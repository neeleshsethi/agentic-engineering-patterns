---
summary: "Four architecture mistakes from one analytics agent, and the small thing behind each: when a file gets read, how far back the chart agent can reach, what an eval grades, and how much freedom the model gets."
---

# Capstone 2 · What the model sees, and what it may do

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 8](primer-8-storing-data.md) storing data.

A user is three turns into a chat with an analytics agent. Turn 1 pulled monthly sales by account, 10,000 rows, and drew a bar chart. Turn 2 pulled call volume, 5,000 rows, and drew another. On turn 3 the user types:

```text
Change the turn 1 chart to a line instead of bar.
```

The agent can't do it. Its chart step was given the tables from this turn and the turn before, and turn 1 has fallen out of that window. The data is still in storage, but nothing puts it in front of the model.

That is one of four architecture mistakes on this page. All four came from the same agent, all four looked reasonable on the day, and each turns on a small thing that is easy to miss:

| Decision | The mistake | What broke | The small thing |
| --- | --- | --- | --- |
| Files | Convert every deck to PDF at upload, so the model could see the slides | The upload task ran out of memory | Extracting at upload was right. Heavy work on that path was not. |
| Chart context | Give the chart agent this turn's tables and the last turn's | "Change the turn 1 chart" failed | Users refer back by meaning, not by recency. |
| Evals | Grade the routing decision | Right route, wrong answer, passing score | A score on an internal step can't see what the user sees. |
| Autonomy | Keep the model on a short leash with source data | Safe, but not autonomous enough | A restriction is tuned to the model you had on the day. |

Three rules came out of the fixes. The prompt holds an index and the content sits behind a tool. Code owns the numbers. The model gets as much freedom as code can check.

