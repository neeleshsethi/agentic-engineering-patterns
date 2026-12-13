---
summary: "Four design calls we had to make twice: when to read a file, how far back the chart agent can reach, what an eval should grade, and how much freedom the model gets."
---

# Capstone 2 · What the model sees, and what it may do

A user is three turns into a chat with an analytics agent. Turn 1 pulled monthly sales by account, 10,000 rows, and drew a bar chart. Turn 2 pulled call volume, 5,000 rows, and drew another. On turn 3 the user types:

```text
Change the turn 1 chart to a line instead of bar.
```

The agent can't do it. Its chart step was given the tables from this turn and the turn before, and turn 1 has fallen out of that window. The data is sitting in storage. The model can't see it.

That failure is the subject of this page, along with three other design calls from the same agent. Each one decides what the model sees or what it may do. Each looked reasonable on the day it was made:

| Call | The question | First answer | What we learned |
| --- | --- | --- | --- |
| Files | When does an uploaded file get read? | Paste it into the prompt (rejected before launch) | Put an index in the prompt and the content behind a tool. |
| Chart context | Which tables can the chart agent see? | This turn and the one before | Users refer back by meaning, not by recency. |
| Evals | What do we grade? | The routing decision | A right route with a wrong answer is a failed turn. |
| Autonomy | How much may the model do with source data? | As little as possible | Freedom is a setting. Re-set it when the model changes, and only as far as code can check. |

The safe mental model is:

> **Put an index in the prompt and the content behind a tool. Let code own the numbers. Then give the model as much freedom as code can check.**

