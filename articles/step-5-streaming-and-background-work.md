---
summary: "The browser closes the stream the moment it sees the end event, and that cancels any save you placed after it. Start required work before the last frame."
---

# Step 5 · Streaming and background work

> **Design question:** [Where does the human come in?](ch2-designing-a-deep-agent.md#where-the-human-comes-in) · **Principles:** Experience First, Fix Root Causes, Test Behavior, Not Implementation

An agent finishes a run. Your code streams a final `end` event to the browser, then saves the turn to the database. It works every time you test it, because you sit and watch the stream finish.

In production, the browser is not so patient. The moment it receives the `end` event, it closes the connection. That disconnect cancels your server code *before the save runs*. The user got their answer, the request returned `200 OK`, and the turn was never written to history. Nothing threw. Nothing logged. This is a [silent failure](glossary.md#transport-success-vs-semantic-success).

The browser did nothing wrong. Closing the stream on `end` is what a client should do. The mistake was letting the connection that shows progress decide whether the work finished. **Required work must outlive the HTTP connection showing its progress.**

**SSE (Server-Sent Events)** is a long-lived HTTP response where the server sends small text frames over time instead of one final body. It is how this agent streams progress to the browser.

## What happens on disconnect

[SSE](glossary.md#sse-server-sent-events) is a generator on the server: it `yield`s frames, and between yields it `await`s. When the browser closes the connection, the server framework (Starlette, FastAPI) cancels that generator at its **next `await`**.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server generator
    participant D as Database
    S->>B: yield "event: token"
    S->>B: yield "event: end"
    B--xS: closes connection on 'end'
    Note over S,D: next await is now cancelled
    S-xD: await save_to_database()  ✗ never runs
```

So any `await` placed *after* the terminal frame is a race against the client hanging up, and the client usually wins.

```python
# BEFORE: the save is cancelled before it starts
yield end_event
await save_to_database(...)   # the browser already left; this await never resolves
```

## The exception you will not catch

There is a second trap. When the framework cancels the generator, Python raises `asyncio.CancelledError`. Since Python 3.8 it inherits from `BaseException`, **not** `Exception`. So the usual safety net misses it entirely:

```python
try:
    await save_to_database(...)
except Exception:      # does NOT catch CancelledError
    logger.error("save failed")
```

The save is cancelled, the `except` never fires, and you have no log line telling you it happened. That is why this bug shipped: the one signal that would have shown it was swallowed by the language.

If a block must notice cancellation, catch it by name, log it, and re-raise it, so the cancellation still propagates:

```python
try:
    await save_to_database(...)
except asyncio.CancelledError:
    logger.warning("save cancelled by client disconnect")
    raise
```

**Principle · Fix Root Causes.** When the deciding fact took a deep dig, add the cheap signal that would have shown it at first look. A logged cancellation turns "the turn is missing from history" into one line in the logs.

## The fix: own the work before the terminal frame

There are three places the required save can go, and each moves the risk somewhere else:

| Where the save runs | What it costs |
| --- | --- |
| Await it, then yield `end` | The save is safe, but the user waits for the database before the answer finishes on screen. A slow write looks like a slow agent. |
| Start it as a background task, then yield `end` | The save no longer depends on the browser. It still lives in this server process, so a crash or deploy in the middle of it loses it. |
| Hand the whole run to a worker that owns it | Neither the browser nor the API process decides whether the work finishes. It needs a queue, a worker and a run record. |

The streaming path in this series uses the second row. Deep runs, which last minutes and survive restarts, move to the third in [Step 7](step-7-queue-and-worker-execution.md).

**Start required work before the terminal frame is yielded.**

```text
BROKEN                              FIXED
──────                              ─────

  server          browser             server          browser
    │                │                  │                │
    │ yield "end" ──▶│                  │ create_task(save) ← background task
    │                │ closes conn      │ yield "end" ──▶│
    │ await save()   │                  │                │ closes conn
    │    ↑ CANCELLED │                  │ (task runs on) │
    │ no log, turn   │                  │ save() ✓       │
    │ missing        │                  │                │
```

Start the required work as a detached background task, and hold a strong reference so it is not garbage-collected mid-flight.

```python
ACTIVE_BACKGROUND_TASKS: set[asyncio.Task] = set()

async def stream():
    async for event in run_graph():
        if event.type == "end":
            task = asyncio.create_task(save_turn(event.turn))
            ACTIVE_BACKGROUND_TASKS.add(task)
            task.add_done_callback(ACTIVE_BACKGROUND_TASKS.discard)
        yield encode_sse(event)
```

The set matters. The event loop keeps only a weak reference to a task, and Python's `asyncio.create_task` documentation warns that a task with no other reference can disappear mid-execution. The set holds it until it finishes, and the done callback removes it.

This does not make the save infallible. It changes the failure mode from *"a client disconnect cancels the save before it starts"* to *"a background task owns its own completion and its own logging."* The task now runs to completion whether or not the browser is still listening.

The standard name for this is **decoupling the work from the transport**: the connection carries progress, and something else owns completion. LangGraph's Agent Server builds it in as a setting. When you create a streamed run, its `on_disconnect` option is `continue` by default, so the run keeps going on the server after the client leaves, and a client can rejoin the run's stream later. A streaming generator you write yourself in FastAPI gets the opposite default: the framework cancels it.

**Principle · Experience First.** When implementation convenience conflicts with the user's experience, choose the experience. The browser should close the stream the moment the answer is done. The server adapts to that, not the other way round.

## Test it with a forced disconnect

The happy-path test never catches this bug. You have to hang up early.

```text
1. Open the stream.
2. Read until the first terminal event.
3. Close the client connection immediately.
4. Assert the database save still completes.
5. Assert lock release still happens, or is safely skipped by its token check.
```

The assertion is on what a user would see next time: the turn is in history. It does not check that `create_task` was called, so the test still passes if the save later moves to a worker.

**Principle · Test Behavior, Not Implementation.** Assert what the code's users can observe. A test that only follows the happy path asserts the order the code happens to run in, and this bug lives in the order.

## Guardrails

- Treat a client disconnect as a first-class cancellation path, not an edge case
- Never place a required write after a terminal `yield`; start it before, as an owned task
- Remember `CancelledError` is a `BaseException`; a bare `except Exception` will not see it
- Propagate cancellation through every task boundary you spawn
- Test with forced early disconnects, not only happy-path streams

---

!!! check "You should now understand"
    - Why SSE is a progress channel, not the source of truth for the run
    - Why an `await` after a terminal `yield` can be cancelled by browser disconnect
    - Why `CancelledError` escapes `except Exception`
    - Why required persistence should be owned before the terminal frame is yielded

??? question "Try this"
    **Your stream yields an `end` event and then awaits `save_turn()`. The frontend closes the EventSource immediately after receiving `end`. What is the silent failure?**

    ??? success "Answer"
        The server generator is cancelled at its next `await`, so `save_turn()` may never start. The user saw the answer and the stream ended cleanly, but history is missing. Start the required save as an owned background task before yielding the terminal frame, and test with a forced disconnect.

*Next: [Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md), the two AWS primitives that Step 6's lock and Step 7's queue are built from.*
