---
summary: "How LangGraph turns an agent into a graph of steps whose state is saved after each one, so a run can pause for a human, survive a crash, and pick up in a later request."
---

# Primer 4 · LangGraph: graphs, state and checkpoints

The agent loop in [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) keeps its message list in a variable. If the program stops, the list is gone. If a human has to approve something halfway through, the program has to sit and wait.

**LangGraph** is a Python library (it also has a JavaScript version) that fixes both. You describe the agent as a **graph**: a set of steps, called **nodes**, joined by arrows, called **edges**. LangGraph runs the nodes in order and saves the agent's data after each step. A later request, minutes or days later and on another machine, can load that saved copy and carry on.

This page builds a two-node graph in real LangGraph, then the same idea in about thirty lines of JavaScript with no library, so you can see what the library does for you. (`pip install langgraph` to run the Python.)

## State, nodes and edges

The **state** is the data the graph carries from step to step: a dictionary whose keys you declare up front. A **node** is a plain function. It receives the current state and returns a dictionary of only the keys it wants to change. LangGraph merges that return value into the state.

How it merges is set per key. A key with no rule is replaced by each write. A key declared with `Annotated[type, function]` (see [Primer 2](primer-2-the-python-this-series-uses.md#type-hints)) has a **reducer**: LangGraph calls the function with the old value and the new write, and saves what it returns. `operator.add` on two lists joins them, so every write is appended.

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver

class State(TypedDict):
    question: str                                # no reducer: a write replaces it
    log: Annotated[list[str], operator.add]      # reducer: a write is appended

def understand(state: State):
    return {"log": [f"understood: {state['question']}"]}

def answer(state: State):
    return {"log": [f"answered: {state['question']}"]}

builder = StateGraph(State)
builder.add_node("understand", understand)
builder.add_node("answer", answer)
builder.add_edge(START, "understand")
builder.add_edge("understand", "answer")
builder.add_edge("answer", END)
graph = builder.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "chat-1"}}
graph.invoke({"question": "sales in Germany"}, config)
result = graph.invoke({"question": "sales in France"}, config)
print(result["question"])
for line in result["log"]:
    print(line)
```

```text
sales in France
understood: sales in Germany
answered: sales in Germany
understood: sales in France
answered: sales in France
```

`START` and `END` are LangGraph's names for where a run begins and stops. `compile` checks the graph and returns something you can run. `invoke` runs it with an input, which is merged into the state like any node's write.

The second run shows both merge rules at once. `question` was replaced. `log` kept the first run's lines and added the second run's. LangGraph saved the state between the two `invoke` calls and loaded it again, because both used the same thread id.

## Checkpoints and threads

A **checkpoint** is a saved copy of the whole state, taken after each step. The **checkpointer** is the part that writes it somewhere. `InMemorySaver` keeps checkpoints in a Python dictionary, which is fine for a test. In production the series uses a checkpointer that writes to a database, so any server can load them.

Checkpoints are filed under a **thread id**, the `thread_id` in `config`. (LangGraph reads per-run settings from the `configurable` dict inside `config`, which is why it is nested.) One thread is one conversation or run. Two calls with the same thread id continue the same saved state. A call with a new thread id starts empty.

That is how the series can split work across requests and machines. The request that starts a run and the request that approves its plan can land on different servers. They find each other by thread id, and the checkpoint tells the second one where the first one stopped.

It also explains a class of bug. A key with no reducer keeps its old value until something writes it. If the code that starts a new turn writes the new message but not the key that holds the question, every node in that turn reads the previous turn's question. [Step 1](step-1-state-and-checkpoints.md) opens with exactly this bug.

## The same idea without a library

Here is a toy runner that does what the Python above relied on: reducers, nodes in order, a save after each step, and saves filed by thread id.

```javascript
const reducers = {
  question: (old, value) => value,                 // replace
  log: (old, value) => [...(old ?? []), ...value], // append
};

function applyWrite(state, write) {
  const next = { ...state };
  for (const [key, value] of Object.entries(write)) {
    next[key] = reducers[key](state[key], value);
  }
  return next;
}

const nodes = {
  understand: (s) => ({ log: [`understood: ${s.question}`] }),
  answer: (s) => ({ log: [`answered: ${s.question}`] }),
};
const order = ["understand", "answer"];

const checkpoints = new Map();                    // thread id -> saved state

function invoke(input, threadId) {
  let state = applyWrite(checkpoints.get(threadId) ?? {}, input);
  for (const name of order) {
    state = applyWrite(state, nodes[name](state));
    checkpoints.set(threadId, state);             // save after every step
  }
  return state;
}

