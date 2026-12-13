---
summary: "Let a follow-up reuse earlier results without pasting megabytes back into the prompt. An index the model always sees beats a lookup tool it has to remember to call."
---

# Step 8d · Carryover and the data manifest

> **Design question:** [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · **Principles:** Exhaust the Design Space, Guard the Context Window, Model the Domain, Fix Root Causes

Two turns ago, the agent pulled New Zealand sales by region: 412 rows. Now the user asks a follow-up:

```text
and how does that compare to last quarter?
```

The rows the agent needs for half of that answer are already in its saved state. Querying the source again is slow, costs money, and can come back with different numbers. So the agent should reuse what it holds.

The obvious way to offer reuse is a tool, `search_held_data(query)`. We compared that tool against two other designs, and it lost for a reason that is easy to miss. **A model cannot look up something it does not know it has.** When the model forgets to call the tool, it re-queries the source. The answer is still correct, the request still returns `200 OK`, and nothing records that a reuse was missed. You pay for the same data twice and never find out.

This page builds the design that won: a short index of every result the agent holds, rebuilt into every model call. The rows stay in state. The model sees what it holds, how big each result is and how old it is, and decides whether to reuse it.

Three terms, used throughout:

- **State** is the agent's working memory for one conversation thread. It is saved to a database after every step (a **checkpoint**), so it survives between turns.
- **Middleware** is a function that wraps each model call and can change the request before it goes out.
- A **provenance id** is the name every retrieval gets, built from the source, the plan, the step and a hash of the sub-question: `REGIONAL:plan-chat-1-1:step-1:a3f9c2d1`. [Step 4](step-4-identifiers.md) covers it in full.

## Three designs for carrying results forward

`state["source_results"]` keeps every retrieval, word for word, for the life of the thread. It only grows, because the final report, its citations and later follow-ups all need the raw rows. One retrieval can be thousands of rows. A long thread holds megabytes.

The question is what the model sees of it. We compared three designs:

| Design | What the model sees | What it costs |
| --- | --- | --- |
| Paste the held rows back | Every held row, on every model call | The rows bury the user's latest message and use up the token budget, on every step of the agent loop. |
| A `search_held_data` tool | Nothing, until it calls the tool | An extra model round trip per lookup. When the model does not call it, it re-queries, and no log line says a reuse was missed. |
| An index in every call | One line per held result | About 100 bytes per result on every call, and the model decides from a summary line, not from the data. |

We chose the index. Its failure is visible: if the model re-queries a result that is listed in front of it, the plan shows a retrieval step where a reuse step should be, and a reviewer can see that. The tool's failure looks exactly like the tool never being needed.

Keeping the bulk payload out of the context window and putting a reference in its place is called **context offloading**. LangChain's Deep Agents does it for you: when a tool result goes over 20,000 tokens, it writes the result to the agent's filesystem and leaves the file path plus the first 10 lines in the conversation. The model reads the rest with file tools if it needs to. The manifest differs in two ways. Deep Agents offloads by size, one result at a time, after the result lands. The manifest offloads every result regardless of size, and lists them all in one block, so the model can compare what it holds before it plans. ([Case study 2](case-study-2-files-across-turns.md#offloading-large-tool-results) uses the Deep Agents version as is, for oversized file reads.)

Showing a short description of everything and loading the detail only when needed is called **progressive disclosure**. Deep Agents uses it for skills: the agent reads each skill's frontmatter at startup and loads the full file only when the skill is relevant. The manifest applies the same idea to data.

**Principle · Exhaust the Design Space.** For a decision with no precedent, put two or three real designs side by side before you commit. The tool looked like the clean answer. Next to the other two, it was the only one whose failure leaves no trace.

## One line per result

Here is one item as it sits in state, next to the line the model is shown for it:

```json
{
  "provenance_id": "REGIONAL:plan-chat-1-1:step-1:a3f9c2d1",
  "source": "market_data",
  "sub_question": "NZ sales by region, 2024",
  "success": true,
  "retrieved_at": "2026-09-10",
  "answer": "NZ sales were led by Auckland (32%), then …",
  "data": [ { "region": "Auckland", "value": 41280 }, "… 412 rows …" ]
}
```

```text
- REGIONAL:plan-chat-1-1:step-1:a3f9c2d1 | ok=True | rows=412 | retrieved 2026-09-10 | NZ sales by region, 2024
```

The code that writes the line:

```python
# manifest.py
def _line(result: dict[str, Any]) -> str:
    question = str(result.get("sub_question") or "")[:_QUESTION_PREVIEW]  # 80 chars
    question = question.replace(MANIFEST_END, "[/held data]")  # can't forge the boundary
    retrieved = str(result.get("retrieved_at") or "")[:10]
    return (
        f"- {result.get('provenance_id', '?')} | ok={bool(result.get('success'))} "
        f"| rows={len(result.get('data') or [])} "
        f"| retrieved {retrieved or '?'} | {question}"
    )
```

Each of the five fields answers a question the model has to settle before it reuses anything:

| Field | The question it answers |
| --- | --- |
| `provenance_id` | What do I call this result when a plan step reuses it? |
| `ok` | Did the retrieval succeed? A failed result is not reusable. |
| `rows` | How much data is behind this line? The count is on the line. The rows are not. |
| `retrieved` | How old is it? A follow-up that asks for current numbers must not reuse last week's pull. |
| question, cut to 80 characters | What was this retrieval about, so it can be matched to the new step? |

The question text came from the user, so it gets one more treatment. Any copy of the block's closing tag inside it is replaced, so a question cannot end the block early and smuggle text in after it. [Step 2](step-2-context-injection.md#two-ways-it-goes-wrong) escapes its own block the same way.

**Principle · Guard the Context Window.** Keep summaries in the working context and route bulk payloads somewhere else. The line carries the row count so the model knows the data exists. It never carries the rows.

## Capped at 30 lines, newest first

```python
# manifest.py
def build_data_manifest(source_results):
    results = [r for r in source_results if isinstance(r, dict)]
    if not results:
        return ""                               # nothing held -> inject nothing
    shown = results[-MANIFEST_MAX_LINES:][::-1]  # newest 30, newest-first
    lines = [_line(r) for r in shown]
    dropped = len(results) - len(shown)
    if dropped:
        lines.append(f"...plus {dropped} older result(s) held in state - "
                     "ask the user before assuming their content.")
    return (f"{MANIFEST_SENTINEL} - results already retrieved ... prefer reusing a held "
            "result over re-querying ... check `retrieved` for staleness. Reference results "
            "by provenance id\n" + "\n".join(lines))
```

Assembled, the block looks like this:

```text
[held data] - results already retrieved this thread. Prefer reusing a held result
over re-querying; check `retrieved` for staleness. Reference results by provenance id.
- REGIONAL:plan-chat-1-1:step-1:a3f9c2d1 | ok=True | rows=412 | retrieved 2026-09-10 | NZ sales by region, 2024
- ONLINE:plan-chat-1-1:step-2:b7e0aa14        | ok=True | rows=88  | retrieved 2026-09-10 | online channel share, NZ, 2024
...plus 3 older result(s) held in state - ask the user before assuming their content.
[/held data]
```

The cap is a count, not a token budget. Thirty lines at about 100 bytes is roughly 3 KB, which fits in any window. The limit is attention. Most results worth reusing are recent, and a long list of old lines would push the useful ones out of focus. Results past the cap stay in state. They collapse into one rollup line that tells the model to ask the user before relying on them.

That rollup line is the cost of the cap. In a long thread, an early result is invisible except as a count, so the model asks instead of reusing it. The rollup is also where a `search_held_data` tool would plug in if threads ever grow past what one index can show. Until then, the tool's silent failure is the worse trade.

Deep Agents handles a growing context with **summarization**: when the context passes 85% of the model's input limit, it summarizes older messages and keeps the most recent 10% as they were. That is a size trigger that fires late, once, when the window is nearly full. The manifest's cap applies on every call, from the first held result. It never rewrites anything. The rollup line is the only place it compresses, and it compresses to a count.

**Principle · Guard the Context Window.** Cap scope before the window fills, not after. A fixed count on every call keeps the block the same size on turn 3 and turn 40.

## Rebuilt on every call, never saved

The manifest is built from state and attached to the latest real user message on every model call. It is never written back into state or into the message history:

```python
# manifest.py (abridged)
def _inject(self, request: ModelRequest) -> ModelRequest:
    manifest = build_data_manifest(...state source_results...)
    # framed onto the latest genuine HumanMessage; returns request unchanged if empty
    ...
def wrap_model_call(self, request, handler):        return handler(self._inject(request))
async def awrap_model_call(self, request, handler): return await handler(self._inject(request))
```

If the block were saved as a message, every turn would add another copy, and the history would carry 30 stale manifests by turn 30. Built fresh in middleware, there is only ever one, and it always matches state. The cost is that the block is rebuilt on every call. It is a pure function over a list that is already in memory, so that cost is small.

Deep Agents has the same mechanism under another name. Its `@dynamic_prompt` middleware builds context-aware instructions on each call from the run's context or store, instead of storing them in the conversation.

**Principle · Boundary Discipline.** Do the assembly at the boundary, as a pure function, and keep the inside clean. State holds the typed results. The model boundary is the only place they turn into text.

## Reuse is a plan step the human can see

A deep agent shows its plan to a human before it runs anything expensive ([Step 3](step-3-planning-and-human-approval.md)). Reuse goes through the same gate. When a held result covers a step, the orchestrator writes the step with no `[source:]` tag and names the result by its provenance id:

```text
# orchestrator_prompts.py (the reuse rule)
Reuse before you re-query ... When a held result covers a step's information need
and the user is not asking for fresh numbers, do NOT create a retrieval step for it —
write the step WITHOUT a [source:] tag and name the held result's provenance id in the
step text (e.g. "Reuse the sales already retrieved
(REGIONAL:plan-chat-1-1:step-1:a3f9c2d1) [group: 1 parallel]").
```

A retrieval step has a source tag and hits the source. A reuse step has none and points at evidence already in state. The plan card shows both, so a reviewer sees "this turn reuses step 1's data" before approving.

Frameworks usually put the human check on tool calls. Deep Agents' `interrupt_on` setting, for example, pauses before the tools you name. Reuse is not a tool call. It happens when the model chooses not to call one, so a tool-level check would never see it. Making reuse its own kind of plan step is what puts it in front of the human.

**Principle · Model the Domain.** Encode the domain in a structure instead of leaving it implicit. "Reuse" is a real kind of step, so it gets its own shape in the plan, and the plan can say it out loud.

## Reuse the conclusion, re-fetch the numbers

The rows are not in the window, and that only stays safe if the model does not act as if they were. Two rules hold the line.

- **Reuse prose only.** The model may reuse a held answer's text when that text already says what the step needs. If the new question needs figures, rankings or breakdowns the held text does not literally contain, the model plans a fresh retrieval. It must never estimate or derive numbers from a held answer. `rows=412` tells it data exists to fetch again. It does not mean the model has seen that data.
- **Check the age.** Every line carries its `retrieved` date, and the instruction is to prefer a fresh retrieval when the held result looks stale. The rollup line for older results says to ask the user.

This rule costs something. Some follow-ups re-query data the agent already holds, because the held answer does not state the exact figure the new question needs. We pay that to keep every number in the report traceable to rows that were actually retrieved, which is the series' **grounding** rule ([Step 8](step-8-orchestrator-prompt.md#grounding-the-purely-prompt-invariant)).

**Principle · Guard the Context Window.** Moving bulk out of the window only works if the model treats what it cannot see as unseen. Reuse the conclusion a prior turn reached. Re-fetch the evidence whenever the answer depends on numbers you are not holding.

## The bug: this turn's data, labelled as earlier

The reactive path, the one-pass mode for simple questions ([Step 8a](step-8a-reactive-mode-prompt.md)), has the same idea under different names: a `[Carried data]` block, `carryover_reuse` rules, and an `answered_from_carried_data` flag. It also shipped this bug. A turn fetched data, and the same turn then framed that fetch inside its `[Carried data … earlier turns]` block.

The label said "earlier". The data was from this turn. Every rule that leans on that label, such as the staleness check, the age the answer declares and the `answered_from_carried_data` flag, then works from a false fact. Nothing errors.

The fix is in the code that writes the label. The manifest filters out the current turn's own results before it labels anything as previously retrieved, so "held from earlier" always means earlier.

**Principle · Fix Root Causes.** Fix the first place the system did something wrong. The label was the first wrong fact. Fixing it there corrects every rule that reads it, with no guard added to any of them.

## Guardrails

- **Index, never copy.** Inject pointers, shape and age. Once the block contains data rows, you are back to burying the conversation.
- **Keep the index in view.** A reuse path the model has to remember to look up is a reuse path it will skip without telling you.
- **Cap by count, newest first.** Roll the rest into one line so old entries do not bury fresh ones.
- **Reuse prose, re-fetch numbers.** Put the row count on the line so the model knows the data exists to fetch, not to guess.
- **Carry the age.** Every line gets its `retrieved` date. Old rollups tell the model to ask before assuming.
- **Escape the closing tag.** User text inside the block must never be able to end it.
- **Label by turn, honestly.** Filter out this turn's own results before anything is called "earlier".
