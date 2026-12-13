---
summary: "Four design calls we had to make twice: when to read a file, how far back the chart agent can reach, what an eval should grade, and how much freedom the model gets."
---

# Capstone 2 · What the model sees, and what it may do

> **Design questions:** [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · [When the requirements change, what do I do with the design I already have?](ch2-designing-a-deep-agent.md#when-requirements-change) · **Principles:** Guard the Context Window, Boundary Discipline, Redesign From First Principles

[Capstone 1](capstone-1-nine-silent-failures.md) was about infrastructure that returned `200 OK` while the run went wrong. This capstone is about four design calls in the same agent. Each one looked reasonable on the day it was made. The first, how to read uploaded files, was settled before it shipped, and it set the pattern. The other three were guesses: about what users would refer back to, about what to measure, and about what the model could be trusted with.

| Call | The question | First answer | What we learned |
| --- | --- | --- | --- |
| Files | When does an upload get read? | Paste it into the prompt (rejected in design) | The model needs an index in the prompt and content behind a tool. |
| Chart context | Which tables can the chart agent see? | This turn and the one before | Users refer back by meaning, not by recency. |
| Evals | What do we grade? | The routing decision | A right route with a wrong answer is a failed turn. |
| Autonomy | How much may the model do with source data? | As little as possible | Freedom is a setting. Re-set it when the model changes, and only as far as code can check. |

The safe mental model is:

> **Put an index in the prompt and the content behind a tool. Let code own the numbers. Then give the model as much freedom as code can check.**

> **Capstone.** This page draws on the four case studies. You can read it first: each section shows the code it needs and links to the page that builds the piece in full.

## 1 · Files: read at chat time, or extract first?

A user drops a 30-slide deck into the chat and asks about slide 12. Somewhere, something has to turn bytes into text and tables. The design question is when, and who holds the result.

We had four options on the whiteboard:

| Option | When the file is parsed | What it costs |
| --- | --- | --- |
| Paste the file into the prompt with middleware | On every model call | The whole file is re-sent on every turn, and on every step of the agent loop inside a turn. |
| Parse when the agent first asks | During the user's question | The user waits on the parse. A file that can't be read is discovered mid-answer. |
| Mount the uploads as a folder the model can browse | Whenever the model opens a file | Reads go around the check that a file belongs to this chat. |
| Extract at upload, read through tools | Once, when the file arrives | The upload request waits on the picture reads. |

We chose the last row. [Case study 1](case-study-1-file-uploads.md) says it in one line: extract eagerly at upload, read lazily through tools.

The upload does all the slow work before the user asks anything:

```python
def upload(chat_id: str, data: bytes) -> str:
    kind = sniff_kind(data)                  # from the bytes, never the extension
    probe = PROBES[kind](data)               # one prober per kind -> parts
    probe = read_pictures(probe, parallel=8, limit=24)   # vision, best effort per picture
    store_parts(chat_id, probe.parts)        # one object-store prefix per chat
    store_manifest(chat_id, probe)           # written last: the commit marker
    return probe.chip                        # "PowerPoint, 20 slides, 1 picture could not be read"
```

Three things fall out of doing it at upload. Each file is parsed once. Every later read is one object-store GET of a table that was already parsed, so the read path is fast and gives the same answer every time. And a broken file shows up in the upload chip, before the user has asked a question that depends on it.

The model never sees the file. It sees a catalog:

```text
[Files]
a1b2c3d4  Q3_ChannelReview.pptx   PowerPoint, 20 slides   (new this turn)
e5f6a7b8  sales_2025.xlsx          Excel, 3 sheets         (attached earlier)
```

and asks for parts by name with `read_attachment(id, "slide:12")`. Each tool returns a small pointer that says what was read and what was not, and the full rows go to state, where charts and citations pick them up.

Two related ideas are worth knowing:

- **Retrieval.** Two people built BM25 search over file chunks in parallel. Then someone argued that for files this size, showing the full text of a part beats retrieving pieces of it. The catalog now shows a part's full text when the file is under 40k characters.
- **A folder to browse.** Large tool results do go to an object-store path the model can `grep` and read by line range ([Case study 2](case-study-2-files-across-turns.md#offloading-large-tool-results)). That path is read-only. The uploads themselves are never mounted, so every read of a file still passes the check that binds the file to this chat.

The parser will misread some layouts: merged headers, two tables on one sheet. The escape hatch is `run_python` with `part: "original"`, which drops the raw file into a sandbox so the model can parse it with pandas. Eager extraction covers the common case, and the sandbox covers the rest.

**The lesson.** Decide where content lives before you decide what the prompt says. A prompt that holds content grows with every turn and every loop step. A prompt that holds an index stays the same size, and the content is one tool call away.

## 2 · Charts across turns: the window that guessed wrong

The first version of the chart agent did not follow that lesson. It gave the agent the tables from the current turn and the previous turn, and nothing older.

```python
def chart_context(turn: int) -> list[Table]:
    return tables_from(turn) + tables_from(turn - 1)    # the window
```

The window was a guess about how users refer back. Watch a three-turn chat:

```text
Turn 1   "Monthly sales by account"        → t1.1, 10,000 rows → c1 (bar)
Turn 2   "Now the same for call volume"    → t2.1,  5,000 rows → c2 (bar)
Turn 3   "Change the turn 1 chart to a line instead of bar"
```

On turn 3 the window holds turn 3 and turn 2. Turn 1 is gone, and so is the table behind `c1`. The agent can't edit a chart whose data it can't see.

Widening the window does not help. Add one more turn and the prompt now carries 15,000 rows the agent doesn't need. To switch a bar to a line, it needs the chart's code and the table's columns. Make the window bigger again and the user refers back one turn further. Any fixed window is a bet on how far back users reach, and users reach back by meaning ("the turn 1 chart", "the accounts one"), not by distance.

The fix separates two things the first version treated as one: what the model reads to decide, and what code needs to draw.

| | Who needs it | Where it lives |
| --- | --- | --- |
| Every table, every turn, all rows | Code, to bind rows into the chart | One folder per chat, never in the prompt |
| A list of every table and every chart on screen | The model, to resolve "the turn 1 chart" | The prompt: recent turns in full, older tables one line each |
| Rows of this turn's tables and of the charts being edited | The model, to design the chart | The prompt, or a profile when a table is too big |
| Anything else | The model, sometimes | One tool call away: `read_result_rows`, `search_chat` |

In code:

```python
def chart_context(chat: Chat, turn: int, target_charts: list[str]) -> dict:
    in_prompt = chat.tables_of(turn) | chat.tables_used_by(target_charts)
    return {
        "tables": {t.ref: rows_or_profile(t) for t in in_prompt},
        "table_list": chat.table_list(full_turns=3),   # older turns: one line per table
        "chart_list": chat.charts_on_screen(),
    }

def rows_or_profile(t: Table):
    if t.serialized_size <= PROMPT_BUDGET:
        return t.rows
    return t.profile()          # stats per column, then the first and last rows
```

Run turn 3 again:

```text
"Change the turn 1 chart to a line instead of bar"

chart list    #1 c1  turn 1  "Monthly sales by account"  bar  uses t1.1   ← one match
target        c1
in the prompt c1's code, and t1.1 as a profile (10,000 rows is over budget)
the model     edits c1's code: bars become a line; title, colours, data unchanged
saved         c1 v2, same id, so a pin on c1 follows
served        code binds all 10,000 rows of t1.1 into the chart
```

The model never held the 10,000 rows. It didn't need them. A chart page stores code and no rows; the route that serves it binds the rows from the folder. So the model can design a chart over any number of rows, and the rows in the chart can't drift from the table it claims to use.

[Case study 3](case-study-3-chart-agent.md) is the design that came out of this, and [Case study 4](case-study-4-chart-agent-as-built.md#what-the-chart-agent-actually-sees) pins down, turn by turn, what enters the prompt.

**The lesson.** A context window should not be a guess about the user. Keep everything reachable, put an index in the prompt, and load content by reference: the chart being edited, the table named in the notes. It is the same rule as the files section, and the same rule [Step 8d](step-8d-carryover-and-data-manifest.md)'s data manifest applies to carried results.

## 3 · Evals: if routing was right and the answer was wrong, the eval was wrong

Our first evaluation graded routing: which sources the agent chose for a question. It never ran retrieval and never looked at the answer. That is useful and cheap, and it is a small part of the turn.

A routing score can't see the failures we hit. The agent picks the right source and then:

| The route was right, and | A routing score says | The user sees |
| --- | --- | --- |
| The answer promises a chart that was never saved | Pass | "See the chart below", and no chart |
| The edit changed every chart instead of the one asked for | Pass | Three charts changed, one was asked for |
| A figure in the text was never read from the rows | Pass | A number nobody can trace |

If the route was right and the answer was wrong, the eval was measuring the wrong thing. Grade what the user gets. The chart agent writes one score per failure a quality review found, computed by code from the saved turn:

```python
def answer_consistent(answer: str, saved_charts: set[str]) -> float:
    cited = set(re.findall(r"\{\{chart:(\w+)\}\}", answer))
    return 1.0 if cited <= saved_charts else 0.0
```

`chart.answer_consistent`, `chart.edit_scoped` and `chart.numbers_bound` are three of them. The full list, and why every score is code-only and observe-only, is in [Case study 4](case-study-4-chart-agent-as-built.md#scores-code-observe-only-on-every-turn). The mechanics of datasets, graders and paired comparisons are in [Bridge · Evaluating an agent](bridge-evaluation.md).

**The lesson.** Grade the outcome the user sees, and tie each score to a failure someone hit. Keep routing scores as a diagnostic for finding where a failed turn went wrong.

## 4 · Autonomy: a setting you re-set as models improve

The last call was about freedom. Early on, the product team was cautious. They did not want the agent displaying data from the sources on its own. The agent could pass on what a source said. It could not do much with the numbers itself.

The agent was safe, but it was not autonomous enough. A short leash looks like this in code, and the first chart pipeline had one:

```python
CHART_TYPES = set(RENDERERS)              # one hand-written renderer per type

def pin(table_ref: str, chart_type: str) -> Pin:
    assert chart_type in CHART_TYPES      # the model picks from a list; our code draws
    return Pin(table_ref, chart_type)
```

Every rule like this fixed a real bug, and together they capped what the agent could do. A user could not ask for sales as bars and calls as a line on one chart, or chart a ratio that needed a computed column ([Case study 3](case-study-3-chart-agent.md) opens with that list).

Then the models changed. A current model can work in a sandbox and run a simulation that holds up, while every number it shows still traces to a source. So we gave it more freedom. Today the chart agent writes its own chart code, joins tables from different turns and sources in `run_python`, computes new tables, and checks its own render before saving. One real turn in [Case study 4](case-study-4-chart-agent-as-built.md#one-real-turn-field-by-field) drew actual volume with a projection and its confidence band.

Freedom like that is safe only where code can check it. The model owns the design. Code owns the data:

```python
def save_chart(code: str, uses: list[str]) -> ChartVersion:
    tables = [folder.read(ref) for ref in uses]
    errors = (columns_exist(code, tables)
              + numbers_bound(code, tables)      # every number in the chart is in a bound table
              + axes_honest(code))               # bars start at 0, one unit per axis
    if errors:
        raise ChecksFailed(errors)               # sent back to the agent to fix once
    return folder.save_chart(code, uses)         # id and version stamped by code
```

A simulation follows the same rule. Its output is a table like any other, stored with the script that made it and the exact tables it read:

```json
"t3.1": {"turn": 3,
         "made_by": {"kind": "script", "script": "t3.1.py",
                     "inputs": ["t1.3", "t2.1"]}}
```

So a computed number can be traced to its inputs, re-run on refresh, and checked by `numbers_bound` like a number from SQL. A figure the model found in text, such as a target in an attached plan, has to become a one-row table with a `SOURCE` column before a chart may use it. The model can't type a number into chart code and have it pass.

Think of autonomy as a dial with a guard at each setting:

| Setting | The model may | Code guarantees |
| --- | --- | --- |
| Relay | Pass on what a source returned | The source's rows are shown as returned |
| Pick | Choose a table and a chart type from a list | Our code draws every chart |
| Build | Write chart code, join and compute tables, run simulations | Every number is bound to a stored table, every computed table keeps its script and inputs, and checks run before save |

Turning the dial takes evidence. The same project removed a guard that held every source query until an uploaded file had been read. Replays showed the agent read the file first 20 times out of 20, and the guard couldn't tell a question about the file from a request for sales data ([Case study 2](case-study-2-files-across-turns.md#reversals-what-was-built-and-then-removed)). The guard protected against a behaviour the model in production didn't have.

**The lesson.** The amount of freedom you give a model is a setting chosen for the model you had on the day you shipped. Re-test it when the model changes, by replaying real turns. Turn it up only as far as code can check the output, and keep grounding in code so that more freedom never means numbers with no source.

## The pattern

| Call | What looked safe | What to do instead |
| --- | --- | --- |
| Files | Put the file in the prompt, or parse it when asked | Extract once at upload; show a catalog; read parts through tools |
| Chart context | A window of recent turns | Keep every table reachable; list them all; load rows by reference; profile what's too big |
| Evals | A high routing score | Score the user's outcome, one score per real failure |
| Autonomy | Keep the model on a short leash | Re-set the dial when models change; code owns the numbers at every setting |

## Review checklist

- Does the prompt hold an index of content, with the content itself one tool call away?
- Is slow parsing done once, before the user asks, with failures shown where the user will see them?
- Can the agent reach every table in the chat, whatever turn it came from?
- Does a big table reach the model as a profile, while code binds the full rows?
- Does each eval score grade something the user sees, and name the failure it catches?
- For each restriction on the model, can you say which model it was written for, and has it been replayed against the current one?
- At the current setting of the dial, which guarantees live in code and which only in the prompt?

---

!!! check "You should now understand"
    - Why files are extracted at upload and read through tools, and what each rejected option cost
    - Why a fixed window of recent turns breaks on "change the turn 1 chart"
    - How to keep every table reachable while the prompt holds only an index, rows by reference, and profiles
    - Why a right route with a wrong answer is a failed eval, and what to score instead
    - Why autonomy is a setting to re-test as models improve, and what code must guarantee before you turn it up

??? question "Try this"
    **On turn 6 a user says: "Put the turn 2 chart and the turn 5 table side by side." The turn 2 table has 8,000 rows. The turn 5 table has 40. Nothing new is fetched this turn. What does the chart agent's prompt hold, and how does it get the rest?**

    ??? success "Answer"
        The chart list in the prompt shows the turn 2 chart and the turn 5 table, so the main agent can resolve both. If the request is an edit of the turn 2 chart, that chart is a target, so its code is in the prompt and its 8,000-row table arrives as a profile. The turn 5 table is from an earlier turn and is not a target, so its rows are not in the prompt. The table list shows it exists, the main agent names its ref in the notes, and the chart agent reads its 40 rows with `read_result_rows`. When the chart is served, code binds all 8,000 rows and all 40. At no point does the model hold the 8,000 rows, and at no point is either table out of reach because of its age.

*Next: [Case study 1 · Letting an agent read an uploaded file](case-study-1-file-uploads.md) builds the file pipeline from section 1, from a blank whiteboard.*