invoke({ question: "sales in Germany" }, "chat-1");
const result = invoke({ question: "sales in France" }, "chat-1");
console.log(result.question);
console.log(result.log.join("\n"));
```

It prints the same five lines. `Object.entries` gives the key and value pairs of an object, like Python's `dict.items()`.

Real LangGraph adds what the toy skips: edges that choose the next node at run time (a **conditional edge** runs a function that returns the next node's name, which is how an agent loops back to the model after a tool call), several nodes running at once, and pausing.

## Super-steps

LangGraph runs a graph in rounds called **super-steps**. A node with an edge from a node that ran in one super-step is scheduled for the next, and everything scheduled for the same super-step runs together, whatever order its threads finish in. LangGraph applies all their writes, then saves one checkpoint. So "a checkpoint after each step" means after each super-step.

Two writes to the same key in one super-step must be merged, so that key needs a reducer:

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    status: str                                  # replace
    done: Annotated[list[str], operator.add]     # append

def fetch_sales(state):
    return {"done": ["sales"]}

def fetch_calls(state):
    return {"done": ["calls"]}

builder = StateGraph(State)
builder.add_node("fetch_sales", fetch_sales)
builder.add_node("fetch_calls", fetch_calls)
builder.add_edge(START, "fetch_sales")   # two edges from START:
builder.add_edge(START, "fetch_calls")   # both nodes run in the same super-step
builder.add_edge("fetch_sales", END)
builder.add_edge("fetch_calls", END)
graph = builder.compile()

# sorted() because writes in one super-step have no fixed order
print(sorted(graph.invoke({"status": "", "done": []})["done"]))   # ['calls', 'sales']
```

Make both nodes write `status` instead, a key with no reducer, and `invoke` raises `InvalidUpdateError`: LangGraph will not guess which write wins. [Chapter 2](ch2-designing-a-deep-agent.md) picks a reducer for one key for this reason.

A super-step can be long. One node may call the model several times, and if the process dies halfway, the next run starts from the last checkpoint and repeats the unfinished nodes from their first line. [Step 7](step-7-queue-and-worker-execution.md) recovers crashed runs this way, and [Step 7a](step-7a-event-feed-and-idempotency.md) deals with what the repeat does to anything a node already sent to the outside world.

## Pausing for a human: `interrupt`

`interrupt(value)` inside a node stops the run, saves a checkpoint, and hands `value` back to whoever called `invoke`. It needs a checkpointer, because the pause lives in the checkpoint. Nothing waits in memory. To continue, call `invoke` again on the same thread with `Command(resume=answer)`. The paused `interrupt` call then returns `answer`.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command

class State(TypedDict):
    plan: str
    approved: bool

def make_plan(state: State):
    return {"plan": "query sales for France, then chart it"}

def approval(state: State):
    print("approval node starts")
    decision = interrupt({"plan": state["plan"]})   # pause here
    print("approval node got:", decision)
    return {"approved": decision == "yes"}

builder = StateGraph(State)
builder.add_node("make_plan", make_plan)
builder.add_node("approval", approval)
builder.add_edge(START, "make_plan")
builder.add_edge("make_plan", "approval")
builder.add_edge("approval", END)
graph = builder.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "chat-2"}}
first = graph.invoke({"plan": "", "approved": False}, config)
print("paused with:", first["__interrupt__"][0].value)

# Later, maybe in another request on another server:
final = graph.invoke(Command(resume="yes"), config)
print("approved:", final["approved"])
```

```text
approval node starts
paused with: {'plan': 'query sales for France, then chart it'}
approval node starts
approval node got: yes
approved: True
```

`invoke` returns the state so far, plus an `__interrupt__` key that LangGraph adds when a run pauses. It holds a list, because several nodes can pause in one super-step, and each item's `.value` is what was passed to `interrupt`.

"approval node starts" prints twice. On resume, LangGraph does not jump back into the middle of the function. It runs the node again from its first line, and this time `interrupt` returns the answer instead of pausing. Any code above `interrupt` in that node runs twice, so it must be safe to repeat. [Step 3](step-3-planning-and-human-approval.md) builds the plan-approval gate on this.

## Words you will meet

**Command.** Besides `resume`, a node can return `Command(update={...}, goto="node_name")` to write state and choose the next node in one value.

**Deep agent and middleware.** The series builds on `deepagents`, a library that sets up the agent loop as a LangGraph graph with planning and subagent tools. You change its behaviour with **middleware**: classes whose methods wrap each model call or tool call, the pattern from [Primer 2](primer-2-the-python-this-series-uses.md#functions-that-wrap-other-functions). `wrap_model_call` is the method that sees, and can change, the request before it reaches the model.

**`write_todos`.** A tool the deep agent offers the model for writing its own step-by-step plan into state.

The [Glossary](glossary.md) has these and the other LangGraph terms in one place.

!!! check "You should now understand"
    - What state, nodes and edges are, and that a node returns only the keys it changes
    - The difference between a key that is replaced and a key with a reducer
    - That a checkpoint is saved after each super-step and filed under a thread id
    - Why two nodes in one super-step cannot both write a key with no reducer
    - That resuming after `interrupt` runs the paused node again from its first line

??? question "Try this"
    **In the approval example, a developer adds `send_email(state["plan"])` at the top of `approval`, before `interrupt`, to tell the reviewer a plan is waiting. What happens?**

    ??? success "Answer"
        The reviewer gets two emails: one when the node first runs and pauses, and one when it runs again on resume. Recording "email sent" in state does not help, because a node's writes are saved only when it returns, and this node paused before returning. Put the email in a node of its own before `approval`, which finishes once and is checkpointed, or record the send in storage outside the graph and check it first. [Primer 9](primer-9-queues-workers-and-retries.md) covers making repeated work safe.

*Next: [Primer 5 · Async Python](primer-5-async-python.md). Model calls and streaming spend most of their time waiting on the network. Async code lets one program wait on many things at once.*
