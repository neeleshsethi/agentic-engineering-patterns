---
summary: "Why agent servers are written with async and await, what the event loop does, and the three rules behind the async bugs in this series: never block the loop, keep a reference to every task, and remember that cancellation is not an ordinary exception."
---

# Primer 5 · Async Python

An agent spends most of its time waiting. A model call takes seconds, a database read takes milliseconds, and in both cases the program has nothing to do until the answer arrives. **Async** code lets one program start many of these waits and work on whichever finishes first, instead of standing idle through each one in turn.

[Primer 1](primer-1-javascript-for-python-programmers.md#promises-await-and-async-generators) showed the syntax in both languages. This page explains what runs it, and the mistakes that only show up in async code.

## `async def` and `await`

A function defined with `async def` is a **coroutine function**. Calling it does not run it. It returns a coroutine, a paused piece of work, and `await` runs that work and waits for its result. While a coroutine waits at an `await`, other coroutines can run.

The program that decides what runs next is the **event loop**. It works with **tasks**, coroutines it has been asked to run side by side. It runs one task until it reaches an `await` that has to wait, then switches to another that is ready. Only one task runs at any moment. The speed comes from overlapping the waiting, not from running code at the same time.

A plain `await` runs the coroutine inside the current task, so two `await`s in a row happen one after the other. To run work side by side you need several tasks. `asyncio.gather` makes them for you.

`asyncio.run(main())` creates an event loop, runs `main` until it finishes, and closes the loop.

=== "Python"

    ```python
    import asyncio, time

    async def call_model(name, seconds):
        await asyncio.sleep(seconds)        # stands in for waiting on the network
        return f"{name} done"

    async def main():
        start = time.perf_counter()
        a = await call_model("first", 1)
        b = await call_model("second", 1)
        print(a, b, f"{time.perf_counter() - start:.1f}s")   # 2.0s: one after the other

        start = time.perf_counter()
        a, b = await asyncio.gather(call_model("first", 1), call_model("second", 1))
        print(a, b, f"{time.perf_counter() - start:.1f}s")   # 1.0s: both at once

    asyncio.run(main())
    ```

=== "JavaScript"

    ```javascript
    const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

    async function callModel(name, ms) {
      await sleep(ms);                       // stands in for waiting on the network
      return `${name} done`;
    }

    let start = performance.now();
    const a = await callModel("first", 1000);
    const b = await callModel("second", 1000);
    console.log(a, b, `${((performance.now() - start) / 1000).toFixed(1)}s`);   // 2.0s

    start = performance.now();
    const [c, d] = await Promise.all([callModel("first", 1000), callModel("second", 1000)]);
    console.log(c, d, `${((performance.now() - start) / 1000).toFixed(1)}s`);   // 1.0s
    ```

`asyncio.gather` and `Promise.all` start several pieces of work and wait for all of them. JavaScript always has an event loop running, so it needs no `asyncio.run`.

## Rule 1: never block the loop

The event loop can switch only at an `await`. Ordinary code that takes a long time without awaiting, such as `time.sleep`, a large file read, a slow library that is not async, or a long calculation, holds the loop. Every other coroutine in the process stops until it finishes. In a web server, that means every other user's request stops too.

```python
import asyncio, time

start = time.perf_counter()

def now():
    return f"{time.perf_counter() - start:.1f}s"

async def tick():
    for i in range(3):
        print("tick", i, now())
        await asyncio.sleep(0.1)

def read_big_file():
    time.sleep(0.5)                    # ordinary code that does not await
    return "contents"

async def blocking():
    read_big_file()                    # freezes the event loop for 0.5s
    print("file read", now())

async def not_blocking():
    await asyncio.to_thread(read_big_file)   # runs in another thread
    print("file read", now())

async def main(reader):
    await asyncio.gather(tick(), reader())

asyncio.run(main(blocking))
start = time.perf_counter()
print("---")
asyncio.run(main(not_blocking))
```

```text
tick 0 0.0s
file read 0.5s
tick 1 0.5s
tick 2 0.6s
---
tick 0 0.0s
tick 1 0.1s
tick 2 0.2s
file read 0.5s
```

In the first run, `tick 1` was due at 0.1 seconds but had to wait until 0.5. `asyncio.to_thread` runs the slow call in a separate thread, a second line of execution inside the same process, so the event loop's own thread is free to keep switching.

## Rule 2: keep a reference to every task

`asyncio.create_task(coro)` starts a coroutine running in the background and returns a **task**, a handle you can await or cancel later. The caller does not wait for it.

Python frees an object once nothing in the program refers to it any more; this is called **garbage collection**. The event loop holds only a **weak reference** to each task, one that does not count as a reference for that purpose. So if no variable, list or set of yours refers to a task, Python may delete it before it finishes. The `asyncio.create_task` documentation says to keep tasks in a collection, such as a set, and remove each one when it is done. [Step 5](step-5-streaming-and-background-work.md) does exactly that for a save that must outlive the request that started it.

## Rule 3: cancellation is not an ordinary exception

Calling `task.cancel()` makes the task's current `await` raise `asyncio.CancelledError`. A web framework such as Starlette, which FastAPI is built on, does the same to a streaming response when the client disconnects. Since Python 3.8, `CancelledError` inherits from `BaseException`, not `Exception`, so `except Exception` does not catch it:

=== "Python"

    ```python
    import asyncio

    async def save(turn):
        try:
            print("saving", turn)
            await asyncio.sleep(1)
            print("saved", turn)
        except Exception:
            print("never printed: CancelledError is not an Exception")
        except asyncio.CancelledError:
            print("save cancelled")
            raise                      # let the cancellation finish

    async def main():
        task = asyncio.create_task(save("turn 3"))
        await asyncio.sleep(0.1)
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            print("task ended:", task.cancelled())

    asyncio.run(main())
    ```

=== "JavaScript"

    ```javascript
    // JavaScript has no built-in task cancellation. Code that can be
    // cancelled takes an AbortSignal and stops when it fires.
    async function save(turn, signal) {
      console.log("saving", turn);
      await new Promise((resolve, reject) => {
        const timer = setTimeout(resolve, 1000);
        signal.addEventListener("abort", () => {
          clearTimeout(timer);
          reject(new Error("save cancelled"));
        });
      });
      console.log("saved", turn);
    }

    const controller = new AbortController();
    const saving = save("turn 3", controller.signal);
    setTimeout(() => controller.abort(), 100);
    try {
      await saving;
    } catch (e) {
      console.log(e.message);
    }
    ```

The Python prints:

```text
saving turn 3
save cancelled
task ended: True
```

The JavaScript prints `saving turn 3`, then `save cancelled`. In neither does `saved turn 3` print. An `AbortController` is an object with an `abort()` method and a `signal`. Code that can be cancelled listens on the signal, here with `addEventListener("abort", ...)`, and stops itself when `abort()` is called. If you catch `CancelledError` to log it, raise it again, as above, so the code that asked for the cancellation sees it finish. `fetch` in JavaScript takes the same `signal`, which is how a browser cancels a request.

[Step 5](step-5-streaming-and-background-work.md) is a bug built from Rule 3. A browser closed a stream, the server cancelled the handler, and a database save after the last message never ran. Nothing logged an error, because the handler caught only `Exception`.

## Async generators

An `async def` that uses `yield` is an **async generator**. Each value can involve a wait, and the reader takes values with `async for`. This is how a server streams a model's reply a few words at a time.

```python
import asyncio

async def frames():
    for word in ["France", "sales", "rose"]:
        await asyncio.sleep(0.1)       # waiting for the next token
        yield word

async def main():
    async for word in frames():
        print(word)

asyncio.run(main())
```

If the reader stops early, the generator stays paused at its `yield`. It is shut down when someone calls its `aclose()` method, which a web server does when the client leaves, or later when Python cleans it up. Closing a generator ends it at that `yield`: `finally` blocks still run, but ordinary code after the `yield` does not.

```python
import asyncio

async def frames():
    try:
        for word in ["France", "sales", "rose"]:
            await asyncio.sleep(0.1)
            yield word
            print("after yield", word)
    finally:
        print("cleanup runs")

async def main():
    gen = frames()
    async for word in gen:
        print(word)
        break                          # the reader leaves early
    await gen.aclose()                 # what a server does when the client goes
    print("closed")

asyncio.run(main())
```

```text
France
cleanup runs
closed
```

`after yield France` never prints.

## One event loop per process

Some objects belong to the event loop that created them. An HTTP client that keeps connections open for reuse is the usual example: its connections are registered with one loop. Every `asyncio.run` call makes a new loop and closes it at the end, so an object cached during one `asyncio.run` and reused in the next points at a closed loop:

```python
import asyncio

class Client:                          # stands in for an HTTP client
    def __init__(self):
        self.loop = asyncio.get_running_loop()   # the loop it was made on

client = None

async def job(n):
    global client
    if client is None:
        client = Client()
    print(f"job {n}: client made on this loop? {client.loop is asyncio.get_running_loop()}")

asyncio.run(job(1))
asyncio.run(job(2))

client = None
async def worker():                    # the fix: one loop for every job
    for n in (3, 4):
        await job(n)

asyncio.run(worker())
```

```text
job 1: client made on this loop? True
job 2: client made on this loop? False
job 3: client made on this loop? True
job 4: client made on this loop? True
```

With a real HTTP client, job 2 fails with `Event loop is closed`. Jobs 3 and 4 share one loop, which `worker` keeps running for as long as there is work. [Step 7](step-7-queue-and-worker-execution.md) opens with this bug in a worker that called `asyncio.run` once per job. The fix is one long-lived loop per process.

## A note on the word "worker"

In this series a **worker** is a separate backend program that takes jobs from a queue and runs them, covered in [Primer 9](primer-9-queues-workers-and-retries.md). It is not a browser Web Worker, the JavaScript feature for running code on a second thread in a web page. No page in the series uses Web Workers.

!!! check "You should now understand"
    - That `await` waits without stopping other coroutines, and the event loop decides what runs
    - Why `gather` or `Promise.all` makes two waits take the time of one
    - Why slow code that does not await freezes everything, and what `asyncio.to_thread` does
    - Why you keep a reference to every task you create
    - That `CancelledError` slips past `except Exception`
    - Why an object made in one `asyncio.run` can fail in the next

??? question "Try this"
    **A streaming endpoint does this. The browser closes the connection as soon as it receives "end". Which lines run?**

    ```python
    async def stream(turn):
        yield "token: France"
        yield "end"
        await save_to_database(turn)
        print("saved")
    ```

    ??? success "Answer"
        Probably neither of the last two. When the browser leaves, the server shuts the generator down. If it is still paused at the second `yield`, it is closed there and the save never starts. If the server had already resumed it past that `yield`, the save has started, and the cancellation stops it at its first `await`. Which one happens depends on timing, which is why a test that reads to the end and waits will usually pass. Start the save as a task before yielding "end", and keep a reference to it. [Step 5](step-5-streaming-and-background-work.md) works through this fix.

*Next: [Primer 6 · HTTP, browsers and streaming](primer-6-http-browsers-and-streaming.md). How the browser and the server talk: requests, status codes, JSON, and a response that keeps sending.*
