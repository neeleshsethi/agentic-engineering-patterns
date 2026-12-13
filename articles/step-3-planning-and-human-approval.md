---
summary: "A follow-up that never touched the plan came back carrying last topic's plan as current. The approval gate runs on some turns and not others, and everything tied to the plan has to know which turn made it."
---

# Step 3 · Planning and human approval

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph · [Primer 6](primer-6-http-browsers-and-streaming.md) HTTP and streaming · [Primer 7](primer-7-processes-replicas-and-races.md) replicas and races · [Primer 8](primer-8-storing-data.md) storing data.

> **Design question:** [Where does the human come in?](ch2-designing-a-deep-agent.md#where-the-human-comes-in) · **Principles:** Make Operations Idempotent, Model the Domain

A user asked a follow-up question. The agent answered it directly, without drafting a new plan, which was correct. Later the conversation showed the previous topic's plan as the current plan.

The plan lived in a state channel that keeps its last value until something overwrites it. The follow-up turn never wrote a new plan, so the channel still held the old one. At the end of every turn we saved the plan to that turn's record. The old plan got stamped onto a turn it had nothing to do with, and later came back looking current.

The approval gate does not run on every turn, so **anything you save about the plan has to know which turn created it.** This page builds the gate: the model drafts a plan, the human approves or refines it, and only then does execution begin. Once the run waits for a person, it can no longer live inside one HTTP request. The fix for the bug is in [the section on turns that skip the gate](#a-plan-that-outlives-its-turn).

> Terms below ([`interrupt()`](glossary.md#interrupt), [checkpoint](glossary.md#checkpoint), [gate](glossary.md#gate), [lease](glossary.md#lease), [replica](glossary.md#replica)) are defined once in the [Glossary](glossary.md).

The running example is a retail analytics agent: it plans a set of data-retrieval steps, a human approves or refines the plan, and only then does it query anything. The identifiers are generic (`BRAND_A`, `SOURCE_A`, `query_source`), but the shape applies to any agent with a costly execute phase.

## The design with and without the gate

This is the system this page builds, next to an agent with no gate:

```text
 WITHOUT approval gate          WITH approval gate
 ───────────────────            ──────────────────

 question                       question
    │                              │
    ▼                              ▼
 Agent plans              Agent calls submit_plan tool
 (internally,                      │
  never shown)            Tool calls interrupt()
    │                     Graph PAUSES: plan shown to human
    ▼                              │
 Agent executes           Human: APPROVE or REFINE?
 (you can't stop it)               │
    │                    ┌─────────┴──────────┐
    ▼                    │ APPROVE            │ REFINE
 Answer                  │                   │
                         ▼                   ▼
                  Tool tells agent:   Tool tells agent:
                  "Execute now."      "Update todos, ask
                         │             me again."
                         ▼                   │
                  Agent executes       Agent edits plan
                         │             calls tool again ↑
                         ▼
                       Answer
```

The `submit_plan` **tool** is the bridge between the agent and the human. The agent calls the tool. The tool pauses everything and shows the human the plan. When the human decides, the tool gets the decision back and **tells the agent what to do next** via a ToolMessage, the message that carries a tool's result back to the model. The agent never talks to the human directly.

## Where the human approves

The standard name for this is **human-in-the-loop** approval. There are three places to put it:

| Option | What it costs |
| --- | --- |
| Ask in the prompt: "check with the user before running queries" | Nothing to build, and nothing enforces it. The model can skip the question. |
| Approve each tool call | The human approves calls, not a plan. A plan with four source queries asks four times, and no prompt shows the whole plan. |
| One plan-level gate: a `submit_plan` tool that pauses the run (chosen) | One approval covers the whole plan. You build the function that turns todos into a plan, the plan's status rules and the resume path on this page. |

Deep Agents ships the second option. Its `interrupt_on` setting names the tools that need approval, and each paused call can be approved, edited or rejected. Calls that need approval in the same step are batched into one interrupt, and a checkpointer is required, for the same reason this page needs one. It fits tools whose individual calls are risky. Our risk was the plan as a whole: spending money on the wrong research. So the gate sits on the plan.

[Pi Durable](https://github.com/earendil-works/pi/tree/main/packages/durable), an experimental open-source durable harness for the pi agent, also gates single tool calls. This agent does not use it, but its README example has one detail worth copying. A `beforeTool` hook parks the call until an approval signal arrives, and the example keys the signal by a digest of the call's arguments: "other arguments, another question". An approval then covers only the exact call the human saw. Our `interrupt_id` does the same job for a plan, binding the approval to one revision. The README also warns that "a later hook that rewrites them can run the call with arguments nobody approved." Whatever the gate approves, nothing should be able to change it afterwards.

## The pause primitive: `interrupt()`

LangGraph's dynamic primitive for pausing a graph to wait for a human is `interrupt()`. It serializes the current graph state to the checkpointer and raises a special exception the runner catches. The HTTP response returns with whatever has streamed so far. The graph is frozen in durable storage, waiting.

```python
from langgraph.types import interrupt, Command

def submit_plan(plan: Plan, thread_id: str) -> str:
    # Pause here. The graph suspends, the HTTP request finishes.
    human_decision = interrupt({"kind": "plan_approval", "plan": plan.model_dump()})
    # Everything above re-runs on every resume (see below).
    # Everything below runs only after the human responds.
    return human_decision
```

The frontend renders the plan, the user clicks approve or asks for a change, and the frontend sends a *second* HTTP request carrying the decision:

```python
{"type": "approve"}
# or
{"type": "refine", "feedback": "add a competitive analysis step"}
```

LangGraph finds the paused graph in the [checkpoint](glossary.md#checkpoint), re-runs the node, and delivers the decision as the return value of `interrupt()`. The two decisions resume in different places. A refine resumes inside the API request with `Command(resume=...)`, because the work after it is short: the agent edits its todos and pauses again. An approve starts the expensive research, so the API writes the resume decision into the checkpoint, queues the work and returns, and a worker later resumes with no graph input.

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as API
    participant C as Checkpoint (DynamoDB)
    U->>A: POST (propose)
    A->>C: run graph, saver.put() each step
    A->>C: interrupt() freezes state
    A-->>U: stream plan, close (no "end")
    Note over U,C: minutes or days pass; no process is running
    U->>A: POST /approve/async  (second request)
    A->>C: read pending interrupt, validate
    A->>C: saver.put_writes() stages resume decision
    A-->>U: 202 queued
    Note over C: Worker later reloads and resumes with input=None
```

Between the two requests, **nothing is running**. The plan lives in the checkpoint, and any [replica](glossary.md#replica) can pick it up.

Notice the stream closes with no `end` frame. That is correct here, and a client that reads "no `end`" as a dropped connection will throw the plan card away. [Step 5](step-5-streaming-and-background-work.md#the-clients-half-a-missing-end-isnt-always-a-drop) has the bug where ours did.

## The node re-runs from the top

When a graph resumes, LangGraph re-runs the current node **from the beginning**, not from the `interrupt()` line. Everything before `interrupt()` runs again, on every resume.

```python
def submit_plan(plan, thread_id):
    send_slack_notification(thread_id, plan)   # runs on EVERY resume
    return interrupt({...})
```

Each pause sends it twice: once when the plan is proposed, and again when the human answers and the node re-runs from the top. Two refines and an approve send six notifications. The fix is one of two things: move side effects to *after* `interrupt()`, or make them idempotent (check whether the work was already done before doing it).

Pi Durable's approval gates live under the same rule. Every wake runs the gate's checks again from the top, so its README tells you to memoize deadlines and keep a gate's side effects idempotent. Both runtimes re-enter at the start of the paused step, so code before the pause point runs again.

It follows that all code before `interrupt()` must be a pure, deterministic function of durable state. If it computes the plan, that computation has to produce the identical plan every time it re-runs.

??? tip "New to this? Pure functions and side effects"

    A **pure function** gives the same output for the same input every time, and changes nothing outside itself. That means two rules:

    - **Same in, same out.** It does not read the clock, a database, a global variable or a random number.
    - **No side effects.** A side effect is anything a function changes outside its own return value: writing a file, calling an API, sending a message, or changing an argument it was passed.

    It matters here because LangGraph re-runs everything before `interrupt()` on every resume. A pure function re-run builds the identical plan. An impure one builds a plan with a new id each time, or sends the same notification again.

    === "Python"

        ```python
        import uuid

        # Impure: a new id on every call, so every resume builds a "different" plan
        def make_plan_id_impure(thread_id):
            return str(uuid.uuid4())

        # Pure: same thread and cycle in, same id out
        def make_plan_id(thread_id: str, cycle: int) -> str:
            return f"plan-{thread_id}-{cycle}"
        ```

    === "JavaScript"

        ```javascript
        import { randomUUID } from "node:crypto";

        // Impure: a new id on every call, so every resume builds a "different" plan
        function makePlanIdImpure(threadId) {
          return randomUUID();
        }

        // Pure: same thread and cycle in, same id out
        function makePlanId(threadId, cycle) {
          return `plan-${threadId}-${cycle}`;
        }
        ```

**Principle · Make Operations Idempotent.** Ask "what if this runs twice?" Before `interrupt()`, the answer is "it does, on every resume", so everything there has to converge on the same result.

## What the interrupt payload carries

The payload is the contract between backend and frontend. Changing it later is a frontend migration, so design it deliberately. It needs to carry two different kinds of thing:

```python
interrupt({
    "kind": "plan_approval",
    # 1. What the human needs to decide:
    "plan": plan.model_dump(),           # the human-readable steps, scope, entities
    # 2. What the code needs to validate the decision on resume:
    "plan_id": plan.plan_id,             # which logical plan
    "thread_id": thread_id,              # which thread
    "owner_id": owner_id,                # who proposed it
    "interrupt_id": f"{plan.plan_id}:{plan.modification_count}",  # which exact pause
})
```

### How to work out the fields

Start from one question: between the moment the browser drew this plan and the moment the click reaches the server, what could have changed? Each answer needs one field.

1. **The plan was refined since this tab drew it.** The click is for an older revision. The payload needs a value that changes with every revision, so the endpoint can compare. That is `interrupt_id`, built from the plan id and `modification_count`.
2. **The conversation moved to a new question.** A new topic mints a new plan with a new `plan_id`. An approve carrying the old `plan_id` is for a plan that is no longer pending.
3. **Someone else clicked.** A shared link or a second user can reach the same thread. The payload records who proposed the plan in `owner_id`. The endpoint refuses an approve from anyone else, and the worker runs the plan as that owner.
4. **Nothing changed: the same tab sent the same click twice.** Every field matches, so the payload cannot catch it. That case needs a different tool, [the claim at the end of this page](#handling-two-approves-at-once).

`thread_id` is in the payload too, but as an address rather than a check: the endpoint finds the pending pause by it.

Validation answers "is this click for the current pause?" It cannot answer "is another request already acting on it?" Both clicks read the same pending pause, and reading it and acting on it are two steps. The second click can finish its read before the first one acts, so it sees nothing wrong.

If the human cannot make an informed decision from the payload, they approve blindly. And if the code cannot identify *which exact pause* the human approved, a stale browser tab can approve a revision that no longer exists.

`plan_id` and `interrupt_id` do different jobs. `plan_id` names the logical plan and may stay stable across refinements. `interrupt_id` is new for each pause, so it is the stronger stale-tab guard.

Don't mint `interrupt_id` with `uuid4()` here. The payload is built before `interrupt()`, so that line runs again on resume and produces an id the browser never saw. The approve check still passes, because it compares against the payload stored in the checkpoint, but any code that reads the id from the re-run gets the wrong one. Deriving it from the plan id and the revision count gives the same id on every re-run and a new one for every revision.

On the approve endpoint, read the payload back from the checkpointer and validate it *before* resuming:

```python
gate = read_pending_interrupt(thread_id)   # reads LangGraph's pending writes; see Step 7
if gate is None:                                  raise HTTPException(404)
if gate["plan_id"]      != request.plan_id:      raise HTTPException(409)
if gate["interrupt_id"] != request.interrupt_id: raise HTTPException(409)
if gate["owner_id"]     != request.user_id:      raise HTTPException(403)
if not acquire_resume_claim(thread_id):           raise HTTPException(409)  # a second click
# only now, in the async production path:
run_id = new_run_id()
persist_resume_decision(thread_id, {"type": "approve"})
put_run_state(thread_id, run_id, status="queued")
enqueue_deep_run(thread_id, run_id)
return Response(status_code=202)
```

Since `interrupt_id` starts with the `plan_id`, a wrong `plan_id` also fails the second check; the first check only gives a clearer error. The pending-pause read relies on how LangGraph stores pending writes rather than on a documented API, so [Step 7](step-7-queue-and-worker-execution.md#persist-intent-before-you-enqueue) pins the LangGraph version. The claim line handles case 4 above, and [the last section](#handling-two-approves-at-once) explains it. If validation fails, the graph stays paused. No state change, no double execution. If validation succeeds, execution still does not run in the approval request; the API has only made the approval durable and queued the worker.

## A refine loop inside the tool

With approve/reject the human can only say yes or no. Refine is more useful: the human describes a change, the agent revises the plan and re-presents it. The tempting implementation is a loop inside the tool:

```python
# DON'T do this
def submit_plan(plan: Plan) -> str:
    while True:
        decision = interrupt({"plan": plan.model_dump()})
        if decision["type"] == "approve":
            plan.status = "locked"
            return "approved"
        plan = call_llm_to_update_plan(plan, decision["feedback"])   # the problem
        continue
```

The marked line breaks the rule from the previous section. It is an LLM call inside the node, and on resume LangGraph re-runs the node from the top. Each earlier `interrupt()` returns its stored answer, but every refine round's LLM call runs again. When the human finally approves, the plan is regenerated by a model that may not write the same plan twice, so the plan that executes is not guaranteed to be the one the human approved.

The call has a second problem. Applying "add a competitive analysis step" means interpreting prose and rewriting research steps, which is LLM work, but the tool is plain Python. The call it makes goes to a model that does not share the agent's system prompt, tools or conversation. The plan the human approves was then written by something other than the agent that will execute it.

## Refine goes back through the agent

The tool should never apply feedback. It hands the feedback back to the agent as its tool result, and the "loop" becomes the agent's own loop. Each `submit_plan` call interrupts exactly once and returns.

Here is one refine round:

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as API
    participant G as Agent (LLM)
    participant T as submit_plan tool
    U->>A: refine: "Add a competitor analysis step"
    A->>T: resume the graph with the feedback
    Note over T: node re-runs, interrupt() returns the feedback
    T->>G: ToolMessage: user wants changes, update todos, call submit_plan again
    Note over G: edits its own todos
    G->>T: calls submit_plan again
    T->>A: interrupt() with the new plan
    A-->>U: new plan and approve button
```

The `submit_plan` tool carries messages and never edits. Going in, it takes the plan to the human through `interrupt()`. Coming back, it gives the agent the human's decision as a ToolMessage. Each refine round is one full trip: a new tool call, a new `interrupt()`, a new HTTP request.

```python
def submit_plan(title, scope, runtime) -> Command:
    plan = project_plan(runtime.state)                 # pure: built from the agent's todos
    decision = interrupt({"plan": plan.model_dump()})  # ONE interrupt, no loop

    if decision["type"] == "approve":
        locked = plan.model_copy(update={"status": "locked"})
        return Command(update={
            "plan": locked.model_dump(),
            # Production approval was staged before the worker resumed.
            # This update runs when the worker drains that pending resume value.
            "messages": [ToolMessage("Plan approved and locked. Execute the steps now.")],
        })

    # refine: DON'T touch the plan; route the feedback back to the agent
    bumped = plan.model_copy(update={"modification_count": plan.modification_count + 1})
    return Command(update={
        "plan": bumped.model_dump(),
        "messages": [ToolMessage(
            f"The user requested changes: {decision['feedback']}\n"
            "Update the todo list, then call submit_plan again. Do not retrieve anything yet.")],
    })
```

## The plan is computed from the todos

The refine design has a prerequisite that also solves the idempotency problem: the agent never writes a `Plan` object directly. It writes plain todo items (natural-language steps, with tags in the text that tell the executor which source each step queries), and the typed `Plan` is *derived* from those todos by a pure function every time it is needed.

Two payoffs:

- **The agent cannot corrupt the plan.** It can only write inconsistent todos; the projection is a sanitizing layer between raw model output and the typed structure the frontend receives. A malformed routing tag fails soft: the raw text stays visible in the step title, and the routing field is left unset for the executor to skip.
- **Resume is safe by construction.** Because `project_plan` is pure and the plan id is derived from the thread and its cycle (`plan-{thread}-{cycle}`, where `cycle` counts the questions asked on the thread), re-running `submit_plan` on every resume rebuilds the bit-for-bit identical plan. A random id or a timestamp here would build a different plan on each resume, and any code that reads the plan after the resume would see an id the browser never saw.

So a refine round means the agent edits its todos, calls `submit_plan` again, and the projection produces the revised plan automatically. There is no plan object being mutated in place.

The todo list is Deep Agents' own planning tool, `write_todos`. Deep Agents treats the list as the plan. This design treats it as raw input and **derives** the plan from it, so only the todos are stored and the plan is recomputed each time.

## Which turns open the gate

The full plan workflow is expensive and state-changing:

```text
write_todos -> submit_plan -> interrupt() -> approve/refine -> execute
```

That workflow should run only when the conversation needs a new approved plan. In the production agent, only two of the common turn shapes opened the gate:

| Turn type | Plan workflow? | What happens |
|---|---:|---|
| First question on a thread | Yes | Draft todos, submit the plan, pause for approval. |
| Follow-up that is a genuinely new topic | Yes | Advance `cycle`, mint a new `plan_id`, and approve a fresh plan. |
| Entity or metric gap with no safe default | No | Ask one clarifying question and end the turn, before any todos exist. |
| Reply to the agent's mid-retrieval question about which source to use | No | Keep the locked plan; re-query only the step that asked back. |
| Extension, such as "also pull New Zealand" | No | Retrieve directly under the current locked plan. |
| Evidence reply or presentation change | No | Answer from held evidence or rebuild artifacts once. |

A locked plan keeps its `plan_id`, step ids, and the results already fetched attached to the same cycle. Re-opening the gate for a reply about the source would mint a new `plan_id`, orphan already-fetched results from the current cycle, and ask the human to approve the same question twice.

The rule fits in one sentence. Clarify the user's entity or metric before planning, leave the choice of source to the plan review, and once a plan is locked, reopen planning only for a genuinely new question.

## A plan that outlives its turn

Most turns skip the gate, and that is where the opening bug lived. The `plan` channel is a `LastValue` channel, LangGraph's default: a turn that does not write it keeps the previous value. The exit path saved the plan onto every completed turn's record, including follow-ups that never called `submit_plan`. A stale plan got stamped onto a follow-up row and later came back as the current plan.

There are two ways to fix it:

- **Clear the plan channel on every turn that skips the gate.** That breaks the turns that should keep the locked plan: an extension or a reply about the source runs under the current plan.
- **Record which turn minted the plan.** Every turn gets a `deep_run_id` from the API, and resumes keep it ([Step 4](step-4-identifiers.md)). Stamp `plan.minted_run_id = deep_run_id` when the plan is created, and save the plan only when that id matches the current turn's run id. If either id is missing, save the plan as before, so a missing id can only bring back the old behavior and never drops a plan the turn really made. This is the fix we shipped.

```python
minted = plan.minted_run_id if plan else None
if plan and (minted is None or deep_run_id is None or minted == deep_run_id):
    persist_plan(turn_record, plan)     # this turn made the plan, or we cannot tell (fail open)
```

**Principle · Model the Domain.** "This turn made the plan" and "this turn ran under the plan" are different facts. Putting the minting turn's id on the plan stores that difference in the data, instead of leaving end-of-turn code to guess it.

## Code owns the plan's status

The plan has a lifecycle, and code makes every transition:

```text
DRAFT --(refine)--> DRAFT (modification_count + 1)
      --(approve)--> LOCKED --> EXECUTING --> COMPLETE
```

The model writes plan content, and only through its todos while the plan is a draft. Only the approve branch, in code, sets `locked`. Prompting the model to enforce this ("only proceed if the plan is approved") would put a state decision in the one place that cannot guarantee it.

One gap remains. After a refine, the agent holds the human's feedback and its retrieval tools are still in the request. Only the line "Do not retrieve anything yet" in the tool result stops it from querying before it resubmits. The gate guarantees the human sees a plan before the first query of a cycle, not before every query. If that gap matters for your tools, take them out of the request until the plan is locked; [Step 8](step-8-orchestrator-prompt.md) shows middleware that removes tools from the request.

## Handling two approves at once

Imagine a user opens the plan approval screen in two browser tabs. Both show the same plan. Both have an "Approve" button. If they click approve in tab A and then again in tab B half a second later, two HTTP requests hit your server at almost the same moment, both trying to resume the same graph thread.

Both clicks carry the same `plan_id`, `interrupt_id` and `owner_id`, so both pass validation. Without a guard, both stage the approve and both queue a run. The research plan executes twice, each run writing to the same thread. The last writer's checkpoint wins and the other run's work drops out of state. Unless your checkpointer rejects the second writer, neither request fails, so nothing reports it.

The fix is a **claim**: before resuming, write a small record to the database that says "I own this thread right now." The write is conditional: it only succeeds if no one else already holds the claim. The second request races to write the same record, loses the race, and gets a `409 Conflict` back. Exactly one approve is staged and queued.

```text
Tab A clicks approve:
  → try to write CLAIM#thread-123 to database
  → nobody holds it yet, write succeeds
  → Tab A stages the decision and queues the run

Tab B clicks approve (50ms later):
  → try to write CLAIM#thread-123 to database
  → record already exists, write fails
  → Tab B gets 409 Conflict
```

The claim needs two more parts to be safe: an expiry, so a crashed request cannot hold it forever, and a per-claim token, so a slow request cannot delete a newer holder's claim. [Step 6 · Distributed locks](step-6-distributed-locks.md) builds the claim with both.

## An implementation path

Each step is runnable and testable before the next:

```text
1. Plan generation only. submit_plan takes a Plan and returns it. No interrupt. Validate content.
2. Add interrupt(). Resume from a test with Command(resume={"type": "approve"}).
3. Add the approve endpoint. Read the pending interrupt, validate, resume. Two real requests.
4. Add the refine path. Return feedback as a ToolMessage; let the agent edit and resubmit.
   Do NOT loop inside the tool or call an LLM from it.
5. Add validation. Put plan_id and interrupt_id in the payload; test the stale-tab case.
6. Add the async approve path. Persist resume decision, write `queued`, enqueue FIFO, return `202`.
7. Add the resume claim. Two simultaneous approves -> one queued run, one 409.
```

Step 5 is where stale-tab bugs show up. Refine once, approve from a tab that still shows the first revision, and confirm a 409. Step 7 is where double execution shows up. Send two approves at once and confirm only one run is queued.

Once a plan is locked, the run itself has to survive worker crashes and reconnects. [Step 7 · Queue and worker execution](./step-7-queue-and-worker-execution.md) covers that.

## Guardrails

- Treat everything before `interrupt()` as code that re-runs on every resume
- Put side effects after the interrupt, or make them idempotent
- Design the interrupt payload to carry both the human's decision inputs and the code's validation inputs
- Never loop inside the gate tool; refine is the agent's own loop
- Derive the plan from the agent's working state with a pure function; never let the model write typed plan fields directly
- Keep every status transition and concurrency check in code, not in the prompt
- Validate `plan_id` and `interrupt_id` before staging the resume decision, to reject stale-tab approvals
- Take the resume claim before staging the decision: validation cannot tell a repeated click from the first one
- In the production path, stage approval in the checkpoint, queue work, and let the worker resume with no input
- Stamp the plan with the run that minted it, and save it onto a turn's record only when that turn made it

---

!!! check "You should now understand"
    - Why planning should happen before expensive execution
    - How `interrupt()` turns one user task into multiple HTTP requests
    - Why everything before `interrupt()` must be deterministic or idempotent
    - Why the interrupt payload must contain both human-readable plan data and machine-checkable validation data
    - Why a double click passes every payload check, and what catches it instead
    - Why refine belongs in the agent loop, not inside the tool function
    - Why a plan that outlives its turn must record which turn minted it

??? question "Try this"
    **A teammate wants to call the LLM from inside `submit_plan()` when the human asks for a refinement. Why is that the wrong boundary?**

    ??? success "Answer"
        The plan would now be authored by a separate out-of-band model call that does not share the agent's full prompt, tools, state, or conversation context. The gate tool should pause exactly once and return the human's feedback as a tool result. The agent loop should read that feedback, update the plan, and call `submit_plan()` again.

*Next: [Step 4 · Identifiers that hold a run together](step-4-identifiers.md). Once a plan can pause, refine, and queue, you need to name the thread, plan, pause, attempt, stream events, and ownership token precisely.*
