---
summary: "The frontend closes the stream the moment it sees the end event, and that cancels any save you placed after it. Start required work before the last frame."
---

# Step 5 · Streaming and background work

> **Read first if new to you:** [Primer 5](primer-5-async-python.md) async Python · [Primer 6](primer-6-http-browsers-and-streaming.md) HTTP and streaming.

> **Design question:** [Where does the human come in?](ch2-designing-a-deep-agent.md#where-the-human-comes-in) · **Principles:** Fix Root Causes, Test Behavior, Not Implementation

A run finishes. The server streams a final `end` event to the browser, then saves the turn to the database. Our frontend calls `EventSource.close()` the moment it receives `end`, which is the right thing for a client to do. That disconnect cancelled the server code that was about to save. The user saw the whole answer, the request returned `200 OK`, and the turn was missing from history.

Code review caught this before a release. A happy-path test would not have, because whether the save survives depends on timing: how fast the database answers, and how soon the disconnect reaches the server. A test that reads the stream to the end and then waits never closes early, so it never loses the race.

The mistake was letting the connection that shows progress decide whether the save finished. Required work has to be started, and owned, before the frame that tells the client it can leave.

## What happens on disconnect

[SSE (Server-Sent Events)](glossary.md#sse-server-sent-events) is a long-lived HTTP response that sends small text frames over time instead of one final body. On the server it is an async generator: it `yield`s frames, and between yields it `await`s. When the client disconnects, Starlette (and FastAPI, which uses it) cancels the response.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server generator
    participant D as Database
    S->>B: yield "event: token"
    S->>B: yield "event: end"
    B--xS: frontend closes the stream on 'end'
    Note over S,D: the response is cancelled
    S-xD: await save_to_database()  ✗ cancelled
```

Depending on timing, the save is cancelled before it starts, or it starts and is cancelled at its first database call, possibly after a partial write. Either way it does not finish.

```python
# BEFORE: the save races the client's disconnect
yield end_event
await save_to_database(...)
```

??? tip "New to this? Async generators and cancellation"

    A **generator** produces values one at a time with `yield`, and pauses after each one until someone asks for the next. An **async generator** can also `await` between yields. Code after a `yield` runs only if the consumer asks for another value. When the consumer stops, the generator is closed at the `yield` where it paused, and the code below it never runs.

    A streaming endpoint is an async generator, and the browser is its consumer. When the frontend closes the stream, the server stops asking for frames. A real server may already be running the code after the last `yield`; then it cancels it at its next `await` instead. Either way, a save placed there does not finish. Starting the save as its own task before the last `yield` takes it out of the generator's hands.

    === "Python"

        ```python
        import asyncio

        saved = []
        TASKS = set()

        async def save(turn):
            await asyncio.sleep(0.1)          # stands in for a database write
            saved.append(turn)

        async def stream(turn):
            yield "token"
            yield "end"
            await save(turn)                  # runs only if the client asks for more

        async def stream_fixed(turn):
            yield "token"
            task = asyncio.create_task(save(turn))   # started before "end"
            TASKS.add(task)                          # keep a strong reference
            task.add_done_callback(TASKS.discard)
            yield "end"

        async def client(frames):
            async for frame in frames:
                if frame == "end":
                    break                     # like EventSource.close() on "end"
            await frames.aclose()

        async def main():
            await client(stream("turn-1"))
            await client(stream_fixed("turn-2"))
            await asyncio.sleep(0.2)          # the server keeps running after the client leaves
            print(saved)                      # ['turn-2']

        asyncio.run(main())
        ```

    === "JavaScript"

        ```javascript
        const saved = [];
        const save = async (turn) => {
          await new Promise((r) => setTimeout(r, 100)); // stands in for a database write
          saved.push(turn);
        };

        async function* stream(turn) {
          yield "token";
          yield "end";
          await save(turn); // runs only if the client asks for more
        }

        async function* streamFixed(turn) {
          yield "token";
          save(turn).catch((err) => console.error("save failed", err)); // started before "end"
          yield "end";
        }

        async function client(frames) {
          for await (const frame of frames) {
            if (frame === "end") break; // like EventSource.close() on "end"
          }
        }

        await client(stream("turn-1"));
        await client(streamFixed("turn-2"));
        await new Promise((r) => setTimeout(r, 200));
        console.log(saved); // [ 'turn-2' ]
        ```

## Why nothing logged it

The cancellation reaches your code as `asyncio.CancelledError`. Since Python 3.8 it inherits from `BaseException`, not `Exception`, so the usual safety net does not see it:

```python
try:
    await save_to_database(...)
except Exception:      # does NOT catch CancelledError
    logger.error("save failed")
```

The exception propagates and the framework treats it as a normal disconnect, so it ends quietly. If the generator was closed at the `yield` instead, the save never ran and there is no exception inside it at all. To see the first case, catch the cancellation by name, log it and re-raise it:

```python
try:
    await save_to_database(...)
except asyncio.CancelledError:
    logger.warning("save cancelled by client disconnect")
    raise
```

That log line is useful while you hunt for the bug. It does not save the turn.

## The fix: own the work before the terminal frame

There are three places the required save can go:

| Where the save runs | What it costs |
| --- | --- |
| Await it, then yield `end` | The answer is already on screen, so the user only waits a little longer for the spinner to stop. Correct and simple when the write is fast. |
| Start it as a background task, then yield `end` | `end` goes out at once and the save no longer depends on the browser. It still lives in this server process, so a crash or deploy in the middle of it loses it. |
| Hand the whole run to a worker that owns it | Neither the browser nor the API process decides whether the work finishes. It needs a queue, a worker and a run record. |

The first two rows both fix this bug. The streaming path in this series uses the second, which is what shipped. Deep runs, which last minutes and must survive restarts, move to the third in [Step 7](step-7-queue-and-worker-execution.md).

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

The set matters. The event loop keeps only a weak reference to a task, and Python's `asyncio.create_task` documentation warns that a task with no other reference can disappear mid-execution. The set holds it until it finishes, and the done callback removes it. The task can still fail, so `save_turn` logs its own errors.

This fix covers only the window after `end`. If the user closes the tab mid-answer, the disconnect cancels `run_graph()` and the generator before `end` exists, and nothing is saved on this path. Runs where that matters belong on a worker.

LangGraph's Agent Server makes the same separation a setting. A streamed run's `on_disconnect` option defaults to `continue`, so the run keeps going on the server after the client leaves. A client can rejoin and replay what it missed only if the run was created with `stream_resumable` on. A generator you write yourself in FastAPI gets the opposite default: the framework cancels it.

**Principle · Fix Root Causes.** Trace the symptom to the first place the system went wrong and fix it there. A retry or a longer client timeout would shrink the race. The root cause was that the connection decided whether the save finished, and the fix takes that decision away from it.

## Test it with a forced disconnect

```text
1. Start the app on a real server, not an in-process test client.
2. Open the stream with a raw HTTP client.
3. Read until the end event, then close the socket immediately.
4. Poll the turn history, with a timeout, until the turn appears.
```

Step 4 polls because the save is now asynchronous; asserting right after the disconnect would fail even when the fix works. An in-process test client may not deliver the disconnect the way a real server does, so the test needs real sockets.

The assertion is on what a user would see next time: the turn is in history. It does not check that `create_task` was called, so the test still passes if the save later moves to a worker.

**Principle · Test Behavior, Not Implementation.** Assert what the code's users can observe. A happy-path test only checks the order the code happens to run in, and this bug lives in the order.

## Guardrails

- Never place a required write after a terminal `yield`; start it before, as an owned task
- Hold a strong reference to every background task until it finishes, and log its failures inside it
- Detach only work that must finish; let everything else cancel with the stream
- Remember `CancelledError` is a `BaseException`; `except Exception` will not see it
- Test with a real early disconnect, and poll for the result

---

!!! check "You should now understand"
    - Why an `await` after a terminal `yield` races the client's disconnect
    - Why `CancelledError` escapes `except Exception`, and why that left no log
    - Why the background task fixes only the window after `end`
    - Why the disconnect test needs a real server and a polling assertion

??? question "Try this"
    **You move the save before `yield end` as a plain `await`. A teammate says the user now waits for the database. Is that a real problem?**

    ??? success "Answer"
        Usually not. The tokens are already on screen, so the user waits only for the spinner to stop. It is a correct fix when the write is fast. The background task is worth it when the write is slow, and a worker is worth it when the save must survive a crash or a deploy.

*Next: [Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md), the two AWS primitives that Step 6's lock and Step 7's queue are built from.*