> **Design questions:** [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · [When the requirements change, what do I do with the design I already have?](ch2-designing-a-deep-agent.md#when-requirements-change) · **Principles:** Guard the Context Window, Boundary Discipline, Redesign From First Principles

[Capstone 1](capstone-1-nine-silent-failures.md) was about infrastructure that returned `200 OK` while the run went wrong. This page moves up a layer, to design. Two names recur below. A **table ref** such as `t1.1` means "the first table from turn 1", and a **chart id** such as `c1` means "the first chart in the chat". Code assigns both, and the model uses them to point at things.

## 1 · Files: read at chat time, or extract first?

The file case came first, and it set the pattern the chart agent should have followed.

A user drops a 30-slide deck into the chat and asks about slide 12. Something has to turn the bytes into text and tables. The design question is when, and who holds the result.

We had four options on the whiteboard:

| Option | When the file is parsed | What it costs |
| --- | --- | --- |
| Paste the file into the prompt | On every model call | The whole file is re-sent on every turn, and on every step of the agent loop inside a turn. |
| Parse when the agent first asks | During the user's question | The user waits on the parse. A file that can't be read is found halfway through an answer. |
| Mount the uploads as a folder the model can browse | Whenever the model opens a file | Reads go around the check that a file belongs to this chat. |
| Extract at upload, read through tools | Once, when the file arrives | Slower uploads, and every file is parsed whether or not anyone asks about it. |

We chose the last row. The upload does the slow work before the user asks anything:

```python
def upload(chat_id: str, data: bytes) -> str:
    kind = sniff_kind(data)                  # from the bytes, never the extension
    parsed = PARSERS[kind](data)             # one parser per file type -> named parts
    parsed = read_pictures(parsed, parallel=8, limit=24)   # vision model, best effort
    store_parts(chat_id, parsed.parts)       # one storage prefix per chat
    store_manifest(chat_id, parsed)          # written last, so a half-done upload is never visible
    return parsed.status_line                # "PowerPoint, 20 slides, 1 picture could not be read"
```

A **part** is the unit the agent reads: `slide:12`, `sheet:Data`, `page:3:table:1`. The status line is what the user sees on the file in the chat, so a picture that couldn't be read shows up there, before anyone asks about it.

In return, each file is parsed once, and every later read is one storage lookup of an already-parsed table: fast, and the same answer every time.

The model never sees the file. It sees a catalog of the files in the chat:

```text
[Files]
a1b2c3d4  Q3_ChannelReview.pptx   PowerPoint, 20 slides   (new this turn)
e5f6a7b8  sales_2025.xlsx          Excel, 3 sheets         (attached earlier)
```

and asks for parts by name with `read_attachment(id, "slide:12")`. The tool returns a short note of what was read and what wasn't, and the full rows go into the agent's state, where charts and citations pick them up.

The costs in the last row are real, and the design pays them on purpose:

- **The upload waits.** Picture reads run during the upload request: 8 at a time, up to 24 per file. A deck full of charts takes longer to attach.
- **Every file is parsed, asked about or not.** The alternative moves the wait, and the failures, into the middle of an answer.
- **A parser bug is baked into stored parts.** The design limits this. Cells are stored as the raw strings from the file, and numbers and header names are worked out when a part is read. A fix to the number parser applies to old uploads without a re-upload.
- **Heavy conversion can't live on that path.** An early version used an office suite to convert each deck to PDF so the model could see the slides. It needed about 2.6 GB inside a 4 GB task and was killed for running out of memory. Reading chart data from the file's own XML replaced it.

The parser will still misread some layouts: merged headers, two tables on one sheet. The escape hatch is `run_python` with `part: "original"`, which puts the raw file in a sandbox, an isolated process where the model's code runs, so the model can parse it with pandas.

The folder option came back only for tool results too big for the prompt: those go to a read-only path the model can `grep`. Uploads are never mounted, so every file read still passes the check that ties it to this chat.

**The lesson.** Decide where content lives before you decide what the prompt says. A prompt that holds content grows with every turn and every loop step. A prompt that holds an index stays the same size, and the content is one tool call away.

## 2 · Charts across turns: the window that guessed wrong

The first chart agent did not follow that lesson. It got the tables from the current turn and the previous turn, and nothing older:

```python
def chart_context(turn: int) -> list[Table]:
    return tables_from(turn) + tables_from(turn - 1)    # the window
```

Back to the chat from the top of the page:

```text
Turn 1   "Monthly sales by account"        → t1.1, 10,000 rows → c1 (bar)
Turn 2   "Now the same for call volume"    → t2.1,  5,000 rows → c2 (bar)
Turn 3   "Change the turn 1 chart to a line instead of bar"
```

On turn 3 the window holds turns 3 and 2. The table behind `c1` is gone, so the agent can't edit `c1`.

Widening the window does not fix it. Add one more turn and the prompt carries 15,000 rows the agent doesn't need. To switch a bar to a line, it needs the chart's code and the table's columns. Make the window bigger again and the user refers back one turn further. Any fixed window is a bet on how far back users reach, and users reach back by meaning ("the turn 1 chart", "the accounts one"), not by distance.

The fix separates two things the first version treated as one: what the model reads to decide, and what code needs to draw.

| | Who needs it | Where it lives |
| --- | --- | --- |
| Every table, every turn, all rows | Code, to put rows into the chart | One storage folder per chat, never in the prompt |
| A list of every table and every chart on screen | The model, to resolve "the turn 1 chart" | The prompt: the last 3 turns in full, older tables one line each |
| Rows of this turn's tables and of the charts being edited | The model, to design the chart | The prompt, or a profile when a table is too big |
| Anything else | The model, sometimes | One tool call away: `read_result_rows`, `search_chat` |

A **profile** is a summary of a table the model can design from: the column names and types, a few statistics per column, then the first and last rows. Ten thousand rows of monthly sales become a few dozen lines.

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
    return t.profile()          # columns, stats per column, first and last rows
```

Run turn 3 again:

```text
"Change the turn 1 chart to a line instead of bar"

chart list    #1 c1  turn 1  "Monthly sales by account"  bar  uses t1.1   ← one match
target        c1
in the prompt c1's code, and t1.1 as a profile (10,000 rows is over budget)
the model     edits c1's code: bars become a line; title, colours, data unchanged
saved         c1 version 2, same id, so a copy pinned to a dashboard follows it
served        code fills in all 10,000 rows of t1.1 when the chart loads
```

The model never held the 10,000 rows. A saved chart stores code and no rows, and the route that serves it fills them in, so a chart can't drift from the table it claims to use.

This design costs something too. A table outside the prompt is one tool call away, and the model has to make that call. Ask for a new chart over an older table and the agent must read it first; if it doesn't, it works without it. The fix is in the handoff: the main agent names the table ref in its notes to the chart agent, and the chart agent reads it. [Case study 3](case-study-3-chart-agent.md) is the full design that came out of this failure, and [Case study 4](case-study-4-chart-agent-as-built.md) is how it shipped.

**The lesson.** A context window should not be a guess about the user. Keep everything reachable, put an index in the prompt, and load content by reference: the chart being edited, the table named in the notes. It is the same rule as the files section.

## 3 · Evals: if routing was right and the answer was wrong, the eval was wrong

Our first evaluation graded routing: which data sources the agent chose. It never ran retrieval or looked at the answer. That is cheap, and it covers a small part of the turn.

A routing score can't see the failures we hit. The agent picks the right source and then:

| The route was right, and | A routing score says | The user sees |
| --- | --- | --- |
| The answer promises a chart that was never saved | Pass | "See the chart below", and no chart |
| The edit changed every chart instead of the one asked for | Pass | Three charts changed, one was asked for |
| A figure in the text was never read from the rows | Pass | A number nobody can trace |

If the route was right and the answer was wrong, the eval was measuring the wrong thing. Grade what the user gets. The chart agent writes one score per failure a quality review found, computed by code from the saved turn:

```python
def answer_consistent(answer: str, saved_charts: set[str]) -> float:
    cited = set(re.findall(r"\{\{chart:(\w+)\}\}", answer))   # charts the answer points at
    return 1.0 if cited <= saved_charts else 0.0
```

Two more are `edit_scoped` (on an edit turn, only the charts asked for changed) and `numbers_bound` (every number in the chart is in a stored table). The scores are observe-only: they are written to the trace and never block a save or change what the user sees. Blocking belongs to the checks that run before a chart is saved. A noisy score that could block would break production.

Code scores have a limit. They check only what can be stated exactly. Whether a chart is clear, or whether the agent reused the right table, needs a second model as a judge, and those judges are not built yet. [Bridge · Evaluating an agent](bridge-evaluation.md) covers datasets, graders and how to compare two runs.

**The lesson.** Grade the outcome the user sees, and tie each score to a failure someone hit. Keep routing scores as a diagnostic for finding where a failed turn went wrong.

## 4 · Autonomy: a setting you re-set as models improve

Start with a guard we deleted. A middleware once held every data-source query until the uploaded file had been read. Replays of real turns showed the agent read the file first 20 times out of 20 on its own. The guard also couldn't tell a question about the file from a plain request for sales data, so it held those requests too. It protected against a behaviour the model in production didn't have, and it went.

The same thing happened at a larger scale. Early on, the product team was cautious. They did not want the agent displaying data from the sources on its own. The agent could pass on what a source said. It could not do much with the numbers itself. The agent was safe, but it was not autonomous enough.

A short leash looks like this in code, and the first chart pipeline had one:

```python
CHART_TYPES = set(RENDERERS)              # one hand-written renderer per type

def pin(table_ref: str, chart_type: str) -> ChartChoice:
    assert chart_type in CHART_TYPES      # the model picks from a list; our code draws
    return ChartChoice(table_ref, chart_type)
```

Each rule like this fixed a real bug. Together they capped what the agent could do: no sales-as-bars with calls-as-a-line on one chart, no ratio that needed a computed column.

Then the models changed. A current model can work in a sandbox and run a simulation that holds up, while every number it shows still traces to a source. So we gave it more freedom, in concrete steps:

- **It writes its own chart code.** No fixed list of types. It renders each chart at desktop and phone width (900 px and 380 px), looks at the screenshots, and fixes what it sees before saving. On edits, a mid-tier model saved 18 charts out of 18 that passed every check.
- **It computes.** `run_python` joins tables from different turns and sources and builds new tables. One real turn drew actual volume with a projection and its confidence band.
- **It finds what it needs.** Asked how a brand is doing against a target in an attached plan, it drew the target line in all 18 prototype runs. When the main agent left the figure out of its notes, the chart agent could search the chat for it.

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

So a computed number can be traced to its inputs, re-run when the chart is refreshed, and checked by `numbers_bound` like a number from SQL. A figure the model found in text, such as a target in an attached plan, has to become a one-row table with a `SOURCE` column before a chart may use it. The model can't type a number into chart code and have it pass.

Think of autonomy as a dial with a guard at each setting:

| Setting | The model may | Code guarantees |
| --- | --- | --- |
| Relay | Pass on what a source returned | The source's rows are shown as returned |
| Pick | Choose a table and a chart type from a list | Our code draws every chart |
| Build | Write chart code, join and compute tables, run simulations | Every number is bound to a stored table, every computed table keeps its script and inputs, and checks run before save |

Turning the dial up has costs. New charts run on a top-tier model because writing the code is the hardest step. Edits over tables the agent already has moved to a mid-tier model only after a side-by-side run: a median of 22 seconds against 41, and the same drawings. And some guarantees end up in the prompt, not in code. The footnote "Target from the brand plan; not refreshed" comes from the chart agent's instructions, so it holds only as long as the model follows them. Know which of your guarantees are code and which are prompt.

**The lesson.** The amount of freedom you give a model is a setting chosen for the model you had on the day you shipped. Re-test it when the model changes, by replaying real turns. Turn it up only as far as code can check the output, and keep grounding in code so that more freedom never means numbers with no source.

## The pattern

| Call | What looked safe | What to do instead | Cost you accept |
| --- | --- | --- | --- |
| Files | Put the file in the prompt, or parse it when asked | Extract once at upload; show a catalog; read parts through tools | Slower uploads; parsing files nobody asks about |
| Chart context | A window of recent turns | Keep every table reachable; list them all; load rows by reference; profile what's too big | The model must make a tool call for older tables |
| Evals | A high routing score | Score the user's outcome, one score per real failure | Code scores check only what can be stated exactly |
| Autonomy | Keep the model on a short leash | Re-set the dial when models change; code owns the numbers at every setting | A stronger model on the hard steps; some guarantees live in the prompt |

## Review checklist

- Does the prompt hold an index, with the content one tool call away?
- Can the agent reach every table in the chat, whatever turn it came from?
- Does each eval score grade something the user sees, and name the failure it catches?
- For each restriction on the model, has it been replayed against the current model?
- Which of your guarantees live in code, and which only in the prompt?

---

!!! check "You should now understand"
    - Why files are extracted at upload and read through tools, and what that choice costs
    - Why a fixed window of recent turns breaks on "change the turn 1 chart"
    - How to keep every table reachable while the prompt holds only an index, rows by reference, and profiles
    - Why a right route with a wrong answer is a failed eval, and what to score instead
    - Why autonomy is a setting to re-test as models improve, and what code must guarantee before you turn it up

??? question "Try this"
    **On turn 6 a user says: "Put the turn 2 chart and the turn 5 table side by side." The turn 2 table has 8,000 rows. The turn 5 table has 40. Nothing new is fetched this turn. What does the chart agent's prompt hold, and how does it get the rest?**

    ??? success "Answer"
        The chart list in the prompt shows the turn 2 chart and the turn 5 table, so the main agent can resolve both. If the request is an edit of the turn 2 chart, that chart is a target, so its code is in the prompt and its 8,000-row table arrives as a profile. The turn 5 table is from an earlier turn and is not a target, so its rows are not in the prompt. The table list shows it exists, the main agent names its ref in the notes, and the chart agent reads its 40 rows with `read_result_rows`. When the chart is served, code fills in all 8,000 rows and all 40. At no point does the model hold the 8,000 rows, and at no point is either table out of reach because of its age.

*Next: [Case study 1 · Letting an agent read an uploaded file](case-study-1-file-uploads.md) builds the file pipeline from section 1, from a blank whiteboard.*
