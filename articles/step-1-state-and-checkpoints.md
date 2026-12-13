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

    A **reducer** is a small function that decides how a new write combines with the value already saved. "Replace it" is one reducer. "Add to the list" is another. A graph runs the reducer only for keys the current turn actually wrote. Every other key keeps what the last turn saved. (In LangGraph, `LastValue` is a channel rather than a reducer, and unlike `last_value` below it raises an error if two nodes write the key in the same super-step.)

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

A key whose lifetime is "this turn" has to be written on every turn, whatever its merge rule. And an appending key cannot be cleared by writing to it, because a write only adds. If a turn-scoped value has to start empty, write it with LangGraph's `Overwrite`, which bypasses the reducer, or keep it in a separate key that is replaced each turn.

Two later wrong-country bugs look the same from outside but have different causes. In [Step 2](step-2-context-injection.md), nothing is stale: a current account default outranks the country the user just typed. In [Step 8](step-8-orchestrator-prompt.md#the-case-that-has-to-be-both), the model resolves the right country at plan time, and a default injected again after approval pulls execution back to the wrong one.

## Designing the schema, one key at a time { #designing-the-schema }

This is the order of thinking that produces the schema, so you can repeat it on a graph of your own. [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md#super-steps) covers the LangGraph terms it uses.

**1. Read what the framework promises.** Three facts decide how writes meet.

- A graph runs in **super-steps**. In the words of the [Graph API docs](https://docs.langchain.com/oss/python/langgraph/graph-api), "Nodes that run in parallel share one super-step. Nodes that run in sequence use separate super-steps." Graph structure and routing decide which nodes share one, not thread timing. A given path clashes every time or never. With conditional edges, `Send` or parallel tool calls, the path depends on state or on the model's output, so a run that took one path tells you nothing about another.
- "With no reducer, updates overwrite the previous value" (same page). A key with no reducer that gets two writes in one super-step, from two nodes, a fan-out or one node returning several `Command` updates, fails with `InvalidUpdateError`. LangGraph's [INVALID_CONCURRENT_GRAPH_UPDATE](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE) page explains it.
- With a checkpointer, a key that nothing writes keeps last turn's value. That is the France and Germany trace above.

**2. Trace who reads and writes what.** List the actors in one turn and mark what each writes. This agent is a model-and-tools loop ([Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md#the-agent-loop)). When the model asks for several tools in one message, each tool call runs as its own task in the same super-step, and tools write state by returning `Command(update=...)`.

| Actor | Writes | Reads |
|---|---|---|
| The turn's input | `raw_question`, `user_context`, the user message | |
| The model | its reply in `messages` | `messages`, with context built from the other keys |
| `submit_plan`, the one tool that may write the plan | `plan`, its tool message in `messages` | |
| Each retrieval call, several in one round | its results in `source_results`, its plan step in `step_status`, its tool message in `messages` | `plan` |
| The exit path that writes the report | | `plan`, `source_results` for the current cycle |

A key that two actors can write in the same super-step needs a reducer. Here that means results, statuses and messages, because one round can hold several retrieval calls. `plan` has one writer, and it stays safe only while the model never calls `submit_plan` twice in one message. If it did, the run would raise `InvalidUpdateError`, so that is a promise the model keeps and the schema cannot enforce.

**3. Ask the two questions from the previous section.** Should a write replace or add? Does the value describe this turn, one plan, or the whole conversation?

| Key | Same super-step? | Replace or add | Lifetime | If you choose wrong |
|---|---|---|---|---|
| `raw_question` | No | Replace | One turn | Not written on a turn, it answers last turn's question, with no error |
| `user_context` | No | Replace | One turn | The same |
| `messages` | Yes, parallel tool calls | Add, update by id | Conversation | No reducer: parallel tool messages raise `InvalidUpdateError`, and sequential ones lose history |
| `plan` | Only if the model calls `submit_plan` twice in one message | Replace | Until a new question | Written every turn, it would wipe the approved plan on follow-ups. Readers must also check which turn made it ([Step 3](step-3-planning-and-human-approval.md)) |
| `source_results` | Yes, parallel retrievals | Append | Conversation | No reducer: parallel retrievals raise `InvalidUpdateError`, and sequential ones silently replace each other |
| `step_status` | Yes, one write per plan step | Merge by plan step | One plan | No reducer: `InvalidUpdateError` when two retrievals finish one round. A list instead of a dict: no current status without a scan |

**4. Read the merge rule off the answers.** Several writers in one super-step need a reducer. Growing history appends. One slot per owner merges by key. One owner with one current value replaces. A one-turn lifetime means the key is written every turn, which is why the factory further down exists. A bounded lifetime on a merging key needs a way to reset.

- `messages` adds with `add_messages` rather than plain list addition, because, in the docs' words, `operator.add` "only appends, so it cannot update an existing message in place during human-in-the-loop edits".
- `step_status` merges dicts with `operator.or_`. That is safe only because each retrieval writes its own plan step id. Two writes to the same id in one super-step would keep one value, with no error.
- `step_status` also shows the cost of the lifetime question. A merge never removes a key, and step ids are ordinal (`step-1`, `step-2`, [Step 4](step-4-identifiers.md)), so every new plan reuses them. Without a reset, a new plan would start with the old plan's statuses. Two fixes work. Key the dict by plan id and step id, or write `Overwrite({})` when a new plan is approved.

**5. See the failure that is quiet.** With no reducer, two writes in one super-step raise an error on the runs that take that path, but two writes in consecutive super-steps silently keep only the last. Here two retrievals run one after another with no reducer on `source_results`:

=== "Python"

    ```python
    import operator
    from typing import Annotated, TypedDict
    from langgraph.graph import StateGraph, START, END

    def build(results_type):
        class S(TypedDict):
            source_results: results_type

        g = StateGraph(S)
        g.add_node("sales", lambda s: {"source_results": ["sales rows"]})
        g.add_node("market", lambda s: {"source_results": ["market rows"]})
        g.add_edge(START, "sales")
        g.add_edge("sales", "market")   # one after the other: two super-steps
        g.add_edge("market", END)
        return g.compile()

    print(build(list[str]).invoke({"source_results": []}))
    # {'source_results': ['market rows']}   the sales rows are gone, no error

    print(build(Annotated[list[str], operator.add]).invoke({"source_results": []}))
    # {'source_results': ['sales rows', 'market rows']}

    # the test that catches it
    assert len(build(list[str]).invoke({"source_results": []})["source_results"]) == 1
    ```

=== "JavaScript"

    ```javascript
    import { StateGraph, Annotation, START, END } from "@langchain/langgraph";

    function build(results) {
      const State = Annotation.Root({ source_results: results });
      return new StateGraph(State)
        .addNode("sales", () => ({ source_results: ["sales rows"] }))
        .addNode("market", () => ({ source_results: ["market rows"] }))
        .addEdge(START, "sales")
        .addEdge("sales", "market")   // one after the other: two super-steps
        .addEdge("market", END)
        .compile();
    }

    console.log(await build(Annotation()).invoke({ source_results: [] }));
    // { source_results: [ 'market rows' ] }   the sales rows are gone, no error

    const append = Annotation({ reducer: (old, next) => old.concat(next), default: () => [] });
    console.log(await build(append).invoke({ source_results: [] }));
    // { source_results: [ 'sales rows', 'market rows' ] }
    ```

The JavaScript uses top-level `await`, so run it as an ES module (a `.mjs` file). The concurrent version, two nodes in one super-step and `InvalidUpdateError`, is in [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md#super-steps).

**6. Write the schema** (simplified: the real state has more keys).

```python
class DeepState(TypedDict):
    plan: NotRequired[dict[str, Any]]        # replace, written only by submit_plan
    raw_question: NotRequired[str]           # replace, written every turn
    user_context: NotRequired[str]           # replace, written every turn
    messages: Annotated[list[AnyMessage], add_messages]          # add, update by id
    source_results: Annotated[list[SourceResult], operator.add]  # append (first version)
    step_status: Annotated[dict[str, str], operator.or_]         # merge by plan step
```

`source_results` started as plain `operator.add`. [Case study 2](case-study-2-files-across-turns.md) replaces it with a reducer that keeps each turn's evidence once and, for one-pass turns, only the last few data turns per market. The reducer changed, and the need for one did not.

[Pi Durable](https://github.com/earendil-works/pi/tree/main/packages/durable), an open-source durable agent harness, answers the same questions by a different route. This agent does not use it. Its README says "All changes go through one line of atomic commits", so within one process two writes never meet, though each commit's own code still decides whether to replace or add. Across processes it requires that "One process writes a storage at a time; there is no cross-process locking", which leaves the host to enforce it, as [Step 6](step-6-distributed-locks.md) does here with one worker per conversation. Its conversation entries "never change once committed", which is stricter than `add_messages`. And each typed document declares its lifetime in the type, with a scope, a history setting and what a fork of the conversation starts with. LangGraph instead lets the tool calls of one round write in the same super-step, so the schema has to answer the merge question itself.

**Principle · Foundational Thinking.** Get the data shapes right before writing logic, trace every access pattern, and ask what concurrent actors share. For every key, settle who writes it, whether two writes can share a super-step, whether a write replaces or adds, and how long the value lives, before any node reads it.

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

A checkpoint also holds **pending writes**. These are the writes of nodes that finished inside a super-step that did not complete, plus special entries for interrupts, errors and resume values. They are not part of `get_state().values`.

Our approval path uses that area directly. When a human approves a plan, the API writes the resume decision into the checkpoint's pending writes with `saver.put_writes()` and a `RESUME` entry, queues the run and returns `202`. A worker later resumes the paused [`interrupt()`](glossary.md#interrupt) with no new input and receives the decision. This relies on LangGraph internals: `RESUME` and the task id it uses are not public API, and they have moved between versions. The public route is `graph.invoke(Command(resume=...), config)`. If you need the same split between the request that approves and the worker that runs, you can store the decision in your own table and have the worker pass it in with `Command(resume=...)`. [Step 3](step-3-planning-and-human-approval.md) covers the approval flow.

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
- A key that several branches write in one super-step but that uses `LastValue`.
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
