---
summary: "We pushed context at the model: digests of data, a growing transcript, a middleware per failure. Here is how the agent changed to hold pointers and pull what it needs, and what that costs."
---

# Capstone 3 · Pull, don't push: an agent that holds big data

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph · [Step 8d](step-8d-carryover-and-data-manifest.md) the data manifest.

> **Design question:** [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · **Principles:** Guard the Context Window, Boundary Discipline, Laziness Protocol, Prove It Works

A user is four turns into a chat with the analytics agent. Turn 2 pulled sales by account, 1,240 rows. Turn 3 ran a `run_python` script that ranked those accounts against a target. Now the user types:

```text
Why did Account K drop out of the top 10 you showed me?
```

To answer, the agent needs three things it no longer has in front of it: one row out of 1,240, the code turn 3 ran, and the ranking that code produced. The first version of the agent tried to have all of that in front of it already. It put summaries of every held table into the prompt, replayed the whole transcript, and added a middleware each time a turn went wrong. It answered this kind of question badly, and nobody could say why a given turn behaved the way it did.

This page is the redesign. It fits in one sentence:

> **The model holds pointers and a few tools. Code holds the data and the facts. The model writes prose around what the tools return.**

The rest of the page is that sentence applied four times, then the prompt format, tool format and review list that fall out of it. It is the companion to [Capstone 2](capstone-2-what-the-model-sees.md), which covers how much the model may *do*. This page covers how much it should *see*.

## The mistake: we pushed context at the model

Every old habit had the same root. We tried to make the model "aware" of everything up front.

| Old habit | What went wrong |
| --- | --- |
| The prompt carried **summaries of the data itself**, a lossy digest of every table the agent held. | The prompt grew with the data. The model read a lossy summary and guessed at the rest. |
| A **middleware** patched each failure: a guard here, a budget there, a rewriter on the output. | Each patch added a hidden rule. Nobody could say why a turn behaved the way it did. |
| The model **retyped table rows** into its answer. | It invented cells and "—" placeholders. Numbers drifted. |
| **Per-tool budgets** ("2 reads per turn"). | The model hit the limit mid-task and stopped, even when the next call was the right one. |

The fix in each row is the same move: stop pushing context at the model and let it **pull**. Give it a short index of what exists and a tool to fetch any part of it. The data stays in code, where it can be paged, filtered, permissioned and checked.

```mermaid
flowchart LR
  Q[User question] --> A[Agent<br/>model + system prompt + few tools]
  A -- tool calls --> T[Tools<br/>query_data · read_result_rows · run_python<br/>read_file / grep / ls · rebuild_artifacts]
  T -- small results --> A
  A --> P[Prose answer]
  T -- big result --> O[(Offload store, per chat<br/>/large_tool_results/&lt;id&gt;<br/>/turns/turn-&lt;n&gt;.md)]
  T -- rows, files --> R[(Stored results by ref<br/>t&lt;turn&gt;.&lt;n&gt;<br/>rows live in code state)]
```

Step through the opening question to see a pull in action:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">1 · the turn starts</span>
      <div class="scrubber-caption">The transcript is cleared. The old messages are not replayed. Code rebuilds two short blocks from state and puts them in front of the user's new question.</div>
      <pre class="scrubber-item">[Carried data] … one line per held result …
- turn 3 | run_python | rows=10 | tables: t3.1 "Top 10 vs target" (shown as bar)
- turn 2 | SALES_DB | rows=1240 | cols: ACCOUNT, NET_SALES, … | tables: t2.1
[Earlier turns]
- turn 3 | /turns/turn-3.md | asked: "rank accounts against target"   <span class="ok">← about 300 characters in all</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">2 · decide what to pull</span>
      <div class="scrubber-caption">The question builds on turn 3's ranking, so the model opens that turn's file. It does not need any rows yet.</div>
      <pre class="scrubber-item">read_file("/turns/turn-3.md")
→ question, answer, and the run_python code, verbatim
  rank = df.sort_values("VS_TARGET", ascending=False).head(10)   <span class="ok">← how the top 10 was made</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">3 · pull one row</span>
      <div class="scrubber-caption">Account K's row sits somewhere in 1,240. The find filter searches the whole table first, then pages the matches, so one call finds it.</div>
      <pre class="scrubber-item">read_result_rows(source="SALES_DB", turn=2, find="Account K")
| ACCOUNT    | NET_SALES | TARGET | VS_TARGET |
| Account K | 3.9M      | 4.4M   | -11%      |   <span class="ok">← match at row 1,187, first call</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">4 · compute, don't guess</span>
      <div class="scrubber-caption">"Why did it drop out" needs the 10th-place cut-off. The model does not do arithmetic in its head. run_python computes it from the stored rows.</div>
      <pre class="scrubber-item">run_python(inputs=["t2.1"], code="… cutoff = ranked.VS_TARGET.iloc[9] …")
→ 10th place: -4%   Account K: -11%, rank 17   <span class="ok">← figures from code</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">5 · write the story</span>
      <div class="scrubber-caption">The model writes the prose: what matters, why, what to look at next. Every number in it came back from a tool this turn.</div>
      <pre class="scrubber-item">"Account K finished 11% under target; the top 10 cut-off was -4%,
 so it ranked 17th …"
grounding: 3.9M seen · -11% seen · -4% seen · rank 17 seen   <span class="ok">← every figure traces</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">The old way, same question</span>
      <div class="scrubber-caption">The prompt held a digest of turn 2's table: totals and the top 20 rows. Account K wasn't in it, and the transcript replay showed the top 10 but not how it was made.</div>
      <pre class="scrubber-item">digest: t2: 1240 rows, top 20 by NET_SALES …   <span class="warn">← Account K not in the digest</span>
model: "Account K's sales fell sharply in the period …"   <span class="bad">✗ a guess, worded as a fact</span></pre>
    </div>
  </div>
</div>

??? tip "New to this? Passing a handle instead of the data"
    A **handle** (or reference) is a short name that points at data kept somewhere else. Instead of giving a function the whole table, you give it the handle and a way to ask for one page. The caller's message stays the same size however big the table grows. **Pagination** means returning a bounded slice plus a note that more exists, so no single call returns everything.

    === "Python"

        ```python
        store = {"t2.1": [{"account": f"Account {i}", "sales": i * 10} for i in range(1240)]}

        def read_rows(ref, offset=0, limit=50, find=None):
            rows = store[ref]
            if find:
                rows = [r for r in rows if find in r["account"]]
            page = rows[offset:offset + min(limit, 100)]
            more = len(rows) - offset - len(page)
            return page, more

        print(len("t2.1"), "characters to name 1,240 rows")
        page, more = read_rows("t2.1", limit=3)
        print(page[0], more)
        page, more = read_rows("t2.1", find="Account 1187")
        print(page, more)
        ```

        This prints `4 characters to name 1,240 rows`, then `{'account': 'Account 0', 'sales': 0} 1237`, then `[{'account': 'Account 1187', 'sales': 11870}] 0`. The search runs over the whole table before paging, so a row near the end comes back on the first call.

    === "JavaScript"

        ```javascript
        const store = { "t2.1": Array.from({ length: 1240 }, (_, i) => ({ account: `Account ${i}`, sales: i * 10 })) };

        function readRows(ref, { offset = 0, limit = 50, find = null } = {}) {
          let rows = store[ref];
          if (find) rows = rows.filter((r) => r.account.includes(find));
          const page = rows.slice(offset, offset + Math.min(limit, 100));
          const more = rows.length - offset - page.length;
          return [page, more];
        }

        console.log("t2.1".length, "characters to name 1,240 rows");
        let [page, more] = readRows("t2.1", { limit: 3 });
        console.log(page[0], more);
        [page, more] = readRows("t2.1", { find: "Account 1187" });
        console.log(page, more);
        ```

        This prints `4 characters to name 1,240 rows`, then `{ account: 'Account 0', sales: 0 } 1237`, then `[ { account: 'Account 1187', sales: 11870 } ] 0`.

Four moves make the pull design work.

## 1 · Big results go to files

**The mistake.** A large tool result went into the conversation whole, and the whole transcript was replayed on the next turn. A 120,000-character file read rode along on every model call for the rest of the chat.

**What broke.** The prompt grew with the data, not with the question. Old tool output buried the user's latest message. And because the transcript lived in the checkpoint, the checkpoint grew with it.

**The choice.** **Context offloading.** A tool result too big for the prompt is written to a file. The model gets a short head and tail, plus the path, and reads more only if it needs to:

- A result over about 80,000 characters goes to `/large_tool_results/<id>`.
- When a turn finishes, its whole working goes to `/turns/turn-<n>.md`. A follow-up turn sees one index line for each of the last three turns and can read the file.
- Both live in object storage under the chat's `thread_id`. They never ride inside the checkpoint, and a chat can read only its own prefix.

Each new question starts from a **cleared transcript**. The old messages are not replayed. What carries forward is the index of held data and the index of turn files ([section 5](#5-what-the-prompt-sees-of-earlier-turns)).

A turn file is plain markdown, written by code:

````markdown
# Turn 3 (US)

## Question
<the user's question>

## Answer
<the final answer text>

## Steps
<any model text written before a tool call>

### Call query_data
```json
{ "...arguments..." }
```

### Result of query_data
<tool result, or "Saved in full at /large_tool_results/<id>; read it there.">

### Call run_python
```python
<code, verbatim>
```
````

**What it costs.** The model must decide to pull. A follow-up that needs turn 3's working costs one `read_file` call it didn't need before. And a turn file is how the work was done, not a data source: a figure in it is a figure as of that turn. That is why the turn index tells the model to take figures from the stored rows or fetch them again, never from the turn file.

**Names for it.** **Context offloading** (Deep Agents does the same for single tool results over 20,000 tokens, which is roughly the same size as 80,000 characters). **Progressive disclosure**: show a one-line description of everything, load the detail on demand. **Context compaction**: the cleared transcript is the extreme form, keeping no messages at all and rebuilding what matters from state.

**Principle · Guard the Context Window.** The prompt carries a pointer; the file carries the bytes.

## 2 · Tables by reference, rows by tool

**The mistake.** The model needed to know what a table held, so we gave it a digest of the rows. When it needed a value, it retyped it from the digest.

**What broke.** A digest is lossy by design. The model answered from the top 20 rows of a 1,240-row table as if it had seen all of them. When it copied rows into its answer, it invented cells and filled gaps with "—".

**The choice.** Every table the agent holds gets a stable reference, like `t3.2` (turn 3, second table), the turn-scoped id from [Case study 2](case-study-2-files-across-turns.md). The model doesn't need rows or a digest. It needs two things:

1. A short list of what it holds, with refs and titles: *what do I hold?*
2. A tool to fetch rows from any of it: *show me rows 0 to 50 of the sales table turn 3 fetched.* The tool takes the source and turn, which is how the carried-data line names a result.

That tool is `read_result_rows`. Its properties are the ones worth copying:

| Property | Why |
| --- | --- |
| **Code renders the table** as markdown. | The model pastes it and never retypes it, so cells can't drift. |
| **Bounded pages**: 50 rows by default, 100 at most. | No call returns "everything". |
| **A `find` filter** that searches the whole table first, then pages the matches. | A match at row 2,000 comes back on the first call. Paging 50 rows at a time would take 41 calls. |
| **Exact substring matching**, case-sensitive, with no fuzzy matching. | A fuzzy hit on the wrong account is worse than no hit. A substring can still match more than one account ("Account K" also finds "Account Kings"), so every match comes back in the page and the model sees them all. |
| **Entitlement lives in the tool.** | It refuses reads outside the user's grant and never names a source the user can't see. |

```python
def read_result_rows(source: str, turn: int, *, offset: int = 0,
                     limit: int = 50, find: str | None = None,
                     columns: list[str] | None = None) -> str:
    table = held_table(source, turn)
    if not user_may_read(table):                 # entitlement in the tool, not the prompt
        return "No stored result for that source and turn."
    rows = table.rows
    if find:
        rows = [r for r in rows if find in " ".join(map(str, r.values()))]   # exact substring
    page = rows[offset: offset + min(limit, 100)]
    more = len(rows) - offset - len(page)
    return render_markdown(page, columns) + (f"\n{more} more rows: offset={offset + len(page)}" if more > 0 else "")
```

A ref is also how the user's words reach the right object. "Make the second chart a bar" resolves to one ref, and the rebuild targets that ref only.

**What it costs.** One tool call per value the model quotes from an older turn. And exact matching misses near-spellings: "St. Louis Supply" won't find "Saint Louis Supply". We accepted that. A miss tells the model to search differently; a fuzzy hit on the wrong row is a wrong number that looks right.

**Names for it.** **Pass-by-reference** for context. **Pagination with server-side filtering.** **Authorization at the tool boundary.**

**Principle · Boundary Discipline.** Entitlement is enforced in the one function every read goes through. A sentence in the prompt asking the model to respect access would hold only when the model follows it.

## 3 · Fewer middlewares, each with one job

**The mistake.** Every failure got a middleware. One guarded against reading a source before a file. One budgeted picture views. One rewrote "see the chart below" out of answers. Each was a reasonable fix for one trace.

**What broke.** Each patch was a hidden rule, invisible in the prompt and in the tool descriptions. When a turn did something odd, the cause could be any of a dozen wrappers. Some of them fought each other: a budget would stop a read that a guard required. ([Capstone 2](capstone-2-what-the-model-sees.md) tells the story of one guard that replays showed was never needed.)

**The choice.** We deleted most of them. Four stayed, because each does something a prompt can't:

| Kept | Why prose couldn't do this |
| --- | --- |
| `AllowedToolsMiddleware` | The framework injects its own tools. An allow-list makes the rest unreachable by structure, not by a sentence in the prompt. |
| `TurnStartMiddleware` | Decides what survives from the last turn: clear the transcript, but keep a turn that asked a clarifying question. That is state, not wording. |
| `CallCapMiddleware` | Caps model calls, and gives the **last call no tools**, so the run ends in an answer instead of "limit exceeded". |
| `ToolFailureMiddleware` | Returns a tool's exception to the model as an error result, so the turn can still answer. |

These four are the guards. The plumbing that offloads big results (section 1) and injects the two blocks in section 5 is middleware too. It doesn't patch a failure, so the same test doesn't apply to it.

The test for any guard you want to add:

> **Could a tool, or a line in the prompt, do this instead?** If yes, don't add it. If the rule must hold even when the model is wrong, it belongs in code, and a middleware is one place code can live.

```python
class CallCapMiddleware(AgentMiddleware):
    def before_model(self, state, runtime):
        return {"model_calls": state.get("model_calls", 0) + 1}   # count must reset each turn

    def wrap_model_call(self, request, handler):
        if request.state.get("model_calls", 0) >= self.cap:
            request = request.override(tools=[])   # last call: answer from what you have
        return handler(request)
```

LangChain's `ModelCallLimitMiddleware` already caps calls. The part worth copying is the last call with no tools: the model can only write an answer, so the user gets one.

**What it costs.** Fewer guarantees in code. Behaviour that a middleware used to force, such as "read the file before asking a source", now depends on the prompt and the tool descriptions, and you need replays and evals to know it holds. One run-wide call cap is also blunter than per-tool budgets: a model that loops on one cheap tool burns the whole cap.

**Names for it.** **Guardrails**, kept to the ones that are **invariants**. The cap with a tool-free last step is a **graceful degradation** of the agent loop.

**Principle · Laziness Protocol.** Every middleware is code someone has to read to understand a turn. Delete the ones a tool or a sentence can replace.

## 4 · Numbers come from tools

**The mistake.** The model did arithmetic in its head and drew tables in markdown.

**What broke.** Totals were off by small amounts. Shares didn't add to 100. Table cells drifted from the rows they came from. None of it was obvious in review, because the prose around it read well.

**The choice.** Split the work by what each side is good at:

- **Numbers come from tools.** One compute tool, `run_python`, does totals, shares and rankings. The model never does arithmetic itself.
- **Tables come from code.** The model quotes what `read_result_rows` returns. It doesn't draw tables.
- **The model writes the story**: what matters, why, and what to do next.
- **Then code checks the prose.** A grounding check takes the answer and asks, for each figure, whether it traces to evidence the agent retrieved or computed. It labels each figure:

| Label | Meaning |
| --- | --- |
| `seen` | The figure appeared in a tool result during this turn. |
| `held` | The figure is in a stored result the agent holds, but no tool returned it this turn. |
| `none` | The figure traces to nothing the agent retrieved or computed. |

Today the check only **observes and scores**. It doesn't block or rewrite an answer. That is the right first step: measure how often `none` happens and on which questions, before you decide what to gate.

**What it costs.** Extra tool calls for every number, and slower turns when an answer needs several computations. A grounding check that only matches literal figures misses a number restated differently ("about four million" for 3.9M) and can't judge whether a true number supports the sentence around it.

**Names for it.** **Tool-augmented computation**, the program-aided pattern. **Grounding** or **attribution checking**. **Observe before you gate**: shadow-mode evaluation.

**Principle · Prove It Works.** A sentence can sound right and be wrong. Check each number against evidence in code, and measure before you enforce.

## 5 · What the prompt sees of earlier turns

A new question starts from a cleared transcript. Just before each model call, middleware puts up to two short blocks in front of the **latest human message**. They exist only inside that one request. They are rebuilt from state on every call, never written to the thread, and never checkpointed. ([Step 2](step-2-context-injection.md) covers where to inject; [Step 8d](step-8d-carryover-and-data-manifest.md) builds the first block.)

The final message the model reads looks like this. It is a different chat from the opening one, picked because it shows a stale entry and an uploaded file:

```text
[Carried data — data already fetched in earlier turns of this conversation,
held in state. Decision rule: a plain re-display, a chart-type/axis/label
change, or a column already in an entry's cols goes through the
rebuild_artifacts rules; a filter, sort, top-N or regroup calls query_data
for the FULL ask this turn. STALE entries are never reused. Never answer
with a gap or offer to fetch later. Stored rows of a data-source entry are
readable via read_result_rows (source + turn) when you need to QUOTE a
stored value.]
- turn 3 | SALES_DB | rows=1240 | period 2026-01..2026-11 | cols: ACCOUNT, NET_SALES, TARGET | tables: t3.1 "Sales by account" (shown as bar)
- turn 2 | file plan.xlsx | rows=88 | cols: MONTH, TARGET | tables: t2.1 "Monthly target" (shown as line) | age 1d — STALE (>24h): re-fetch before reuse
[/Carried data]

[Earlier turns — the working of earlier turns in this chat, one read-only
file each, with the country it ran under: the question, every tool call with
its arguments (run_python code verbatim), each tool result, and the answer.
When this question builds on one of those turns, read its file with
read_file before you answer. Otherwise leave them unopened. A turn file shows
how that turn's work was done; it is not a data source. Take any figure by
the carried-data rules: quote it with read_result_rows or fetch it again
with query_data.]
- turn 3 (US) | /turns/turn-3.md | asked: "top accounts against target"
- turn 2 (US) | /turns/turn-2.md | asked: "what's in the attached plan"
[/Earlier turns]

<the user's new question>
```

How to read it:

| Part | What it is | Why it is shaped this way |
| --- | --- | --- |
| `[Carried data …]` header | A short decision rule, then one line per held result, newest turn first | The model decides **reuse or re-fetch** from one line. It never needs the rows to decide. |
| Entry fields | `turn`, `source`, `rows`, `period`, `cols`, `tables` (ref, title, drawn as), `age`, `asked` | Enough to match "the second chart" to a ref, and to know whether a column is already held. |
| `tables: t3.1 "title" (shown as bar)` | Ref, title, and the type currently drawn | A rebuild can target one table, and the model sees what the user is looking at. |
| `STALE (>24h)` | Older entries still render, marked, with the re-fetch instruction | The model sees the old result and the rule for it. An entry that silently vanished would leave it guessing why. |
| Clarification entries | Rendered with no columns or rows (`was a clarification, no reusable data`), or `AWAITING YOUR REPLY` while pending | A provisional table must never look reusable. |
| `[Earlier turns …]` | A separate block, one line per earlier turn, newest first, last 3 kept | A turn file is *how* work was done, not data. It sits outside the carried-data block on purpose. |
| `/turns/turn-<n>.md` | The whole turn, offloaded to object storage | The model opens it with `read_file` only when the new question builds on that turn. |

Design rules to copy from this format:

1. **One line per held thing.** The prompt's cost stays flat as the data grows. A window (the last 3 turns that fetched data) keeps the line count bounded too.
2. **Put the decision rule next to the inventory.** The lines say what exists; the header says what to do about it.
3. **Mark staleness and non-reusability in the line itself.** Don't make the model infer it from a timestamp.
4. **Inject transiently.** Rebuild the block from state on every call and never store it in the thread. A stored copy goes stale and piles up, one more copy per turn.
5. **Sanitise anything user- or model-written** that sits inside a sentinel. A title containing `[/Carried data]` would close the block early, so code replaces it.
6. **Skip this turn's own fetches.** Only genuinely earlier turns are "carried". Listing this turn's fetch as earlier data makes the model reuse a table it is still building.
7. **Keep the two blocks separate.** Held data and turn files answer different questions, and downstream code reads them separately.

!!! note "What actually changed"
    The inventory block existed before this redesign, in the reactive loop. What changed is what rides in it: one line per result instead of a digest of rows, plus a second block that points at whole turns on disk.

## The format of a good tool

Every tool in this design has the same shape. Copy it.

1. **A name that says one thing.** `read_result_rows`, not `data_helper`.
2. **A description that says when to use it and when not to.** The tool description is part of your prompt. Write it with the same care, and put the "don't use this for…" line in it.
3. **Small, typed inputs.** Source, turn, offset, limit, columns. No free-form blobs.
4. **A bounded output.** Never return "everything". Return a page, plus how to get the next one.
5. **Code-rendered output.** Markdown, JSON or a file path. Never something the model must reformat.
6. **Failures are results.** Return the error text to the model, short and specific, and let it decide what to do.
7. **No hidden per-turn budget.** Use one run-wide call cap as the safety net, not a quota per tool.

## Before you build: seven questions

Answer these in writing before you write code. Each answer becomes a section of your design doc.

1. **What are the big things?** Tables, files, long tool outputs. For each one: how big can it get?
2. **What does the model truly need in the prompt?** Usually a pointer plus a title. Write the shortest line that lets it decide whether to pull.
3. **How does it pull more?** Name the tool and its paging. If there is no way to pull, you haven't offloaded anything. You have deleted it.
4. **Where do the bytes live, and who can read them?** Scope by chat or by user. Decide when they expire.
5. **What must never come from the model?** Figures, table cells, entitlements, source names. Give each one to code.
6. **What must hold even if the model is wrong?** Those rules need code. A middleware is one place to put it.
7. **How will you know it works?** Pick a trace, or an eval case, that fails today.

## Working the questions on the opening example

Here is how you would answer the seven questions for the agent at the top of this page, in the order you would meet them.

1. **The big things.** List every tool and what it can return. A data query can return thousands of rows (turn 2 returned 1,240). `run_python` returns a small table but also code worth keeping. A file read can be 120,000 characters. Write the worst case next to each.
2. **The prompt line.** For each big thing, ask what the model needs to decide *whether* to pull it. For a held table that is who fetched it (turn, source), how big it is (`rows`), what columns it has, and the ref and title the user sees on screen. That is the carried-data line in section 5. Nothing in it grows with the row count.
3. **The pull.** Each prompt line needs a tool that can fetch what it points at. Table lines get `read_result_rows` with paging and `find`. Turn lines get `read_file`. If you write a prompt line with no tool behind it, the model can only guess.
4. **Where the bytes live.** Rows stay in graph state, keyed by turn. Offloaded results and turn files go to object storage under the chat's `thread_id`, so one chat can't read another's, and they stay out of the checkpoint.
5. **What never comes from the model.** Go through an answer like the Account K one and mark each kind of token: account names and figures come from rows, the cut-off comes from `run_python`, entitlement comes from the user's grant. Each mark is a tool's job.
6. **What must hold when the model is wrong.** The model might call a framework tool it shouldn't, keep calling tools without end, or hit a tool that throws. And each turn must start from the right state whatever the model does. Those four needs are the four guards in section 3. Everything else on your list is a prompt line or a tool description.
7. **How you'll know.** Take the Account K question as an eval case. Under the old design the digest lacked the row and the answer was a guess. Under the new one the grounding check should label every figure `seen`.

## Anti-patterns to catch in review

| You see | Why it's wrong | Instead |
| --- | --- | --- |
| A summary of the data pasted into the prompt "so the model knows what is there" | A lossy digest the model treats as complete | One line per held result, and a tool to read rows |
| A middleware that rewrites the model's output | A hidden rule nobody sees in the prompt or tools | Fix the tool or the prompt |
| A regex or keyword list deciding something a model could judge | Brittle, and wrong at the edges | Let a model judge; let code supply the facts |
| A cap that silently truncates | The model can't know data is missing | A bounded page that says "more exists" |
| A per-tool quota | Stops the right next call | One run-wide call cap |
| Two ways to do the same thing (two compute tools, two read paths) | The model calls both, and they disagree | Pick one and delete the other |

## The four moves side by side

| Decision | The mistake | What to do instead | Cost you accept | Technique · principle |
| --- | --- | --- | --- | --- |
| Big results | Kept whole in the conversation; transcript replayed | Offload to files; clear the transcript; index each turn | A `read_file` call when a follow-up needs old working | Context offloading, progressive disclosure · Guard the Context Window |
| Tables | A digest of rows in the prompt; rows retyped | Refs in the prompt; `read_result_rows` with `find` | A tool call per quoted value; exact match misses near-spellings | Pass-by-reference, server-side filtering · Boundary Discipline |
| Middleware | One per failure | Keep only what must hold when the model is wrong | More behaviour lives in the prompt and needs evals | Guardrails as invariants · Laziness Protocol |
| Facts | Model arithmetic and model-drawn tables | Tools compute; code renders; a grounding check scores | More tool calls; the check sees only literal figures | Tool-augmented computation, grounding · Prove It Works |

## Review checklist

- Does the prompt carry one line per held thing, with no digest of rows?
- Can the model pull every held table by ref, with paging and a `find` filter?
- Does a result over the size limit go to a file, with a head, a tail and a path?
- Does each new turn start from a cleared transcript, with earlier turns reachable as files?
- Is every middleware there because the rule must hold when the model is wrong?
- Does every number in an answer come from a tool, and does a check measure that?
- Do tools return bounded, code-rendered output, and failures as results?

---

!!! check "You should now understand"
    - Why pushing context at the model (digests, replayed transcripts, middleware patches) fails as data grows
    - How context offloading and a cleared transcript keep the prompt flat, and what the model must do to pull
    - Why tables are referenced, not summarised, and what makes a row-reading tool safe
    - The one test for whether a rule belongs in a middleware
    - How a grounding check labels figures `seen`, `held` or `none`, and why it observes before it gates

??? question "Try this"
    **A teammate adds a middleware that appends "Top 5 rows of every held table" to each prompt, "so the model stops calling `read_result_rows` so much." What do you say in review?**

    ??? success "Answer"
        It reintroduces the digest this design removed. The prompt grows with the number of held tables. The model will treat the top 5 rows as the table and answer questions about row 1,187 from them. It also fails the middleware test: if the goal is fewer calls, that is a tool or prompt problem. Better options are a `find` filter in the tool description ("search before you page") or a `columns` argument so one call returns exactly what's needed. First check the trace: if the model calls `read_result_rows` many times to scan for one account, the tool description isn't teaching `find`.

## Exercises

1. **Paper design (one page).** Take "an agent that answers questions over a 500,000-row table". Draw the diagram from the top of this page for it. Write the one line the prompt carries for that table, name the tool that pulls rows and how it pages, and say where the bytes live.
2. **Delete one.** Open your own agent's build function and list the middleware it wires in. For each one, write one sentence on why a tool or a line in the prompt can't do its job. Any middleware whose sentence you can't write is a candidate to delete.
3. **Build a toy.** Write a 40-line agent with two tools: `list_tables` (returns refs and titles only) and `read_rows(ref, offset, limit, find)`. Load a 5,000-row CSV and ask a question whose answer is at row 4,000. Check that it finds the row with `find` instead of paging.
4. **Break it on purpose.** Make a tool return 200,000 characters. Add offloading so the model gets a head, a tail and a file path. Then ask a question whose answer is in the middle, and check that the model reads the file to find it.
5. **Score the prose.** Write a function that takes an answer and a list of evidence strings, and returns which numbers in the answer appear in the evidence (`seen`) and which don't (`none`). Run it on ten real answers. Which misses are real, and which are formatting ("3.9M" against "3,912,440")?

*Next: [Case study 1 · Letting an agent read an uploaded file](case-study-1-file-uploads.md) builds the file pipeline these tools read from, from a blank whiteboard.*
