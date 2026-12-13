---
summary: "Our worker's first job ran fine and its second died with \"Event loop is closed\". Once work moves to a worker, the worker process is the thing that lives for days, and everything it caches has to match that."
---

# Step 7 · Queue and worker execution

> **Read first if new to you:** [Primer 5](primer-5-async-python.md) async Python · [Primer 7](primer-7-processes-replicas-and-races.md) replicas and races · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

Our worker ran its first job perfectly. The second job died on its first model call with `Event loop is closed`.

Each job called `asyncio.run()`, which creates a fresh event loop and closes it when the job ends. The HTTP client was cached so jobs could reuse its connections, but an async client's connections belong to the event loop they were first used on. On the second job, the cached client still pointed at the first job's loop, which was already closed.

The same caching had worked in the API. A web server runs one loop for its whole life, so a cached client always matched the loop it ran on. The worker broke that by giving each job its own loop. Once approved work moves out of the API and onto a worker, **the worker process is the long-lived thing, and anything it caches has to live exactly as long as the process does.** This page builds that worker.

> **Design question:** [What happens when it crashes halfway?](ch2-designing-a-deep-agent.md#crash-halfway) · **Principles:** Encode Lessons in Structure, Separate Before Serializing Shared State, Make Operations Idempotent

!!! note "Before you read"
    This page assembles pieces taught earlier. Skim the linked section first if any is hazy.

    - **The staged resume decision.** Approval is written into the checkpoint before anything is queued, so a worker can resume with no input. Shown end to end in [Chapter 3](ch3-architecture-and-flow.md), built in [Step 3](step-3-planning-and-human-approval.md).
    - **SQS FIFO behavior.** Message groups, the visibility timeout, and redelivery after silence. Taught in the [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md).
    - **The lease and the zombie.** A lock that expires unless renewed, and a stalled worker that wakes after losing it. Taught in [Step 6](step-6-distributed-locks.md).

## Where the run executes

A long agent run should survive a worker crash, a deploy, and a client that closes its laptop. So the run cannot live in one process's memory. It lives in durable storage, and any process can rebuild it from there.

| Option | What it costs |
| --- | --- |
| A background task in the API process ([Step 5](step-5-streaming-and-background-work.md)) | Nothing to run. The task dies with the process on a deploy or crash, and nothing retries it. |
| A queue and a separate worker (chosen) | You run the queue, the worker, a run-state record and the pickup sequence on this page. |
| A managed agent server | LangGraph's Agent Server creates runs on a thread and executes them in the background, with the `multitask_strategy` from Step 6 deciding what a second run on the same thread does. You take its storage and its run model. |

## One event loop per process

A worker that calls `asyncio.run()` per job gets a new loop for every job and closes the old one. Any async client cached across jobs is then bound to a closed loop. There are three ways out:

- **Build a new client per job.** Simple, and every job throws away its connection pool.
- **Make the whole worker one async program.** Call `asyncio.run(main())` once, and poll the queue inside it. This means rewriting a synchronous worker.
- **Keep the synchronous handler and give it one loop for the life of the process.** This is what we did: one process-lifetime `asyncio.Runner` (in the standard library since Python 3.11), with pooled clients closed at shutdown.

```python
runner = asyncio.Runner()          # one loop for the whole worker process

def handle(message):
    runner.run(run_job(message))   # every job shares the loop and its clients

def shutdown():
    runner.run(close_clients())
    runner.close()
```

This fits a worker that handles one message at a time from one thread. `asyncio.Runner` is not thread-safe, so a worker that takes several messages in parallel needs one async main program instead.

The fix did not stop at the runner. The cached clients now remember, by weak reference, the loop that created them. If a job ever runs on a different loop, they raise a named error that says a per-job loop is back, instead of the vague `Event loop is closed` on some later call.

**Principle · Encode Lessons in Structure.** A lesson is a mistake you have already made once. The principle says to keep the rule that prevents it in code that runs, not in text someone has to remember.

- **The mistake:** each job called `asyncio.run()`, and the cached client failed on the next job with `Event loop is closed`.
- **Where the rule lived:** nowhere. A loop per job was the design, and the API's single long-lived loop had hidden the problem.
- **Where it lives now:** one runner for the process, and cached clients that remember the loop that created them. Used on a different loop, a client raises an error that names the per-job loop, instead of the vague `Event loop is closed` on some later call.

```python
asyncio.run(run_job(message))   # before: a new loop per job
runner.run(run_job(message))    # after: one loop for the process
```

??? tip "New to this? Event loops and the objects bound to them"

    An **event loop** runs your async code: it switches between tasks whenever one `await`s. Async objects that wait on things, such as a connection pool, an `asyncio.Event` or a lock, attach to the loop that first uses them. Python can run many loops in one process, one after another, so an object cached from an old loop can outlive it. Node.js runs exactly one loop for the whole process, so this bug cannot happen there.

    === "Python"

        ```python
        import asyncio

        ready = asyncio.Event()             # cached across jobs, like a pooled async client

        async def job(n):
            asyncio.get_running_loop().call_soon(ready.set)
            await ready.wait()              # first wait binds `ready` to the running loop
            ready.clear()
            return f"job {n} ok"

        # One loop per job: the second job runs on a new loop
        for n in (1, 2):
            try:
                print(asyncio.run(job(n)))
            except RuntimeError:
                print(f"job {n} failed: bound to a different event loop")

        # One loop for the whole process
        ready = asyncio.Event()
        with asyncio.Runner() as runner:
            for n in (1, 2):
                print(runner.run(job(n)))   # job 1 ok, job 2 ok
        ```

    === "JavaScript"

        ```javascript
        // Node runs one event loop for the whole process, so there is
        // no per-job loop to close, and a client cached across jobs keeps working.
        import { Agent } from "node:http";

        const agent = new Agent({ keepAlive: true }); // a pooled client, created once

        async function job(n) {
          await new Promise((r) => setImmediate(r)); // some async work
          return `job ${n} ok`;
        }

        for (const n of [1, 2]) console.log(await job(n)); // job 1 ok, job 2 ok
        agent.destroy(); // close the pool at shutdown
        ```

## Checkpoints and the feed are written separately

The worker writes two kinds of record:

- **Checkpoints** are the graph's state, written by the framework's saver after every super-step. They exist for resume, and they are the source of truth.
- **Events** are human-readable feed lines written by your own code for the user's progress view.

```text
worker executes graph
  ├── saver.aput()  -> checkpoints table   (state, for resume)
  └── emitter       -> events table         (feed lines, for the UI)
```

The emitter catches and logs its own errors. A failed feed write then makes the feed go quiet while the run keeps executing. A failed checkpoint write has no such catch, and it fails the run.

## One worker per thread, from the queue

Two runs on the same conversation must not execute concurrently, or they corrupt each other's state. A FIFO queue with a per-thread group id will not deliver a second message for a group while one is still in flight, so most of that guarantee comes from the queue instead of a lock you maintain.

```text
approve -> enqueue {thread_id, run_id}, group_id = thread_id
queue delivers at most one in-flight message per group
different threads (groups) still run in parallel
```

The FIFO group is not the whole story. If a run outlives the message's visibility timeout, the queue can hand the same message to a second worker, which is why the run lock from Step 6 still backs it.

**Principle · Separate Before Serializing Shared State.** Remove the sharing first, and serialize only what is still shared. Partitioning by thread keeps different conversations fully parallel, and only messages for the same conversation wait in line.

## Persist intent before you enqueue

At the approval boundary, write durable state first and send the message last:

```python
# 1. stage the approval decision in the checkpoint
persist_resume_decision(thread_id, {"type": "approve"})

# 2. write a run-state record so the run exists before a worker touches it
put_run_state(thread_id, status="queued", run_id=run_id)

# 3. enqueue a small pointer, not the state
send_message({"thread_id": thread_id, "run_id": run_id}, group_id=thread_id)
```

A lost message can be sent again, but a lost approval cannot be rebuilt. So the message is only a pointer, and the real state, including the pending resume decision, is already in the checkpoint. Sending a pointer instead of the payload is the **claim check** pattern.

Writing state before the message is the ordering half of the **transactional outbox** pattern. In our system, a run left in `queued` after a failed send is sent again. Steps 1 and 2 are still two separate writes, so this is not a full outbox: a crash between them leaves an approval staged with no run record. What the order does guarantee is that no message ever points at a run that was not approved. A double-clicked approve never reaches step 1 twice, because the claim from [Step 6](step-6-distributed-locks.md) turns the second click away.

The approval is not a normal state field. It is staged in LangGraph's pending-writes area, so the paused `interrupt()` consumes it on resume. That relies on how LangGraph stores pending writes rather than on a documented API, so pin your LangGraph version and test resume after every upgrade.

## The run-state record

One row per thread, keyed `run#{thread_id}` in the events table, holding the current run's `run_id`. A redelivery updates the same row, and so does the thread's next run. Every part of the system can read it:

| Field | Meaning |
| --- | --- |
| `thread_id` | Which conversation |
| `run_id` | Which run |
| `status` | `queued`, `running`, `retrying`, `completed` or `failed` |
| `receive_count` | How many times the queue has delivered this run's message |
| `reason` | Filled in on failure, shown to the user |

The API writes `queued`. The worker writes `running` on its first delivery and `retrying` on later ones, then `completed` or `failed` at the end.

The stream reader checks `status` on every poll and closes the stream on `completed` or `failed`. It does not wait for a "done" event, because a crashed worker never writes one, and the user would watch a spinner forever.

## The pickup sequence

You can derive what a worker must do on receiving a message by starting from the obvious version and asking, at each line, what breaks if the worker dies there or if a second worker holds the same message.

```text
receive message
run the graph
delete message
```

Go down it one question at a time:

1. **How many times has this run been tried? (stamp)** The queue knows, through `ApproximateReceiveCount`, but it tells only whoever receives the message. The API and the user never do. So the worker copies the count onto the run-state record, where the stream reader and a person can see it.
2. **Could a second worker be running this thread right now? (lock)** Yes. If the first worker is slow and the visibility timeout lapses, the queue hands the same message to another worker ([Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md#five-sqs-fifo-behaviors)). So the worker takes the run lock before touching the graph, and a worker that cannot get it stops.
3. **Where do this worker's feed lines go? (seed)** A previous attempt may already have written lines 1 to 40. If this worker starts counting at 1, its lines collide with the old ones. So it reads the highest `seq` written for the thread and counts on from there.
4. **What keeps the message and the lock from expiring during a forty-minute run? (wrap, renew)** Both have deadlines shorter than the run. Something has to push them forward, but only while the run is making progress. So the worker wraps the checkpoint saver so that every checkpoint write renews the lock and extends the message's visibility (the next section), and it renews once more right before the run starts.
5. **What input does the graph get? (run)** None. The approval is already staged in the checkpoint, so the worker passes `None`, and the paused node re-runs from the top with `interrupt()` returning the staged value.
6. **When is the message deleted? (after the run)** Last, after the final run-state write. Deleting earlier means a crash in between loses the run. Deleting last means a crash in between replays a finished run, and [Chapter 3](ch3-architecture-and-flow.md#the-four-durable-records) shows why that replay is harmless.

The words in brackets name the steps of the fixed sequence that runs before the graph does:

```text
1. stamp   copy the queue's receive count onto the run-state record
2. lock    conditional-put a fresh lease token for this thread
3. seed    read max(seq) for this thread's events
4. wrap    compile the graph with a lease-extending saver
5. renew   push the lease expiry forward
6. run     call agent.astream_events(None, config)
```

After the run come the last three: write `completed` or `failed`, release the lock, and delete the message.

The order has one cost. The stamp comes before the lock, so a duplicate worker that then fails to take the lock has already written its receive count and its `running` or `retrying` status onto the row the live run uses.

## Heartbeat on progress, not on a clock

The worker must keep proving it is alive, or the queue redelivers the message to a second worker. A wall-clock timer would keep a stuck process looking healthy. Instead, the heartbeat rides on the checkpoint write, which only happens when the run makes progress.

```python
class LeaseExtendingSaver(BaseCheckpointSaver):
    """Every checkpoint write also renews the lock and the message's visibility."""

    def __init__(self, inner, heartbeat):
        self._inner = inner
        self._heartbeat = heartbeat   # async: renew the lock, extend queue visibility

    async def aput(self, config, checkpoint, metadata, new_versions):
        result = await self._inner.aput(config, checkpoint, metadata, new_versions)
        try:
            await self._heartbeat()
        except LostClaim:
            raise                     # another worker owns the run now: stop
        except TransientError:
            logger.warning("heartbeat failed; next checkpoint will retry")
        return result

    # aput_writes, aget_tuple, alist delegate to self._inner unchanged
```

The worker runs the graph with `astream_events`, which uses the saver's async methods, so the heartbeat belongs in `aput`, not `put`. It also depends on LangGraph's `durability` setting. With `"exit"`, the saver writes only when the run ends, so the heartbeat never fires mid-run. It needs `"sync"` or `"async"`. A failed lock renewal means the run was replaced and must stop, as [Step 6](step-6-distributed-locks.md#the-lease-must-be-short-the-work-is-long) explains. Only a transient error is safe to skip until the next checkpoint.

Size the visibility timeout from the longest gap between checkpoints. LangGraph checkpoints once per super-step, and one super-step can contain several model calls, their retries (two 300-second timeouts in the retry story below), or a subagent that runs for minutes. SQS limits how long one received message can stay hidden to 12 hours from when it was received, and extending the timeout does not reset that. A run that could take longer than 12 hours needs to be split across messages. Do not add a heartbeat in the middle of a step; it would keep a stuck worker alive.

## Crash recovery re-runs one super-step

When a worker dies mid-run, the heartbeat stops, the visibility timeout lapses, and the queue redelivers the message with a higher receive count. The next worker runs the same pickup sequence and resumes from the last checkpoint.

Nodes that finished in the interrupted super-step keep their pending writes and do not run again. Nodes that had not finished run again from the top, with every model and tool call inside them. The feed lines they emit again get new `seq` values but the same idempotency keys, so the reader shows each one once. [Step 7a](step-7a-event-feed-and-idempotency.md) builds the feed and its keys.

**Principle · Make Operations Idempotent.** Ask "what if this runs twice?" and "what if the last run crashed at every possible point?" The pickup sequence answers both. A redelivered message reloads the same checkpoint, re-runs only the unfinished part of one super-step, and its repeated feed lines collapse on their idempotency keys. What it does not make safe is the work inside a re-run node. A model call made twice costs twice, and a tool that changes something outside the system changes it twice unless the tool itself carries an idempotency key.

### How Pi Durable handles the same crash

[Pi Durable](https://github.com/earendil-works/pi/tree/main/packages/durable), an experimental durable agent harness that this agent does not use (its README warns the API changes without notice), makes the last point a per-tool decision. Its README says each tool call's "intent is committed before `execute()` runs. If the process dies mid-call, the tool reruns on reopen only when it is declared `replay: "safe"`; otherwise the model gets an `interrupted` error result with the output committed so far."

| Question | This worker, on LangGraph | Pi Durable |
| --- | --- | --- |
| What re-runs after a crash? | Every node that had not finished in the super-step, with all its calls | Only tools declared replay-safe. Any other cut-off call becomes an error result the model can read and work around |
| What does the cap count? | Queue deliveries of the whole run, three before the dead-letter queue, however far each one got | Restarts per task, "until the count reaches `settings.restartLimit` (default 5...)", and "a new state the task commits starts the count over". A capped tool call ends as an error result rather than ending the run. Model requests are counted separately, as retries |
| Is a deploy a crash? | Yes. A killed worker uses up a delivery | A graceful close is not: "A close is not a crash: a request it stopped is sent again". A killed process is |

The difference that matters is where the answer to "is this safe to run twice?" lives. Here it lives in each tool's own code, invisible to the worker. In Pi Durable it is declared on the tool, and an undeclared tool is never re-run blindly. The declaration is still the tool author's promise. The README adds that "a replay-safe tool with external effects still needs its own idempotency". If you build on LangGraph, you can get part of that by having a tool with outside effects write its own intent record before acting and check it on entry.

## Retry only what never started

A redelivered message retries the whole run. Inside the run, each model or tool call has its own retries, and those need a rule too.

Ours classified httpx's `ReadTimeout` as retryable, with a 300-second read timeout. A model call that waited 300 seconds without receiving data was sent again and waited another 300, and the two attempts burned 600 seconds on work that had no reason to go faster the second time.

A `ReadTimeout` means the request was sent and the server stopped sending data back for longer than the timeout. The server may still be working on it, or may have finished. For a model call, a second attempt asks the same slow question again and mostly doubles the wait. For a call that changes something, it can also run the change twice. The fix was to retry only failures that happen before the request is sent (`ConnectError`, `ConnectTimeout`) and responses that say the server refused the work (`429`, `503`), with jittered exponential backoff. By the same rule httpx's `PoolTimeout`, raised when no connection in the client's own pool frees up in time, is safe to retry, because nothing was sent. A `502` is weaker evidence: a gateway failed to get an answer from the server behind it, which may or may not have run the request. Retry it only for calls that change nothing, like a model call. Give the whole call a total time budget too, so retries cannot stack past the visibility timeout.

## A message that keeps failing

A message that kills every worker must not retry forever. Cap the delivery count. On the final permitted attempt, the worker wraps execution and, on failure, sets the run to `failed` with a reason the user can read. If that attempt dies too hard to write anything, the queue moves the message to a dead-letter queue, a depth alarm on it pages an operator, and the run's status stays where it was until someone acts. Until then the stream reader keeps waiting too, because no terminal status was written. That is the one case the status-based stop does not cover.

Deploys count against the cap. A deploy that kills a worker uses up one delivery, so a healthy long run that sits through three deploys can end up in the dead-letter queue. Drain workers before a deploy, or set the cap with deploys in mind.

## Guardrails

- Keep one event loop for the life of the worker process, and fail with a named error if a per-job loop comes back
- Let feed writes fail without failing the run
- Persist approval and run-state before enqueuing; enqueue only a pointer
- Renew on checkpoint writes, in the async saver path, and stop the run when a renewal is refused
- Size visibility timeouts from the longest super-step, retries included
- Terminate streams on durable status, never on an event a crash can skip
- Retry only calls that never reached the server, plus refusals, inside a total time budget
- Count deploys against the delivery cap

---

!!! check "You should now understand"
    - Why a worker's cached clients must live as long as its event loop, and that loop as long as the process
    - Why approved work is persisted before it is enqueued, and what that order does not guarantee
    - Why the heartbeat rides on checkpoint writes and must stop the run when the lock is lost
    - Why a crash re-runs the unfinished part of one super-step, not one call
    - Why retrying a `ReadTimeout` wasted time, and why a `PoolTimeout` is safe to retry
    - How each step of the pickup sequence answers one "what if the worker dies here?" question

??? question "Try this"
    **A teammate fixes the `Event loop is closed` error by creating a new HTTP client inside every job. It works. What did it cost, and what would you do instead?**

    ??? success "Answer"
        Every job now opens new connections and pays the connection setup again, because the pool is thrown away with each job. Keep one event loop for the life of the worker, with an `asyncio.Runner` or one async main program, cache the clients on that loop, and close them at shutdown. Add a check that fails with a clear error if a job ever runs on a different loop.

*Next: [Step 7a · The event feed and idempotency](step-7a-event-feed-and-idempotency.md). The run now survives a crash; make sure its progress frames still appear exactly once.*
