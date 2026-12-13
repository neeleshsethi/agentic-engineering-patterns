---
summary: "How long work moves to a background worker through a queue, why the queue may hand the same job out twice, and how to make work safe to repeat: idempotency keys, derived ids, and retrying only what is safe to retry."
---

# Primer 9 · Queues, workers and retries

An agent run can take minutes. A web request should not. So the server answers at once with [202 Accepted](primer-6-http-browsers-and-streaming.md#status-codes) and hands the run to a separate program to do later. That hand-off goes through a **queue**, and the program that does the work is a **worker**.

This page covers how queues behave when things fail, and the habit that makes failure safe: writing every step so that running it twice does no more harm than running it once.

## Queues and workers

A queue is a list of **messages** that lives in a separate system, run by its own servers, outside your app. (These are not the model messages of [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md); a queue message is a small note describing a job.) The API server **sends** a message describing a job, such as "run r2". A worker **receives** a message, does the job, then **deletes** the message to say it is finished. Several workers can read the same queue, so adding workers adds capacity, and the API never waits for a job to finish.

Receiving does not remove a message. It hides it for a set time, the **visibility timeout**. If the worker deletes it within that time, it is gone. If the worker crashes, or is still working when the time runs out, the message reappears and another worker receives it. That is what keeps a job from being lost when a worker dies, and it means a job can run twice.

So most queues promise **at-least-once delivery**: every message is delivered, possibly more than once. A worker on a long job can extend the visibility timeout while it works, a regular "still working" signal called a **heartbeat**. A message that keeps failing would come back forever, so you can set the queue to move it, after a set number of receives, to a separate **dead-letter queue** (DLQ) for a person to look at.

The [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md) shows these behaviors in Amazon SQS, the queue the series uses, including FIFO (first in, first out) queues that hand one group's messages to one worker at a time.

## Making work safe to repeat

An operation is **idempotent** if doing it twice has the same effect as doing it once. Setting a status to "done" is idempotent. Adding 1 to a counter, appending a line to a feed or sending an email is not.

A worker must assume any message may arrive twice, so every step with an effect outside the worker needs a way to notice it already happened. The usual tool is an **idempotency key**: a value that names one piece of work and comes out the same every time that work is attempted. Before doing the work, check whether that key is already recorded. Here a worker crashes after sending an email but before deleting the message. The crash is simulated: instead of stopping, the handler puts the message back on the queue, which is what the real queue does when the visibility timeout runs out. The set of done keys is in memory only to keep the example short; a real worker keeps it in a database, because a crash would wipe the worker's memory.

=== "Python"

    ```python
    from collections import deque

    emails_sent = 0
    done_keys = set()                       # in production: a table with conditional writes
    queue = deque()

    def handle(message, crash_before_delete, idempotent):
        global emails_sent
        key = f"{message['run_id']}:{message['step']}"   # same work, same key
        if idempotent and key in done_keys:
            print("  already done, skipping", key)
        else:
            emails_sent += 1                 # the side effect
            done_keys.add(key)
        if crash_before_delete:
            print("  worker crashed before deleting the message")
            queue.append(message)            # the queue hands it out again later

    for idempotent in (False, True):
        queue.append({"id": "m1", "run_id": "r2", "step": "email the report"})
        emails_sent = 0
        done_keys.clear()
        crash = True
        while queue:
            handle(queue.popleft(), crash_before_delete=crash, idempotent=idempotent)
            crash = False                    # the second attempt succeeds
        print(f"idempotent={idempotent}: emails sent = {emails_sent}")
    ```

=== "JavaScript"

    ```javascript
    const doneKeys = new Set();             // in production: a table with conditional writes
    let emailsSent = 0;
    let queue = [];

    function handle(message, crashBeforeDelete, idempotent) {
      const key = `${message.runId}:${message.step}`;   // same work, same key
      if (idempotent && doneKeys.has(key)) {
        console.log("  already done, skipping", key);
      } else {
        emailsSent++;                        // the side effect
        doneKeys.add(key);
      }
      if (crashBeforeDelete) {
        console.log("  worker crashed before deleting the message");
        queue.push(message);                 // the queue hands it out again later
      }
    }

    for (const idempotent of [false, true]) {
      queue = [{ id: "m1", runId: "r2", step: "email the report" }];
      emailsSent = 0;
      doneKeys.clear();
      let crash = true;
      while (queue.length > 0) {
        handle(queue.shift(), crash, idempotent);   // shift() is Python's popleft()
        crash = false;                       // the second attempt succeeds
      }
      console.log(`idempotent=${idempotent}: emails sent = ${emailsSent}`);
    }
    ```

```text
  worker crashed before deleting the message
idempotent=False: emails sent = 2
  worker crashed before deleting the message
  already done, skipping r2:email the report
idempotent=True: emails sent = 1
```

This version still has a gap. If the worker crashes after sending the email and before recording the key, the next attempt finds no key and sends again. Recording the key first does not help: then a crash after recording and before sending loses the email. Recording the key with a [conditional write](primer-8-storing-data.md#writes-the-database-can-refuse) stops two workers from both doing the work at the same moment, but not this gap. Only the outside service can close it, when it accepts an idempotency key of its own, as many payment and messaging APIs do. Pass yours along, and the service drops the second request. Where a service has no such key, decide which is worse, a duplicate or a loss, and record the key before or after the send to match. [Step 7a](step-7a-event-feed-and-idempotency.md) applies this to a run's activity feed.

## Random ids and derived ids

The key above was built from the run id and the step name, so a retry builds the same key. That is the property an idempotency key needs. A random id would be new on every attempt and would never match.

=== "Python"

    ```python
    import hashlib, json, uuid

    print(uuid.uuid4())                      # random: different on every call
    print(uuid.uuid4())

    def step_key(run_id, step):
        # A JSON list keeps the parts apart. separators= matches JavaScript's format.
        text = json.dumps([run_id, step], separators=(",", ":"))
        return hashlib.sha256(text.encode()).hexdigest()[:16]

    print(step_key("r2", "email the report"))   # derived: the same on every call
    print(step_key("r2", "email the report"))
    ```

=== "JavaScript"

    ```javascript
    import { createHash, randomUUID } from "node:crypto";

    console.log(randomUUID());               // random: different on every call
    console.log(randomUUID());

    function stepKey(runId, step) {
      const text = JSON.stringify([runId, step]);
      return createHash("sha256").update(text).digest("hex").slice(0, 16);
    }

    console.log(stepKey("r2", "email the report"));   // derived: the same on every call
    console.log(stepKey("r2", "email the report"));
    ```

A **UUID** is a standard 128-bit id written as 32 hexadecimal digits in five groups. `uuid4` and `randomUUID` give a **random** one: right for naming a new thing, such as a new run, where two must never clash. A **hash**, such as SHA-256, turns any text into a fixed-length string that is always the same for the same text and, in practice, different for different text. Hashing the inputs that define a piece of work gives a **derived id** that every retry rebuilds exactly. The inputs go in as a JSON list, so that `("a:b", "c")` and `("a", "b:c")` cannot give the same text, and both languages must format that text identically, or their keys differ. Keeping 16 hexadecimal digits (64 bits) of the hash is plenty for keys inside one system. Python's `uuid.uuid5` builds a derived id in UUID format from a namespace and a name. A hash of a file's bytes, a **content hash**, lets you store one short value per file and tell later whether a file has changed by comparing hashes.

[Step 4](step-4-identifiers.md) asks four questions of every id in the agent, including whether a replay of the code that builds it should give it a new value.

## Retries

Some failures go away if you try again: the network dropped part of a message, the server was restarting, a model provider said [429 or 503](primer-6-http-browsers-and-streaming.md#status-codes). Others never will: a 400 for a malformed request, a 403 for missing permission. Retry only the first kind.

When you retry, wait first, and let the longest allowed wait double each time: up to 0.1 seconds, then up to 0.2, then up to 0.4. That is **exponential backoff**. Pick each actual wait at random between zero and that limit, called **jitter**, so that a thousand clients that failed together do not all retry at the same instant. A single wait can come out shorter than the one before; the limits are what grow. A 429 response often carries a `Retry-After` header saying how long to wait, and you should use it when it is there.

=== "Python"

    ```python
    import asyncio, random

    class Retryable(Exception):
        """The request never reached the server, or the server said: try later."""

    attempts = 0
    async def flaky_call():
        global attempts
        attempts += 1
        if attempts < 3:
            raise Retryable(f"attempt {attempts}: 503 Service Unavailable")
        return "answer"

    async def with_retries(fn, max_attempts=5, base=0.1):
        for attempt in range(1, max_attempts + 1):
            try:
                return await fn()
            except Retryable as e:
                if attempt == max_attempts:
                    raise
                limit = base * 2 ** (attempt - 1)          # 0.1, 0.2, 0.4 ...
                delay = random.uniform(0, limit)           # jitter: anywhere up to the limit
                print(f"{e}; retrying in {delay:.2f}s")
                await asyncio.sleep(delay)                 # never time.sleep in async code

    print(asyncio.run(with_retries(flaky_call)))
    ```

=== "JavaScript"

    ```javascript
    class Retryable extends Error {}

    const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
    let attempts = 0;

    async function flakyCall() {
      attempts++;
      if (attempts < 3) throw new Retryable(`attempt ${attempts}: 503 Service Unavailable`);
      return "answer";
    }

    async function withRetries(fn, maxAttempts = 5, baseMs = 100) {
      for (let attempt = 1; ; attempt++) {
        try {
          return await fn();
        } catch (e) {
          if (!(e instanceof Retryable) || attempt === maxAttempts) throw e;
          const delay = Math.random() * baseMs * 2 ** (attempt - 1);   // backoff with jitter
          console.log(`${e.message}; retrying in ${(delay / 1000).toFixed(2)}s`);
          await sleep(delay);
        }
      }
    }

    console.log(await withRetries(flakyCall));
    ```

```text
attempt 1: 503 Service Unavailable; retrying in 0.08s
attempt 2: 503 Service Unavailable; retrying in 0.03s
answer
```

The waits are random, so yours will differ. The Python uses `await asyncio.sleep`, not `time.sleep`, because a worker is async code and [Primer 5](primer-5-async-python.md#rule-1-never-block-the-loop) forbids blocking the loop. In the JavaScript, `for (let attempt = 1; ; attempt++)` has no stop condition: the loop ends only by `return` or `throw`.

One more test before you mark an error retryable: could the first attempt have done the work? A failure to connect means the request never arrived, so a retry is safe. A **timeout while waiting for the answer** means you cannot tell: the request may have arrived, and the server may have finished the work, so a retry may do it twice. [Step 7](step-7-queue-and-worker-execution.md) shows what retrying those cost in one agent.

!!! check "You should now understand"
    - Why long work goes through a queue to a worker, and why the API can answer 202 at once
    - What the visibility timeout does, and why it makes at-least-once delivery
    - What idempotent means, and what an idempotency key is
    - Why an idempotency key must be derived from the work, not random
    - Which errors are worth retrying, and why backoff needs jitter
    - Why a timeout while waiting for a reply is not safe to retry blindly

??? question "Try this"
    **A worker appends a line to a run's activity feed with a new random id each time: `feed.add(id=uuid4(), text="Querying sales")`. The worker crashes and the message is redelivered. What does the user see, and how would you fix it?**

    ??? success "Answer"
        "Querying sales" twice, because each attempt made a new id and nothing could tell the two lines were the same event. Derive the line's id from what defines it, such as the run id, the step and the event's position within that step, and write it with "create only if absent". The second attempt's write is refused, and the feed shows the line once.

*Next: [Chapter 1 · Problem, design, and implementation plan](ch1-problem-and-plan.md).*
