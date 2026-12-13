---
summary: "Keep uploaded files straight across turns: table refs, dedup under parallel reads, provenance, and the bugs that shaped it."
---

# Case study 2 · Files across turns

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph · [Primer 8](primer-8-storing-data.md) storing data.

> **Design questions:** [What happens when two things happen at once?](ch2-designing-a-deep-agent.md#two-at-once) · [When it breaks, how do I fix it for real?](ch2-designing-a-deep-agent.md#fixing-it-for-real) · **Principles:** Make Operations Idempotent, Separate Before Serializing Shared State, Fix Root Causes

The first version of table refs restarted at `t1` on every request. On turn 2 a user asked for "the sales trend as a line". The model saw turn 1's `t1` in the conversation history and pinned it. Code bound `t1` to the table the current request had just returned, which was a different table, and drew that. Every component reported success, and the user got the wrong chart with no error.

That bug is typical of this feature. [Case study 1](case-study-1-file-uploads.md) got a file into named parts the agent reads through tools. Everything on this page happens after that, on turn two and later, when the user says *"make the revenue one a bar chart"*, or the model reads the same slide twice in parallel, or a deep run pauses for plan approval and resumes on another worker. Almost every bug lived at one of those boundaries, and the fixes apply to any agent that carries evidence across turns, not only to files.

Four rules came out of it. Give every kind of state one home and one lifetime. De-duplicate where results merge. Give every table a handle that is unique across the thread. Let every number say where it came from. The least obvious lesson is in the provenance section, where a row label on a card turned out to be an access key for another service.

## Multi-turn state: what lives where

| State | Where | Lifetime | Who writes |
| --- | --- | --- | --- |
| Original, parts, manifest | Object-store prefix | 7 days | The upload request only |
| Bound attachment ids | `bound-ids.json` | The chat | A chat turn, by compare-and-set (5 tries, then 409) |
| `[Files]` catalog and rules | `FileContext` | One request | Rebuilt every turn, never cached |
| Evidence (`source_results`) | LangGraph checkpoint | Last 3 data turns (reactive); deep plan evidence is never evicted | Tools, through the reducer |
| Stream context | Per-stream response context | One stream | Same records; the chart step reads this one |
| Rendered charts and cards | `turn_artifacts` | Windowed by turn | Chart assembly |
| Pictures | Request-only message | One model call | Picture-injection middleware |
| Large tool results | Object-store offload | The chat | Filesystem middleware |

Evidence lives in **two** places, the checkpoint and the live stream's context. That detail comes back in the dedup section, because a rule enforced in one and not the other is not enforced.

The reducer on `source_results` is where multi-turn and dedup meet:

```python
def reduce_source_results(existing, new):
    merged = once_per_turn(list(existing or []) + list(new or []))
    kept = {country: set(sorted(ids)[-TURNS:]) for country, ids in reactive_turns(merged).items()}
    return [
        e for e in merged
        if plan_id_of(e) is not None                 # deep plan evidence: never evicted
        or turn_id(e) in kept[country_key(e)]        # reactive: last N data turns per market
    ]
```

This is a custom reducer, not the `operator.add` channel from [Step 1](step-1-state-and-checkpoints.md#designing-the-schema). Plain append was fine while every result was unique. Files broke that assumption.

### Rebuild versus re-query

*"Make it a bar chart"* should not re-read anything. A `rebuild_artifacts` tool re-renders the carried results through the same chart assembly. It refuses when data was fetched this turn, when nothing is carried, or when a small classifier says the instruction changes the **data** ("only the top 5", "in USD"). That classifier fails closed: when unsure, it says "data change", and the agent re-queries or computes. A silent re-render of unfiltered rows that reported `ok=true` was an earlier bug class. The data-change check runs over every stored row, so "add a total" over file rows goes to `run_python` instead of being dropped.

### Which chart did they mean?

One answer often shows several charts. "Make the revenue one a bar" has to change one chart and leave the rest alone. Three pieces make that work.

1. **Remember what is on screen.** Each answer saves its charts in `turn_artifacts`, each with `{graph_type, title, table_ref}`. A rebuild records which data turns it drew from, so a chart still counts as shown after later turns push its data out of the 3-turn window.
2. **Tell the model.** The carried-data manifest lists every table with what the user sees: `t1.1 "Monthly sales" (shown as line), t1.2 "Sales by account" (not drawn)`. The model matches "the revenue one" to a ref and calls `rebuild_artifacts(charts=[{"table_ref": "t1.1", "chart_type": "bar"}])`.
3. **Redraw only what was shown.** The chart step draws per table, so the rebuild first trims stored results to the tables on screen. A table the planner left out never appears on "make it a bar".

| User says | Before | After |
| --- | --- | --- |
| "make the revenue trend a bar" (3 charts shown) | All three became bars. | One chart changes. Deep mode refuses a bare type over several charts and lists them by title so the model picks one. |
| "make it a bar chart" (`t1.2` never drawn) | `t1.2` appeared as a second bar chart. | Only `t1.1` is redrawn. |
| "change the colour of sales to blue" | "I changed it to blue", with nothing changed. | "Colours are set by the app and can't be changed here." |
| "show it as a pie" (rows can't be a pie) | "I changed it to a pie", drawn as a table. | The reply lists it as `not_applied`; the answer names the type it is shown as. |

The state already knew what was drawn. The fix was to **read it back** rather than send chat history to the chart step and hope it guessed intent from prose. This is the same idea as [Step 8d](step-8d-carryover-and-data-manifest.md)'s manifest, extended with one more column for what the user can see.

**Principle · Fix Root Causes.** Every row in that table was first reported as a chart-step bug, and the tempting fix was a better prompt for guessing which chart the user meant. The cause was upstream. The chart step was never told what was on screen, so it had to guess. Once `turn_artifacts` recorded what was drawn and the manifest showed it to the model, all four symptoms went away without a single intent heuristic.

## Table refs: `t<turn>.<n>`, and why they need the turn

The model writes the answer; code draws the charts. The model needs a way to say "draw *that* table as a line", so each table a tool returns gets a short handle, a **table ref**. The answer carries `charts: [{"table_ref": "t3.1", "chart_type": "line"}]` and code binds it.

The first version minted `t1`, `t2`, … per request. On turn 2, message history still held turn 1's `t1` pointer, and a new `t1` existed in the current request. The model pinned `t1` meaning the old table, and code drew the new one.

```text
Turn 1   query returns two tables  → t1, t2          (history now mentions t1)
Turn 2   query returns one table   → t1  (again!)
         model: "draw t1 as a line"   (meaning turn 1's table)
         code:  draws turn 2's t1                     ✗ wrong chart, no error
```

`t<turn>.<n>` fixes it: turn 1's tables are `t1.1`, `t1.2`; turn 2's are `t2.1`. An id must be unique over the whole scope in which it is visible, and the model sees the whole thread.

Step through the same two turns, first with per-request refs and then with turn-scoped refs:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 1 · old scheme</span>
      <div class="scrubber-caption">The query returns two tables. Refs are minted per request, starting at t1. The tool message saying &quot;t1 = Monthly sales&quot; is now in history.</div>
      <pre class="scrubber-item">t1 = Monthly sales     t2 = Sales by account
history: &quot;…t1 (Monthly sales)…&quot;   <span class="ok">← fine so far</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 2 · old scheme</span>
      <div class="scrubber-caption">A new query returns one table. The counter restarts, so it is t1 again.</div>
      <pre class="scrubber-item">t1 = Orders by region   <span class="warn">← same name, different table</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 2 · the pin</span>
      <div class="scrubber-caption">The user says &quot;draw the sales trend as a line&quot;. The model reads history and pins t1, meaning turn 1&#x27;s table.</div>
      <pre class="scrubber-item">model: charts: [{table_ref: &quot;t1&quot;, chart_type: &quot;line&quot;}]</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 2 · the bind</span>
      <div class="scrubber-caption">Code binds t1 to the current request&#x27;s t1. Every component reports success.</div>
      <pre class="scrubber-item">draws: Orders by region as a line   <span class="bad">✗ wrong chart, no error</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 1 · new scheme</span>
      <div class="scrubber-caption">Refs carry the turn. Turn 1&#x27;s tables are t1.1 and t1.2.</div>
      <pre class="scrubber-item">t1.1 = Monthly sales   t1.2 = Sales by account</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Turn 2 · new scheme</span>
      <div class="scrubber-caption">Turn 2&#x27;s table is t2.1. Nothing can collide, and no shared state was read to mint it.</div>
      <pre class="scrubber-item">t2.1 = Orders by region
model: charts: [{table_ref: &quot;t1.1&quot;, chart_type: &quot;line&quot;}]
draws: Monthly sales as a line   <span class="ok">← the chart the user meant</span></pre>
    </div>
  </div>
</div>

**Why not "highest ref in state, plus one"?** Two parallel tool calls in one model message both see the state from before either wrote, so both would mint the same ref. Window eviction would also recycle refs that still appear in message history. Putting the turn in the ref makes it unique without reading shared state. ([Step 4](step-4-identifiers.md) makes the same argument for run identifiers.)

**One counter for every tool.** Source queries, `run_python` output tables and file reads all share the turn's counter, in both modes. In one turn the refs run `t3.1`, `t3.2`, `t3.3` whichever tool made each table. Earlier, file tables used a separate `f` series, so a deck's chart types could only be applied as one turn-wide hint, and mixed types cancelled each other out. One series means the model never needs to know where a table came from to name it.

**Pins are dropped, not guessed.** A pin is ignored if its ref is unknown, if two tables carry the same ref, if the type is unsupported, or if the same ref is pinned twice. The field is taught only when a file is bound, because on ordinary turns the writer added pins nobody asked for in 3 of 15 replays.

**Principle · Separate Before Serializing Shared State.** The obvious way to make refs unique is a shared counter in state, read and incremented by each tool. Parallel tool calls would then race on it, and the fix would be some form of locking. Putting the turn in the ref removes the sharing instead. Each tool call mints from the turn it is in and the position of its own table, so there is nothing to serialize.

## Dedup and identity: the bug family that took longest

Duplicates came from three places. For each one, ask the same questions you would ask of any state key ([Step 1](step-1-state-and-checkpoints.md#designing-the-schema)). Who writes it? Can two writes land in the same super-step? When two records are the same thing, which one should survive?

| Duplicate | Who writes | Same super-step? | Which survives | Identity key |
| --- | --- | --- | --- | --- |
| The model reads the same part twice | `read_attachment` | Yes, when the calls are in one model message | The first. Both reads return the same rows. | `(provenance_id, turn_id)` |
| The model saves a csv, then a corrected version | `run_python` | Not necessarily, but order still matters | The last, as with a file on disk | `(turn, csv title)` |
| The model copies a file table into a `run_python` csv | `run_python` | Not necessarily | The file table. The copy is not drawn. | Rows equal to a file table's rows |

The "same super-step" column decides where the key is enforced. If two writes can arrive together, a check inside either tool cannot see the other, so the key has to live where the writes merge.

```python
def once_per_turn(entries):
    seen, kept = set(), []
    for entry in entries:
        if is_uploaded_file(entry):
            key = (entry["provenance_id"], entry["turn_id"])   # first read wins
            if key in seen:
                continue
            seen.add(key)
        kept.append(entry)
    # csv saves: key = (turn, csv title); the LAST save wins, as the file on disk does
    latest = {key: i for i, e in enumerate(kept) for key in saved_csv_keys(e)}
    return [e for i, e in enumerate(kept) if not is_superseded_csv(e, i, latest)]
```

??? tip "New to this? A reducer that de-duplicates"

    A [reducer](primer-4-langgraph-graphs-state-and-checkpoints.md#state-nodes-and-edges) is the function that merges a node's update into a state key. Plain append keeps every write. A de-duplicating reducer keeps one record per key, so two identical writes from parallel calls leave one record.

    === "Python"

        ```python
        def first_wins(existing, new):
            seen = {(e["part"], e["turn"]) for e in existing}
            merged = list(existing)
            for e in new:
                key = (e["part"], e["turn"])
                if key not in seen:
                    seen.add(key)
                    merged.append(e)
            return merged

        # Two parallel calls both read slide 4 on turn 3.
        a = {"part": "slide:4", "turn": 3}
        b = {"part": "slide:4", "turn": 3}

        print(len([] + [a] + [b]))                    # plain append: 2
        print(len(first_wins(first_wins([], [a]), [b])))  # de-duplicated: 1
        ```

    === "JavaScript"

        ```javascript
        function firstWins(existing, incoming) {
          const seen = new Set(existing.map((e) => `${e.part}|${e.turn}`));
          const merged = [...existing];
          for (const e of incoming) {
            const key = `${e.part}|${e.turn}`;
            if (!seen.has(key)) {
              seen.add(key);
              merged.push(e);
            }
          }
          return merged;
        }

        // Two parallel calls both read slide 4 on turn 3.
        const a = { part: "slide:4", turn: 3 };
        const b = { part: "slide:4", turn: 3 };

        console.log([...[], a, b].length);                  // plain append: 2
        console.log(firstWins(firstWins([], [a]), [b]).length); // de-duplicated: 1
        ```

!!! warning "Dedupe where results merge, not in the tool"
    The first fix was a check inside the tool: "has this part already been read?" It failed for two reads in the same model message. They ran concurrently, and each saw the state from before the other wrote, so both passed the check. Only the **reducer** sees both writes. Then the same rule had to run on the **stream** path too, because the chart step reads the live stream's context, not the checkpoint. One function serves both. This is [Step 7a](step-7a-event-feed-and-idempotency.md)'s lesson in a new place: an idempotency check is only as good as the point where all the writers meet.

Step through the race that defeated the tool-level check:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">t = 0 · one model message</span>
      <div class="scrubber-caption">The model planned the same read twice and emits two parallel tool calls in one message. Both start from the same state.</div>
      <pre class="scrubber-item">call A: read_attachment(slide:4:chart:1)
call B: read_attachment(slide:4:chart:1)
source_results: []</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 1 · both check</span>
      <div class="scrubber-caption">Each tool asks &quot;is this part already in source_results?&quot; against the state from before the message. Neither has written yet.</div>
      <pre class="scrubber-item">A: already read? no   <span class="warn">← stale view</span>
B: already read? no   <span class="warn">← same stale view</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 2 · both write</span>
      <div class="scrubber-caption">Each returns one evidence record. The tool-level check passed twice.</div>
      <pre class="scrubber-item">A → UPLOAD:a1b2/slide:4:chart:1:9f3e
B → UPLOAD:a1b2/slide:4:chart:1:9f3e</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 3 · old reducer</span>
      <div class="scrubber-caption">Plain append keeps both. The chart step draws the table twice.</div>
      <pre class="scrubber-item">source_results: [rec, rec]   <span class="bad">✗ every table shown twice</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 3 · new reducer</span>
      <div class="scrubber-caption">The reducer is the only place that sees both writes. It keys upload evidence by (provenance_id, turn_id) and keeps the first.</div>
      <pre class="scrubber-item">source_results: [rec]   <span class="ok">← one record</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 4 · the stream path</span>
      <div class="scrubber-caption">The chart step reads the live stream&#x27;s context, not the checkpoint. The same once_per_turn function runs there too, or the duplicate comes back on screen.</div>
      <pre class="scrubber-item">stream context: [rec]   <span class="ok">← same rule on both paths</span></pre>
    </div>
  </div>
</div>

The other two keys came from bugs too.

- **The last csv save wins.** Seven stale csv saves were drawn beside their corrections in one deep run. A later write with the same name now replaces the earlier one, as it would on a filesystem.
- **Skip csv copies of file tables, and only of file tables.** When rows equal a file table's rows (with `2` equal to `2.0`), the copy is not drawn again. The key is deliberately narrow, so it matches only true copies.

**Principle · Make Operations Idempotent.** A read that runs twice should leave the same state as a read that runs once. The tool cannot promise that under parallel calls, so the promise is made by the reducer, and again on the stream path, which is the other place the same records are merged. An idempotency check is only as good as the point where all the writers meet.

### Chart identity is "one view", not "same columns"

Chart assembly merges tables that share a column schema. That rule exists because a text-to-SQL source sometimes splits one result into per-product tables, and the user wants one chart. Applied to a 27-slide deck, the same rule folded 13 slides that shared one table layout into one chart and drew 3 charts from 14 chartable parts.

Now uploaded and derived tables are **own-view** sources: each part keeps its own chart, keyed by position, not by title, because two uploads can share a filename. Chart identity is *one view the author made*, not *one column schema*.

## Provenance: every number says where it came from

Every evidence record carries an id that encodes source, scope and a content hash:

```text
UPLOAD:a1b2c3d4/slide:4:chart:1:9f3e21ab          reactive mode
UPLOAD:plan_7f2c:step_2:9f3e21ab                  deep mode, under a plan
└─┬──┘ └──┬───┘ └──────┬──────┘ └──┬───┘
source   file id     part name     hash of the rows read
```

**Lineage through computation.** The sandbox records each `run_python` input as `file:{id}:{part}` or as the held result's provenance id. A derived card shows a **Method** row and its `derived_from` lineage.

**Cards on the wire.** An upload card has File, Page and Part rows. The stream's final payload carries chart metadata, source cards, report citations and chart anchors.

**Deep reports cite files differently.** Governed retrievals get numbered citations. File evidence is cited by filename and page, with no retrieval number. The report writer gets part content re-read from the object store at write time, not from the checkpoint.

**Never leak internal ids into user text.** The model once copied `UPLOAD:…/page:83:…` into a plan title as if it were a page reference. A filter now strips these tokens, and the plan title shows the filename instead.

!!! danger "A label that looks cosmetic can be an access key"
    The backend scoped pinned dashboard cards by the values in their "Data Source" row. A filename matched no access grant, so pinned upload cards silently vanished from their tabs. The same thing happened again when derived cards labelled a row "Calculation Logic"; relabelling it "Method" fixed it. **Before you pick a field name, grep every consumer of it**, including the ones in other repos.

## Offloading large tool results

The deepagents `FilesystemMiddleware` evicts any tool result over about 80k characters (20k tokens × 4) to `/large_tool_results/<tool_call_id>`. The model gets a head-and-tail preview plus the path, and can `grep` or `read_file` with line ranges. `read_attachment(part="all")` can return up to 160k characters, so it hits this often.

```mermaid
flowchart LR
  T[read_attachment part=all<br/>~120k chars] --> F{over ~80k?}
  F -- no --> M[Tool message to model]
  F -- yes --> O[(Object-store offload<br/>per chat)]
  O --> P[Preview head + tail<br/>+ path]
  P --> M
  M --> G[model: grep / read_file<br/>on the path]
  G --> O
```

- **Stored in the object store, not checkpoint state.** Offloads survive follow-ups like "what did slide 31 say?" without bloating every checkpoint.
- **One value per line.** A middleware reflows offloaded JSON so `grep` and line-range reads page through it cleanly.
- **Read-only.** A write-deny permission on the offload path means the model cannot "edit" evidence.
- **Uploads are not mounted as a filesystem.** Mounting the upload prefix as a virtual directory was evaluated and rejected. Files are reached only through tools, so every read passes the chat-binding check.

## Reactive versus deep: one tool set, two harnesses

| | Reactive ([Step 8a](step-8a-reactive-mode-prompt.md)) | Deep |
| --- | --- | --- |
| Tools | `read_attachment`, `view_picture`, `run_python`, filesystem tools | Same factories; `run_python` refused while a plan is running |
| Where `[Files]` goes | System prompt slot | Rules in the orchestrator prompt; `[Files]` placed in front of the latest user message |
| Model-call cap | 30 | 60 |
| Evidence id | `UPLOAD:{id}/{part}:{h8}` | `UPLOAD:{plan}:{step}:{h8}` under a plan |
| Writer sees the file | Pointers in the loop | Content re-read from storage at report time |
| Rebuild a chart | A bare type means every shown chart | A bare type over several charts is refused with the list |

Two deep-mode bugs are worth retelling:

- **A plan that never unlocked.** A plan stayed `locked` after its report was written, so every later turn looked planned: `run_python` was refused, the wrong exit branch ran, and no charts came out. The fix was an explicit state, `running_plan`, true only while the plan is locked and not yet reported. [Step 8c](step-8c-plan-lifecycle.md) is about exactly this.
- **A tool no runtime could use.** The deep worker's IAM role had an implicit deny on the code sandbox, so deep mode could not run code in any environment. Smoke-test each tool under each runtime role.

## Bug catalog: symptom, cause, fix, lesson

The catalog below is a selection from 35 production bugs. Each row is a lesson you can reuse.

| Symptom | Cause | Fix | Lesson |
| --- | --- | --- | --- |
| Every table shown twice after the agent read the deck twice | A tool-level "already read?" check, bypassed by two parallel calls | Dedupe in the reducer and in the stream context with one shared function | Dedupe where results merge, on every read path |
| 13 same-layout slides folded into one chart | Same-schema merging, meant for split source results, applied to file parts | Uploads are own-view sources: one chart per part, keyed by position | Chart identity is one view, not the same columns |
| A file chart shown as an ASCII paste | Reading a part never stored its grid as evidence | Named-part reads write upload evidence with tables | Every read that can be charted must enter the evidence channel |
| Deep "reproduce each slide" gave markdown tables, no charts | The exit node wrote no charts on an unplanned turn | Run reactive assembly over this turn's file tables | Every exit path needs the same chart step |
| A chart only the model saw | `run_python` drew with matplotlib; the picture reached the model, not the user | A csv under `out/` becomes chart rows | Users see what code draws from tables, never model-side images |
| A source asked about "the uploaded file" | The model named the file in a source question | Prompt rule plus a code refusal in the source tools | Enforce cross-system boundaries in code, not only the prompt |
| A PDF titled after a source sent daily data to a source with no daily grain | The file title read as a named source | A prompt rule, plus a code bounce of daily series to a source that has a day grain | When a prompt fix fails replay, enforce the rule in code |
| "Can you reproduce…?" answered "Yes, I can" plus a plan | A question read as a request for permission | A reproduce request is done this turn | Teach the action, not the capability |
| Swapped KPIs and a hidden value after column 8 | Unlabelled charts and a silent column cut | Geometry labels; a column window that names what it leaves out | Never truncate silently. Say what you cut |
| A turn-1 pin bound turn 2's table | Refs restarted at `t1` each request | `t<turn>.<n>` | An id must be unique over the scope where it is visible |
| A pie read two turns ago forced pie onto a new chart | The type hint counted all held reads | Count only this turn's reads | Scope hints to the turn |
| This turn's images lost after plan approval resumed | The ids lived only in the request | Persist them to state before the agent runs | Interrupt and resume cross requests. Persist what resume needs |
| Earlier charts rendered under a later message | The response shipped whatever was in state | Ship only this stream's writes | Separate checkpoint state from stream output |
| Deep crashed at about 9 model calls | The run config overrode the graph recursion limit | Raise it, sized from the model-call cap ([Step 8e](step-8e-code-components-and-organization.md)) | Know every limit in the stack |
| Process abort in 1 of 3 runs | The native PDF library is not thread-safe, even across documents | One process-wide lock | Check native libraries for thread safety |
| Hidden slides shifted page N away from slide N | The PDF export skipped hidden slides | Export hidden slides too | Keep index mappings 1:1 |

## Reversals: what was built and then removed

Each of these was built, shipped or nearly shipped, and then taken out. They show what the replays and the costs taught that the design did not.

**The file-first guard.** A middleware held every source query until the file had been read. Four review fixes followed: parallel calls slipped past it, it fought the budget, and a failed read lifted it. Then it was deleted. Replays showed the agent read the file first 20 times out of 20, and the guard couldn't tell "get me the sales data" from a question about the file. *Replay before you guard, and keep the trace as an eval case.*

**Rendered slide pictures.** An office suite converted each deck to PDF so the model could see slides. It needed about 2.6 GB inside a 4 GB API task and was OOM-killed. Each failure cost about 14 seconds and fed the agent "could not be read". It was removed. Reading legend shapes and box grids from the file's own XML replaced it. *Look for the structure in the file before you reach for render-plus-vision, and keep heavy converters off the request path.*

**Back-compat for decks that never existed.** A fallback for decks uploaded under the old picture path was reverted the same day: uploads weren't in production yet. *Don't write migration code for data that doesn't exist.*

**Per-tool budgets.** Replaced by one model-call cap. *Keep a budget only on expensive external calls; one loop breaker handles the rest.*

**Two overlapping tools.** A `calculate` tool and `run_python` did the same job, and the model called both for the same figure. They were merged. *Overlapping tools cost a step and invite disagreement.*

**BM25 search.** Two people shipped retrieval over file chunks in parallel. Then someone argued that for files this size, showing the full text beats retrieval. The catalog now shows full part text when the file is under 40k characters. *At small scale, show everything before you build retrieval.*

**The glued-figure gate.** A heuristic blocked "tables" of glued-together numbers from slide navigation, and also legitimate cells like `Bottom Up (S1'25)`. It was narrowed to grids rebuilt from layout. *Heuristics meant for reconstructed layouts shouldn't touch cells the author typed.*

## Rebuild blueprint for another project

Build in this order. Each step ends in something you can check before the next, the same discipline as [the build-order question](ch2-designing-a-deep-agent.md#build-order) in Chapter 2.

1. **Types.** Probe, Part (with a name grammar), Grid as raw strings, a flags list. An evidence record shaped like your other data sources.
2. **Store.** One prefix per owner and conversation. Original, parts, manifest last. A deterministic id from the client upload id. A lifecycle rule, and tell users about it.
3. **Ingest.** A body cap before multipart parsing. Sniff the kind from bytes. Zip-bomb and XML-entity guards. One prober per kind in a dispatch table. Picture reads are best effort, per picture.
4. **Bind.** Claim ids into the conversation with compare-and-set. Rebuild a request-scoped context every turn. Take identity from the verified token.
5. **Tools.** List, read parts (batched, size-capped), find, view picture (as a user message), and run code on the original. Return pointers with next-step hints. Errors are advice.
6. **Prompts.** File rules render only when a file is bound. Put each rule beside its decision, or in the tool result. Version the prompt by content hash.
7. **State.** One evidence channel with a reducer that de-duplicates per (identity, turn) and windows by turn. Apply the same function on the stream path.
8. **Charts.** Sources return tables. One chart per own-view part. Turn-scoped refs for pins. Latest save wins. Skip csv copies of file tables.
9. **Provenance.** Encode source, scope and a hash in the id. Show File, Page and Part. Strip internal ids from user text. Grep every consumer of a label before you choose it.
10. **Offload.** Large results go to object storage, laid out for grep, read-only.
11. **Evals.** Each production trace that broke becomes a case. Replay before guarding. Test with real files from every market, saved in local code pages. ([Bridge · Evaluating an agent](bridge-evaluation.md) covers how.)

---

!!! check "You should now understand"
    - Why each kind of file state has its own home and lifetime
    - Why table refs carry the turn, and why one counter must serve every tool
    - Why de-duplication belongs in the reducer and on the stream path, not in the tool
    - Why chart identity is one view rather than one column schema
    - How a provenance id encodes source, scope and hash, and why display labels can be access keys

??? question "Try this"
    **The model emits two `read_attachment` calls for `slide:4:chart:1` in the same message (it planned the read twice). Each tool checks "is this part already in `source_results`?" before writing. How many evidence records end up in state, and where should the fix go?**

    ??? success "Answer"
        Two. Both calls run concurrently against the state from before the message, so each check sees no earlier read and both write. The chart step then draws the table twice. The fix goes where the writes meet: the `source_results` reducer keys upload evidence by `(provenance_id, turn_id)` and keeps the first. Because the chart step reads the live stream's context rather than the checkpoint, the same function must run there too. A tool-level check is unsafe under parallel tool calls by construction.

*Next: [Case study 3 · A chart agent that writes its own charts](case-study-3-chart-agent.md), the redesign that replaced fixed chart types, pins and rebuild guards with one folder per chat and a chart subagent.*
