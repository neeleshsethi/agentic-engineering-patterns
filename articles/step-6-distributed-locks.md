---
summary: "A lease ends without telling its holder, and our release deleted whatever claim was in the slot, including a newer request's. Every write a holder makes after it may have lost the lock has to be one the storage can refuse."
---

# Step 6 · Distributed locks

> **Read first if new to you:** [Primer 7](primer-7-processes-replicas-and-races.md) replicas and races · [Primer 8](primer-8-storing-data.md) storing data · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

Our resume claim had a 30-minute lease. When a run finished, it deleted the claim with a plain `delete_item`. Code review caught what that delete does to a run that outlived its lease.

Such a run has lost its claim without knowing it. Once the lease lapses, a second request can take the slot and start its own run, so two runs already overlap. Then the first run finishes and deletes the claim it finds, which is now the second request's. The slot sits empty while the second run is still going, and a third request can walk in. Nothing logged any of it.

The fix was one condition on the delete. The wider lesson is about expiry. A lease ends silently, and the old holder keeps running. So every write it makes from then on should be one the storage can refuse. This page builds the lock that way, and says where it falls short: the feed and the lock are fenced, while the old holder's checkpoint writes and tool calls are not.

> **Design question:** [What happens when two things happen at once?](ch2-designing-a-deep-agent.md#two-at-once) · **Principles:** Separate Before Serializing Shared State, Make Operations Idempotent, Fix Root Causes

!!! note "Before you read"
    This page builds on three ideas. Skim the linked section first if any is hazy.

    - **Conditional writes.** A write that succeeds only if a condition holds at that instant, and a rejected write as the normal "someone else got there first" signal. Taught in the [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md).
    - **The double-approve race.** Two requests trying to resume the same paused thread. Introduced in [Step 3](step-3-planning-and-human-approval.md).
    - **Idempotency key versus `seq`.** A key that comes out the same when a step is replayed, and a counter that does not. Introduced in [Step 4](step-4-identifiers.md#four-questions-for-any-identifier). The write fence below depends on it.

## Why the lock exists

A user opens an approved research plan in two browser tabs and clicks **Approve** in both. Or they click once, the page is slow, and they click again. Two requests now arrive to run the same plan.

In the plain design, both requests start the graph, the plan executes twice (two sets of database queries, double the cost), and the saved state is whatever the request that finishes last wrote. Both return `200 OK`.

So only one request may run a given conversation at a time, and the rest are turned away. That rule, enforced through data, is a **lock**. This series calls a lock that guards a resumable run a **claim**: a small item a request writes before running, which says it is running this thread.

You can reach the whole design by asking seven questions in order, each prompted by the answer before it. The rest of the page takes them one at a time.

1. Where can every replica see the lock? In storage they all share.
2. How do two requests avoid both thinking they won? The check and the write happen in one conditional write.
3. What if the holder crashes? The claim needs an expiry, or the conversation is stuck forever.
4. What if the work outlasts the expiry? The living holder renews it, but only when the run makes progress.
5. How does a renewal know it is renewing its own claim, and not a newer one? Each acquisition gets a fresh token, and every later write to the claim checks it.
6. What about the data a replaced holder writes after it lost the claim? Each feed line goes into a slot that must be empty, so the storage refuses most stale lines. The rest of this answer is the gap the page admits.
7. What does release delete? Only a claim that still carries the releaser's token. Ours skipped this check, which is the bug at the top.

## Why an in-process lock is not enough

Your API does not run as one process. It runs as several identical copies ([replicas](glossary.md#replica)) behind a load balancer, and the two approve clicks can land on two different replicas.

```text
Browser tab A  ->  API replica 1  ┐
                                  ├─>  the lock must live HERE, where both can see it
Browser tab B  ->  API replica 2  ┘
```

A Python `threading.Lock` lives inside one replica's memory and is invisible to the other. There are four usual ways to get one writer per thread:

| Option | What it costs |
| --- | --- |
| `threading.Lock` in the API process | It costs nothing and does not work, because other replicas cannot see it. |
| Redis `SET key value NX PX ttl` | A new piece of infrastructure to run. The expiry alone does not stop a stalled holder from writing after it lost the lock. |
| A conditional item in the database you already use | One write per acquire, renew and release. Your code has to handle expiry and ownership, which is the rest of this page. |
| Don't share at all: one FIFO queue group per thread | The queue hands a thread's messages to one worker at a time. It does not cover the Approve click, which happens before anything is queued. If a run outlives the message's visibility timeout, the queue can hand the same message to a second worker. |

This system uses the third option for the Approve click, and the fourth backed by the third on the worker side. Pi Durable, an experimental open-source agent harness this agent does not use, assumes a single writer and leaves enforcing it to its host. Its README says "One process writes a storage at a time; there is no cross-process locking." A host that runs it from several machines has to supply that rule itself, which is what this page does. The Approve lock is one DynamoDB item. LangGraph's Agent Server exposes the same choice as a per-run `multitask_strategy`, and the Approve path here behaves like its `reject` value: the second click gets a 409.

**Principle · Separate Before Serializing Shared State.** Remove the sharing first, and serialize only what is still shared. On the worker side, one FIFO group per thread already keeps two workers off the same thread most of the time. The Approve click comes before any queue, so two requests really do share one plan there, and that is where the lock earns its place.

## The conditional write

The lock rests on one database feature, the [**conditional write**](glossary.md#conditional-write). It succeeds only if a condition is true *at the moment of writing*, and the database checks and writes as one step, so no second writer can slip in between.

`attribute_not_exists(PK)` means "only if no item exists at this exact address", which is this partition key and sort key together. For a lock, that is "acquire only if nobody holds it".

```python
table.put_item(
    Item={
        "PK": f"CLAIM#{thread_id}",   # the slot this claim lives in
        "SK": "RESUME",
        "claim_token": token,          # which acquisition holds it (explained below)
        "expires_at": now + 1800,      # when it lapses (explained below)
        "ttl": ttl,                    # cleanup only (see Two kinds of expiry)
    },
    ConditionExpression="attribute_not_exists(PK) OR expires_at < :now",
    ExpressionAttributeValues={":now": now},
)
```

Read the condition as one sentence: **write this claim only if the slot is empty, or the claim already there has expired.** Two racing approves both attempt this write, and exactly one wins. The loser's write is rejected with `ConditionalCheckFailedException`. That is the expected "someone else got there first" signal, not an error, so return a 409 and stop.

The unsafe version reads the row, decides in Python that it looks free, then writes. Two workers can both read before either writes, and both think they won. Every write on this page avoids that by putting the check inside the write.

??? tip "New to this? Conditional writes and leases"

    A **conditional write** checks a condition and writes in one step that nothing can interrupt. A **lease** is a lock with an expiry, so a holder that dies cannot hold it forever. A fresh random **token** per acquisition lets every later write ask "is this still my lease?"

    The examples below fake the database with an in-memory table whose `put_if` and `delete_if` do the check and the write together, the way DynamoDB does.

    === "Python"

        ```python
        import threading, time, uuid

        class Table:                                  # stands in for DynamoDB
            def __init__(self):
                self.items, self._mu = {}, threading.Lock()

            def put_if(self, key, item, cond):        # check and write as one step
                with self._mu:
                    if not cond(self.items.get(key)):
                        return False                  # ConditionalCheckFailedException
                    self.items[key] = item
                    return True

            def delete_if(self, key, cond):
                with self._mu:
                    if not cond(self.items.get(key)):
                        return False
                    del self.items[key]
                    return True

        table = Table()

        def acquire(thread_id, lease_s):
            token = uuid.uuid4().hex
            ok = table.put_if(
                thread_id,
                {"token": token, "expires_at": time.time() + lease_s},
                lambda cur: cur is None or cur["expires_at"] < time.time(),
            )
            return token if ok else None

        def release(thread_id, token):
            return table.delete_if(thread_id, lambda cur: cur is not None and cur["token"] == token)

        a = acquire("t1", lease_s=0.05)
        print(acquire("t1", 30))      # None: A holds it
        time.sleep(0.1)               # A stalls past its lease
        b = acquire("t1", 30)
        print(b is not None)          # True: B took over
        print(release("t1", a))       # False: A cannot delete B's claim
        print(release("t1", b))       # True
        ```

    === "JavaScript"

        ```javascript
        import { randomUUID } from "node:crypto";

        // Stands in for DynamoDB. JavaScript runs one callback at a time,
        // so each method's check and write already happen as one step.
        const items = new Map();
        const putIf = (key, item, cond) => {
          if (!cond(items.get(key))) return false; // ConditionalCheckFailedException
          items.set(key, item);
          return true;
        };
        const deleteIf = (key, cond) => {
          if (!cond(items.get(key))) return false;
          items.delete(key);
          return true;
        };

        function acquire(threadId, leaseMs) {
          const token = randomUUID();
          const ok = putIf(
            threadId,
            { token, expiresAt: Date.now() + leaseMs },
            (cur) => cur === undefined || cur.expiresAt < Date.now(),
          );
          return ok ? token : null;
        }

        const release = (threadId, token) =>
          deleteIf(threadId, (cur) => cur !== undefined && cur.token === token);

        const a = acquire("t1", 50);
        console.log(acquire("t1", 30000));         // null: A holds it
        await new Promise((r) => setTimeout(r, 100)); // A stalls past its lease
        const b = acquire("t1", 30000);
        console.log(b !== null);                   // true: B took over
        console.log(release("t1", a));             // false: A cannot delete B's claim
        console.log(release("t1", b));             // true
        ```

## A lease the work keeps renewing { #the-lease-must-be-short-the-work-is-long }

Why is there an `expires_at` at all?

- **If the claim never expires**, a request that crashes while holding it wedges the conversation. Every later request finds a live claim and backs off until someone deletes the row by hand.
- **If the claim expires quickly**, a healthy request whose work runs longer than the expiry loses the claim mid-run.

The way out is renewal. Keep the expiry short and have the living holder keep pushing it forward while it works. This sliding expiry is the claim's [**lease**](glossary.md#lease). It trades a wedged conversation for a bounded wait.

Two items use this pattern, and each is renewed by the run it guards. The API's resume claim, `CLAIM#{thread_id}`, guards a run the API executes itself: the refine path, which takes the claim, resumes the graph, streams and releases, and the earlier design in which approve streamed the run in its own response. On today's queued approve, the API takes the same claim so a second click gets a 409 ([Chapter 3](ch3-architecture-and-flow.md#phase-2-approval-stages-intent-then-queues-work)). The worker's run lock, `lock#{thread_id}` in the events table, guards a queued run, and the worker renews it ([Step 7](step-7-queue-and-worker-execution.md#heartbeat-on-progress-not-on-a-clock)). The code on this page shows the claim. The run lock has the same shape.

Renew where the work already proves it is alive and making progress. In a checkpointing graph, that is each [checkpoint](glossary.md#checkpoint) write, not a wall-clock timer. A timer keeps renewing a process that is alive but stuck; a renewal tied to checkpoints only extends a run that is advancing.

```python
# renew, piggybacked on each checkpoint write
try:
    table.update_item(
        Key={"PK": f"CLAIM#{thread_id}", "SK": "RESUME"},
        UpdateExpression="SET expires_at = :new",
        ConditionExpression="claim_token = :token",   # only if it is still MY claim
        ExpressionAttributeValues={":new": now + 1800, ":token": token},
    )
except ClientError as err:
    if err.response["Error"]["Code"] != "ConditionalCheckFailedException":
        raise
    raise LostClaim(thread_id)   # someone else holds it now: stop the run
```

A renew whose condition fails means the run has been replaced, and the only safe response is to stop. A renew that was throttled or timed out is different. It says nothing about who holds the claim, so the next checkpoint tries again ([Step 7](step-7-queue-and-worker-execution.md#heartbeat-on-progress-not-on-a-clock)).

The renewal runs after the checkpoint write it rides on. So a holder that was replaced while stalled writes one more checkpoint before its renew fails and it stops. Nothing fences that write.

Size the lease from the longest gap between renewals, not from the whole run. LangGraph checkpoints once per super-step, and one step can be long: a single model call, or a step that calls a subagent and waits minutes for it. The lease has to outlast that step with margin.

`now` comes from each replica's own clock. If one replica's clock runs ahead, it can judge a live lease expired. Keep the lease long compared with any clock skew you expect.

## Each acquisition gets a new token

Every write to the claim after acquire is guarded by "only if the stored token still equals mine". The [**token**](glossary.md#token) is a fresh random string minted each time the claim is acquired. It identifies **this tenure**, not the worker.

Think of a hotel key card. At check-in the desk programs a new card for the room, with no name on it. When the next guest checks in, the door is reprogrammed for their card, and your old card stops working. Nobody has to find you and take it back.

Takeover works the same way. A new holder overwrites the expired claim with its own token. There is no separate "break the old lock" step, and the old holder is never told. Step through one takeover; each state is one DynamoDB item:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">t = 0 · A acquires</span>
      <div class="scrubber-caption">Request A mints token "aaa" and writes the claim with a 1800-second lease. The slot is empty, so the conditional write succeeds.</div>
      <pre class="scrubber-item">CLAIM#abc { claim_token: "aaa", expires_at: 1800 }   <span class="ok">A holds it</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 0 to 40 · A renews</span>
      <div class="scrubber-caption">On every checkpoint, A renews. The lease slides forward. A is healthy.</div>
      <pre class="scrubber-item">CLAIM#abc { claim_token: "aaa", expires_at: 1840 }   <span class="ok">lease pushed forward</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 45 · A stalls</span>
      <div class="scrubber-caption">A is stuck in one long step: a hung model call, or a blocked event loop. No checkpoints, so no renewals. The table does not change.</div>
      <pre class="scrubber-item">CLAIM#abc { claim_token: "aaa", expires_at: 1840 }   <span class="warn">not renewing</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 1840 · lease lapses</span>
      <div class="scrubber-caption">expires_at passes. Nothing happens in the table. Expiry is not an event. It only means the next acquire's condition will now pass.</div>
      <pre class="scrubber-item">CLAIM#abc { claim_token: "aaa", expires_at: 1840 }   <span class="warn">1840 &lt; now, reclaimable</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 1860 · B takes over</span>
      <div class="scrubber-caption">Request B runs the same acquire. The "OR expires_at &lt; now" half is now true, so the write succeeds and overwrites the whole item. That overwrite is the takeover.</div>
      <pre class="scrubber-item">CLAIM#abc { claim_token: "bbb", expires_at: 3660 }   <span class="ok">B holds it now</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 1900 · A wakes</span>
      <div class="scrubber-caption">A's step returns. It still believes it owns the thread. Its next renew is guarded by claim_token = "aaa", but the item says "bbb", so the write fails and A must stop.</div>
      <pre class="scrubber-item">renew if claim_token = "aaa"  vs  stored "bbb"   <span class="bad">✗ ConditionalCheckFailed</span></pre>
    </div>
  </div>
</div>

A holder that was replaced without knowing it is a [**zombie**](glossary.md#zombie). The token keeps it out of the claim item. It does nothing yet about the zombie's writes to the data.

The standard name for that defence is a **fencing token**, from Martin Kleppmann's 2016 essay "How to do distributed locking". In his version the lock service hands out a number that grows with every grant, and the storage rejects any write carrying an older number. Our claim token is random, not increasing, so it can only guard writes to the claim item itself.

## The write fence { #the-write-fence-when-even-the-lock-check-races }

On the worker side the same pattern guards a second item, the run lock, which [Step 7](step-7-queue-and-worker-execution.md) takes when it picks a job off the queue. A worker could check that lock before every event write, but it could still lose the lock between the check and the write. So the last line of defence is the data write itself.

Each event goes into a numbered slot (`seq`), written with "this slot must be empty". When a zombie's next write lands in a slot the new holder has already filled, the write fails. This is a [**write fence**](glossary.md#fencing).

```python
try:
    table.put_item(
        Item={"PK": thread_id, "SK": seq, "idem_key": key, ...},
        ConditionExpression="attribute_not_exists(PK)",   # this exact slot must be empty
        ReturnValuesOnConditionCheckFailure="ALL_OLD",     # on failure, return the occupant
    )
except ClientError as err:
    if err.response["Error"]["Code"] != "ConditionalCheckFailedException":
        raise                                  # throttling or a real error, not a collision
    existing = returned_item(err)              # who is already in my slot?

    if existing["idem_key"] == my_write.idem_key:
        # Branch 1: the occupant is my own logical write. A retry or a replay
        # already landed it, so the write is satisfied.
        return seq

    lock = get_run_lock(thread_id)
    if lock is None or lock["claim_token"] != token or lock["expires_at"] < now:
        # Branch 2: I lost the lock while stalled. Stop writing entirely.
        raise ZombieWriter(thread_id)

    # Branch 3: a foreign occupant, but I still hold the lock. A dead predecessor's
    # late write landed after I started. Re-read the max seq, skip past it, retry.
    seq = reseed()
    retry_bounded()
```

Three things make this work:

- **The zombie learns it lost from its own failed write.** Nobody has to tell it. The write that would have overwritten the new holder's event is the one the storage refuses.
- **"Mine" is decided by content.** Branch 1 compares an [idempotency key](glossary.md#idempotency-key), derived from position in the run and identical on replay, not a worker id. This is why the key must not be built from `seq`, which changes on replay; see [Step 7a · The event feed and idempotency](step-7a-event-feed-and-idempotency.md).
- **Healthy workers never read the lock.** It is read only on the collision path, so the common case costs nothing extra.

The fence has a gap. If the zombie writes the next slot *before* the new holder does, that write succeeds. The new holder then collides, still holds the lock, and takes Branch 3, so the zombie's event stays in the log. `seq` numbers events, not tenures, so it cannot tell a zombie's write from a dead predecessor's. Kleppmann's increasing token closes this gap by checking the grant number on every write. Here the gap stays small because the zombie stops at its first collision or its next failed renew, though until then it can write several lines, and the reader deduplicates by idempotency key, so a zombie event that repeats a step the new holder also runs is shown once.

**Principle · Make Operations Idempotent.** Ask "what if this runs twice?" Branch 1 answers it: a write that already landed is treated as done, decided by its content, so a retry converges on the same log.

## Release must prove ownership

Releasing the claim is a token-guarded delete:

```python
table.delete_item(
    Key={"PK": f"CLAIM#{thread_id}", "SK": "RESUME"},
    ConditionExpression="claim_token = :token",   # only delete MY claim
    ExpressionAttributeValues={":token": token},
)
```

Without the guard, a run that already lost its lease deletes the next holder's claim when it finishes, and the slot is free while that holder is still running. That is the bug this page opened with.

The fix had a second half. A release whose condition fails is now logged at info level. It is not an error, because a run that outlived its lease is expected now and then. Before the fix the same event left no trace, so the next time a run outlives its lease, there is now a line to find.

**Principle · Fix Root Causes.** Trace the symptom to the first place the system went wrong. The overlap between the old and new holder is what leases cost, and the fence limits it. The extra run came from the first write that acted without proof of ownership, the delete, so the fix went there and not into a check at the start of the next run.

## Two kinds of expiry

The word "expiry" hides two unrelated fields on a lock item, and confusing them is a real bug.

| Field | Who enforces it | Purpose |
|-------|-----------------|---------|
| `expires_at` | **Your code**, inside the acquire and renew conditions | The lease. How long an acquisition stays valid before another worker may take over. A healthy holder keeps pushing it forward. |
| `ttl` | **DynamoDB's sweeper** | Cleanup only. Deletes abandoned rows so a crashed run's lock eventually disappears. AWS deletes expired items typically within a few days, so no lock logic may depend on it. |

Never let `ttl` stand in for the lease. A sweeper that runs days late would leave a dead lock wedging the thread long after its holder died.

## Guardrails

- Put the lock where every replica can see it: a database item, never process memory
- Treat `ConditionalCheckFailedException` as normal contention, and only that error code
- Mint a fresh token per acquisition, and guard every renew and release with it
- Stop the run when a renew fails
- Size the lease from the longest step between checkpoints, with margin for clock skew
- Back the lock with a write fence, and know that a per-event `seq` is not a per-tenure token
- Never delete a claim unconditionally, and log a release that finds someone else's claim

---

!!! check "You should now understand"
    - Why a lease ends silently, and why the old holder keeps running
    - Why acquire, renew and release are each one conditional write
    - Why a failed renew must stop the run
    - What the write fence catches, and the zombie write it can miss

??? question "Try this"
    **Request A holds a claim with token `aaa`. It stalls, the lease expires, and Request B acquires the same thread with token `bbb`. Request A wakes up and tries to release the lock. What must happen?**

    ??? success "Answer"
        A's release must fail because the stored token is now `bbb`. Release is "delete only if `claim_token` equals my token". Without that check, A deletes B's live claim, and a third request can take the slot while B is still running.

*Next: [Step 7 · Queue and worker execution](step-7-queue-and-worker-execution.md), the full run that survives crashes, deploys, and reconnects, with the lock as one part of the worker ritual.*
