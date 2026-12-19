---
summary: "What shipped after the chart-agent design: model routing, why the old engine was slow and what fixed it, content-addressed storage, code-only scores, refresh scenario by scenario, and one real turn traced to its files."
---

# Case study 4 · The chart agent, as built

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 8](primer-8-storing-data.md) storing data.

> **Design questions:** [When it breaks, how do I fix it for real?](ch2-designing-a-deep-agent.md#fixing-it-for-real) · [Where are the boundaries, and who may write what?](ch2-designing-a-deep-agent.md#boundaries) · **Principles:** Explain the Number, Make Operations Idempotent, Prove It Works

A new deployment went live before one warehouse source's settings were loaded. When a user refreshed a pinned chart over that source, refresh answered `static`, because it could not run the query. On the backend, `static` freezes a pin's refresh for good. A configuration gap that would have been fixed in the next deploy permanently disabled refresh on every pin over that source, with no error anyone would notice. The fix was a separate answer, `unchanged` with a reason, for "this can't refresh here, today", kept apart from `static`, which means "this can never refresh".

That bug is the kind this page is about. [Case study 3](case-study-3-chart-agent.md) was the design as it was argued, reviewed adversarially but not yet built. This page is the same system after about a dozen main pull requests merged and it ran on a development environment. Most of the design survived. The useful part is where the build came out different, because a design document can't show it: which model runs where, what is stored twice on purpose, which steps never call an LLM, and how you would find a failure in the middle of the night.

## Where it stands

The release went out in small pieces, each one mergeable on its own. In order:

| Piece | What it does for the user |
| --- | --- |
| Charts before the answer, reactive mode | The reactive loop calls `make_charts` before it writes the answer. The old chart path is deleted. |
| Charts before the report, deep mode | Deep mode does the same before it writes the report. |
| Labels, cleanup, export, cheaper edits | Friendly column labels ("Net Sales (EUR)"). An answer cleanup that removes "see the chart below" when no chart is shown. PNG export. Edits over the same tables run on a cheaper model. |
| Refresh by chart id | Refresh from each table's recipe, months lined up across sources. |
| Scores on every chart turn | Code-computed scores in the trace. They only watch; they never change what the user sees. |
| Charts bind from the manifest | An old turn's table still draws. Numbers default to English grouping (before, every user got one regional grouping). |
| Pins store chart id and version | In the backend, in the same wave. Refresh of pins goes by chart id. |
| Sandboxed iframe in the frontend | Draws each chart page in a locked-down iframe. |
| Readable tables, axis titles, target vs actual | Covered [below](#target-versus-actual). Adds the `search_chat` tool. |
| Market scoping, "unchanged" for unknown sources | A chart may bind only tables fetched under the screen's market. A source this deployment can't run answers `unchanged`, not `static`. |
| Verification journeys | Scripted chart journeys in the project's verify skill. |
| Ten follow-up fixes | Render hardening, a quick-chart fallback, CJK search, id columns not treated as measures, and others. |

Ten fixes landed *after* the main feature merged. A feature that changes what users see has that kind of tail, and the plan should leave time for it.

## Which model does which job

The design said "a strong model". The build had to pick one per job, and write down why.

| Job | Model tier | Why this one |
| --- | --- | --- |
| Chart agent, new charts | Top tier | Writes the D3 code the user sees. The hardest step. |
| Chart agent, edits over the same tables | Mid tier | An A/B run: median 22 s against 41 s on the top tier, all 18 saves passed every check, same drawings. |
| Column labels | Small, low effort | Short business labels for raw column names, once per table. |
| Answer cleanup | Small, low effort | Finds sentences that claim a card nobody can see. |
| Reactive orchestrator | Mid tier, low effort | Medium effort cost about 9 s more per call on an interactive turn. |
| Deep orchestrator | Mid tier, medium effort | Long-horizon planning; medium effort buys most of the gain. |
| Upload table reader | Vision model, with a fallback | Reads PDF pages and images as tables. |

**Principle · Explain the Number.** "Edits are cheaper" was a guess until the A/B run. The number behind the edit row says what was compared (the same edit turns on two tiers), what moved (median time, 22 s against 41 s) and what did not (18 of 18 saves passed every check, with the same drawings). The run was small and reports medians only, so it supports this routing choice and nothing broader about the two tiers. What makes it a decision is the part that did not move. [Bridge · Evaluating an agent](bridge-evaluation.md) sets the same bar for any score.

## Why the old chart agent was slow

**The mistake.** The old engine made three top-tier model calls per chart, and in the middle one the model **typed every row of the chart's data** as output.

| Call | Time | What it did |
| --- | --- | --- |
| Plan the chart | 10–14 s | Picked the chart type and fields |
| Generate the chart | 7–73 s | Wrote the full chart payload, every row included |
| Write the insight | 4–9 s | Wrote one sentence about the chart |

**What broke.** Users asking for a table of 70-odd territories waited over a minute for something they could have read from the source answer. The generate time followed the size of the output:

| Output | Generate time |
| --- | --- |
| A 74-territory table | 73 s |
| A 91-territory table | 65 s |
| One metrics card | 7 s |

The arithmetic explains it. At a typical output speed of about 120 tokens a second, 73 s of generating is roughly 8,800 output tokens. That figure is an estimate from the time, since the calls' token counts weren't logged here. Almost all of those tokens were data the model copied from its own prompt. Output tokens are the slow part of a model call, and we were spending them on copying. The two tables don't line up exactly (91 rows took less time than 74), so row count isn't the whole story. Both still sit about ten times above the one-card output.

To find this in your own agent, log each model call's duration next to its output token count and sort by duration. When the slowest calls are also the ones with the most output, the model is typing. When output is small and the time is still long, it is thinking or waiting on something else.

Step through one table request in each engine:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">Old · plan call</span>
      <div class="scrubber-caption">A fixed planning call runs before every generation, whatever the request.</div>
      <pre class="scrubber-item">call 1: plan → {"type": "table", "fields": [TERRITORY, NET_SALES, …]}   10–14 s</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Old · generate call</span>
      <div class="scrubber-caption">The model writes the whole payload. Every one of the 74 rows passes through its output, one token at a time.</div>
      <pre class="scrubber-item">call 2: {"rows": [["North-01", 412300, …], ["North-02", 398100, …], … 74 rows]}
≈ 8,800 output tokens at ≈ 120 tokens/s   <span class="bad">73 s, spent copying</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Old · insight call</span>
      <div class="scrubber-caption">A third call writes one sentence about the chart.</div>
      <pre class="scrubber-item">call 3: "Sales fell 12% after June, led by the north."   4–9 s
total: three calls, about 90 s for one table   <span class="bad">✗</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">New · decide in the loop</span>
      <div class="scrubber-caption">There is no separate plan call. The chart agent reads the request in its own loop and sees the user wants the rows themselves, not a chart.</div>
      <pre class="scrubber-item">agent: "a table of every territory" → table card, no chart</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">New · one short tool call</span>
      <div class="scrubber-caption">The model passes settings, not rows. Code builds the card and binds the stored table by reference, so the output is the same size for 10 rows or 10,000.</div>
      <pre class="scrubber-item">save_table_card(
  ref="t4.1",
  sort_by="NET_SALES", descending=true,
  money=["NET_SALES"], currency="EUR")
<span class="ok">← about 40 output tokens</span>
code: bind t4.1 → build the card → commit with an id and version</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">New · in the browser</span>
      <div class="scrubber-caption">The card draws 200 rows a page. All rows still travel to the browser, so sort and filter see the whole table.</div>
      <pre class="scrubber-item">rows bound when served   sort: NET_SALES desc   page 1 of 1   <span class="ok">← no row passed through the model's output</span></pre>
    </div>
  </div>
</div>

**The choice.** Take the model out of every step that is copying, and out of every call that has no decision in it. Eight changes, each removing one slow part:

| # | Change | What it removes |
| --- | --- | --- |
| 1 | The model writes chart *code* that reads rows by reference (`ctx.tables["t1.2"].rows`). Code binds the rows when the card is opened. | Rows in the model's output, for every chart |
| 2 | `save_table_card`: a table card built entirely in code from settings | The model writing anything at all for a table |
| 3 | The insight is a slot in the same body the model writes | The separate insight call |
| 4 | The agent plans inside its own loop; saving nothing is a valid result | The fixed planning call |
| 5 | A table over the prompt budget reaches the model as a profile | Rows in the model's *input* |
| 6 | Edits that keep their tables run on a mid-tier model | Top-tier time on small patches |
| 7 | A turn-level deadline, a call cap and no silent retries | Turns that hang on a slow call |
| 8 | A repeated identical save returns the earlier card | Checks and renders run twice |

A few of these need more than one line.

**Fix 1 keeps the model from typing numbers anyway.** The `numbers_bound` check refuses any figure in the chart text, the script's strings or the drawn chart unless it is a cell of the bound rows, a whole-column aggregate (total, mean, share, first-to-last change), a value the script computed and wrapped with `Chart.fact(label, value)`, a year, or a small count. A fact whose value also appears as a literal in the script is refused: compute, never type. A figure stated only in text, such as a target in an attached plan, goes through `run_python(inputs=[])` into a one-row table with a `SOURCE` column first ([target versus actual](#target-versus-actual)).

**Fix 2 is settings in, a card out.** The model passes only arguments. The tool checks them, binds the stored table, and writes a fixed body with each setting as a `data-` attribute. That body goes through the same parse, assembly and commit as model-written code, so a table card gets a chart id, a version and a place in the answer like any chart. Its docstring sets the rule: *no row passes through a prompt, whatever the table's size.*

| Argument | What it does | Checked by the tool |
| --- | --- | --- |
| `ref` | The stored table, such as `"t1.1"` | Must be a listed table |
| `replaces` | A target table card to update in place | Must be a target of this turn, or a card saved earlier this turn |
| `columns` | Columns to show, in order, only when the user named them | Each must exist |
| `sort_by`, `descending` | The *first* sort, only when the user asked for an order | Column must exist |
| `money`, `currency`, `percent`, `decimals` | Formatting for columns the user or source named | Columns exist; currency is three capitals; decimals 0–6 |
| `bars` | In-cell bars on measure columns (on by default) | Nothing to check |

A bad argument returns `ok: false` with the reason, such as the table's real column names, and nothing is saved. The card also serves as the **fallback**: when `save_chart` fails its checks twice, the second save stores a table card with a footnote saying why, so the user still gets every row, built in code.

**Fix 5 bounds the input, not only the output.** A table over the prompt budget is shown as its row count, each column's type, min, max, distinct count and top values over all rows, and its first and last 20 rows. The model summarises it with `run_python` (a total per region and month, a top 20 with the rest as "Other") and charts that. A check refuses any `save_chart` that binds the profiled table itself.

**Fix 7 puts a deadline on the turn.** A deadline middleware stops the run before the next model call once the turn's chart deadline has passed, and gives each call the time left as its request timeout. A hung call ends at the deadline as an error and is not retried. A cap of 40 model calls bounds the loop, and the chart model is built with `max_retries=0`, so a failed call can't quietly double its time.

**Fix 8 makes saves idempotent.** When the model saves a chart identical to one already saved this turn (same code, same tables), the tool returns the earlier card with `same_as_earlier_save: true` and skips the checks and the browser render.

**What it costs.** The model no longer sees the numbers it charts, so it designs from column names, a profile or a page it asked for. A chart that needs a reading of the data costs a `read_result_rows` or `run_python` call first. Large tables still cost the *browser*: each drawn row is about 70 KB of page, and drawing all of one table's rows, about 460,000, froze Chrome at about 10 GB. That is why the card draws 200 rows a page and keeps copy-out (CSV, TSV, Markdown) to 10,000 rows. And the faster path is fast only if the model takes it: a model that writes a long D3 script for a table the user only wanted to read is back to slow. No score watches for that yet, which is why re-measuring is still open.

**Principle · Explain the Number.** "The chart agent is slow" was a complaint. "Generate time follows output size, and the output was copied rows" was a diagnosis, and it pointed at the fix. Model calls generate output one token at a time while they read input in parallel, so output is where the time goes. The new engine's time hasn't been measured yet, so the claim that the fix worked still waits on that number.

## What changed between design and build

| Design said | Build did | Why |
| --- | --- | --- |
| `search_tables(text)` finds old tables. | `search_chat(text)` searches tables, every source's answer text, the conversation, and attached files. | Target figures live in prose, not tables (see target versus actual). |
| The chart agent sees every source's answer, all turns. | It sees **this turn's** source answers only. Older answers are a `search_chat` away. | The prompt budget. An old answer is rarely needed and always findable. |
| The table list shows the last 3 data turns. | The last 3 turns in full; **older tables on one line each**. | The model can still see that an older table exists without paying for its details. |
| A huge table goes to offload. | A table over the prompt budget is shown as a **profile**: stats per column, then the first and last rows. | A profile lets the model design the chart without the rows. Code binds the rows anyway. |
| `preview_chart` renders the chart. | Renders at **900 px and 380 px**, runs the checks, returns both screenshots. | Phone width is where charts break. |
| (nothing) | `save_table_card(ref)`: a code-written table card with every row, no checks. | Tables don't need a model to draw them. |
| (nothing) | `needs_data`: on an edit turn with no new fetch, tells the main agent the held tables don't cover the ask. | The chart agent can't fetch, so it needs a way to say "go get more". |
| Refresh decides the rule when the table is fetched. | Same, and **by code only**. The LLM tier of rule detection is switched off at save time. | A rule decided by a model can't be reproduced on refresh. |
| One static table makes the whole chart static. | Only a provider answer or SQL fixed to a period freezes a chart. Uploads and script tables with no inputs are used as stored, and a chart over them alone is static. | A target or an uploaded plan never changes, so freezing the live actuals beside it would take away the refresh the user wanted. |
| Rows live in the folder; the checkpoint keeps refs. | Rows live in the folder **and** in a spill blob the checkpoint points at. | See the next section. |
| A refresh trace in the tracing tool. | One structured log line. The trace was not built. | Not built yet; listed under Still open. |

## Storage, as built

```text
chat-folders/{user}/{chat_id}/
  manifest.json                  index: tables, history, charts, answers
  tables/{16 hex of data_hash}.parquet   rows of one table version; same rows = same file
  tables/t3.1.py                 a run_python table's script
  spill/{sha256}.json.gz         rows moved out of the LangGraph checkpoint
  charts/{16 hex of sha256(html)}.html   one chart page, NO rows; rows bound when served
```

**Files are named by content, not by ref or version.** The manifest maps ref to file, and chart version to file. Two consequences fall out for free. A re-fetch that returns identical rows writes no new file. And a refresh that keeps the chart code points the new version at the **same** HTML file, with new row hashes. Content addressing makes "did anything change?" one hash comparison.

**Two copies of the rows, on purpose.** The design said the checkpoint keeps only refs. The build kept the checkpoint format and swapped each stored table's rows for a `rows_at` pointer (`key`, `sha256`, `field`, `count`) to a spill blob, restored by a custom serializer on load. That removed the 1.5 MB rows-in-checkpoint budget without changing anything that reads the checkpoint.

| Copy | Holds | Read by |
| --- | --- | --- |
| Spill blob | Raw rows exactly as the source sent them: strings, `""` for nulls | The checkpoint loader. If the blob is missing, the checkpoint can't load. |
| Parquet | The typed table, versioned through the manifest | Every chart reader, `run_python`, refresh |

Both are content-addressed and small (about 400 bytes and 4.8 KB for one table in a real turn). Duplicating them is cheaper than migrating every checkpoint reader in one wave. The reason is written next to the duplication, so the next engineer does not "fix" it.

??? tip "New to this? Naming a file by its content"

    A content-addressed file is named after a hash of its bytes. Two writes with the same rows produce the same name, so the second write changes nothing, and checking "did the rows change?" is comparing two names.

    === "Python"

        ```python
        import hashlib, json

        def file_name(rows):
            data = json.dumps(rows, sort_keys=True).encode()
            return hashlib.sha256(data).hexdigest()[:16] + ".parquet"

        november = [{"MONTH": "2026-11", "SALES": 120}]
        refetch = [{"MONTH": "2026-11", "SALES": 120}]
        december = november + [{"MONTH": "2026-12", "SALES": 131}]

        print(file_name(november) == file_name(refetch))    # True: no new file
        print(file_name(november) == file_name(december))   # False: rows changed
        ```

    === "JavaScript"

        ```javascript
        import { createHash } from "node:crypto";

        function fileName(rows) {
          const data = JSON.stringify(rows);
          return createHash("sha256").update(data).digest("hex").slice(0, 16) + ".parquet";
        }

        const november = [{ MONTH: "2026-11", SALES: 120 }];
        const refetch = [{ MONTH: "2026-11", SALES: 120 }];
        const december = [...november, { MONTH: "2026-12", SALES: 131 }];

        console.log(fileName(november) === fileName(refetch));   // true: no new file
        console.log(fileName(november) === fileName(december));  // false: rows changed
        ```

    The two languages serialize rows differently (Python sorts keys and adds spaces), so their names for the same rows differ. That is fine as long as one writer always serializes rows the same way, which is what the build does.

**The chart page holds no rows.** It has three blocks: an empty data slot, the model's chart code (about 20 KB), and a pinned D3 build (about 473 KB). The serving route fills in the rows and a nonce. Open a saved chart file in a browser and you see an empty chart; that is correct. It also means the rows in a chart can never drift from the table they claim to use.

**Retention.** The chat folder is kept for two years, as long as chat history. Original uploads still expire after 7 days, and refresh never needs them, because an upload's parsed table is already in the folder.

**No model reads `manifest.json`.** Code reads it and writes it. `query_data` and `run_python` add tables, `save_chart` adds charts and versions, and refresh adds new versions. Each turn, code renders the manifest into the table list and chart list in the prompts.

## What the chart agent actually sees

The design listed the prompt contents. The build pinned them down to the turn, which is what you need when a chart comes out wrong.

```text
Turn 1 fetched t1.1. Turn 2 fetches t2.1 and asks for a chart.

t2.1  full rows in "Tables this turn", plus its source answer
t1.1  a few lines in the table list (columns, scope, refresh, "shown in c1")
      (no rows, no source answer)
turn 1 question and reply: in "Conversation so far"

"Make the turn-1 chart horizontal"   (an edit of c1)
      → c1's code and all rows of t1.1 are in the prompt
"Now chart the turn-1 table by region"   (a new chart)
      → the agent must call read_result_rows("t1.1")
```

The rule underneath: **rows enter the prompt for this turn's tables and for the tables of any chart being edited. Everything else is a tool call away.** Writing that rule down turned "the agent ignored my old table" from a mystery into expected behaviour. Naming the ref in the notes makes the agent read it.

## Scores

Each chart turn writes scores to the trace. Most scores are the share of the turn's charts (1 is good) that avoided one failure a quality review found. A few, such as `chart.delivered`, are one value per turn. A score that doesn't apply to the turn isn't written. **Every score is computed by code.**

| Score | How | Catches |
| --- | --- | --- |
| `chart.checks_first_try` | `save_chart` passed with no retry | Prompt or model regressions |
| `chart.renders` | The chart drew, and didn't fall back to a table | Blank or broken charts |
| `chart.numbers_bound`, `chart.units_shown` | Numbers tied to rows; a unit on every measure | Invented numbers, unitless axes |
| `chart.answer_consistent` | Every `{{chart:id}}` exists; no chart claimed that wasn't saved | False chart claims |
| `chart.table_shown` | A table the user asked to see got a table card | Missing table cards |
| `chart.period_covered` | The chart covers the whole period asked for | Partial years drawn as full |
| `chart.sources_cited` | The chart keeps its source citation | Citations lost to a relabelled row |
| `chart.edit_scoped` | On an edit turn, only `target_charts` got new versions | The wrong chart changed |
| `chart.delivered` | The turn showed at least one chart | Turns that promised a chart and drew none |
| `chart.axis_titled` | Axes with tick text against axis titles in the saved SVG | Untitled axes |
| `answer.no_routing_talk` | The answer never explains which tool was chosen | "I reused the held table" in the answer |

Three design choices worth copying:

- **Observe-only.** A score never blocks a save or changes what the user sees. Gates live in `save_chart`'s checks; scores measure. Mixing the two means a noisy score can break production.
- **Idempotent ids.** Score id = `uuid5(trace_id, name)`, so a retried turn upserts instead of double-counting. Like [Step 7a](step-7a-event-feed-and-idempotency.md)'s key, it is built from what the work is, not when it ran.
- **Every score maps to a named failure.** "Citations lost to a relabelled row" is the bug from [Case study 2](case-study-2-files-across-turns.md#provenance).

Not built yet, and said so: two sampled LLM judges (reuse scope, visual quality) and any refresh score.

**Offline evals while building.** A multi-turn journey dataset (this page's scenarios plus every journey from the old pipeline's refactor guide), each item with code assertions such as *"turn 4: c1 is v2, c2 to c6 unchanged"* or *"turn 5: `run_python` inputs are t1.2 and t5.1, never t2.1"*. Each run is a scored dataset run, so two builds diff side by side. The release gate for "users are happier" is a side-by-side: thumbs-down chart sessions replayed, old and new screenshots in an annotation queue, and domain experts pick the better one.

## Refresh, as built

!!! note "The save has changed since"
    This section and the manifest fields [below](#one-real-turn-field-by-field) show the refresh spec as it was first built: a `refresh` field on each table, set once at save time by rules. The spec is still there, but the way it is saved has since changed so that more refreshes succeed. [Case study 7](case-study-7-saving-the-refresh-spec.md) covers what changed.

Refresh is plain code with two exceptions: an LLM may rewrite fixed dates in a query, and the chart agent runs only when a refreshed table comes back with different columns.

### LLM or code, step by step

| Step | LLM or code | Why |
| --- | --- | --- |
| Refresh rule, set when the table is saved | Code | Pattern rules over the SQL and question. The LLM tier is switched off here. |
| Trigger and request | Code | Ids only: `{chat_id, chart_id, user_id}`. No SQL, no rows from the browser. |
| Plan the tables | Code | Reads each recipe in the manifest. |
| SQL that already rolls | Code | Runs as stored. An LLM rewrite once moved such a window to today and dropped months with no data yet. |
| SQL with written-in dates (rule `open_period`) | **LLM, inside the warehouse** | Decides whether the SQL is dynamic and rewrites its dates. Code checks the result is a read-only SELECT with the same tables, columns, grouping and joins, and falls back to its own date rewrite. |
| Run the query | Code | On the recipe's own source only, never a default source. A source this deployment can't run is noted and gives `unchanged`. |
| Line up months | Code | Calendar math. |
| Did the rows change | Code | Row compare and hash. |
| Column labels | Code | Kept from the stored table. A new column gets a rule-based label; the labelling model is not called. |
| `run_python` tables | Code | The same stored script in the sandbox. |
| Rebind (same columns) | Code | Same chart code, new rows. |
| Redraw (columns changed) | LLM | The chart agent, with a note naming old and new columns. |
| Version and reply | Code | `llm_calls` counts the redraw only. |

Notice the row for SQL that already rolls. The obvious design ("let a model rewrite every query's dates") was tried, and it broke a query that was already correct. **Don't send work to a model that code can prove needs no change.** And where a model does run (the date rewrite), code checks its output and has a fallback, so a bad rewrite can't reach the user.

### The planner

Refresh walks each table's recipe, depth first, visiting each table once:

| `made_by.kind` | What the planner does |
| --- | --- |
| `sql`, rule `rolling` or `open_period` | Adds a query on the table's own source. |
| `sql`, rule `static` | Stops: the whole chart is static ("t1.2 covers a fixed period"). |
| `sql` on a source this deployment can't run | Notes it. If nothing else stops the plan, the chart is `unchanged` with that reason. |
| `source_answer` (a provider answer without SQL) | Stops: static. |
| `script` (`run_python`) | Visits each input first, recursively, then adds the script. A script over a script is ordered inputs-first. |
| `upload` | Nothing to run. Its stored rows are used as they are. |
| A table marked `superseded_by` | Skipped. |

No query in the plan at all means static.

The `unchanged`-not-`static` row is the fix from the top of this page. An irreversible state should only follow from a permanent cause.

### Atomic saves

```text
plan → run all SQL (parallel) → line up months → compare
     → re-run scripts whose inputs changed (in plan order)
     → save tables → decide the chart outcome → reply
```

Nothing is written until every query and script has succeeded. Any failure raises before the save step, so the chart, its tables and the pin stay exactly as they were. There is no partial refresh to clean up.

### Four scenarios

**A · One table with rolling SQL.** Plan: one query, no scripts. The SQL already computes its window from the latest month of data, so it runs as stored. Same rows: `unchanged`, no new version. New rows: a new parquet, and chart v2 rebinds the *same* HTML file with the new hash. `llm_calls=0`.

**B · One chart over two sources.** Both queries run in parallel, each on its own source's connection with its own rewrite decision. Sales ends in December, calls end in November, so sales is cut back to November and the chart has no month with sales but no calls. Both tables change, the columns are the same, and the chart rebinds: `queries=2 scripts=0 tables_changed=2 llm_calls=0`. If either table were a provider answer or a fixed period, the chart would be static before any SQL ran.

**C · `run_python` over an uploaded plan and a live table.**

```text
plan     visit t3.1 (script)
           → visit t1.1 (upload): nothing to run
           → visit t2.1 (sql, rolling): add query
           → add script t3.1 after its inputs
run SQL  t2.1
compare  t2.1 changed?
  no  →  no input changed → t3.1 is NOT re-run → unchanged
  yes →  re-run t3.1 in the sandbox:
           inputs/t1.1.parquet   stored upload rows
           inputs/t2.1.parquet   NEW rows
         read back the output with t3.1's title, compare
save     t2.1 v2 and t3.1 v2 together → chart rebinds
```

SQL always runs before scripts, because a script reads its inputs' new rows. The uploaded file never changes on refresh, and a chart over uploads alone is static. If the script fails on the new rows (a column it reads is gone), nothing is saved: not t2.1, not t3.1, not the chart.

Step through scenario C, including the branch where the script fails:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">1 · plan</span>
      <div class="scrubber-caption">The chart uses t3.1, a run_python table. The planner visits its inputs first: the upload has nothing to run, the SQL table adds a query, and the script goes after both.</div>
      <pre class="scrubber-item">c7 → t3.1 (script) → t1.1 (upload), t2.1 (sql, rolling)
queries: [t2.1]   scripts: [t3.1]   <span class="ok">← inputs before scripts</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">2 · run the SQL</span>
      <div class="scrubber-caption">t2.1 runs on its own source. Its stored rule says the SQL already rolls, so it runs exactly as stored.</div>
      <pre class="scrubber-item">t2.1 on SALES_DB  (reexecute)</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">3 · compare</span>
      <div class="scrubber-caption">The new rows are compared with the stored parquet. Nothing has been written yet.</div>
      <pre class="scrubber-item">t2.1: new December row   <span class="warn">← changed</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">4 · re-run the script</span>
      <div class="scrubber-caption">t3.1&#x27;s stored code runs in the sandbox. The upload is passed as stored; the changed input is passed as its new rows.</div>
      <pre class="scrubber-item">inputs/t1.1.parquet  stored upload rows
inputs/t2.1.parquet  NEW rows
run tables/t3.1.py  → out/&lt;t3.1 title&gt;</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">5a · success: save</span>
      <div class="scrubber-caption">Only now is anything written. Both changed tables get new versions, and the old entries move into history.</div>
      <pre class="scrubber-item">t2.1 v2   t3.1 v2   <span class="ok">← saved together</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">6a · success: rebind</span>
      <div class="scrubber-caption">Same columns, so the chart&#x27;s existing code is bound to the new rows. The new chart version points at the same HTML file.</div>
      <pre class="scrubber-item">c7 v2 = rebind   llm_calls=0   <span class="ok">← pin moves to v2</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">5b · failure instead</span>
      <div class="scrubber-caption">Suppose the new rows lack a column the script reads. The script errors, and refresh raises before the save step.</div>
      <pre class="scrubber-item">t3.1.py: KeyError &#x27;MONTH&#x27;   <span class="bad">✗ RefreshExecutionError</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">6b · nothing saved</span>
      <div class="scrubber-caption">No new t2.1, no new t3.1, no new chart version. The pin stays exactly as it was, and there is nothing half-written to clean up.</div>
      <pre class="scrubber-item">t2.1 v1   t3.1 v1   c7 v1   <span class="ok">← atomic: all or nothing</span></pre>
    </div>
  </div>
</div>

**D · The refreshed table comes back with different columns.** The stored chart code may read a column that no longer exists. Refresh calls the chart agent with `target_charts=["c6"]` and a note: *"t2.1 was MONTH, NET_SALES; now MONTH, NET_SALES, UNITS. Redraw c6."* `llm_calls=1`.

### Every outcome at a glance

| Situation | Status | What runs | Pin |
| --- | --- | --- | --- |
| All rolling SQL, rows the same | `unchanged` | The SQL, then nothing | Refresh time updates |
| Rows changed, columns the same | `refreshed` | SQL, changed scripts, rebind | Moves to the new version |
| Columns changed | `refreshed` | SQL, scripts, chart-agent redraw | Moves to the new version |
| A table is an answer with no SQL | `static` | Nothing | Frozen for good |
| A SQL table covers a fixed period | `static` | Nothing | Frozen for good |
| Only uploads or input-less scripts | `static` | Nothing | Frozen for good |
| A source this deployment can't run | `unchanged` + reason | Nothing | Stays refreshable |
| A query or script fails | HTTP error | Stops; nothing saved | Left as it was |

Versions only move forward. A save is the current version plus one; a save with the same code and tables returns the existing version. The backend takes a returned version only when it is higher than the pin's own.

**Principle · Make Operations Idempotent.** A retried refresh can arrive after the first one finished. Three choices make that second run harmless. Files are named by content, so the same rows write no new file. A save with the same code and tables returns the existing version. The backend ignores a version that is not higher than the one it holds. Atomic saves cover the other case, a run that fails halfway, by writing nothing at all.

## Target versus actual

A user asks: *"How is Brand A doing against the monthly target in the attached plan?"* Before this change the chart showed actual bars only. The target was in a file, and nothing carried it to the chart.

The fix had three parts.

**1. The notes become an analyst's brief.** The orchestrator's `make_charts` notes now say what the chart must show, any comparison the question implies (target, plan, budget, benchmark, prior period, peer) with each reference figure's value, unit, period and origin, and the finding the answer will lead with. The chart agent's prompt asks *"what does this compare against?"* first. "How are we doing" means against the target, even if the user didn't say "target".

**2. The chart agent can look for itself.** `search_chat` searches every turn's tables, every source's answer text, the conversation and the text of attached files. The code names no source, so a source added next year is covered with no change. The PR tested this with a made-up source.

**3. A figure stated in text becomes a table.** A target that exists only as words is never typed into chart code; `save_chart`'s check that every number is bound to a row would refuse it. The agent first saves it as a one-row table with a `SOURCE` column ("plan, attached file"), then binds it beside the actuals. That table is a `run_python` table with **no inputs**, so code records it as `static`. On refresh, the actuals re-run and the target keeps its value; the chart is not frozen, because another table still rolls. A chart over the target alone is static.

The prototype ran each case 3 times per setup:

| Result | What it means |
| --- | --- |
| Target drawn in 18 of 18 runs | Across both setups and every case: attached plan, earlier source answer, earlier target table. |
| Brief alone: 3 of 3 on the upload case | When the orchestrator passes the figure, the chart agent drew it in all three runs. |
| Search alone: 2 of 3 | With an empty brief, `search_chat` found the target twice; the third run got it from a target column the orchestrator had put in its SQL. |

Both ship. The brief is the cheap path that worked in every run where it was tested alone. Search is the backstop when a low-effort orchestrator forgets the figure, and the only path for figures in older turns' answers.

One caveat: the footnote *"Target from the attached plan; not refreshed"* comes from the chart agent's prompt, not from code, so it depends on the model following it. Know which of your guarantees are code and which are prompt.

### Readable tables and axis titles

The same change made table cards readable: descriptive columns (month, market, account) first, then measures; a column with one value on every row shown once as a caption ("Market: M1 · Brand: A"); a light bar behind each number, sized against its column, with negatives drawn from zero; columns empty on every row hidden with a note. And the chart agent is told to title every axis from the column's friendly label, with the unit on the measure axis.

## One real turn, field by field

The fastest way to understand a system you built is to take one real trace and find every file it produced. One reactive turn: turn 4 of a chat, one table back from the sales source (`t4.1`, 16 rows), and the chart agent saved `c2`, a table card, and `c3`, a line of actual volume with a projection and its confidence band.

```text
chat-folders/<user>/<chat_id>/
  manifest.json                  12.9 KB
  tables/f524….parquet           t3.1  14 rows
  tables/3c9e….parquet           t4.1  16 rows
  spill/25e2….json.gz            turn 3 rows
  spill/f058….json.gz            turn 4 rows
  charts/3a35….html              c1 v1 (turn 3)
  charts/1445….html              c2 v1, table card
  charts/837f….html              c3 v1, line + band
```

```json
"t4.1": {"turn": 4, "source": "SALES_DB",
  "rows": 16, "complete": true,
  "data_hash": "3c9e…", "key": "tables/3c9e….parquet",
  "same_rows_as": null, "asking": false,
  "scope": {"kind": "known", "filters": [], "period": null, "partial": true},
  "refresh": {"kind": "rolling", "spec": {"is_relative": true,
    "anchor": "current_date", "rewrite_strategy": "reexecute"}},
  "made_by": {"kind": "sql", "sql": "WITH … MAX(period) … UNION ALL …"},
  "superseded_by": null,
  "spans": [{"column": "PERIOD", "first": "202603", "last": "202706"}]}
```

What reading the real fields taught:

| Field | Meaning | What this turn showed |
| --- | --- | --- |
| `title` | Copied from the source result. Empty if the source sent none. | `t3.1` had none, so chart `c1` was titled `"t3.1"`. A fallback to an internal ref leaked into the UI. |
| `refresh.kind` | Set once at save time, by rules only. No relative signal means static. | `t4.1` is rolling: its SQL computes the window from `MAX(...)`. |
| `rewrite_strategy` | `reexecute` runs the stored SQL as is; otherwise the in-warehouse LLM rewrites the dates. | `reexecute`. |
| `anchor` | `latest_available_data` or `current_date`. **A label only: refresh never reads it.** | `current_date`, though this SQL actually anchors on the latest month of data. Don't trust a field nothing reads. |
| `scope` | Filters and period from the **outermost** WHERE, parsed from SQL. `partial: true` means some conditions weren't captured. | No filters, `partial: true`: every filter sat inside CTEs under a top-level `UNION ALL`. Scope parsing is best-effort; the flag says so. |
| `spans` | First and last value of each period column. Tells the models a period outside the range needs a fresh fetch, not an edit. | `PERIOD` 202603 to 202706. A month-*name* column gets no span. |
| `same_rows_as` | Points a later ref at an earlier one with the same hash, so a re-fetch isn't mistaken for new data. | `null`. |
| `checks`, `axis_titles` | Only model-drawn charts are checked. Code-written table cards have `checks: []`. | `c3`: 13 checks passed, 2 of 2 axes titled. |

Two of those rows are bugs found by reading, not by testing: a title falling back to an internal ref, and a field (`anchor`) that looks authoritative but that nothing reads. It is [Capstone 1](capstone-1-nine-silent-failures.md)'s method applied to a healthy turn.

**Principle · Prove It Works.** Every check on this system passed for that turn, and the turn still had two problems. The chart titled `"t3.1"` and the `anchor` field that nothing reads were found only by opening the files the turn produced and reading each field against what the code does with it. Passing checks show the system did what the checks ask. Reading one real trace end to end shows what it actually did.

When a refresh goes wrong, the path is: find the one `chart_refresh` log line (`status`, `version`, `queries`, `scripts`, `tables_changed`, `llm_calls`, `seconds`), then the manifest. `history` holds the table versions from before the refresh, and the chart's `versions[]` shows whether a new version was written.

## Still open

- **Refresh wording.** A rebind reuses the chart code as is and runs no wording check, so a phrase like "sales rose" can become false after refresh. The proposal stands: re-run the insight check on refresh and call the chart agent for text only when it fails.
- **A refresh trace.** Refresh logs one line but opens no trace, so it is invisible to the scores and journeys above.
- **Refresh scores and LLM judges.** Designed, not built.
- **Chat deletion.** Confirm the delete route removes the folder prefix.
- **Latency budget.** p50/p95 for a 4-chart turn on a replay.
- **Re-measure the slow table turn.** The 65–73 s timings came from the old engine. Run the 74-row and 91-row table requests on the new one and record wall time, plus the tool and output tokens of each model call. If a new trace is still slow, check which tool each chart model call used and how many output tokens it produced. The likely cause is `save_chart` with a long script for a table the user only wanted to read, where `save_table_card` takes one short call.

Settled since the design: the sandbox reads and writes parquet as raw bytes (measured: two 200,000-row tables joined into a 4 MB output in about 12 s, one run); a pin follows a chart's newest version and never moves back; charts draw their own filter dropdowns, and old pinned cards stay on the old renderer.

## Review checklist

- Does every model choice have a measured reason next to it?
- Is there a table of every difference between the design and the build?
- Are files named by content, so "did anything change?" is one hash compare?
- If rows are stored twice, is the reason written down where the next engineer will see it?
- Are scores computed by code, observe-only, idempotent, and each tied to a named failure?
- Does refresh run with no LLM call when code can prove nothing needs rewriting?
- Does any irreversible state (a frozen pin) follow only from a permanent cause?
- Is refresh atomic: nothing saved unless every query and script succeeded?
- Does any model call spend its output tokens copying data that code already holds?
- Does every turn have a deadline, a call cap and no silent retries?
- Has someone walked one real trace through every file it produced?

---

!!! check "You should now understand"
    - Why the build routes the same agent to different models by job, and why each choice needs a measurement
    - Why the old engine's time grew with the number of rows, and how passing rows by reference removed it
    - Why content-addressed file names make change detection and rebinding cheap
    - Why the build stores rows twice, and when duplication beats migration
    - Why scores are code-only and observe-only, with idempotent ids
    - Which refresh steps call an LLM, and why "already rolling" SQL must never be rewritten
    - Why `unchanged` and `static` must stay different states
    - How a target stated only in text becomes a static one-row table that survives refresh

??? question "Try this"
    **A pinned chart uses `t4.1` (rolling SQL) and `t2.2` (a provider answer with no SQL). The user clicks refresh. What status comes back, and what happens to the pin? What changes if `t2.2` is an uploaded plan instead?**

    ??? success "Answer"
        With a provider answer, the planner stops at `t2.2` and the chart is `static` before any SQL runs. The backend freezes the pin's refresh for good, which is right, because a provider answer with no SQL can never be re-run. With an uploaded plan, the planner uses the upload's stored rows, runs `t4.1`'s query, and rebinds the chart to the new actuals if the columns are the same. The pin moves to the new version and stays refreshable. This is one of the places the build differs from Case study 3, where any static table froze the chart.

*Next: [Case study 5 · Send now: steering a running answer](case-study-5-send-now.md) designs letting the user add a message to an answer that is already running.*
