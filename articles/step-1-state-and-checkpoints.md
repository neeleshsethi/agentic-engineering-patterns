---
summary: "Give the agent memory that survives one request, and learn why a key you did not write still has last turn's value."
---

# Step 1 · State and checkpoints

> **Design question:** [What are the nouns and states?](ch2-designing-a-deep-agent.md#nouns-and-states) · **Principles:** Foundational Thinking, Model the Domain, Encode Lessons in Structure

A user asks, "What were sales in France?" The agent answers with a confident, well-formatted report about **Germany**. The request returned `200 OK`. No error, no retry, no log line out of place. The previous question in that conversation had been about Germany, and somehow it leaked into this turn.

The node logic is fine. The bug is in how [state](glossary.md#state) carries over between turns. To see why, you have to know the one rule that governs every value your graph stores.

> Key terms ([state](glossary.md#state), [channel](glossary.md#channel), [LastValue](glossary.md#lastvalue-the-footgun), [checkpoint](glossary.md#checkpoint)) are defined once in the [Glossary](glossary.md).

## The mental model: state is a dictionary with a rule per key

LangGraph state is a dictionary. What makes it different from a plain dict is that **each key has a rule attached**, called a [channel](glossary.md#channel), that decides what happens when a node writes to it.

The default rule is [`LastValue`](glossary.md#lastvalue-the-footgun): the latest write replaces the previous value. That sounds harmless until you notice its other half:

> If a new run does **not** write a key, `LastValue` keeps whatever the [checkpoint](glossary.md#checkpoint) already had.

**"I did not write this key" does not mean "clear this key." It means "keep the old value."** In an ordinary request handler, a variable you don't set is empty. In a checkpointed graph, a key you don't write is *stale*.

??? tip "New to this? Reducers, and why an unwritten key stays"

    A **reducer** is a small function that decides how a new write combines with the value already saved. "Replace it" is one reducer. "Add to the list" is another. A graph runs the reducer only for keys the current turn actually wrote. Every other key keeps what the last turn saved.

    === "Python"

        ```python
        def last_value(old, new):     # the new write replaces the old value
            return new

        def append(old, new):         # the new write is added to the old list
            return old + new

        REDUCERS = {"raw_question": last_value, "messages": append}

        def merge(saved, update):
            state = dict(saved)                   # start from what was saved
            for key, value in update.items():     # only keys this turn wrote
                state[key] = REDUCERS[key](saved.get(key), value)
            return state

        saved = {"raw_question": "sales in Germany", "messages": ["sales in Germany"]}
        turn = {"messages": ["sales in France"]}  # this turn never wrote raw_question
        print(merge(saved, turn))
        # raw_question is still "sales in Germany"
        ```

    === "JavaScript"

        ```javascript
        const lastValue = (old, next) => next;          // the new write replaces the old value
        const append = (old, next) => [...old, ...next]; // the new write is added to the old list

        const REDUCERS = { raw_question: lastValue, messages: append };

        function merge(saved, update) {
          const state = { ...saved };                    // start from what was saved
          for (const [key, value] of Object.entries(update)) { // only keys this turn wrote
            state[key] = REDUCERS[key](saved[key], value);
          }
          return state;
        }

        const saved = { raw_question: "sales in Germany", messages: ["sales in Germany"] };
        const turn = { messages: ["sales in France"] };  // this turn never wrote raw_question
        console.log(merge(saved, turn));
        // raw_question is still "sales in Germany"
        ```

Here is the France/Germany bug as a state trace:

```text
Checkpoint before the new turn
  raw_question = "sales in Germany"
  user_context = "default country: Australia"

New graph input (this turn)
  messages = ["sales in France"]

Checkpoint after the input is merged
  messages      = previous messages + ["sales in France"]
  raw_question  = "sales in Germany"            <- STALE, never rewritten
  user_context  = "default country: Australia"  <- STALE, never rewritten
```

The caller wrote `messages` and nothing else. `add_messages` appended the new message correctly, but `raw_question` and `user_context` still hold last turn's values, because nobody overwrote them. A downstream node reads `raw_question`, sees "Germany," and does exactly what it was told.

```mermaid
flowchart LR
    subgraph t1 ["Turn 1 — 'Germany'"]
        a1["writes:<br/>messages = [Turn 1]<br/>raw_question = Germany<br/>user_context = Australia"]
    end
    subgraph c1 ["Checkpoint after Turn 1"]
        b1["messages = [Turn 1] ✓<br/>raw_question = Germany ✓<br/>user_context = Australia ✓"]
    end
    subgraph t2 ["Turn 2 — 'France'"]
        a2["writes:<br/>messages = [Turn 2]<br/>⚠ raw_question — not written<br/>⚠ user_context — not written"]
    end
    subgraph c2 ["Checkpoint after Turn 2"]
        b2["messages = [Turn 1, Turn 2] ✓<br/>raw_question = Germany ← STALE<br/>user_context = Australia ← STALE"]
    end
    t1 --> c1 --> t2 --> c2
    style b2 fill:#fff0f0,stroke:#cc3333
```

The fix fits in one sentence. If a key must describe *this* turn, the caller must write it *every* turn. Everything below is how to make that discipline hard to get wrong.

**Principle · Foundational Thinking.** Get the data shapes right before writing logic. Every key in the schema needs one question answered before any node reads it: when a turn does not write this key, should the old value stay?

Two later wrong-country bugs look the same from outside but have different causes. In [Step 2](step-2-context-injection.md), nothing is stale: a current account default outranks the country the user just typed. In [Step 8](step-8-orchestrator-prompt.md#the-case-that-has-to-be-both), the model resolves the right country at plan time, and a default injected again after approval pulls execution back to the wrong one.

## State versus checkpoint

Two words that sound the same and are not:

- **State** is the logical data your graph reads and writes during a run.
- **[Checkpoint](glossary.md#checkpoint)** is the durable stored copy that lets LangGraph resume the run later, possibly in a different process after a deploy.

```text
node returns {"plan": plan_dict}
  → LangGraph applies the channel rule for each key
    → checkpointer stores a durable snapshot
      → a later HTTP request resumes with the same thread_id
        → LangGraph reloads state from the checkpoint
```

A checkpoint holds more than the final visible state. During an [`interrupt()`](glossary.md#interrupt) it also records pending writes and the interrupt payload needed to resume. That is why the stale-value problem survives across pauses, not just across turns.

There is one exception to the channel model: a human resume decision is staged as checkpoint plumbing, not as normal state. In the production approval path, the API writes `(RESUME, {"type": "approve"})` into LangGraph's pending-writes area with `saver.put_writes()`. That value is neither `LastValue` nor a reducer; it is a one-shot resume value drained when the worker re-enters the paused `interrupt()`.

## Channel types: replace versus combine

You choose the rule per key. There are two you will use constantly:

- **`LastValue`**: one current value. The active plan, the current raw question. New write replaces old.
- **Reducer channels**: values that should *combine* across writes. Message history uses `add_messages` so new messages **append** instead of replacing the whole list.

```python
class DeepState(TypedDict):
    plan: NotRequired[dict[str, Any]]        # LastValue: replace
    entity_groups: NotRequired[list[dict[str, str]]]  # LastValue: full-list swap
    raw_question: NotRequired[str]           # LastValue: replace
    user_context: NotRequired[str]           # LastValue: replace
    messages: Annotated[list[AnyMessage], add_messages]  # reducer: append
    source_results: Annotated[list[SourceResult], operator.add]  # reducer: append
    step_status: Annotated[dict[str, str], operator.or_]  # reducer: merge
```

Rule of thumb: reach for `LastValue` **only** when stale carry-over is acceptable, or when every new turn is guaranteed to write an explicit replacement. If you cannot guarantee that, you have a France/Germany bug waiting to happen.

In the production deep agent, the main channels behaved like this:

| State key | Channel behavior | Why |
|---|---|---|
| `messages` | `add_messages` reducer | Conversation turns append; a new user message should not erase history. |
| `source_results` | `operator.add` reducer | Each retrieval writes one result. Parallel fan-out merges losslessly, and later turns can reuse carried evidence. |
| `step_status` | dict merge reducer | Parallel branches can update different plan steps without clobbering each other. |
| `files` | delta merge reducer | The playbook workspace evolves over the run. |
| `plan` | `LastValue`, but sticky by design | Only the gate should write it. Once locked, it must not be replaced by follow-up turns. |
| `cycle` | `LastValue` | This is the turn-boundary counter that feeds `plan_id`. It advances only for genuinely new questions. |
| `raw_question`, `user_context`, `deep_run_id` | `LastValue`, rewritten per proposal | These describe the current proposal. If they are omitted, the old proposal leaks forward. |
| `final_answer`, `source_cards`, `reported_cycle` | `LastValue` outputs | The visible report is the latest delivered report for the current evidence set. |

The approval decision is missing from this table on purpose. As described above, it lives in checkpoint pending writes, and the worker drains it when the paused `interrupt()` resumes.

The function that decides how a write combines with the old value is called a **reducer**. LangGraph's own `MessagesState` shows both kinds side by side: its `messages` key has an append reducer (`add_messages`), so history always grows, and any key you add without a reducer is `LastValue`.

**Principle · Model the Domain.** Pick a reducer instead of ad hoc mutation, and let the access pattern choose it. `step_status` is a merge because parallel branches update different plan steps in the same step of the graph. A `LastValue` there would fail the run with `InvalidUpdateError`, because LangGraph accepts only one write per `LastValue` key in a step.

## Turn the convention into an API

The discipline "write these keys every turn" is a convention, and conventions rot, because every new endpoint is a chance to forget one. So don't let endpoints hand-build graph input. Put the required keys behind one factory:

```python
def build_proposal_graph_input(question: str, user_context: str) -> dict:
    return {
        "messages": [{"role": "user", "content": question}],
        "raw_question": question,
        "user_context": user_context,
    }
```

The fix is the `raw_question` line:

```python
"raw_question": question,
```

That line must run for every new user turn. Without it, the new message is appended to `messages`, but the old `raw_question` stays in the checkpoint.

Here is the bug and the fix side by side:

```python
# BUG: only writes the chat transcript.
# raw_question silently remains whatever the previous turn wrote.
graph_input = {
    "messages": [{"role": "user", "content": question}],
}
```

```python
# FIX: write every turn-scoped LastValue field on every turn.
graph_input = {
    "messages": [{"role": "user", "content": question}],
    "raw_question": question,
    "user_context": user_context,
}
```

Now the convention is an API. A reviewer checks one function instead of searching every route that starts the graph, and a forgotten key becomes impossible rather than merely unlikely.

Before the factory, the rule lived in three places: a hand-built dict in one file, the channel declarations in a second, and the readers in a third ([Capstone 1](capstone-1-nine-silent-failures.md#5-a-three-file-invariant-had-no-structural-owner-and-no-error-on-violation), Bug 5). There are four places a rule like this can live, from strongest to weakest:

| Where the rule lives | What catches a mistake |
| --- | --- |
| A type signature | The type checker, before the code runs |
| A factory function beside the channel declarations | The factory, every time the graph starts |
| A documented convention | A reviewer who remembers to check |
| Tribal knowledge | Nobody, until a user reports the wrong country |

The factory sits second. Its cost is small but real: every new turn-scoped key has to be added to it, and a key that someone declares and forgets to add there is back to being a convention.

A different design takes the key out of saved state altogether. Deep Agents has **runtime context**: values passed with `context=` on every invoke, readable by tools, and never checkpointed. A request-only value kept there cannot go stale, because it is never saved. The price is that whatever starts or resumes the run has to supply it every time, including a worker resuming a paused run. This series keeps `user_context` in state and makes the factory write it.

**Principle · Encode Lessons in Structure.** When a rule keeps being written down as an instruction, turn it into code. "Remember to write `raw_question`" became a function that cannot be called without it.

## Empty is not absent

The same family of bug showed up outside the graph. After each turn, the agent saved the resolved entities (country, brand, time period) as a field on the assistant message record in the database. The next turn scanned history backwards for the most recent record with that field and injected it as context.

One turn reset the entities to an empty list, and the reset never landed. Three convenient lines each looked fine on their own:

```python
entity_groups = values.get("entity_groups") or None   # 1. an explicit reset [] became None

if md.entity_groups:                                   # 2. None was skipped, so the reset
    item["entity_groups"] = md.entity_groups           #    turn was saved with no field at all

for msg in reversed(memory):                           # 3. the scan looked for the newest
    groups = msg.get("entity_groups", [])              #    non-empty value, skipped the reset
    if groups:                                         #    turn, and found an older one
        return groups
```

`x or None` turned "the user cleared this" into "nobody set this", and every later step treated it that way. The fix moved session state out of message records into a store that is overwritten directly:

```python
state_value = values.get("session_state")
if state_value is not None:          # None: never set, leave the previous value alone
    store.put(session_id, state_value)   # []: an explicit reset, overwrite

state_value = store.get(session_id)  # one lookup, no scan
```

This is the mirror image of the `LastValue` bug. There, a key that was not written kept its old value. Here, a key that was written as empty was treated as not written. Both come from code that does not keep "empty" and "absent" apart. [Capstone 1](capstone-1-nine-silent-failures.md#9-embedding-stateful-context-in-message-records-made-an-explicit-reset-invisible) (Bug 9) has the full trace.

**Principle · Model the Domain.** Give state a structure that fits how it is read. Session state is read by key, so it belongs in a store with direct lookup, not inside message records that have to be scanned. The direct store also keeps `None` and `[]` as two different values.

## What goes wrong

The problem is rarely that state is *absent*. Far more often, state exists but has the wrong **shape, lifetime, or merge semantics**. Watch for:

- Treating an omitted key as if it clears prior state (the France/Germany bug).
- Collapsing an explicit empty value into "not set" with `x or None` (the reset bug).
- A channel that should merge but uses `LastValue`, so writes clobber each other.
- A sticky `LastValue` channel, such as `plan`, being re-persisted on a later turn even though it was minted for an older `deep_run_id`.
- Confusing checkpoint pending writes with ordinary state fields. The approval decision is staged beside state so a worker can resume with no input; it should not appear in `get_state().values`.
- Multiple nodes writing the same key with incompatible assumptions.
- Mutable objects shared across parallel branches, mutated in place.
- Channel declaration, initialization, and consumption split across unrelated files, so no one place shows the full contract.

## Guardrails for review and tests

- Use a clearly typed state model, and keep durable state separate from ephemeral execution metadata.
- Review channel **merge behavior** as part of code review, not just the node logic.
- Add tests that assert how state evolves across *multiple* node transitions, not a single call.
- Add the test that catches this whole class: a **second turn that intentionally passes empty context**, asserting no value from the first turn survives.

---

The next step, [Step 2 · Context injection](step-2-context-injection.md), is about a specific, high-stakes case of getting values into that state: attaching the *right* context to the model at the *right* boundary, and how the wrong context, like a stale `user_context` above, produces an answer that looks fine and is wrong.

---

!!! check "You should now understand"
    - Why `LastValue` channels keep stale data when a key is not written in a new turn ("omitted ≠ cleared")
    - The difference between *state* (the data your graph reads and writes) and *checkpoints* (the durable snapshot that survives crashes and deploys)
    - How to prevent stale carry-over: every turn-scoped key must be written explicitly on every turn
    - Why a resume decision is checkpoint pending-write plumbing, not a state channel
    - Why "write required keys through one factory function" turns a convention into an API that a reviewer can check in one place

??? question "Try this"
    **A node reads `raw_question` from state, uses it to query an external data source, and writes the result back to state. On turn 2, a new engineer updates the endpoint so `raw_question` is only included in the graph input when the user explicitly sends it. On turns where the user doesn't send it, the field is omitted. What is the failure mode, and how do you catch it in a code review?**

    ??? success "Answer"
        `raw_question` is a `LastValue` channel. Omitting it on turn 2 does not clear it; it keeps the turn-1 value. The node then queries an external source with a stale question and writes a stale result to state. The response is `200 OK`, the logs look clean, and the user gets an answer to a question they didn't ask. In review, ask: "Is there any path through this endpoint that omits a state key that a downstream node reads?" The answer here is yes. The fix is to make the input factory require `raw_question` on every call. A `TypeError` at startup beats a silent wrong answer in production.
