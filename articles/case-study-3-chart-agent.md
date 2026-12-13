---
summary: "Replace fixed chart types and rebuild guards with one folder per chat, a chart subagent that writes code, and refresh by recipe."
---

# Case study 3 · A chart agent that writes its own charts

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 6](primer-6-http-browsers-and-streaming.md) HTTP and streaming · [Primer 8](primer-8-storing-data.md) storing data.

> **Design question:** [Where are the boundaries, and who may write what?](ch2-designing-a-deep-agent.md#boundaries) · **Principles:** Redesign From First Principles, Boundary Discipline, Model the Domain

An adversarial review of this redesign found that refresh judged a table by the question on the current turn. The same SQL over the same months came out as rolling when the user had asked for "the last 3 months", and as static when the user asked to "combine turns 1 and 2". Whether a chart could refresh depended on how it was talked about later, not on how its data was made. The fix was to decide the refresh rule once, when the table is fetched, and store it with the table.

[Case study 2](case-study-2-files-across-turns.md) ended with a chart pipeline held together by rules: fixed chart types, a model that *pins* a table ref to a type, a classifier that guards rebuilds, and a 3-turn window over carried rows. Each rule fixed a real bug. Together they capped what charts could be. A user could not ask for a bar-plus-line combo across two turns, change a colour, or chart an insight that needed a computed column.

This page is the redesign, a **target architecture** reviewed adversarially before it was built. [Case study 4](case-study-4-chart-agent-as-built.md) shows what it became once it shipped. The goal was charts as good as the interactive HTML charts a strong model writes by hand when you ask it in a chat window, with no fixed list of chart types, while refresh, multi-turn edits, combining tables from any turns, replicating an uploaded chart and charting an insight all keep working.

## The design in brief

Code owns the data, and the model owns the design. Every table the conversation produces goes into **one folder per chat**, with all its rows and a note of how it was made. The chart agent is a **tool the main agent calls before writing the answer**, so the answer can point at charts that really exist. The chart agent sees the whole conversation so far, every source's own answer, all rows of the tables it is working on, and a list of every table from every turn. It writes HTML + D3 over any of them, and joins tables or computes new ones with `run_python`. **Code supplies the numbers.** Refresh re-runs each table's recipe and keeps the same chart code.

## Components

| # | Component | Kind | Job |
| --- | --- | --- | --- |
| 1 | Main agent | LLM, exists | One `query_data` per turn (often several sources). Resolves "the second chart" from the on-screen list. Calls `make_charts` **before** writing the answer, then writes the answer with `{{chart:c6}}` markers. |
| 2 | Chat folder | Code, replaces rows-in-checkpoint | Every table, every partition, full rows. How each was made: SQL and refresh rule, script and input refs, upload, or third-party provider. Every chart's code and versions. The checkpoint keeps only refs. |
| 3 | Chart agent | LLM, new | A subagent on a strong model with its own context. Writes HTML + D3, any number of charts, over any tables from any turn. Looks at its own render before saving. |
| 4 | Checks | Code | Safe code (no network, no `eval`). Every column it uses exists. Bars start at 0, one unit per axis. Numbers in text are bound to data. On failure, the errors go back to the agent once. |
| 5 | Code sandbox | Code, reused | `run_python` reads any table by ref. Joins, totals and shares across sources and turns. Its output is a new table that keeps its script. |
| 6 | Screen | Frontend, simpler | Each chart in a locked-down iframe. Real rows bound on load. Cards keyed by chart id, not position. A pin is a chart id. |
| 7 | Refresh | Code, extended | The refresh rule is decided when the table is fetched. Re-runs SQL, then scripts in order. Same columns: same code, new rows, no LLM. |
| 8 | Backend and frontend | Other repos | Pins store chart id and version. Chat reload reads the folder. Per-type renderers are deleted. Ships in the same wave as the agent, with no feature flag. |

The LLM decides *what to draw and how it looks*. Code decides *which rows exist, where they came from, whether the chart is honest, and how it refreshes*. [Step 8](step-8-orchestrator-prompt.md) draws the same boundary for the orchestrator, where prompts express judgment and code enforces invariants.

**Principle · Boundary Discipline.** The line between model and code follows trust. What the model writes (chart code, notes, titles) is checked by code on the way in. `save_chart` stamps the identity, the checks bind every number to a column, and the code runs in a locked-down iframe with no network access. Nothing the model writes is trusted to say which rows exist. One judgment stays with the model, held only by a prompt rule, which is whether a table it already has fits a new question. Turn 5 below shows why that rule says any doubt means fetch.

## Tools and prompts

### Main agent (reactive or deep)

| Tool | What it does | Versus before |
| --- | --- | --- |
| `query_data(question, sources[])` | One call per turn, often several sources. Code writes every returned table to the chat folder. The agent sees a summary and the refs. | Rows go to the object store, not the checkpoint. |
| `run_python(code, inputs=[refs])` | Totals, shares and joins over any tables from any turn. The output is a new table saved with its script. | Inputs by ref; no 24-hour staleness refusal; outputs can be inputs. |
| `read_attachment(file, part)` | Reads an upload. Its tables become `tN.k` tables. | Same. |
| `read_result_rows(ref, page)` | Pages through any stored table to quote rows. | Paged; no 100-row cap. |
| `read_table_info(ref)` | The table's full SQL, source answer, scope, columns and row count. | **New.** The agent decides reuse versus fetch; the rebuild classifier is deleted. |
| `make_charts(notes, target_charts[])` | Calls the chart agent before the answer is written. Returns the charts that now exist. | **New.** Replaces the rebuild tool and the post-answer chart step. |
| `ask_user(question)` | Asks when "which chart?" is genuinely unclear. | Same. |

### Chart agent (subagent, strong model)

| Tool | What it does |
| --- | --- |
| `read_rows(ref)` | All rows of any table from any turn. This turn's tables and the target charts' tables are already in the prompt. |
| `run_python(code, inputs=[refs])` | Builds a joined or computed table from any tables, any turn. |
| `read_chart(id)` | The code of an earlier chart, so an edit keeps its look. |
| `search_tables(text)` | Finds a table by words ("the share-of-voice table") across all turns. |
| `view_picture(file, page)` | Sees an uploaded chart to replicate it. |
| `preview_chart(code, uses)` | Renders the chart in a headless browser and returns a screenshot. The agent checks its own work. |
| `save_chart(code, uses, replaces?)` | Runs the checks. `replaces` makes a new version of an existing chart. |

### What both prompts share: the table list and the chart list

Code turns the manifest into two lists, every turn. No model ever reads `manifest.json` directly.

```text
Tables (last 3 data turns; older via search_tables):

t1.1  turn 1 · SALES_DB · "Top accounts by revenue"
      columns: ACCOUNT (text), REVENUE_EUR (number)
      rows: 5 · complete: yes (5 of 5 held)
      made by: SQL on SALES_DB
      scope: BRAND=A, MARKET=M1, 2025-12 to 2026-11
      refresh: rolling, last 12 months · shown in: c1

t1.2  turn 1 · SALES_DB · "Brand A monthly sales"
      columns: MONTH (month), SALES_EUR (number)
      rows: 6 · complete: yes
      scope: BRAND=A, MARKET=M1, 2026-06 to 2026-11
      refresh: rolling, last 6 months · shown in: c2, c6

t1.3  turn 1 · ACTIVITY_DB · "Territories by sales visits"
      columns: TERRITORY (text), VISITS (number)
      scope: BRAND=A, MARKET=M1, 2026-09 to 2026-11
      refresh: rolling, last 3 months · shown in: c3

t2.1  turn 2 · ACTIVITY_DB · "Monthly call volume"
      columns: MONTH (month), CALLS (number)
      scope: MARKET=M1, all brands, 2026-06 to 2026-11
      refresh: rolling, last 6 months · shown in: c4, c6

t2.2  turn 2 · PROVIDER_API · "Share of voice"
      columns: BRAND (text), SOV_PCT (percent)
      made by: provider answer (no SQL)
      scope: unknown (no SQL to read)
      refresh: static · shown in: c5

Charts on screen:
#1 c1 v1  turn 1  "Top 5 accounts by revenue"     bar    uses t1.1
#2 c2 v1  turn 1  "Brand A monthly sales (€M)"    line   uses t1.2
#3 c3 v1  turn 1  "Top 5 territories by visits"   bar    uses t1.3
#4 c4 v1  turn 2  "Monthly call volume"           line   uses t2.1
#5 c5 v1  turn 2  "Share of voice"                donut  uses t2.2
#6 c6 v1  turn 3  "Sales vs call volume"          bar+line  uses t1.2, t2.1
```

The table list can show five things a bare table ref never did: **scope**, **completeness**, **how it was made**, **its refresh rule**, and **where it is shown**. Those fields let the model reuse, edit and refresh without guessing. It extends [Step 8d](step-8d-carryover-and-data-manifest.md)'s data manifest.

### How the main agent picks the right chart

```text
User: "make the accounts chart from the first answer a donut"

1. Words to match: "accounts" → title; "first answer" → turn 1
   ("the second one" → display #2; "that chart" → last chart shown)
2. Match against the chart list:
     #1 c1 turn 1 "Top 5 accounts by revenue"   ← one match
3. One match   → make_charts(target_charts=["c1"], notes="donut")
   Two or more → ask_user("The revenue or the volume accounts chart?")
   None        → search_tables / older charts, then retry
   Bare "make it a pie" → every chart of the newest answer;
   a named older chart  → only that one
4. The chart agent reads c1's code and edits it → c1 v2 (same id)
```

### What the chart agent's prompt holds

1. The conversation so far: every earlier turn's question and final answer, in full.
2. This turn: the question, the main agent's notes, `target_charts`.
3. Each source's own answer text this turn, in full.
4. All rows of this turn's tables and of the tables the target charts use, with columns and types.
5. The table list and the chart list.

**Not in it: this turn's final answer.** That answer is written *after* the charts, so it can point at them. Rows of other tables are one `read_rows` call away. A huge table is moved to a file by the existing offload middleware and read with `read_rows` or `run_python`.

## Storage: one folder per chat

Not a relational database, not a new table. One prefix in the existing artifacts bucket.

```text
chats/{user}/{chat_id}/
  manifest.json            index of tables and charts
  tables/t1.1.parquet      full rows, every partition
  tables/t1.2.parquet
  tables/t2.2.parquet      provider rows taken from its chart series
  tables/t5.2.parquet      built by run_python
  tables/t5.2.py           its script
  charts/c2/v1.html        chart code
  charts/c6/v1.html
  charts/c6/v2.html        a refresh or an edit adds a version
```

```json
{"tables": {
   "t1.2": {"turn": 1, "source": "SALES_DB",
            "columns": ["MONTH", "SALES_EUR"], "rows": 6, "complete": true,
            "made_by": {"kind": "sql", "sql": "SELECT ...",
                        "refresh": {"rolling": true, "window_months": 6}}},
   "t5.2": {"turn": 5,
            "made_by": {"kind": "script", "script": "t5.2.py",
                        "inputs": ["t1.2", "t5.1"]}}},
 "charts": {
   "c6": {"turn": 3, "title": "Sales vs call volume",
          "uses": ["t1.2", "t2.1"], "versions": [1, 2]}}}
```

- **The folder is the single source of truth.** It lives as long as chat history (two years). The checkpoint (30 days) keeps refs and a pointer to the manifest, so an expired checkpoint can be rebuilt from the folder.
- **The checkpoint gets lighter.** Rows used to live in the LangGraph checkpoint under a 1.5 MB budget, which silently truncated large source results (2 of 15 partitions fetched). With refs in the checkpoint, that budget goes away.
- **The user id is in the path.** The chart route checks ownership by key. Deleting a chat deletes the prefix.
- **Charts across tables are a list in `uses`.** The chart code loads every table it uses.
- **One writer per kind of entry.** `query_data` and `run_python` add tables. `save_chart` adds charts and versions. Refresh adds new table and chart versions. Everything else reads.

??? tip "New to this? A recipe, not a snapshot"

    A table stored with the recipe that made it (SQL with a date window, or a script and its inputs) can be re-run later with the window moved forward. That table *rolls*. A table stored as rows alone, or SQL over a fixed period, is static. A chart can refresh only if every table under it rolls.

    === "Python"

        ```python
        tables = {
            "t1.2": {"refresh": "rolling"},   # SQL over the last 6 months
            "t2.1": {"refresh": "rolling"},
            "t2.2": {"refresh": "static"},    # provider answer, no SQL
        }
        charts = {"c6": ["t1.2", "t2.1"], "c9": ["t1.2", "t2.2"]}

        def refreshable(chart_id):
            return all(tables[t]["refresh"] == "rolling" for t in charts[chart_id])

        print(refreshable("c6"), refreshable("c9"))   # True False
        ```

    === "JavaScript"

        ```javascript
        const tables = {
          "t1.2": { refresh: "rolling" },   // SQL over the last 6 months
          "t2.1": { refresh: "rolling" },
          "t2.2": { refresh: "static" },    // provider answer, no SQL
        };
        const charts = { c6: ["t1.2", "t2.1"], c9: ["t1.2", "t2.2"] };

        function refreshable(chartId) {
          return charts[chartId].every((t) => tables[t].refresh === "rolling");
        }

        console.log(refreshable("c6"), refreshable("c9"));   // true false
        ```

**Principle · Model the Domain.** The old pipeline's nouns were a table ref and a chart type, so refresh, edits and reuse each had to reconstruct facts the system had already thrown away. The redesign has two nouns that carry their own history. A table holds its rows, scope and recipe. A chart holds its code, the tables it uses and its versions.

## Walkthrough: five turns and a refresh

Step through the whole chat first: what the user sees, and what lands in the chat folder. The detail for each turn follows.

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 1 · three charts</span>
      <div class="scrubber-caption">One query_data call across two sources. Code writes every table to the folder with its SQL and refresh rule, then the chart agent draws three charts before the answer is written.</div>
      <pre class="scrubber-item">screen:  c1 accounts (bar) · c2 monthly sales (line) · c3 territories (bar)
folder:  + t1.1 t1.2 t1.3   + c1 c2 c3 v1   <span class="ok">← rows and recipes stored</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 2 · two more</span>
      <div class="scrubber-caption">A second source adds call volume and the provider&#x27;s share of voice. The provider has no SQL, so its table is stored as static.</div>
      <pre class="scrubber-item">screen:  + c4 call volume (line) · c5 share of voice (donut)
folder:  + t2.1 (rolling)
         + t2.2 (static: provider answer, no SQL)   <span class="warn">← can never refresh</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 3 · combine two turns</span>
      <div class="scrubber-caption">&quot;Show sales and call volume together.&quot; The chart code joins t1.2 and t2.1 by month. t2.1 counts calls for every brand, so the line is labelled as all brands.</div>
      <pre class="scrubber-item">screen:  + c6 sales (bars) + calls (line)
folder:  + c6 v1  uses [t1.2, t2.1]   <span class="ok">← no new fetch</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 4 · edit an old chart</span>
      <div class="scrubber-caption">&quot;Make the accounts chart from the first answer a donut.&quot; The main agent resolves c1 from the on-screen list. The chart agent edits c1&#x27;s code and saves a new version under the same id, so pins follow.</div>
      <pre class="scrubber-item">screen:  c1 is now a donut; c2–c6 unchanged   <span class="ok">← only the target changed</span>
folder:  c1 v2</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 5 · reuse or fetch?</span>
      <div class="scrubber-caption">&quot;Sales per rep call each month.&quot; read_table_info shows that t2.1&#x27;s SQL has no brand filter, so it counts calls for every brand. Any doubt means fetch.</div>
      <pre class="scrubber-item">t1.2 sales: brand A ✓ months ✓ complete ✓   <span class="ok">← reuse</span>
t2.1 calls: brand ✗ (all brands)   <span class="bad">✗ do not use</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 5 · fetch the gap</span>
      <div class="scrubber-caption">Fetch only Brand A calls as t5.1, then compute the ratio with run_python. The output keeps its script and inputs, so it refreshes too.</div>
      <pre class="scrubber-item">folder:  + t5.1 (Brand A calls)
         + t5.2 = run_python(inputs=[t1.2, t5.1])
screen:  + c7 sales per call   <span class="ok">← right numbers</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">December · refresh c6</span>
      <div class="scrubber-caption">The request carries only the chart id. Code walks from c6 to its tables and their two SQL queries, runs both in parallel, shifts the dates and lines up the months.</div>
      <pre class="scrubber-item">POST /charts/c6/refresh
SQL A (SALES_DB) ‖ SQL B (ACTIVITY_DB)</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">December · rebind</span>
      <div class="scrubber-caption">Same columns, new rows: the same chart code is bound to the new tables. No model runs. The old version stays readable.</div>
      <pre class="scrubber-item">folder:  t1.2 v2, t2.1 v2   c6 v2 (same code)   <span class="ok">← llm_calls = 0</span>
screen:  c6 now Jul–Dec</pre>
    </div>
  </div>
</div>

**Turn 1, three charts.** *"Brand A, market M1: top 5 accounts by revenue, monthly sales for the last 6 months, and the top 5 territories by sales visits."*

The main agent makes **one** `query_data` call routed to two sources. As each table arrives, code fetches every partition and writes it to the folder. The refresh rule is decided now, from this turn's question and the SQL, and stored with the table.

```text
PUT tables/t1.1.parquet   5 rows   (SALES_DB)
PUT tables/t1.2.parquet   6 rows   (SALES_DB)
PUT tables/t1.3.parquet   5 rows   (ACTIVITY_DB)
PUT manifest.json         + t1.1, t1.2, t1.3 with SQL and refresh rule

Main agent receives (no rows):
  SALES_DB answer: "Account A leads with €4.2M …"   tables: t1.1, t1.2
  ACTIVITY_DB answer: "North had the most visits (412) …"   tables: t1.3
```

Then, **before writing anything**, the main agent calls the chart agent. It passes notes, not numbers:

```python
make_charts(notes="One chart per ask: accounts, monthly trend, territories. "
                  "Account A is the headline.",
            target_charts=[])
```

The chart agent already has every row of `t1.1`–`t1.3` in its prompt, so it needs no tool call to see the data. It writes three charts, previews each, and saves them. The checks pass, and the main agent writes the answer around `{{chart:c1}}`, `{{chart:c2}}` and `{{chart:c3}}`.

**Turn 3, combine two turns.** *"Show sales and call volume together."* Sales is `t1.2` (turn 1, `SALES_DB`). Calls is `t2.1` (turn 2, `ACTIVITY_DB`). Same monthly grain, so the chart's own code joins them. The scopes differ, though. `t1.2` is Brand A only and `t2.1` counts every brand's calls. Side by side that is honest as long as the line says "all brands", and the chart agent sees the scope in the table list. Turn 5 is where the same pair would produce a wrong number.

```js
window.DATA.tables = {
  "t1.2": {"columns": ["MONTH", "SALES_EUR"], "rows": [/* 6 */]},
  "t2.1": {"columns": ["MONTH", "CALLS"],     "rows": [/* 6 */]} };

Chart.render(ctx => {
  const calls = d3.index(ctx.tables["t2.1"].rows, r => r.MONTH);
  const joined = ctx.tables["t1.2"].rows.map(r => ({
    month: r.MONTH, sales: r.SALES_EUR, calls: calls.get(r.MONTH)?.CALLS }));
  drawBars(joined, "sales");   // left axis
  drawLine(joined, "calls");   // right axis
});
```

If the grains differed, the agent would call `run_python(inputs=[...])` to build a new table `t3.1` with a saved script, and chart that. Chart `c6` is saved with `uses: ["t1.2", "t2.1"]`, one chart across two turns and two sources.

**Turn 4, edit an old chart.** *"Make the accounts chart from the first answer a donut."* The main agent resolves `c1` from the chart list. The chart agent reads `c1`'s code and edits it, so the title, colours and data stay the same and only the form changes. It saves `c1 v2` under the **same id**, so any pin on `c1` follows.

**Turn 5, reuse or fetch?** *"Show me sales per rep call each month."*

`t1.2` has monthly sales and `t2.1` has monthly calls. It looks like no fetch is needed. The agent must be sure before it skips `query_data`, so it reads the full recipe behind each candidate:

```text
read_table_info("t2.1"):
  SQL: SELECT MONTH, COUNT(*) AS CALLS FROM REP_CALLS
       WHERE MARKET='M1' AND MONTH BETWEEN '2026-06' AND '2026-11'
       GROUP BY MONTH
  scope: MARKET=M1, all brands
  source answer: "Rep calls in M1 grew to 1,560 in November."
```

Then it reasons through every way a held table could be wrong for this question. The prompt rule is *any doubt means fetch*.

```text
Need: Brand A sales / Brand A rep calls, by month, M1, Jun–Nov.

t1.2 sales   measure ✓  brand A ✓  market ✓  months ✓  6 of 6 rows ✓  EUR ✓
t2.1 calls   measure ✓  months ✓
             brand ✗   the SQL has no brand filter; these are calls for
             every brand. The turn-2 answer says "rep calls in M1",
             not Brand A.

Decision: reuse t1.2. Fetch Brand A calls. Do not use t2.1.
```

It fetches only the gap (`t5.1`, Brand A calls), and tells the chart agent which tables to use and which to avoid:

```python
make_charts(notes="Sales per call by month. Sales: t1.2. Calls: t5.1 (Brand A only). "
                  "Do NOT use t2.1, it is all brands.", target_charts=[])
```

The chart agent computes the ratio:

```python
run_python(inputs=["t1.2", "t5.1"], code="""
out = tables["t1.2"].merge(tables["t5.1"], on="MONTH")
out["SALES_PER_CALL_EUR"] = out.SALES_EUR / out.CALLS
save(out[["MONTH", "SALES_PER_CALL_EUR"]])""")
# → t5.2, saved with its script and inputs ["t1.2", "t5.1"]
```

Both inputs are rolling and share the same scope, so `t5.2` refreshes too. The old design failed silently on this turn. A rebuild over `t2.1` would have divided Brand A sales by every brand's calls, and the user would have seen a clean chart with a wrong number on every bar.

**Refresh, two sources and two SQLs.** In December the user clicks refresh on `c6`, in chat or on a pinned dashboard card. The request carries only the chart id; no SQL travels from the browser.

```text
POST /charts/c6/refresh   {chat_id: "chat-42"}

Run plan (code follows each chart's tables down to their SQL):
c6 ── t1.2 ── SQL A on SALES_DB
   └─ t2.1 ── SQL B on ACTIVITY_DB

1. SQL A and SQL B   (parallel, as the signed-in user)
2. scripts           (none here; a chart over t5.2 would re-run t5.2.py after its inputs)
3. rebind c6
```

```python
def refresh_chart(chat_id, chart_id, user):
    m = load_manifest(chat_id)
    leaves, scripts = plan(m, chart_id)            # every input table; scripts in input order
    if not all(t.refresh.rolling for t in leaves):  # provider and upload tables are static
        return Static(chart_id)                     # all or nothing
    sql_leaves = [t for t in leaves if t.made_by.kind == "sql"]
    new = parallel(run_sql(t.source, rewrite_dates(t.sql, t.refresh), as_user=user)
                   for t in sql_leaves)
    write_new_versions(new)                         # tables/*.parquet v2; v1 kept
    for s in scripts:                               # same script, new inputs
        run_python(s.script, inputs=s.inputs)
    align_to_latest_common_month(chart_id)
    if hashes_same(chart_id):  return current_version(chart_id)
    if columns_same(chart_id): return rebind(chart_id)          # 0 LLM calls
    return chart_agent_edit(chart_id, "columns changed")
```

Four rules sit inside that function:

- **All or nothing.** A chart is refreshable only if every table under it is rolling. One static table (like the provider's share of voice) makes the whole chart static.
- **Each SQL is rewritten on its own.** `BETWEEN '2026-06' AND '2026-11'` becomes `BETWEEN '2026-07' AND '2026-12'` in both.
- **Line up the months.** If one source has data only to November, both tables are cut to November so the chart has no gap.
- **The LLM runs only when columns change.** Same columns means the same chart code bound to new rows: `c6 v2`, zero model calls. Old table versions are kept, so `c6 v1` still shows what the user saw.

## Why charts come before the answer

The old pipeline wrote the answer first and drew charts after. Two failures followed by construction. The writer could promise a chart that never appeared. And the "chart missing" note had nothing to check against, because the chart step ran after the text was final.

Calling `make_charts` first inverts the dependency. The writer is told what was drawn by `make_charts`' return value, not by a prediction. With nothing to chart, it returns an empty list and the answer is written knowing that. When the agent drew a different type than asked (a pie over rows that can't be a pie), the return value carries a note and the answer says so. The deep-mode report writer calls the same tool before it writes, so both modes place `{{chart:id}}` markers the same way.

## Adversarial review

Three different models were asked to break the first version of this design, against the current codebase, the proof-of-concept branch and the backend. Each finding below was reproduced by re-running the adversary's command, not taken on trust. A claim survives only if something re-runs it, the same bar [Bridge · Evaluating an agent](bridge-evaluation.md) sets for a score.

| Proven problem | Fix in the target |
| --- | --- |
| Chart agent after the answer: the writer can promise a chart that never appears. | The chart agent is a tool called before the answer. |
| "Make the second one a line chart" had nobody to resolve it once the main loop stopped binding table refs. | The on-screen list carries display order; the main agent resolves and passes `target_charts`. |
| The proof-of-concept chart shell supported one table only. | The shell, bound facts and checks are extended to `DATA.tables`. Listed as new work. |
| `run_python` refused any table older than 24 hours. | Any held table is accepted. Its age is shown and the user can refresh it. |
| A `run_python` output couldn't be an input to another `run_python`. | Computed tables are inputs. Refresh re-runs the chain in order. |
| `run_python` recorded inputs as per-source lineage tokens, not the exact refs it read. | `inputs=["t1.3", "t2.1"]` by ref, stored with the script. |
| Large source results were cut off at a 1.5 MB checkpoint budget. | Rows go straight to the folder, all partitions. |
| The third-party provider returned a chart but no rows. | Rows are taken from its chart series and stored as a static table. |
| Listing every table and chart in the prompt grows to about 18.7k tokens at 50 turns (computed, not measured). | The prompt lists the last 3 data turns plus charts on screen; `search_tables` reaches the rest. |
| Refresh couldn't run a script: no sandbox in the refresh service, and the request model rejected a table with no SQL. | The refresh service gets a sandbox session and takes a chart id. It resolves recipes from the manifest. |
| Refreshability was judged by the *current* question: the same SQL was rolling for "last 3 months" but static for "combine turns 1 and 2". | The refresh rule is decided once, when the table is fetched, and stored with it. |
| Cards were keyed by position, and each generation made a new id, so an edit couldn't update the shown or pinned card. | A stable chart id with versions. An edit emits a new version under the same id. |
| Pinned-card refresh lived in the backend with SQL and no chart code. | Pins store chart id and version; existing pins are migrated once. Ships in the same wave, no flag. |

Two items were **not** counted as proven: chat-folder deletion (it lives in another repo and was checked only by grep), and the latency budget (estimated, not run). Both stay open.

## What the redesign keeps, changes and adds

The old pipeline had 32 written invariants. A redesign that silently drops one reintroduces its bug. Each was mapped to the target as **kept** (same behaviour, still enforced in code), **changed** (the intent stays, but how it is enforced moves, in some cases from code to a prompt rule or the chart agent's judgment), **gone** (the code it protected is deleted), or **work** (must be built or decided). A sample:

| Invariant today | Target | Status |
| --- | --- | --- |
| No successful, non-clarifying source means no chart. | The table list holds only successful tables. With nothing to use, `make_charts` returns an empty list. | Kept |
| A source that asked a clarifying question is never charted. | Code marks its tables `asking: true` and leaves them out of the table list. The model never sees them. | Kept |
| An all-empty chart is a failure, never a "No data" card. | `save_chart` check: every bound table must have rows. | Kept |
| Identity never comes from LLM output. | `save_chart` stamps `chart_id`, `version` and source cards, and checks the model's `uses` list against the tables the chart code reads. The model never writes an id. | Kept |
| A type the data can't take is drawn as one it can, with a note. | The chart agent returns a note per chart; the answer, written after, states what was drawn. | Kept |
| Table fallback when generation fails. | When checks fail twice, `save_chart` saves a plain table card and a note. | Kept |
| One chart per uploaded or derived table. | A prompt rule for the chart agent, plus an eval case. Not a code gate. | Changed |
| Same-schema tables merged; different schemas split. | The chart agent decides. One chart may use several tables. | Changed |
| Request precedence: pin > chart type > hint. | One channel: `make_charts(notes, target_charts)`. The user's words reach the chart agent as written. | Changed |
| Pie, metrics and bubble config shapes. | No per-type JSON. | Gone |
| Five writers must all file charts for a turn. | One writer: `save_chart`. The deep-mode file-turn gap disappears by construction. | Changed |
| Empty "N/A" cells omitted; all-empty columns dropped. | A `save_chart` check: no "NA"/"N/A" text in the rendered chart. | Work |
| Persona filters become selectors. | Filters become controls inside the chart, built from the bound rows. | Work |
| New fields on the streaming contract. | Add `chart_id`, `version`, `uses`, `url` to the contract and its test in the same PR. | Work |

Tests move with the code. Tests that pinned the planner, the per-type shapes and selector casing are deleted with that code. Each kept invariant gets a **behaviour** test on `make_charts`, `save_chart` or `refresh_chart`.

**Principle · Redesign From First Principles.** Each rule in the old pipeline was a patch on the design before it, and adding a combo chart or colour edits would have meant one more patch. The redesign started again from the requirements (any chart, any table from any turn, refresh, edits) and then checked every old invariant against the new design. That mapping is what keeps a redesign from quietly bringing back a bug the old rules had fixed.

## Still open

- **Sandbox spike.** Can the managed code sandbox read and write parquet by reference? Today it takes text only.
- **Latency budget.** How many chart-agent calls a 4-chart turn needs, and p50/p95 on a replay.
- **Pins.** Does a pin follow the newest version of a chart, or stay on the version that was pinned?
- **Chat deletion.** Confirm the delete route removes the folder prefix.
- **Refresh wording.** Numbers in a chart's text update with the rows, but a word like "rose" can turn false. Proposal: re-run the insight check on refresh, and call the chart agent for text only when it fails.
- **Where `preview_chart` runs.** A sidecar headless browser, or inside the sandbox.

## Review checklist

- Does every table land in one store with all its rows, its scope, and the recipe that made it?
- Is the refresh rule decided when the table is fetched, not when it is next asked about?
- Is the chart step called before the answer, so the answer can only cite charts that exist?
- Does the model resolve "that chart" against a code-built list with display order and titles, and ask when two match?
- Does `save_chart` stamp identity in code, and refuse empty or unbound charts?
- Does refresh run with zero LLM calls when columns are unchanged?
- Has every old invariant been mapped to kept, changed, gone or work?

---

!!! check "You should now understand"
    - Why the redesign splits the system into "code owns the data" and "the model owns the design"
    - Why one folder per chat, with recipes, replaces rows in the checkpoint
    - Why the chart agent runs before the answer is written
    - How the main agent decides reuse versus fetch by reading a table's full recipe
    - How refresh re-runs recipes and rebinds the same chart code with no model call
    - Why an adversarial review only counts findings that were re-run

??? question "Try this"
    **A pinned dashboard card shows chart `c8`, which uses `t4.1` (rolling SQL on `SALES_DB`) and `t2.2` (the provider's static share-of-voice table). The user clicks refresh. What happens, and what should the card say?**

    ??? success "Answer"
        Refresh is all or nothing: `t2.2` is static, so `c8` is not refreshable, and `refresh_chart` returns `Static(c8)` without running any SQL. Refreshing only `t4.1` would draw a chart that mixes December rows with a share-of-voice snapshot from an earlier month, and the user couldn't tell. The card should say it can't refresh because one of its inputs is a fixed snapshot, and show that table's age. If the user wants fresh numbers, the main agent can fetch new provider data on a new turn and the chart agent can make a new version of `c8` over it.

*Next: [Case study 4 · The chart agent, as built](case-study-4-chart-agent-as-built.md), the same design after it merged: which model runs where, what is stored twice on purpose, and refresh scenario by scenario.*
