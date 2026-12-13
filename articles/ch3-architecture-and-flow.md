---
summary: "The whole approve-to-worker run, end to end, before any piece is built."
---

# Chapter 3 · End-to-end architecture and orchestrator flow

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph · [Primer 6](primer-6-http-browsers-and-streaming.md) HTTP and streaming · [Primer 7](primer-7-processes-replicas-and-races.md) replicas and races · [Primer 8](primer-8-storing-data.md) storing data · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

> **Design question:** [What happens when it crashes halfway?](ch2-designing-a-deep-agent.md#crash-halfway) · **Principles:** Make Operations Idempotent

A deep run once streamed its `end` event to the browser and then awaited its database save. The browser closed the connection the moment it saw `end`, which cancelled the save, and the answer was never stored ([Capstone 1](capstone-1-nine-silent-failures.md#6-the-post-stream-database-write-got-cancelled-when-the-client-hung-up), Bug 6). Review caught it, and the fix for that one bug was small. The question behind it was bigger. The approved research run can take up to forty minutes, and an HTTP request that ends when the browser leaves is the wrong owner for it.

This chapter maps the design where neither the browser nor the API process decides whether the work finishes. It is a map, and it moves fast. Hold onto three things: the four durable records and their jobs, the order in which approval writes them, and why the worker resumes from the checkpoint with no input. Everything else here, such as pending writes, SQS, DynamoDB and the event curator, is fine to skim now. Steps 1 to 7 build each piece, and the [terms list](ch1-problem-and-plan.md#terms-youll-meet) at the end of Chapter 1 gives a sentence on each word.

A production deep agent hands one turn across several requests and processes. The API plans and pauses at a checkpoint. A human approves. The API queues the run. A worker resumes it, and the browser follows along by tailing an event feed. Each handoff crosses from one process or request to another, and each one is a place where one side can die while the other carries on. This chapter gives you the map so the implementation chapters have somewhere to attach.

## The four durable records

One approved research turn has four different records, with four different jobs:

| Record | Job | Who reads it |
|---|---|---|
| Checkpoint | Graph truth: state, pending interrupt, pending resume decision | LangGraph and approval validation |
| Run-state | Durable lifecycle: `queued`, `running`, `retrying`, `completed`, `failed` | API, worker, SSE tail |
| Queue message | A tiny pointer: `thread_id`, `run_id` | Worker |
| Event log | Curated progress feed for humans | Browser SSE tail |

The checkpoint is the graph's source of truth, the event log is narration, the queue message is only a pointer, and run-state tells the UI when to stop waiting.

You can derive the four by asking what must survive each thing that can die. Go through the parts one at a time:

| If this dies | What must survive it | So it lives in |
|---|---|---|
| The browser, mid-run | The run itself, and the progress so far for when the user comes back | Run-state and the event log, written by the worker, not the request |
| The API replica, just after approve | The human's decision, which can't be asked for again, and the fact that a run should start | The checkpoint (the decision), run-state `queued` written by the API, and the queue message |
| The worker, mid-run | Where the graph got to, and a way for another worker to pick it up | The checkpoint, and a queue message that is deleted only at the end |
| The worker, after writing `completed` but before deleting the message | Nothing new: the work is done | The checkpoint already sits at the end of the graph, so the next worker resumes, finds nothing left to run, and writes the same status again |
| A queue message, lost in sending | Nothing new: a run left in `queued` after a failed send is sent again | Nowhere. The message holds only ids. |

The table has one gap the design admits. The decision and run-state `queued` are two separate writes, so an API that dies between them leaves a decision staged with no run record ([Step 7](step-7-queue-and-worker-execution.md#persist-intent-before-you-enqueue)). Two lock items also live in the same tables, a resume claim and a worker run lock, but they guard the records rather than hold any of the run, so the table leaves them out. Phases 2 and 3 show where each is taken.

Blur these together and the system becomes hard to repair after a crash. A lost event should not lose the run, a lost queue message should be sendable again, and a finished worker should not need a live browser to make the run count as finished.

The code mirrors these records, with one module group per boundary. [Step 8e](step-8e-code-components-and-organization.md) maps every module once you have seen what each boundary does.

## Phase 1: planning runs in the API

The first request starts from a user question.

```text
POST /chat/stream?mode=deep
  -> build graph input for this turn
  -> inject user context at model-call time
  -> orchestrator writes todos
  -> submit_plan projects a typed plan
  -> interrupt() persists the pause
  -> API streams a plan event and closes at interrupt
```

The plan phase is allowed to be synchronous because it ends quickly at the gate. The browser watches it over SSE, but the artifact that matters is the checkpoint, which now contains state plus a pending interrupt payload.

The `submit_plan` tool is deliberately split by concern:

- The plan's step structure is derived from the agent's `write_todos` state.
- The resolved entities arrive as an explicit `entities` tool argument.
- The gate sanitizes those entities and persists them to `state["entity_groups"]`.

So the model decides what the plan says, and code decides what shape is saved and approved.

## Phase 2: approval stages intent, then queues work

In the production path, the approval request does not run research.

```text
POST /deep/{thread_id}/approve/async
  -> read pending interrupt from checkpoint
  -> validate owner, plan, and interrupt
  -> take the resume claim CLAIM#{thread_id} (a second click gets 409)
  -> stage the decision as a pending write on the RESUME channel
  -> put run-state: status = queued
  -> enqueue SQS FIFO message, MessageGroupId = thread_id (content-based dedup on)
  -> return 202 queued
```

The staging line is, roughly, `await saver.aput_writes(paused_config, [(RESUME, {"type": "approve"})], task_id=NULL_TASK_ID)`. It attaches a write on LangGraph's `RESUME` channel to the paused checkpoint, so the paused `interrupt()` can consume it later. It is not a normal state field, so neither `LastValue` nor a reducer applies. This relies on how LangGraph stores pending writes rather than on a documented API, which is why [Step 7](step-7-queue-and-worker-execution.md#persist-intent-before-you-enqueue) pins the LangGraph version.

The write order is the contract:

```text
checkpoint resume decision -> run-state queued -> queue message
```

A queue message can be re-sent. A human approval decision cannot be reconstructed safely after the fact, so it is written first.

An earlier design had the approve request itself stream execution synchronously in the HTTP response. That helped with local testing but was never the production target. The production path returns `202 queued` and lets a separate background worker own the long run.

## Phase 3: the worker resumes with no input

When the worker receives the FIFO message, it already has everything it needs.

```text
SQS receive
  -> stamp attempt/receive count into run-state
  -> acquire the worker run lock lock#{thread_id}
  -> compile graph with a lease-extending saver
  -> agent.astream_events(None, config)
  -> curate raw events into StreamEnvelope
  -> write terminal run-state
  -> release lock
  -> delete SQS message last
```

The `None` is deliberate. Approval was already staged in the checkpoint as a pending resume write. LangGraph reloads the checkpoint and re-runs the paused node from the top, and this time `interrupt()` returns the staged value instead of pausing.

Two different locks appear on this path. The API takes the resume claim, `CLAIM#{thread_id}` in the checkpoint table, so two approve clicks cannot both stage a decision. The worker takes its run lock, `lock#{thread_id}` in the event table next to run-state, so two workers cannot run one thread at once, and releases it before deleting the message. [Step 6](step-6-distributed-locks.md) builds both.

Deleting the SQS message is last because loss is worse than duplication. If the worker crashes before terminal status, the message redelivers and another worker resumes from the checkpoint. If a message keeps killing workers, the final permitted attempt sets the run to `failed`. An attempt that dies too hard to write anything sends the message to a dead-letter queue, and an operator is paged ([Step 7](step-7-queue-and-worker-execution.md#a-message-that-keeps-failing)).

**Principle · Make Operations Idempotent.** The design asks of each record what happens if it is written twice. The queue redelivers, so the worker resumes from the checkpoint instead of starting over, and crash recovery re-runs at most the super-step that was in flight ([Step 7](step-7-queue-and-worker-execution.md#crash-recovery-re-runs-one-super-step)). That re-run is not free: model and tool calls inside the unfinished nodes run again. The approval is written before the message, so a message sent again points at the same staged decision. The event log keys each line so a replayed step does not show twice ([Step 7a](step-7a-event-feed-and-idempotency.md)).

## Phase 4: the browser tails a projection

The frontend should never consume raw LangGraph or DeepAgents events. Those are framework internals. The UI gets a curated `StreamEnvelope`.

The two phases use different streaming paths:

```text
PLAN PHASE
──────────
  Browser ←── SSE ←── API (curator runs here, inline)

RESEARCH PHASE
──────────────
  Worker (curator runs here)
      │
      │  writes curated events
      ▼
  DynamoDB event log
  (one row per event, keyed by thread_id + seq)
      │
      │  API polls: "give me rows where seq > the browser's Last-Event-ID"
      ▼
  API SSE tail endpoint
      │
      ▼
  Browser
```

During research, **the API and the worker never talk to each other directly.** The worker writes to the event log. The API reads from it. The browser's `Last-Event-ID` header is the cursor. If the browser reconnects after a network blip, it sends the last `seq` it saw, and the API picks up from there.

??? tip "New to this? Resuming a feed from a cursor"
    A cursor is the position of the last item a reader saw. The reader sends it back on reconnect, and the server returns only what came after. A cursor alone does not stop a replayed step from showing twice, because replayed lines get new `seq` values. [Step 7a](step-7a-event-feed-and-idempotency.md) adds an idempotency key for that.

    === "Python"

        ```python
        log = [{"seq": n, "text": f"step {n}"} for n in range(1, 6)]

        def tail(log, after):
            return [e for e in log if e["seq"] > after]

        seen = tail(log, after=0)[:2]          # the connection drops after 2 events
        cursor = seen[-1]["seq"]               # what Last-Event-ID carries
        rest = tail(log, after=cursor)
        print(cursor, [e["seq"] for e in rest])
        ```

        This prints `2 [3, 4, 5]`.

    === "JavaScript"

        ```javascript
        const log = [1, 2, 3, 4, 5].map((n) => ({ seq: n, text: `step ${n}` }));

        function tail(log, after) {
          return log.filter((e) => e.seq > after);
        }

        const seen = tail(log, 0).slice(0, 2); // the connection drops after 2 events
        const cursor = seen[seen.length - 1].seq; // what Last-Event-ID carries
        const rest = tail(log, cursor);
        console.log(cursor, rest.map((e) => e.seq));
        ```

        This prints `2 [ 3, 4, 5 ]`. In a browser, `EventSource` sends the last id for you as the `Last-Event-ID` header when it reconnects.

The stream ends when run-state says so, not when a final event arrives. On each poll the API also reads run-state:

```text
status is completed or failed   send a terminal frame, close the stream
any other status                keep tailing the event log
```

```python
if run.status in ("completed", "failed"):
    yield terminal_frame(run.status)
    return
```

Do not rely only on a final `done` event, because a crashed worker never writes one. Run-state can still be set to `failed` by the worker's final attempt, and the browser stops with a reason the user can read.

## The tools the orchestrator could call

Most pages in this series use one `query_source` tool to keep examples short. In production the orchestrator had seven allowed tools, with two retrieval tools where the examples have one (renamed here):

```text
write_todos
submit_plan
query_internal_data
query_provider_data
run_analysis
rebuild_artifacts
read_file
```

Middleware filters each model request down to this list, so a default tool the framework adds, such as `task` for starting a subagent, is never offered ([Step 8](step-8-orchestrator-prompt.md#what-code-enforces-and-what-it-does-not)).

## The whole run

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant C as Checkpoint
    participant R as Run-state
    participant Q as SQS FIFO
    participant W as Worker
    participant E as Event log

    B->>A: Ask deep question
    A->>C: Run plan phase and interrupt
    A-->>B: SSE plan + interrupt
    B->>A: Approve interrupt_id
    A->>C: Take resume claim, stage pending resume decision
    A->>R: status = queued
    A->>Q: enqueue {thread_id, run_id}
    A-->>B: 202 queued
    W->>Q: receive message
    W->>R: status = running/retrying
    W->>R: acquire lock#thread_id
    W->>C: resume with None
    W->>E: write curated events
    B->>A: Open research SSE
    A->>E: tail from Last-Event-ID
    A-->>B: StreamEnvelope events
    W->>R: status = completed/failed
    W->>R: release lock
    W->>Q: delete message last
```

The rest of the series zooms into each box: state, context, approval, identifiers, streams, locks, queue execution and prompt design, and the two capstones collect the mistakes made at each.

---

!!! check "You should now understand"
    - Why production approval queues work instead of streaming execution inside the approval request
    - Why the resume decision lives in checkpoint pending writes, not in ordinary state
    - Why the worker resumes with `None`
    - Why checkpoints, run-state, queue messages, and event logs are separate records
    - Why raw framework events are curated before the frontend sees them

??? question "Try this"
    **A worker writes `completed` to run-state and dies before deleting the queue message. The message comes back. What does the next worker do?**

    ??? success "Answer"
        It runs the same pickup and resumes from the checkpoint with `None`. The checkpoint already sits at the end of the graph, so nothing runs again. It writes `completed` a second time, which changes nothing, and deletes the message.
