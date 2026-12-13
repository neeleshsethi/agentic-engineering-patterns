---
summary: "Name the run, plan, pause, attempt, event, lock tenure and fact. Each id has to say what makes it change, and a re-run of the code that builds it must not count."
---

# Step 4 · Identifiers that hold a run together

> **Read first if new to you:** [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

> **Design question:** [What are the nouns and states?](ch2-designing-a-deep-agent.md#nouns-and-states) · **Principles:** Model the Domain, Make Operations Idempotent

A worker crashed partway through a run, and its replacement resumed from the last [checkpoint](glossary.md#checkpoint). Some progress lines appeared twice in the user's activity feed. The reader dropped repeats by the line's sequence number, `seq`, and the replacement worker gave the replayed lines new sequence numbers ([Step 7a](step-7a-event-feed-and-idempotency.md) tells it in full).

`seq` is a fine counter. It was the wrong kind of id for the job. It is new every time a line is written, and the reader needed an id that is the same every time the *same* line is written, including when replayed code writes it again.

The same choice comes up for every id in a run, and the trap is always the same. LangGraph resumes by running code again, so "new for each pause" or "new for each event" has to mean new when the pause or the event changes, not new whenever the line that builds the id runs. The approval card's `interrupt_id` in [Step 3](step-3-planning-and-human-approval.md) is a second example. Built with `uuid4()` inside the paused node, it would come out different on resume, because the node runs again from the top. Built as `f"{plan_id}:{modification_count}"`, it is the same on every re-run and new for every revision of the plan.

> All of these terms live in the [Glossary](glossary.md) too. This page is where they connect.

??? tip "New to this? Random ids versus derived ids"

    A **random id** (a UUID) is different every time the line that makes it runs. A **derived id** is built from facts that already exist, such as a plan id and a revision number, so it comes out the same whenever those facts are the same. If code can run twice for one event, a random id gives that one event two names. A derived id gives it one. A derived id is only as stable as its inputs, so the current time, a model's output and Python's built-in `hash()` of a string (which changes between processes) do not belong in one.

    === "Python"

        ```python
        import uuid

        def build_pause_random(plan_id, revision):
            return str(uuid.uuid4())

        def build_pause_derived(plan_id, revision):
            return f"{plan_id}:{revision}"

        shown = build_pause_random("plan-T1-2", 0)
        rerun = build_pause_random("plan-T1-2", 0)     # same pause, code ran again
        print(shown == rerun)                          # False: one pause, two ids

        shown = build_pause_derived("plan-T1-2", 0)
        rerun = build_pause_derived("plan-T1-2", 0)
        print(shown == rerun)                          # True: same pause, same id
        print(build_pause_derived("plan-T1-2", 1))     # plan-T1-2:1, a real new revision
        ```

    === "JavaScript"

        ```javascript
        // Save as an .mjs file (or set "type": "module") so the import works.
        import { randomUUID } from "node:crypto";

        const buildPauseRandom = (planId, revision) => randomUUID();
        const buildPauseDerived = (planId, revision) => `${planId}:${revision}`;

        let shown = buildPauseRandom("plan-T1-2", 0);
        let rerun = buildPauseRandom("plan-T1-2", 0);  // same pause, code ran again
        console.log(shown === rerun);                  // false: one pause, two ids

        shown = buildPauseDerived("plan-T1-2", 0);
        rerun = buildPauseDerived("plan-T1-2", 0);
        console.log(shown === rerun);                  // true: same pause, same id
        console.log(buildPauseDerived("plan-T1-2", 1)); // plan-T1-2:1, a real new revision
        ```

## Four questions for any identifier

1. **What does it name?** A conversation, an attempt, a plan revision, a fact?
2. **How long does it live?** One request, one run, the whole thread?
3. **What event gives it a new value?** A new question, a new revision, a new attempt, a new lock tenure? And does a replay of the code that builds it count as that event?
4. **What breaks if it is wrong?**

An id that names a thing (the thread, the plan, a step, a fact, a logical event) must come back identical when code replays. An id that names an attempt (a run, a lock tenure, a stream position) is new for each attempt. The duplicate progress lines came from using an attempt-style counter, `seq`, as the identity of an event.

## Follow one run

Each identifier is created at one point in a run and checked or reused at later ones.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as API
    participant G as Plan gate (interrupt)
    participant Q as SQS
    participant W as Worker
    participant S as Sources
    participant F as Feed table
    participant R as Feed reader (in the API)

    B->>A: ask (thread_id = T1)
    Note over A: cycle = 2, plan_id = plan-T1-2<br/>deep_run_id created for this turn
    A->>G: submit_plan, then interrupt()
    Note over G: interrupt_id = plan-T1-2:0<br/>step ids step-1 … step-N drafted
    G-->>B: plan card (owner_id = U)
    B->>A: Approve (plan_id, interrupt_id)
    Note over A: check plan_id, interrupt_id and owner_id<br/>step ids fixed at approval
    A->>Q: enqueue {thread_id, run_id = R1}
    Q->>W: deliver (run_id = R1)
    Note over W: claim_token created (lock tenure)
    W->>S: retrieve step-1
    Note over S: provenance_id =<br/>SOURCE_A:plan-T1-2:step-1:a1b2c3d4
    W->>F: write feed line (idem_key = task#n, seq)
    R->>F: poll new lines
    Note over W: report, cycle_stamp = {plan_id, sorted provenance_ids}
    R-->>B: feed and report over SSE
```

| Point in the run | Identifier | What gives it a new value | Same on replay? | What it guards |
|---|---|---|---|---|
| User opens a chat | `thread_id` | Nothing; given from outside | Yes | Names the conversation. Also the FIFO group key, so the queue hands one thread's messages to one worker at a time, until a message outlives its visibility timeout. |
| A new question arrives | `cycle` | The gate adds one for a genuinely new question | Yes | The question number within the thread. It makes `plan_id` derivable. |
| Model proposes a plan | `plan_id = plan-{thread_id}-{cycle}` | A new cycle | Yes | The plan the human approves. |
| Model proposes a plan | `deep_run_id` | A new turn | No, by design. Created by the API and passed in, so a resume in a later turn sees the later value | Records which turn made a plan, so a later turn does not save it again ([Step 3](step-3-planning-and-human-approval.md)). |
| Plan is written | step id (`step-1` … `step-N`) | Fixed when the plan is approved | Yes | "The result of step 2" means the same thing on every replay and in every citation. |
| Graph pauses at the gate | `interrupt_id = {plan_id}:{modification_count}` | A new revision of the plan | Yes | The stale-tab check. |
| API enqueues to SQS | `run_id` | A new approved enqueue | Created outside the graph. A redelivered message carries the same `run_id` | Keys the run-state record. Redeliveries of the same run are counted by `receive_count`. |
| Worker claims the run | `claim_token` | A new acquisition of the lock | New per acquisition, created outside the graph | Fences the lock so a worker that lost it cannot renew or delete it. |
| Each retrieval runs | `provenance_id = {source}:{plan_id}:{step_id}:{sha1(sub_question)[:8]}` | A different plan, step or sub-question | Yes | Ties every cited fact to the retrieval request behind it. An identical retry reuses the id. |
| Each feed line is written | `idem_key = {task_id}#{n}` | A different node run or line position | Yes, if `n` counts only lines whose number is the same on replay | Lets the reader drop replayed lines. |
| Each feed line is written | `seq` | Every write | No | Orders lines and acts as the reader's cursor. Never used as identity. |
| Exit writes the report | `cycle_stamp = {plan_id, sorted provenance_ids}` | A different evidence set | Yes | Stops a redelivery from writing the same report twice. |
| The whole way through | `trace_id` | Nothing; seeded from `thread_id` | Yes | Ties the proposal, refine and approve requests into one trace. Never affects correctness. |

Two patterns show up in the table. First, the plan's id is part of the evidence's id and the report's id. That lets the exit path ask "does this evidence belong to this plan?" with a string compare, which the next section uses. Second, the ids that name a thing come back the same on replay, and the ids that name an attempt are created outside the graph, in the API or the worker, where replay never runs them again.

Three of these ids sound alike. `run_id` names one approved enqueue, `deep_run_id` names one turn, and `trace_id` names the whole thread's trace for debugging.

**Principle · Model the Domain.** Give each concept its own name, with its own rule for when it changes. A thread, an attempt, a plan revision and a fact are different things, and one universal id cannot answer all four questions for all of them.

## The thread and the attempt

- **[`thread_id`](glossary.md#thread-thread_id)** names one conversation. It never changes. It is also the FIFO group key on the queue ([Step 7](step-7-queue-and-worker-execution.md)).
- **[`run_id`](glossary.md#run_id)** names one approved enqueue of that thread's work. The API creates it and puts it in the queue message, so an SQS redelivery of the same message carries the same `run_id`, and the run-state record counts deliveries in `receive_count`.

One thread has many runs over its life. Logs keyed only on `thread_id` cannot tell one run from the next. Logs keyed on `run_id` can, and adding `receive_count` tells one delivery of a run from another.

## The plan, its revisions and its steps

- **[`plan_id`](glossary.md#plan-plan_id-interrupt_id)** names the logical plan. It is derived from the thread and the cycle, so re-running `submit_plan` on resume rebuilds the identical id. A random id or a timestamp would give the same plan a new name on every replay, and resume would no longer find it. ([Step 3](step-3-planning-and-human-approval.md) covers why the plan is rebuilt from state rather than stored as an object.)
- **[`interrupt_id`](glossary.md#plan-plan_id-interrupt_id)** names one revision of the plan as shown to the user. It changes when the user refines the plan, which `plan_id` does not, so it is the stale-tab guard.
- **Step id** (an [ordinal id](glossary.md#ordinal-id)) is a step's position within an approved plan, `step-1`, `step-2` and so on. It is fixed at approval, so "the result of step 2" means the same thing on every replay and in every report.

## Ownership and the lock

- **[`owner_id`](glossary.md#owner_id)** is the user who proposed the plan. It is checked before an approval is accepted, so one user cannot approve another user's run.
- **[`claim_token`](glossary.md#token)** names one acquisition of the run's lock, not the worker. It is created each time a worker claims the run, and every write to the claim is conditioned on the stored token still matching. A worker that lost the claim can neither renew nor delete it. [Step 6](step-6-distributed-locks.md) builds this.

## Facts and their provenance

A **[provenance id](glossary.md#provenance-id)** points from a fact back to the retrieval that produced it. Every number in the report carries the id of its retrieval. Code can check that every citation points at a real retrieval in this plan. Checking that the number matches what that retrieval returned is still a reviewer's job ([grounding](glossary.md#grounding)).

A deep run needs this more than a one-shot agent does. A one-shot agent can treat the tool results in memory as the answer. In a deep run:

- SQS can redeliver the same work, and the report writer must recognize the same evidence set.
- `source_results` keeps results from every turn, so "all results in state" is not "results for this question".
- Parallel retrievals can finish in the same step, and retries need deterministic deduplication.
- Citations, cards, charts and the activity log all need to point at the exact retrieval behind a fact.

The id is derived, not random:

```python
provenance_id = f"{source}:{plan_id}:{step_id}:{hashlib.sha1(sub_question.encode()).hexdigest()[:8]}"
# e.g. SOURCE_A:plan-thread-123-2:step-1:a1b2c3d4
```

An identical retry gets the same id, so the id names the retrieval request, not one result. A failed attempt and its successful retry share it, and whatever stores results by this id needs a rule for which one counts, such as keeping the latest successful result. A changed clarification answer changes the sub-question, so the new retrieval gets a new id. Because `plan_id` is inside the id, the report path can pick out this plan's evidence by rebuilding the id for the current plan and comparing strings:

```python
def current_cycle_results(plan, source_results):
    # build_provenance_id is the f-string above, as a function
    plan_id = plan["plan_id"]
    return [
        result
        for result in source_results
        if result["provenance_id"] == build_provenance_id(
            result["source"],
            plan_id,
            result["step_id"],
            result["sub_question"],
        )
    ]
```

State can keep old evidence for follow-ups, and the report path still has an exact answer to "which retrievals belong to this approved plan?" It needs no timestamps, no "last N results" and no cleanup that deletes evidence.

A sub-question worded differently gets a different hash, so the id cannot tell that two retrievals asked the same thing in different words. [Step 8d](step-8d-carryover-and-data-manifest.md) runs into this when it tries to spot a repeated query.

Citations, cards and charts are joined to their retrieval by `provenance_id`, never by position. A position such as a card's place in the display list is a counter, and one retrieval can produce several cards, so a join by position can land on a neighboring retrieval's card.

### The evidence set behind a report

A report needs an identity for its whole evidence set, not just one per retrieval:

```python
cycle_stamp = {
    "plan_id": plan["plan_id"],
    "provenance_ids": sorted({r["provenance_id"] for r in results}),
}
```

`reported_cycle` stores the stamp of the last delivered report. If an SQS redelivery reaches the exit path with the same stamp, the exit writes nothing, not even a cosmetic change such as a fresh chat label. The comparison is whole-dict equality, so it means the same plan and the same set of evidence.

| Value | Names | Exists to |
|---|---|---|
| `cycle` | The question number within a thread | Derive `plan_id` |
| `plan_id` | The approved plan for that cycle | Pick out this plan's evidence and bind the approval |
| `cycle_stamp` | The exact evidence set a report was built from | Block duplicate reports on redelivery |

**Principle · Make Operations Idempotent.** Ask "what if this runs twice?" An id derived from what the work is, rather than from when it ran or a random draw, gives the same answer both times, so a repeat can recognize itself and do nothing.

## The whole map on one axis

| Same on replay: names a thing | New per attempt: names a try |
|---|---|
| `thread_id`, the conversation | `run_id`, one approved enqueue |
| `cycle` and `plan_id`, the question and its plan | `deep_run_id`, one turn |
| `interrupt_id`, the plan revision | `claim_token`, the lock tenure |
| step id, the position in the plan | `seq`, the stream position |
| idempotency key, the logical event | |
| `owner_id`, provenance id, `cycle_stamp`, `trace_id` | |

When you add an id, decide which column it belongs in, and then check where it is created. A left-column id created inside code that replays must be derived from facts that replay unchanged. A right-column id should be created outside the replayed code, or it changes when nothing new has happened.

---

!!! check "You should now understand"
    - Why a run needs several identifiers, not one universal id
    - Why "new for each pause" has to mean new for each revision, not new each time the code runs
    - Which ids must come back the same on replay, and which must be new per attempt
    - Why sequence numbers are good cursors but bad identities
    - How embedding `plan_id` in provenance ids lets the report path pick out this plan's evidence with a string compare

??? question "Try this"
    **You add a `report_id` so the browser can link to a finished report. A teammate creates it with `uuid4()` in the exit node, just before the report is saved. A worker crashes after saving the report but before the exit node's checkpoint is written, and a new worker replays the exit node. What happens, and how should `report_id` be built?**

    ??? success "Answer"
        The replayed exit node creates a second `uuid4()` and saves the report again under the new id, so one evidence set now has two reports, and any link the browser already received points at the first. The `reported_cycle` check does not help here, because it lives in state, and the checkpoint that would have recorded it was never written. A report names a thing, the report for one evidence set, so derive its id from the `cycle_stamp` (for example a SHA-1 of `json.dumps(cycle_stamp, sort_keys=True)`) and save it with a conditional put that only succeeds if no item with that id exists. The replay then builds the same id and its save is refused. `reported_cycle` still covers a redelivery that arrives after the checkpoint was written.

*Next: [Step 5 · Streaming and background work](step-5-streaming-and-background-work.md).*
