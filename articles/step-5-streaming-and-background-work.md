---
summary: "The frontend closes the stream the moment it sees the end event, and that cancels any save you placed after it. And a stream with no end event isn't always a dropped connection. Both halves of the terminal-frame contract."
---

# Step 5 · Streaming and background work

> **Read first if new to you:** [Primer 5](primer-5-async-python.md) async Python · [Primer 6](primer-6-http-browsers-and-streaming.md) HTTP and streaming.

> **Design question:** [Where does the human come in?](ch2-designing-a-deep-agent.md#where-the-human-comes-in) · **Principles:** Fix Root Causes, Test Behavior, Not Implementation

A run finishes. The server streams a final `end` event to the browser, then saves the turn to the database. Our frontend calls `EventSource.close()` the moment it receives `end`, which is the right thing for a client to do. That disconnect cancelled the server code that was about to save. The user saw the whole answer, the request returned `200 OK`, and the turn was missing from history.

Code review caught this before a release. A happy-path test would not have, because whether the save survives depends on timing: how fast the database answers, and how soon the disconnect reaches the server. A test that reads the stream to the end and then waits never closes early, so it never loses the race.

The mistake was letting the connection that shows progress decide whether the save finished. Required work has to be started, and owned, before the frame that tells the client it can leave.

The browser had the mirror-image bug, covered [at the end](#the-clients-half-a-missing-end-isnt-always-a-drop): it read a stream with no `end` as a dropped connection.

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

This fix covers only the window after `end`. A tab closed mid-answer is a separate case. In the first version that disconnect cancelled `run_graph()` before `end` existed, and nothing was saved. Quick mode now keeps running when the browser closes, and the reattach described below lets the user pick the turn back up.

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

## The client's half: a missing `end` isn't always a drop

The bug above was the server relying on the connection after `end`. The same week, the frontend shipped a bug from the other side: it read a missing `end` as proof that the connection had dropped.

**The mistake.** The frontend added **reattach**. If you close the tab mid-answer and come back, the browser reconnects to the running turn and keeps showing it. To decide when to reattach, it asked one question: *did my stream end with an `end` frame, or was it cut off?*

Two paths acted on that answer. The sketch is pseudocode; the real code lives in the browser's chat store.

```python
def on_stream_closed():
    if not bubble.finished:          # no `end` arrived: "the connection dropped"
        reattach()                   # also reloads history

def on_queue_check():
    if not turn.answered:            # the turn never finished, so refresh it
        reload_history()

def reload_history():
    state["messages"] = server.get_history(chat_id)   # replaces the list, doesn't merge
```

That rule is true for quick answers, which always finish with `end`. It is false for deep mode at the plan gate. There the server sends an `interrupt` frame and closes the stream **on purpose, with no `end`**, because the real work starts later, after the user clicks Approve ([Step 3](step-3-planning-and-human-approval.md#the-pause-primitive-interrupt)).

| Mode | How its stream finishes |
| --- | --- |
| Quick | Always with an `end` frame |
| Deep, at the plan gate | An `interrupt` frame, then the stream closes. No `end`. |

**What broke.** The chat went blank right after the plan appeared. Only the user's question stayed on screen. Step through it:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">+0 s · the question</span>
      <div class="scrubber-caption">The user asks a deep question. The browser holds the question in its state; React draws the screen from that list.</div>
      <pre class="scrubber-item">state["messages"] = [question]</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">+14 s · the gate</span>
      <div class="scrubber-caption">The server streams status, then the plan, then interrupt, and closes the stream on purpose. The plan card appears.</div>
      <pre class="scrubber-item">frames: status → plan → interrupt → (stream closes, no "end")
state["messages"] = [question, plan card]   <span class="ok">← correct so far</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">+14 s · the wrong conclusion</span>
      <div class="scrubber-caption">The close handler asks one question. For deep mode at the gate the answer is "no" by design, but the handler reads it as a dropped connection.</div>
      <pre class="scrubber-item">got an "end" frame?   no
conclusion: "the connection dropped"   <span class="bad">✗ wrong</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">+14 s · reattach and reload</span>
      <div class="scrubber-caption">It reattaches, marks history stale, and reloads history from the server. At the gate, the server's history holds only the question: the plan card isn't saved as a message, and the report is saved only when it's done.</div>
      <pre class="scrubber-item">GET /chat/{id}/stream     reattach
GET /chats/{id}           history reload ×2
server history = [question]   <span class="warn">← no plan yet</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">+14 s · the list is replaced</span>
      <div class="scrubber-caption">The reload replaces the list instead of merging into it. The plan card leaves the list, so it leaves the screen.</div>
      <pre class="scrubber-item">state["messages"] = [question]   <span class="bad">✗ plan card wiped</span>
screen: only the question</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">later · the backend was fine</span>
      <div class="scrubber-caption">The user went Home, reopened the chat (which brought the plan back) and approved it. The worker ran and finished normally. Every server log said success; the frontend had simply thrown away what it was showing.</div>
      <pre class="scrubber-item">worker: run finished   <span class="ok">← backend worked</span>
frontend: reattach + 2 history reloads in the same second   <span class="warn">← where the bug was</span></pre>
    </div>
  </div>
</div>

The reattach change had tests, and they passed. They covered quick chats, the only mode where "no `end`" always means a drop.

**The choice.** Fix the first wrong step. The quick patch would have stopped the history reload from wiping messages. But the reload was only the last step. The first wrong step was deciding "dropped" at all. So the fix teaches the client that `interrupt` is a proper finish too:

```python
def on_interrupt(frame):
    show_plan_card(frame)
    bubble.finished = True           # stops the reattach
    turn.answered = True             # stops the queue check's reload
```

In the real code that was two small changes in the chat store. On `interrupt`, mark the plan bubble as finished drawing, which stops the reattach. Also mark the turn answered, which stops a history reload that the next queue check would otherwise trigger on its own.

A review comment found a second path. A message sent while another is running waits in a queue and runs on the same connection, and that queued turn got fresh handlers without the fix. So the fix became a wrapper applied to **every** turn's handlers:

```python
def ends_at_gate(handlers):
    original = handlers.on_interrupt
    def on_interrupt(frame):
        original(frame)
        bubble.finished = True
        turn.answered = True
    handlers.on_interrupt = on_interrupt
    return handlers
```

Two new tests render the real plan card and click the real Approve button: one for a direct deep send, one for a queued deep turn. Each fails without its fix and passes with it.

**What it costs.** The client now has to know every frame that can legitimately end a stream. Add a third way to finish, such as a clarifying question that also pauses, and the same bug comes back unless that frame is added to the list. Naming the terminal frames in one place that server and client share would stop that.

Treating "no `end`" as an error is **inferring failure from absence**, and that is safe only when absence has exactly one cause. When code guesses from a missing signal, list every case where the signal is missing on purpose, and fix the guess itself. Patching what the guess set off leaves the wrong guess in place. The reload that replaces the list is worth fixing on its own too, because a real drop hits it as well and loses anything the server hasn't saved yet.

## Guardrails

- Never place a required write after a terminal `yield`; start it before, as an owned task
- Hold a strong reference to every background task until it finishes, and log its failures inside it
- Detach only work that must finish; let everything else cancel with the stream
- Remember `CancelledError` is a `BaseException`; `except Exception` will not see it
- Test with a real early disconnect, and poll for the result
- List every frame that may legitimately end a stream (`end`, `interrupt`) in one place the client and server share; treat only the rest as a drop
- When the client reloads from the server, merge or check what the snapshot can't hold yet; don't replace the list
- Test reattach logic in every mode, including a deep turn stopped at its gate and a queued turn

---

!!! check "You should now understand"
    - Why an `await` after a terminal `yield` races the client's disconnect
    - Why `CancelledError` escapes `except Exception`, and why that left no log
    - Why the background task fixes only the window after `end`
    - Why the disconnect test needs a real server and a polling assertion
    - Why a stream with no `end` frame isn't always a dropped connection, and why the fix belongs at the guess

??? question "Try this"
    **You move the save before `yield end` as a plain `await`. A teammate says the user now waits for the database. Is that a real problem?**

    ??? success "Answer"
        Usually not. The tokens are already on screen, so the user waits only for the spinner to stop. It is a correct fix when the write is fast. The background task is worth it when the write is slow, and a worker is worth it when the save must survive a crash or a deploy.

*Next: [Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md), the two AWS primitives that Step 6's lock and Step 7's queue are built from.*