Each section goes in the same order: the mistake, the options, what we chose and what it cost, the technique's standard name, and the principle behind the call. The names come from [LangChain's guide to context engineering in Deep Agents](https://docs.langchain.com/oss/python/deepagents/context-engineering), which ships several of these techniques as defaults, so each section says where we kept the default and where we changed it.

> **Design question:** [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · **Principles:** Boundary Discipline, Guard the Context Window, Test Behavior, Not Implementation, Prove It Works

[Capstone 1](capstone-1-nine-silent-failures.md) was about assumptions at the boundaries around the model: state, locks, streams and storage. This page moves up a layer, to what the model is given and what it is allowed to do. Two names recur below. A **table ref** such as `t1.1` means "the first table from turn 1", and a **chart id** such as `c1` means "the first chart in the chat". Code assigns both, and the model uses them to point at things.

## 1 · When a file gets parsed

**The mistake.** An early version converted every uploaded deck to PDF with an office suite, so the model could look at the slides. The conversion ran inside the upload request. It needed about 2.6 GB in a 4 GB task, and the task was killed for running out of memory. Reading chart data from the file's own XML replaced it.

The conversion sat on the upload path because of an earlier choice, and that choice was right. A user drops a 30-slide deck into the chat and asks about slide 12. Something has to turn the bytes into text and tables. The question is when, and who holds the result.

**The options.** We had four on the whiteboard:

| Option | When the file is parsed | What it costs |
| --- | --- | --- |
| Paste the file into the prompt | On every model call | The whole file is re-sent on every turn, and on every step of the agent loop inside a turn. |
| Parse when the agent first asks | During the user's question | The user waits on the parse. A file that can't be read is found halfway through an answer. |
| Mount the uploads as a folder the model can browse | Whenever the model opens a file | The check that a file belongs to this chat moves out of the one tool that does it now and into the mount. |
| Extract at upload, read through tools | Once, when the file arrives | Slower uploads, and every file is parsed whether or not anyone asks about it. |

**The choice.** The last row. The upload does the slow work before the user asks anything:

```python
def upload(chat_id: str, data: bytes) -> str:
    kind = sniff_kind(data)                  # from the bytes, never the extension
    parsed = PARSERS[kind](data)             # one parser per file type -> named parts
    parsed = read_pictures(parsed, parallel=8, limit=24)   # vision model, best effort
    store_parts(chat_id, parsed.parts)       # one storage prefix per chat
    store_manifest(chat_id, parsed)          # written last, so a half-done upload is never visible
    return parsed.status_line                # "PowerPoint, 20 slides, 1 picture could not be read"
```

A **part** is the unit the agent reads: `slide:12`, `sheet:Data`, `page:3:table:1`. The status line is what the user sees on the file in the chat, so a picture that couldn't be read shows up there, before anyone asks about it. Each file is parsed once, and every later read is one storage lookup: fast, and the same answer every time.

The model never sees the file. It sees a catalog of the files in the chat:

```text
[Files]
a1b2c3d4  Q3_Review.pptx          PowerPoint, 20 slides   (new this turn)
e5f6a7b8  sales_2025.xlsx          Excel, 3 sheets         (attached earlier)
```

and asks for parts by name with `read_attachment(id, "slide:12")`. The model gets the rows or text it asked for, up to a size cap, with pointer fields that say what is still unread. A typed evidence record goes into the agent's state, where charts and citations pick it up. [Case study 1](case-study-1-file-uploads.md) builds this pipeline in full.

**What it costs.** The design pays these on purpose:

- **The upload waits.** Picture reads run during the upload request: 8 at a time, up to 24 per file. A deck full of charts takes longer to attach.
- **Every file is parsed, asked about or not.** The alternative moves the wait, and the failures, into the middle of an answer.
- **A parser bug is baked into stored parts.** The design limits this. Cells are stored as the raw strings from the file, and numbers and header names are worked out when a part is read. A fix to the number parser applies to old uploads without a re-upload.
- **Heavy work can't live on that path.** That is the mistake at the top of this section. The right place to parse a file is the wrong place for a job that needs most of the task's memory. Picture reads stay because they are slow but light: they wait on a model, not on memory.

The parser will still misread some layouts: merged headers, two tables on one sheet. The escape hatch is `run_python` with `part: "original"`, which puts the raw file in a sandbox, an isolated environment for running the model's code, so the model can parse it with pandas.

The folder option came back for one job: tool results too big for the prompt go to a read-only path the model can `grep`. Uploads are never mounted, so every file read still passes the check that ties it to this chat.

**Names for it.** The catalog with parts read on demand is **progressive disclosure**: the prompt carries a one-line description of everything, and full content loads only when it's needed. Deep Agents does the same for skills. It reads each skill's frontmatter at startup and loads the rest only when the skill looks relevant. The read-only path is **context offloading**. Deep Agents does it by default: a tool result over 20,000 tokens is written to the backend, and the model gets a file path and a short preview. We kept that middleware and changed three things. Offloads live in object storage per chat rather than in checkpointed state, which [Case study 3](case-study-3-chart-agent.md) found had a size budget that silently cut large results. Their content is reflowed to one value per line, so `grep` and line-range reads page through it cleanly. And the path is read-only, so the model can't edit its own evidence.

**Principle · Boundary Discipline.** Parse raw data into your own types where it enters the system, and trust those types inside. The upload is that boundary: bytes become named parts once, and every later step reads parts. The tool is a second boundary: `read_attachment` checks that the file belongs to this chat on every read, which is why mounting the uploads lost.

## 2 · How far back the chart agent can reach

**The mistake.** The first chart agent got the tables from the current turn and the previous turn, and nothing older:

```python
def chart_context(turn: int) -> list[Table]:
    return tables_from(turn) + tables_from(turn - 1)    # the window
```

It looked reasonable. Most edits are about the chart just drawn, and old tables cost prompt space. Back to the chat from the top of the page:

```text
Turn 1   "Monthly sales by account"        → t1.1, 10,000 rows → c1 (bar)
Turn 2   "Now the same for call volume"    → t2.1,  5,000 rows → c2 (bar)
Turn 3   "Change the turn 1 chart to a line instead of bar"
```

On turn 3 the window holds turns 3 and 2. The table behind `c1` is gone, so the agent can't edit `c1`.

**The options.** Widening the window does not fix it. Add one more turn and the prompt also carries turn 2's tables, which this edit doesn't need. To switch a bar to a line, it needs the chart's code and the table's columns. Make the window bigger again and the user refers back one turn further. Any fixed window is a bet on how far back users reach, and users reach back by meaning ("the turn 1 chart", "the accounts one"), not by distance.

**The choice.** Separate two things the first version treated as one: what the model reads to decide, and what code needs to draw.

| | Who needs it | Where it lives |
| --- | --- | --- |
| Every table, every turn, all rows | Code, to put rows into the chart | One storage folder per chat, never in the prompt |
| A list of recent tables and every chart on screen | The model, to resolve "the turn 1 chart" | The prompt: tables from the last 3 data turns, and every chart on screen with the tables it uses |
| Rows of this turn's tables and of the charts being edited | The model, to design the chart | The prompt, or a profile when a table is too big |
| Anything else | The model, sometimes | One tool call away: `search_tables` finds an older table, `read_result_rows` reads it, `search_chat` searches the conversation |

A **profile** is a summary of a table the model can design from: the column names and types, a few statistics per column, then the first and last rows. Ten thousand rows of monthly sales become a few dozen lines.

??? tip "New to this? Building a table profile"
    A profile keeps what you need to design a chart (column names, types, ranges, a few rows from each end) and drops the rest. The first rows alone would hide the range, since here they show January only. Min and max of a text column mean something only when the text sorts in a useful order, like these ISO dates.

    === "Python"

        ```python
        rows = [{"month": f"2025-{m:02d}", "account": a, "sales": m * 10 + i}
                for m in range(1, 13) for i, a in enumerate("ABC")]

        def profile(rows, ends=2):
            cols = {}
            for name in rows[0]:
                values = [r[name] for r in rows]
                cols[name] = {"type": type(values[0]).__name__,
                              "min": min(values), "max": max(values),
                              "distinct": len(set(values))}
            return {"rows": len(rows), "columns": cols,
                    "first": rows[:ends], "last": rows[-ends:]}

        p = profile(rows)
        print(p["rows"], p["columns"]["month"]["min"], p["columns"]["month"]["max"])
        print(p["columns"]["sales"])
        ```

        This prints `36 2025-01 2025-12`, then `{'type': 'int', 'min': 10, 'max': 122, 'distinct': 36}`.

    === "JavaScript"

        ```javascript
        const rows = [];
        for (let m = 1; m <= 12; m++) {
          ["A", "B", "C"].forEach((a, i) => {
            rows.push({ month: `2025-${String(m).padStart(2, "0")}`, account: a, sales: m * 10 + i });
          });
        }

        function profile(rows, ends = 2) {
          const columns = {};
          for (const name of Object.keys(rows[0])) {
            const values = rows.map((r) => r[name]);
            const sorted = [...values].sort((x, y) => (x < y ? -1 : x > y ? 1 : 0));
            columns[name] = {
              type: typeof values[0],
              min: sorted[0],
              max: sorted[sorted.length - 1],
              distinct: new Set(values).size,
            };
          }
          return { rows: rows.length, columns, first: rows.slice(0, ends), last: rows.slice(-ends) };
        }

        const p = profile(rows);
        console.log(p.rows, p.columns.month.min, p.columns.month.max);
        console.log(p.columns.sales);
        ```

        This prints `36 2025-01 2025-12`, then `{ type: 'number', min: 10, max: 122, distinct: 36 }`. JavaScript's default `sort` compares as text, so the function passes its own comparison.

```python
def chart_context(chat: Chat, turn: int, target_charts: list[str]) -> dict:
    in_prompt = chat.tables_of(turn) | chat.tables_used_by(target_charts)
    return {
        "tables": {t.ref: rows_or_profile(t) for t in in_prompt},
        "table_list": chat.table_list(data_turns=3),   # older tables: search_tables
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

**What it costs.** A table outside the prompt is one tool call away, and the model has to make that call. Ask for a new chart over an older table and the agent must read it first; if it doesn't, it works without it. The fix shipped in the handoff: the main agent names the table ref in its notes to the chart agent, and the chart agent reads it. That still relies on the model making the call. Passing the refs to the chart agent as an argument, and having code add them to the prompt, would make it a code guarantee.

This looks like the lookup tool that [Chapter 2](ch2-designing-a-deep-agent.md#how-much-the-model-sees) rejects, and the difference is what the model knows. Chapter 2 rejected a lookup for held results because the model only looks up what it suspects exists. Here the chart list and the table list show the model what exists, and the tool only fetches rows. Numbers still reach a chart only through code binding stored rows, never through the model reusing figures it remembers. [Case study 3](case-study-3-chart-agent.md) is the full design that came out of this failure, and [Case study 4](case-study-4-chart-agent-as-built.md) is how it shipped.

**Names for it.** Three techniques, each a little different from the framework default:

- **Context offloading.** Deep Agents offloads by size: a result over a threshold leaves the prompt, and a path and a preview stay behind. Here every table is stored outside the prompt whatever its size, the table list is the index, and code brings back only this turn's tables and those behind the charts being edited.
- **Compression.** Deep Agents compresses the conversation: when it nears 85% of the model's window (where the model's input limit is known), it summarizes the history and keeps the most recent part. The chart agent compresses one table at a time, when that table is over its budget. The design first sent big tables to the generic offload, which leaves a path and the first few rows. It shipped with a profile instead, because column types and ranges are what the model needs to design a chart. The first ten rows of 10,000 rows of sales show ten accounts and none of the range.
- **Context isolation.** The chart agent is a subagent with its own context. Deep Agents' `task` tool starts a subagent in a fresh context and gets back one final report. Our chart agent's prompt is built by code from a fixed list: earlier questions and answers, the main agent's notes, this turn's tables, and the two lists. It hands back the charts that now exist.

**Principle · Guard the Context Window.** Widening the window would have bolted more rows onto the old design. Splitting storage from the prompt let the prompt hold only what the model decides with: refs, two lists, and rows or a profile for the tables in play. The 10,000 rows stay in storage, and code fills them in when the chart is served, so the model never holds data it would only copy.

## 3 · What an eval grades { #3-evals-if-routing-was-right-and-the-answer-was-wrong-the-eval-was-wrong }

**The mistake.** Our first evaluation graded routing: which data sources the agent chose. It never ran retrieval or looked at the answer. That is cheap, and it covers a small part of the turn.

**What broke.** A routing score can't see the failures we hit. The agent picks the right source and then:

| The route was right, and | A routing score says | The user sees |
| --- | --- | --- |
| The answer points at a chart that was never saved | Pass | A gap where the chart should be |
| The edit changed every chart instead of the one asked for | Pass | Three charts changed, one was asked for |
| A figure in the text was never read from the rows | Pass | A number nobody can trace |

**The choice.** If the route was right and the answer was wrong, the eval was measuring the wrong thing. Grade what the user gets. The chart agent writes one score per failure a quality review found, computed by code from the saved turn. The answer points at charts with `{{chart:id}}` markers, which the app replaces with the chart:

```python
def answer_consistent(answer: str, saved_charts: set[str]) -> float:
    cited = set(re.findall(r"\{\{chart:(\w+)\}\}", answer))   # charts the answer points at
    return 1.0 if cited <= saved_charts else 0.0
```

A promise with no marker, like "see the chart below" on a turn that drew nothing, is caught by a separate score, `delivered`, which checks the turn showed at least one chart. Two more are `edit_scoped` (on an edit turn, only the charts asked for changed) and `numbers_bound` (every number in the chart is in a stored table).

The scores are observe-only. They are written to the trace and never block a save or change what the user sees. Blocking belongs to the checks that run before a chart is saved. A noisy score that could block would break production.

**What it costs.** Code scores check only what can be stated exactly. Whether a chart is clear, or whether the agent reused the right table, needs a second model as a judge, and those judges are not built yet. [Bridge · Evaluating an agent](bridge-evaluation.md) covers datasets, graders and how to compare two runs.

**Names for it.** Grading one decision inside the agent, like the route, is **single-step** or component evaluation. Grading the sequence of steps and tool calls is **trajectory** evaluation. Grading what the user got is **outcome**, or final-response, evaluation. Scores computed by code from the saved turn are **code-based graders**, as opposed to model judges.

**Principle · Test Behavior, Not Implementation.** A test should fail when what the user sees breaks and keep passing when only the internals change. Break the answer and the routing score still passes, so it proved nothing about the answer. The route is internals. Keep routing scores as a diagnostic for finding where a failed turn went wrong, not as the grade.

## 4 · How much freedom the model gets

**The mistake.** We kept the model on a short leash, and the smallest example shows the cost. A middleware once held every data-source query until the uploaded file had been read. Replays of recorded turns showed the agent read the file first 20 times out of 20 on its own. The guard also couldn't tell a question about the file from a plain request for sales data, so it held those requests too. Twenty clean replays don't prove the model never skips the file; they bound how often it does. Against a guard that was certainly holding good requests, that was enough, and the guard went.

The same thing happened at a larger scale. Early on, the people who owned the product were cautious. They did not want the agent displaying data from the sources on its own. The agent could pass on what a source said. It could not do much with the numbers itself. A short leash looks like this in code, and the first chart pipeline had one:

```python
CHART_TYPES = set(RENDERERS)              # one hand-written renderer per type

def pin(table_ref: str, chart_type: str) -> ChartChoice:
    if chart_type not in CHART_TYPES:     # the model picks from a list; our code draws
        raise ValueError(chart_type)
    return ChartChoice(table_ref, chart_type)
```

**What broke.** Nothing crashed. Each rule like this fixed a real bug. Together they capped what the agent could do: no sales-as-bars with calls-as-a-line on one chart, no ratio that needed a computed column. Safe, yes, and far short of what the agent could have done.

**The choice.** Then the models changed. A current model can work in a sandbox and run a simulation that holds up, while code checks that every number it shows is in a stored table. So we gave it more freedom, in concrete steps:

- **It writes its own chart code.** No fixed list of types. It renders each chart at desktop and phone width (900 px and 380 px), looks at the screenshots, and fixes what it sees before saving.
- **It computes.** `run_python` joins tables from different turns and sources and builds new tables. One real turn drew actual volume with a projection and its confidence band.
- **It finds what it needs.** Asked how a product is doing against a target in an attached plan, it drew the target line in all 18 prototype runs. When the main agent left the figure out of its notes, the chart agent could search the chat for it.

Freedom like that is safe only where code can check it. The model decides the design, and code checks the data before anything is saved:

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
{"t3.1": {"turn": 3,
          "made_by": {"kind": "script", "script": "t3.1.py",
                      "inputs": ["t1.3", "t2.1"]}}}
```

So a computed number can be traced to its inputs, re-run when the chart is refreshed, and checked by `numbers_bound` like a number from SQL. A figure the model found in text, such as a target in an attached plan, has to become a one-row table with a `SOURCE` column before a chart may use it, so the model can't type a number straight into chart code and have it pass. That binds the number to a table, not to the sentence it came from. The model writes the one-row table and its `SOURCE` label itself, so a mistyped target would still pass. Checking the value against the part of the file it was read from would close that gap.

Think of autonomy as a dial with a guard at each setting:

| Setting | The model may | Code guarantees |
| --- | --- | --- |
| Relay | Pass on what a source returned | The source's rows are shown as returned |
| Pick | Choose a table and a chart type from a list | Our code draws every chart |
| Build | Write chart code, join and compute tables, run simulations | Every number is bound to a stored table, every computed table keeps its script and inputs, and checks run before save |

**What it costs.** New charts run on a top-tier model because writing the code is the hardest step. Edits over tables the agent already has moved to a mid-tier model only after a side-by-side run: 18 charts out of 18 passed every check before save, the median time was 22 seconds against 41, and the drawings came out the same. Those are pre-save checks, so they show the charts were valid, not that each was the one the user wanted. And some guarantees end up in the prompt, not in code. The footnote "Target from the plan; not refreshed" comes from the chart agent's instructions, so it holds only as long as the model follows them.

**Names for it.** Running model-written code in an isolated environment is **sandboxed code execution**. Deep Agents adds an `execute` tool when a sandbox backend is configured, and its guide advises writing large outputs to files. We went further. Every output comes back as a table stored with its script and inputs, so a computed number keeps its **provenance** and passes the same checks as a number from SQL.

**Principle · Prove It Works.** The guard and the leash both rested on a belief about how the model behaved, formed on an older model. Replaying recorded turns against the current model tested that belief, and the replays stay as eval cases, so the next model is tested the same way. That let us delete the guard, and turn the dial up only as far as code can verify the output.

## The four calls side by side

| Decision | The mistake | What to do instead | Cost you accept | Technique · principle |
| --- | --- | --- | --- | --- |
| Files | Heavy conversion on the upload path | Extract once at upload; show a catalog; read parts through tools | Slower uploads; parsing files nobody asks about | Progressive disclosure, offloading · Boundary Discipline |
| Chart context | A window of recent turns | Keep every table reachable; list them all; load rows by reference; profile what's too big | The model must make a tool call for older tables | Offloading, compression, isolation · Guard the Context Window |
| Evals | A high routing score | Score the user's outcome, one score per real failure | Code scores check only what can be stated exactly | Outcome evaluation, code-based graders · Test Behavior, Not Implementation |
| Autonomy | Keep the model on a short leash | Re-set the dial when models change; code owns the numbers at every setting | A stronger model on the hard steps; some guarantees live in the prompt | Sandboxed execution, provenance · Prove It Works |

## Review checklist

- Does the prompt hold an index, with the content one tool call away?
- Is anything heavy running on a path every request takes, like the upload?
- Can the agent reach every table in the chat, whatever turn it came from?
- Does each eval score grade something the user sees, and name the failure it catches?
- For each restriction on the model, has it been replayed against the current model?
- Which of your guarantees live in code, and which only in the prompt?

---

!!! check "You should now understand"
    - Why files are extracted at upload and read through tools, and why heavy conversion can't share that path
    - Why a fixed window of recent turns breaks on "change the turn 1 chart"
    - How to keep every table reachable while the prompt holds only an index, rows by reference, and profiles
    - Where each fix matches a standard technique (progressive disclosure, offloading, compression, isolation) and where it departs from the framework default
    - Why a right route with a wrong answer is a failed eval, and what to score instead
    - Why autonomy is a setting to re-test as models improve, and what code must guarantee before you turn it up

??? question "Try this"
    **On turn 6 a user says: "Put the turn 2 chart and the turn 5 table side by side." The turn 2 table has 8,000 rows. The turn 5 table has 40. Nothing new is fetched this turn. What does the chart agent's prompt hold, and how does it get the rest?**

    ??? success "Answer"
        The chart list in the prompt shows the turn 2 chart, and the table list shows the turn 5 table as long as turn 5 is among the last 3 turns that fetched data. So the main agent can resolve both. If the request is an edit of the turn 2 chart, that chart is a target, so its code is in the prompt and its 8,000-row table arrives as a profile. The turn 5 table is from an earlier turn and is not a target, so its rows are not in the prompt. The table list shows it exists, the main agent names its ref in the notes, and the chart agent reads its 40 rows with `read_result_rows`. When the chart is served, code fills in all 8,000 rows and all 40. At no point does the model hold the 8,000 rows, and at no point is either table out of reach because of its age.

*Next: [Capstone 3 · Pull, don't push: an agent that holds big data](capstone-3-pull-dont-push.md) covers the other half of this page: not how much the model may do, but how much it should see.*
