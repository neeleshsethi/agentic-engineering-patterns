---
summary: "Give the agent memory that survives one request, and learn why every saved key needs two decisions: how a write merges, and how long the value should live."
---

# Step 1 · State and checkpoints

> **Read first if new to you:** [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph.

> **Design question:** [What are the nouns and states?](ch2-designing-a-deep-agent.md#nouns-and-states) · **Principles:** Foundational Thinking, Model the Domain, Encode Lessons in Structure

A user asks, "What were sales in France?" The previous question in the same conversation was about Germany. If the code that starts the new turn writes only the new message into the agent's saved state, a node that reads the question from a separate key still sees "Germany". The agent returns a confident, well-formatted report about Germany, the request returns `200 OK`, and no log line looks wrong.

Our code had exactly this gap. Starting a turn required three keys to be written together, and nothing enforced it. This page explains why an unwritten key keeps last turn's value, and the decision underneath it that most first designs skip. Every saved key needs a merge rule and a lifetime, and the two are separate choices.

> Key terms ([state](glossary.md#state), [channel](glossary.md#channel), [LastValue](glossary.md#lastvalue-the-footgun), [checkpoint](glossary.md#checkpoint)) are defined once in the [Glossary](glossary.md).

## How state is stored

LangGraph state is a dictionary, and each key has a rule attached, called a [channel](glossary.md#channel), that decides what happens when a node writes to it.

The default rule is [`LastValue`](glossary.md#lastvalue-the-footgun). The latest write replaces the previous value. If a new run does **not** write a key, `LastValue` keeps whatever the [checkpoint](glossary.md#checkpoint) already had. In an ordinary request handler, a variable you don't set is empty. In a checkpointed graph, a key you don't write holds last turn's value.

??? tip "New to this? Reducers, and why an unwritten key stays"

    A **reducer** is a small function that decides how a new write combines with the value already saved. "Replace it" is one reducer. "Add to the list" is another. A graph runs the reducer only for keys the current turn actually wrote. Every other key keeps what the last turn saved. (In LangGraph, `LastValue` is a channel rather than a reducer, and unlike `last_value` below it raises an error if two nodes write the key in the same step.)

    === "Python"

        ```python
        def last_value(old, new):     # the new write replaces the old value
            return new

        def append(old, new):         # the new write is added to the old list
            return (old or []) + new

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
        const lastValue = (old, next) => next;                  // the new write replaces the old value
        const append = (old, next) => [...(old ?? []), ...next]; // the new write is added to the old list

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

Here is the France and Germany case as a state trace:

```text
Checkpoint before the new turn
  raw_question = "sales in Germany"
  user_context = "from turn 1: user is preparing the Germany review"

New graph input (this turn)
  messages = ["sales in France"]

Checkpoint after the input is merged
  messages      = previous messages + ["sales in France"]
  raw_question  = "sales in Germany"                                   <- STALE, never rewritten
  user_context  = "from turn 1: user is preparing the Germany review"  <- STALE, never rewritten
```

The caller wrote `messages` and nothing else. The message reducer appended the new message correctly, but `raw_question` and `user_context` still hold last turn's values, because nobody overwrote them. A downstream node reads `raw_question`, sees "Germany", and does exactly what it was told.

```mermaid
flowchart LR
    subgraph t1 ["Turn 1, Germany"]
        a1["writes:<br/>messages = [Turn 1]<br/>raw_question = Germany<br/>user_context = turn 1 notes"]
    end
    subgraph c1 ["Checkpoint after Turn 1"]
        b1["messages = [Turn 1] ✓<br/>raw_question = Germany ✓<br/>user_context = turn 1 notes ✓"]
    end
    subgraph t2 ["Turn 2, France"]
        a2["writes:<br/>messages = [Turn 2]<br/>⚠ raw_question not written<br/>⚠ user_context not written"]
    end
    subgraph c2 ["Checkpoint after Turn 2"]
        b2["messages = [Turn 1, Turn 2] ✓<br/>raw_question = Germany, STALE<br/>user_context = turn 1 notes, STALE"]
    end
    t1 --> c1 --> t2 --> c2
    style b2 fill:#fff0f0,stroke:#cc3333
```

## Merge rule and lifetime are separate choices

The obvious reading of that trace is that `LastValue` is the problem. It is not. Every checkpointed key carries over when a turn does not write it, whatever its channel. `messages` carries over too, and that is what you want, because history should survive.

So each key needs two answers:

- **Merge rule.** When a node writes this key, does the write replace the old value or combine with it?
- **Lifetime.** Does this value describe the current turn, or the whole conversation?

The two are independent. `plan` and `raw_question` use the same channel type, `LastValue`, with opposite lifetimes. The approved plan is meant to outlive the turn that made it, so a follow-up turn must not replace it. The raw question describes only this turn, so every turn must replace it. `source_results` appends, and it lives for the whole thread on purpose, because later turns reuse earlier evidence.

A key whose lifetime is "this turn" has to be written on every turn, whatever its merge rule. And an appending key cannot be cleared by writing to it, because a write only adds. If a turn-scoped value has to start empty, give it a reducer that understands a reset value, or keep it in a separate key that is replaced each turn.

**Principle · Foundational Thinking.** Get the data shapes right before writing logic. Before any node reads a key, decide two things: how a write merges, and whether the value belongs to this turn or the whole conversation.

Two later wrong-country bugs look the same from outside but have different causes. In [Step 2](step-2-context-injection.md), nothing is stale: a current account default outranks the country the user just typed. In [Step 8](step-8-orchestrator-prompt.md#the-case-that-has-to-be-both), the model resolves the right country at plan time, and a default injected again after approval pulls execution back to the wrong one.

## State versus checkpoint

People use the two terms interchangeably, and they are different things.

- **State** is the logical data your graph reads and writes during a run.
- **[Checkpoint](glossary.md#checkpoint)** is the durable stored copy that lets LangGraph resume the run later, possibly in a different process after a deploy.

How a node's return value becomes something a later request can resume from:

1. A node returns `{"plan": plan_dict}`.
2. LangGraph applies the channel rule for each key.
3. The checkpointer stores a durable snapshot.
4. A later HTTP request arrives with the same `thread_id`.
5. LangGraph reloads state from the checkpoint and carries on.

A checkpoint also holds **pending writes**. These are the writes of nodes that finished inside a step that did not complete, plus special entries for interrupts, errors and resume values. They are not part of `get_state().values`.

Our approval path uses that area directly. When a human approves a plan, the API writes the resume decision into the checkpoint's pending writes with `saver.put_writes()` and a `RESUME` entry, queues the run and returns `202`. A worker later resumes the paused [`interrupt()`](glossary.md#interrupt) with no new input and receives the decision. This relies on LangGraph internals: `RESUME` and the task id it uses are not public API, and they have moved between versions. The public route is `graph.invoke(Command(resume=...), config)`. If you need the same split between the request that approves and the worker that runs, you can store the decision in your own table and have the worker pass it in with `Command(resume=...)`. [Step 3](step-3-planning-and-human-approval.md) covers the approval flow.

## Channel types: replace versus combine

You choose the merge rule per key. Two kinds cover most keys:

- **`LastValue`**: one current value. The active plan, the current raw question. A new write replaces the old.
- **Reducer channels**: values that combine across writes. Message history uses `add_messages`, which adds messages by id, so history grows unless a message with the same id is replaced or removed.

A simplified version of our state:

```python
class DeepState(TypedDict):
    plan: NotRequired[dict[str, Any]]        # LastValue: replace
    raw_question: NotRequired[str]           # LastValue: replace
    user_context: NotRequired[str]           # LastValue: replace
    messages: Annotated[list[AnyMessage], add_messages]  # reducer: add by id
    source_results: Annotated[list[SourceResult], operator.add]  # reducer: append
    step_status: Annotated[dict[str, str], operator.or_]  # reducer: merge dicts
```

| State key | Merge rule | Lifetime | Why |
|---|---|---|---|
| `messages` | add by id | conversation | A new user message must not erase history. |
| `source_results` | append | conversation | Parallel retrievals merge without loss, and later turns reuse earlier evidence. |
| `step_status` | dict merge | one plan | Parallel branches update different plan steps without overwriting each other. |
| `plan` | `LastValue` | until a new question starts a new plan | Only the planning code writes it. A follow-up turn that did not make a new plan must not write it again. |
| `raw_question`, `user_context` | `LastValue` | one turn | They describe the current question. If a turn omits them, the old question leaks forward. |

`step_status` has to merge, not replace. Parallel branches update different plan steps in the same step of the graph, and LangGraph accepts only one write per `LastValue` key in a step. A `LastValue` there would fail the run with `InvalidUpdateError`.

**Principle · Model the Domain.** Pick each key's merge rule from who writes it and when. Several branches writing at once need a merge. One owner writing one current value needs a replace.

## Writing required keys through one function { #turn-the-convention-into-an-api }

"Write these keys every turn" is a convention, and every new route that starts the graph is a chance to forget one. So don't let routes hand-build graph input. Put the required keys behind one factory, placed beside the channel declarations:

```python
def build_proposal_graph_input(question: str, user_context: str) -> dict:
    return {
        "messages": [{"role": "user", "content": question}],
        "raw_question": question,
        "user_context": user_context,
    }
```

What it replaced was a hand-built dict like this:

```python
# BUG: only writes the chat transcript.
# raw_question silently remains whatever the previous turn wrote.
graph_input = {
    "messages": [{"role": "user", "content": question}],
}
```

A reviewer now checks one function instead of every route that starts the graph, and a forgotten key is caught in one place.

Before the factory, the rule lived in three places: a hand-built dict in one file, the channel declarations in a second, and the readers in a third ([Capstone 1](capstone-1-nine-silent-failures.md#5-a-three-file-invariant-had-no-structural-owner-and-no-error-on-violation), Bug 5). A rule like this can live in several places, from strongest to weakest:

| Where the rule lives | What catches a mistake |
| --- | --- |
| A typed input that the type checker reads, such as a `TypedDict` with `Required` keys returned by the factory | The type checker, in CI, before the code runs |
| A factory function beside the channel declarations | Python, when a caller leaves out an argument |
| A documented convention | A reviewer who remembers to check |
| Nobody's job | A user who notices the wrong country |

The factory has a cost. Every new turn-scoped key has to be added to it, and a key that someone declares and forgets to add there is back to being a convention.

A different design takes the key out of saved state altogether. LangGraph has **runtime context**, values passed with `context=` on every invoke and readable by nodes, tools and middleware, and never checkpointed. A request-only value kept there cannot go stale, because it is never saved. The price is that whatever starts or resumes the run has to supply it every time, including a worker resuming a paused run. This series keeps `user_context` in state and makes the factory write it.

**Principle · Encode Lessons in Structure.** A lesson is a mistake you have already made once. The principle says to keep the rule that prevents it in code that runs, not in text someone has to remember.

- **The mistake:** a route started a turn without writing `raw_question`, so a node read the previous turn's question.
- **Where the rule lived:** a convention spread over three files, "remember to write `raw_question`".
- **Where it lives now:** the factory above. A caller that leaves the question out gets an error from Python before the graph runs.

## Explicit empty values versus missing values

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

This is the mirror image of the `LastValue` case. There, a key that was not written kept its old value. Here, a key that was written as empty was treated as not written. Both come from code that does not keep "empty" and "absent" apart. [Capstone 1](capstone-1-nine-silent-failures.md#9-embedding-stateful-context-in-message-records-made-an-explicit-reset-invisible) (Bug 9) has the full trace.

**Principle · Model the Domain.** Give state a structure that fits how it is read. Session state is read by key, so it belongs in a store with direct lookup, not inside message records that have to be scanned. The direct store also keeps `None` and `[]` as two different values.

## What goes wrong

The problem is rarely that state is missing. Far more often, state exists but has the wrong **shape, lifetime, or merge rule**. Watch for:

- Treating an omitted key as if it clears prior state (the France and Germany case).
- Collapsing an explicit empty value into "not set" with `x or None` (the reset bug).
- A key that several branches write in one step but that uses `LastValue`.
- An appending key that is meant to start empty each turn but has no way to be cleared.
- A long-lived key, such as `plan`, being written again by a later turn that did not create it.
- Multiple nodes writing the same key with incompatible assumptions.
- Mutable objects shared across parallel branches, mutated in place.
- Channel declaration, initialization, and use split across unrelated files, so no one place shows the full contract.

## Guardrails for review and tests

- Write down each key's merge rule and lifetime next to its declaration.
- Review channel merge behavior as part of code review, not just the node logic.
- Add tests that assert how state evolves across multiple node transitions, not a single call.
- Add the test that catches this whole class: a second turn that intentionally passes empty context, asserting that no turn-scoped key keeps its turn-1 value.

---

The next step, [Step 2 · Context injection](step-2-context-injection.md), is about getting the right context to the model at the right boundary, and how the wrong context produces an answer that looks fine and is wrong.

---

!!! check "You should now understand"
    - Why an unwritten key keeps last turn's value, whatever its channel
    - Why each key needs both a merge rule and a lifetime, and why they are separate choices
    - The difference between *state* (the data your graph reads and writes) and *checkpoints* (the durable snapshot that survives crashes and deploys)
    - Why our resume decision lives in checkpoint pending writes, and what the public alternative is
    - Why writing required keys through one factory function lets a reviewer check one place

??? question "Try this"
    **A node reads `raw_question` from state, uses it to query an external data source, and writes the result back to state. An engineer later changes the factory so `raw_question` is included in the graph input only when the user explicitly sends it, and omitted otherwise. What is the failure mode, and how do you catch it?**

    ??? success "Answer"
        `raw_question` has a lifetime of one turn, but its channel is `LastValue`. Omitting it does not clear it, so it keeps the previous turn's value. The node queries the source with a stale question and writes a stale result. The response is `200 OK`, the logs look clean, and the user gets an answer to a question they didn't ask. The two-turn test from the guardrails catches it: turn 2 omits the question, and the test asserts that no turn-scoped key keeps its turn-1 value. Statically, have the factory return a `TypedDict` that marks `raw_question` as `Required`, so the type checker flags the omission in CI. In review, ask whether any path into the graph leaves out a key that a downstream node reads and that belongs to the current turn.
