---
summary: "Let a follow-up reuse earlier results without pasting megabytes back into the prompt, and why we chose an index the model always sees over a lookup tool it has to remember to call."
---

# Step 8d · Carryover and the data manifest

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph.

> **Design question:** [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · **Principles:** Exhaust the Design Space, Guard the Context Window, Model the Domain, Fix Root Causes

Two turns ago, the agent pulled sales by region (412 rows) and the online channel's share of sales. Both answers are saved in the agent's state. Now the user asks a follow-up:

```text
write that up as two lines for the leadership note
```

The conclusions the agent needs are already in the held answers. Querying the source again is slow, costs money, and can come back with different numbers. So the agent should reuse what it holds.

The obvious way to offer reuse is a tool, `search_held_data(query)`. We put that tool on paper next to two other designs and chose against it. The reason is easy to miss. The model only calls a lookup tool when it already suspects there is something to look up, and it has no reason to suspect that about results it cannot see. When it does not call the tool, it plans a fresh query. The answer is still correct, the request still returns `200 OK`, and you pay for the same data twice.

This page builds the design we chose, a short index of every result the agent holds, rebuilt into every model call. The rows stay in state. The model sees what it holds, how big each result is and how old it is, and decides whether to reuse it.

Three terms, used throughout:

- **State** is the agent's working memory for one conversation thread. It is saved to a database after every step (a **checkpoint**), so it survives between turns.
- **Middleware** is a function that wraps each model call and can change the request before it goes out.
- A **provenance id** is the name every retrieval gets, built from the source, the plan, the step and a hash of the sub-question: `SOURCE_A:plan-chat-1-1:step-1:a3f9c2d1`. [Step 4](step-4-identifiers.md) covers it in full.

## Three designs for carrying results forward

`state["source_results"]` keeps every retrieval, word for word, for the life of the thread. It only grows, because the final report, its citations and later follow-ups all need the raw rows. One retrieval can be thousands of rows. A long thread holds megabytes.

The question is what the model sees of it. We compared three designs:

| Design | What the model sees | What it costs |
| --- | --- | --- |
| Paste the held rows back | Every held row, on every model call | The rows bury the user's latest message and use up the token budget, on every step of the agent loop. |
| A `search_held_data` tool | Nothing, until it calls the tool | An extra model round trip per lookup. When the model does not think to call it, it re-queries. |
| An index in every call | One line per held result | About 100 to 170 characters per result on every call, and the model decides from a summary line, not from the data. |

We chose the index because of what the model has in front of it while it plans. With the index, every held result is listed in the same call that writes the plan, so reuse is a choice the model makes with the options in view. With the tool, reuse depends on the model first suspecting that something is held, and nothing in its context gives it a reason to.

Neither design shows you a missed reuse for free. A plan that re-queries held data looks like any other plan on the card. You can catch some misses in code under either design. A new retrieval whose sub-question hash matches the hash part of a held provenance id is a repeat. That check only works when the sub-question is worded the same way twice. A follow-up that rewords it ("regional sales" for "sales by region") slips past it with the index or with the tool.

??? tip "New to this? Offloading and progressive disclosure"

    **Context offloading** means keeping a bulky payload out of the model's context window and leaving a short reference in its place. LangChain's Deep Agents does this for a single tool result over 20,000 tokens: it writes the result to a file and leaves the path and a preview in the conversation. The manifest offloads every held result, whatever its size, and lists them all in one block, so the model can compare what it holds before it plans. [Case study 2](case-study-2-files-across-turns.md#offloading-large-tool-results) uses the Deep Agents middleware with three changes.

    **Progressive disclosure** means showing a short description of everything and loading the detail only when needed. Deep Agents uses it for skills. The manifest uses it for data.

**Principle · Exhaust the Design Space.** For a decision with no precedent, put two or three real designs side by side before you commit. The tool looked like the clean answer. Next to the other two, it was the only design that asks the model to look for something it was never shown.

## One line per result

Here is one item as it sits in state, next to the line the model is shown for it:

```json
{
  "provenance_id": "SOURCE_A:plan-chat-1-1:step-1:a3f9c2d1",
  "source": "SOURCE_A",
  "sub_question": "sales by region, 2024",
  "success": true,
  "retrieved_at": "2026-09-10",
  "answer": "Sales were led by the North region (32%), then …",
  "data": [ { "region": "North", "value": 41280 }, "… 412 rows …" ]
}
```

```text
- SOURCE_A:plan-chat-1-1:step-1:a3f9c2d1 | ok=True | rows=412 | retrieved 2026-09-10 | sales by region, 2024
```

The code that writes the line:

```python
# manifest.py
def _line(result: dict[str, Any]) -> str:
    question = str(result.get("sub_question") or "")[:_QUESTION_PREVIEW]  # 80 chars
    question = question.replace(MANIFEST_END, ESCAPED_END)  # explained below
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

The planner writes each sub-question from the user's words, so the question text gets one more treatment. `MANIFEST_END` is the block's closing tag. Any copy of it inside the question is swapped for `ESCAPED_END`, a copy that differs in letter case, so only the code ever writes the real closing tag. [Step 2](step-2-context-injection.md#text-that-closes-its-own-block) explains the pattern and its limit. A model is not a parser, and a tag that differs only in case may still look like a boundary to it. The escape still guarantees that the block's real end is always where the code put it.

The line does not carry the held answer's text. The planner decides whether a held result covers a step from the question that was asked, not from what was answered.

## Capping the index

```python
# manifest.py (abridged)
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

The closing tag, `MANIFEST_END`, is added when the block is framed onto the user message. Assembled, the block looks like this:

```text
[held data] - results already retrieved this thread. Prefer reusing a held result
over re-querying; check `retrieved` for staleness. Reference results by provenance id.
- SOURCE_A:plan-chat-1-1:step-1:a3f9c2d1 | ok=True | rows=412 | retrieved 2026-09-10 | sales by region, 2024
- SOURCE_B:plan-chat-1-1:step-2:b7e0aa14 | ok=True | rows=88 | retrieved 2026-09-10 | online channel share, 2024
...plus 3 older result(s) held in state - ask the user before assuming their content.
[/held data]
```

The cap is a count of lines, not a token budget. A line runs from about 100 characters to about 170 with a full 80-character question, so 30 lines stay around a thousand to fifteen hundred tokens. Size is not what the cap protects. It protects attention. Most results worth reusing are recent, and a long list of old lines pushes the useful ones out of focus. Thirty is a setting, not a derived number. Tune it against the length of your own threads.

Results past the cap stay in state and collapse into one rollup line that tells the model to ask the user before relying on them. In a long thread, an early result is then visible only as a count, so the model asks instead of reusing it. The rollup is also the natural place for a `search_held_data` tool if threads ever grow past what one index can show. The tool would then cover the old results the model has been told exist, which is the case where it works.

Deep Agents handles a growing conversation with **summarization**. When the model has a profile that states its input limit, Deep Agents summarizes older messages each time the context passes 85% of that limit, and keeps the most recent messages, up to 10% of that limit, as they were. Summarization rewrites history once the window is nearly full. The manifest's cap applies on every call, from the first held result, and it rewrites nothing. The rollup line is the only place it compresses, and it compresses to a count.

**Principle · Guard the Context Window.** Cap scope before the window fills, not after. A fixed count on every call keeps the block under the same ceiling on turn 3 and turn 40.

## Building the block on every call

The manifest is built from state and attached to the latest real user message on every model call. It is never written back into state or into the message history.

??? tip "New to this? A derived view versus a saved copy"

    A **derived view** is a value you compute from the data whenever you need it, instead of storing it. If you save it instead, every save adds another copy, and old copies go stale. A **pure function** is one whose output depends only on its input and that changes nothing else, so calling it again is always safe.

    === "Python"

        ```python
        def manifest(results: list[str]) -> str:
            return "[held]\n" + "\n".join(results)

        results = ["sales by region"]
        saved_history, rebuilt_history = [], []

        for turn in range(3):
            results.append(f"result {turn}")
            saved_history.append(manifest(results))   # saved: one more copy per turn
            rebuilt_history = [manifest(results)]     # derived: built fresh each call

        print(sum("[held]" in m for m in saved_history))    # 3 copies, two of them stale
        print(sum("[held]" in m for m in rebuilt_history))  # 1 copy, always current
        ```

    === "JavaScript"

        ```javascript
        const manifest = (results) => "[held]\n" + results.join("\n");

        const results = ["sales by region"];
        const savedHistory = [];
        let rebuiltHistory = [];

        for (let turn = 0; turn < 3; turn++) {
          results.push(`result ${turn}`);
          savedHistory.push(manifest(results));    // saved: one more copy per turn
          rebuiltHistory = [manifest(results)];    // derived: built fresh each call
        }

        console.log(savedHistory.filter((m) => m.includes("[held]")).length);   // 3 copies, two of them stale
        console.log(rebuiltHistory.filter((m) => m.includes("[held]")).length); // 1 copy, always current
        ```

```python
# manifest.py (abridged)
def _inject(self, request: ModelRequest) -> ModelRequest:
    manifest = build_data_manifest(...state source_results...)
    # framed onto the latest genuine HumanMessage; returns request unchanged if empty
    ...
def wrap_model_call(self, request, handler):        return handler(self._inject(request))
async def awrap_model_call(self, request, handler): return await handler(self._inject(request))
```

If the block were saved as a message, every turn would add another copy, and by turn 30 the history would carry 30 manifests, each one stale once a result was added after it. Built fresh in middleware, there is only ever one, and it always matches state. Rebuilding costs little, because it is a pure function over a list that is already in memory.

Where the block goes matters too. LangChain's `@dynamic_prompt` middleware rebuilds the system prompt on each call, which is the obvious place for context like this. The manifest goes on the latest user message instead, because providers' prompt caches match on an identical prefix. Within one turn's agent loop, the system prompt and the history before the latest user message stay the same from call to call, so the cache hits up to that message. It misses from that message on whenever a new result changes the manifest. On the next turn, the previous user message goes back to plain text, so the cache misses from there. A manifest in the system prompt would change the first part of the prompt whenever a result was added, and the cache would miss on everything. [Case study 1](case-study-1-file-uploads.md#why-pictures-go-in-a-user-message-not-in-the-tool-result) saw the same effect with pictures. Re-inserting them at the end of the prompt on every call produced zero cached tokens.

## Reuse as a plan step

This agent shows its plan to a human before it runs anything expensive ([Step 3](step-3-planning-and-human-approval.md)). Reuse goes through the same gate. When a held result covers a step, the orchestrator writes the step with no `[source:]` tag and names the result by its provenance id:

```text
# orchestrator_prompts.py (the reuse rule)
Reuse before you re-query ... When a held result covers a step's information need
and the user is not asking for fresh numbers, do NOT create a retrieval step for it —
write the step WITHOUT a [source:] tag and name the held result's provenance id in the
step text (e.g. "Reuse the sales already retrieved
(SOURCE_A:plan-chat-1-1:step-1:a3f9c2d1) [group: 1 parallel]").
```

A retrieval step has a source tag and hits the source. A reuse step has none and points at evidence already in state. The plan card shows both, so a reviewer sees "this turn reuses step 1's data" before approving.

Frameworks usually put the human check on tool calls, as Deep Agents' `interrupt_on` setting does. Reuse happens when the model chooses not to call a retrieval tool, so a check on retrieval tool calls never sees it.

**Principle · Model the Domain.** Encode the domain in a structure instead of leaving it implicit. "Reuse" is a real kind of step, so it gets its own shape in the plan, and the plan can say it out loud.

## What the model may reuse

The rows are not in the window, and that only stays safe if the model does not act as if they were. Two rules cover it, and they bind whichever step uses a held result.

- **Reuse prose only.** The model may reuse a held answer's text when that text already says what the step needs. If the new question needs figures, rankings or breakdowns the held text does not literally contain, the model plans a fresh retrieval. It must never estimate or derive numbers from a held answer. `rows=412` tells it data exists to fetch again. It does not mean the model has seen that data.
- **Check the age.** Every line carries its `retrieved` date, and the instruction is to prefer a fresh retrieval when the held result looks stale. The rollup line for older results says to ask the user. A date only means something next to today's date, so if your prompt does not carry it, write an age on each line instead.

The write-up for the leadership note passes the first rule, because the held answers already state the conclusions. A different follow-up, "and how does that compare to 2023?", does not. It needs figures for both years, so the plan retrieves them, including 2024's, which the agent holds as rows but not as figures in the answer text.

This rule costs something. Some follow-ups re-query data the agent already holds, because the held answer does not state the exact figure the new question needs. We pay that to keep every number in the report traceable to rows that were actually retrieved, which is the series' **grounding** rule ([Step 8](step-8-orchestrator-prompt.md#grounding-the-purely-prompt-invariant)).

## A mislabelled turn in the reactive path

The reactive path, the one-pass mode for simple questions ([Step 8a](step-8a-reactive-mode-prompt.md)), carries results forward with its own names: a `[Carried data]` block, `carryover_reuse` rules, and an `answered_from_carried_data` flag. It shipped a bug the manifest does not have. A turn fetched data, and the same turn then framed that fetch inside its `[Carried data … earlier turns]` block.

The label said "earlier", but the data was from this turn. Every rule that leans on that label then worked from a false fact: the staleness check, the age the answer declares, and the `answered_from_carried_data` flag. None of them raised an error.

The fix went into the code that writes the reactive block. It filters out the current turn's own results before it labels anything as from earlier turns, so "earlier" always means earlier. The manifest avoids the problem by what its header claims. It says "already retrieved this thread", which is true of this turn's results too.

**Principle · Fix Root Causes.** Fix the first place the system did something wrong. The label was the first wrong fact. Fixing it there corrects every rule that reads it, with no guard added to any of them.

## Guardrails

- **Index, never copy.** Inject pointers, size and age. Once the block contains data rows, you are back to burying the conversation.
- **Keep the index in view.** A reuse path the model has to remember to look up is one it will skip without telling you.
- **Cap by count, newest first.** Roll the rest into one line, and tune the count to your threads.
- **Reuse prose, re-fetch numbers.** The row count says the data exists to fetch, not to guess from.
- **Give the model today's date.** A `retrieved` date is useless without it.
- **Escape the closing tag.** User text inside the block must never write the block's real end.
- **Label by turn, honestly.** Filter out this turn's own results before anything is called "earlier".
