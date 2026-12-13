---
summary: "The two AWS primitives the next steps lean on: conditional writes and FIFO queues."
---

# Bridge · DynamoDB conditional writes and SQS

> **Read first if new to you:** [Primer 7](primer-7-processes-replicas-and-races.md) replicas and races · [Primer 8](primer-8-storing-data.md) storing data · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

> **Principles:** Make Operations Idempotent

When our resume claim's run finished, it removed the claim with a plain `delete_item`. A run that outlived its lease would delete whatever claim sat in the slot, including a newer request's, and nothing would log it. Code review caught it, and the fix was one condition on the delete ([Step 6](step-6-distributed-locks.md)). The bug was easy to write because it reads like ordinary database code. Seeing it requires knowing that DynamoDB applies a write to whatever is at the address right now, with no idea who you think is there.

Steps 6 and 7 are built from two AWS services. DynamoDB stores the run's state, and SQS hands approved work to a background worker. Both steps assume you know how these services behave when two writers collide or when a worker dies. This page teaches that behavior. The lock, the fence and the worker's pickup sequence come later.

The running example is the same retail analytics agent. A user asked for BRAND_A sales by market, approved a plan that queries SOURCE_A and SOURCE_B, and the run is now executing on thread `abc`.

## A DynamoDB item and its address

DynamoDB stores **items**. An item is a bag of named attributes, like a Python dict. Every item has an address made of two parts, the partition key and the sort key ([PK / SK](glossary.md#pk-sk)). The PK groups related items. The SK orders items inside that group. Together they name exactly one item.

This series uses two tables:

| Table | Holds | Example address |
|-------|-------|-----------------|
| `{env}-agent-events` | the run's feed lines, its run-state row, its run lock | `PK=abc, SK=12` is feed line 12 of thread `abc` |
| `{env}-agent-checkpoints` | the graph's saved state, and the resume claim | `PK=CLAIM#abc, SK=RESUME` |

DynamoDB enforces no schema beyond the key. So one table can hold several kinds of item, told apart by a prefix on the PK. In the events table, `abc` is the feed, `run#abc` is the thread's run-state row, and `lock#abc` is the worker's run lock. This page names the two key attributes `PK` and `SK` to keep the examples short. The events table names them `thread_id` and `seq`, and [Step 7a](step-7a-event-feed-and-idempotency.md)'s code uses those names.

Writing an item looks like this:

```python
import boto3

table = boto3.resource("dynamodb").Table("prod-agent-events")

table.put_item(Item={
    "PK": "abc",
    "SK": 12,
    "event": "Querying SOURCE_A for BRAND_A sales by market",
})
```

One fact about `put_item` matters more than any other. **If an item already exists at that address, `put_item` replaces it completely.** It does not merge, and it does not warn you.

## Why read-then-write races

Suppose two workers both think they should write feed line 12. The obvious way to avoid clobbering is to look first.

```python
existing = table.get_item(Key={"PK": "abc", "SK": 12}).get("Item")
if existing is None:
    table.put_item(Item={"PK": "abc", "SK": 12, "event": my_line})
```

Each line is a separate request, and the other worker can run between them.

```text
worker A: get_item(abc, 12)  -> empty
worker B: get_item(abc, 12)  -> empty
worker A: put_item(abc, 12)  -> writes A's line
worker B: put_item(abc, 12)  -> overwrites A's line
```

Both workers checked, both saw an empty slot, and both wrote. A's line is lost and nobody got an error. The gap between the read and the write is the bug. Faster code makes it rarer, and a retry does not touch it.

## A conditional write closes the gap

A [conditional write](glossary.md#conditional-write) sends the check and the write as one request. DynamoDB evaluates the condition against the item currently at that address and applies the write only if the condition is true. It does both as one atomic step, so no other writer can act between them.

The condition goes in the [`ConditionExpression`](glossary.md#conditionexpression) parameter. The most common one is [`attribute_not_exists(PK)`](glossary.md#attribute_not_existspk).

```python
table.put_item(
    Item={"PK": "abc", "SK": 12, "event": my_line},
    ConditionExpression="attribute_not_exists(PK)",
)
```

Read it as "write only if no item lives at this address." The condition is checked against the one item at `PK=abc, SK=12`. It does not ask whether partition `abc` has any items at all. Every item has a PK, so "this item has no PK attribute" can only be true when the item does not exist.

Now replay the race. A's write finds the slot empty and succeeds. B's write finds A's item and is rejected. Exactly one worker wins.

??? tip "New to this? Check-then-write against a conditional write"
    The store below is a dict, and the two workers' steps run in the interleaved order from the table above. The first version checks and writes in two steps, so B's check happens before A's write. The second version puts the check and the write inside one call, so there is no point between them where the other worker can run. In one process a plain function already gives you that. Across workers it does not, which is why the condition has to run inside the database.

    === "Python"

        ```python
        store = {}

        # check, then write: two separate steps
        a_saw = store.get(12)
        b_saw = store.get(12)
        if a_saw is None: store[12] = "A"
        if b_saw is None: store[12] = "B"
        print("check-then-write:", store[12])

        # conditional write: check and write in one step
        store = {}
        def put_if_absent(key, value):
            if key in store:
                return False
            store[key] = value
            return True
        print("conditional:", put_if_absent(12, "A"), put_if_absent(12, "B"), store[12])
        ```

        This prints `check-then-write: B`, so A's line is gone, and then `conditional: True False A`.

    === "JavaScript"

        ```javascript
        let store = new Map();

        // check, then write: two separate steps
        const aSaw = store.get(12);
        const bSaw = store.get(12);
        if (aSaw === undefined) store.set(12, "A");
        if (bSaw === undefined) store.set(12, "B");
        console.log("check-then-write:", store.get(12));

        // conditional write: check and write in one step
        store = new Map();
        function putIfAbsent(key, value) {
          if (store.has(key)) return false;
          store.set(key, value);
          return true;
        }
        console.log("conditional:", putIfAbsent(12, "A"), putIfAbsent(12, "B"), store.get(12));
        ```

        This prints `check-then-write: B`, then `conditional: true false A`.

Conditions can say more than "empty." `expires_at < :now` and `claim_token = :token` are both valid conditions, and Step 6 uses them. Values from your code go in `ExpressionAttributeValues`, with names that start with a colon.

## A failed condition is a normal outcome

When the condition is false, DynamoDB writes nothing and boto3 raises a `ClientError` whose code is `ConditionalCheckFailedException`. That error does not mean the database is broken. It means another writer got there first, and that is information your code asks for on purpose.

```python
from botocore.exceptions import ClientError

try:
    table.put_item(
        Item={"PK": "abc", "SK": 12, "event": my_line},
        ConditionExpression="attribute_not_exists(PK)",
        ReturnValuesOnConditionCheckFailure="ALL_OLD",
    )
except ClientError as err:
    if err.response["Error"]["Code"] != "ConditionalCheckFailedException":
        raise                              # a real failure: throttling, permissions, network
    occupant = err.response.get("Item")    # the item already in the slot, in DynamoDB's typed form
```

`ReturnValuesOnConditionCheckFailure="ALL_OLD"` asks DynamoDB to put the existing item in the error response. It arrives in the low-level typed form, such as `{"PK": {"S": "abc"}}`, so convert it with boto3's `TypeDeserializer` before you read it. Without it, you know you lost but not to whom, and finding out takes a second read. That second read reopens a gap, because the item can change before you read it. Step 6 inspects the returned occupant to decide what kind of collision it hit.

## TTL deletes old items, late

DynamoDB can delete old items for you. You pick one Number attribute (this series calls it `ttl`), store a Unix timestamp in seconds, and turn on [TTL](glossary.md#ttl-time-to-live) for the table. A background process deletes items whose timestamp has passed.

That process is best-effort. It can delete an item long after its timestamp, and until it does, the expired item still shows up in reads and queries and still blocks an `attribute_not_exists` write. So TTL only keeps old rows from piling up. Any rule about time that your code depends on, such as "this lease has expired," must be a timestamp your own condition compares against the current time. Step 6 keeps these two fields apart on purpose.

## Five SQS FIFO behaviors

SQS is a message queue. The API sends a message, a worker receives it, does the work, and deletes it. This series uses a [FIFO queue](glossary.md#fifo-queue), whose name ends in `.fifo`. Five behaviors matter.

**1. Message groups serialize work per thread.** Every message sent to a FIFO queue carries a `MessageGroupId`. While one message from a group is in flight, SQS will not deliver the next message from that same group. Messages from other groups still flow to other workers in parallel. With `MessageGroupId=thread_id`, thread `abc`'s messages are handed out one at a time, while threads `abc` and `xyz` run side by side. One exception matters. If a worker is slow and its visibility timeout runs out, the same message goes to a second worker while the first is still running. That is why Step 6's run lock still exists.

```python
import json

sqs = boto3.client("sqs")

sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps({"thread_id": "abc", "run_id": "run-001"}),
    MessageGroupId="abc",
)
```

FIFO queues also drop duplicate sends. Each message needs a deduplication id, or the queue can have content-based deduplication turned on, in which case SQS uses a hash of the body. A second send with the same id within five minutes is accepted but not delivered. Our queue has content-based deduplication on, so the same `{thread_id, run_id}` pointer sent twice within five minutes is delivered once. The window does not know intent, so a second send that was meant to start new work would be dropped too. A new run gets a new `run_id`, which keeps its body different. A double-clicked approve is stopped earlier than this, by the claim in Step 6.

**2. Receiving a message hides it rather than removing it.** When a worker receives a message, SQS makes it invisible to other consumers for the [visibility timeout](glossary.md#visibility-timeout). The worker removes it by calling `delete_message` with the receipt handle it got on receive. Otherwise it stays until it moves to the dead-letter queue (behavior 5) or its retention period ends. A worker that needs more time calls `change_message_visibility` to push the deadline out.

**3. Silence means redelivery.** If the timeout runs out before the worker deletes the message, SQS makes the message visible again and another worker receives it. SQS cannot tell a crashed worker from a slow one. It only sees that the message was not deleted in time.

**4. SQS counts receives.** Each delivery increments the message's `ApproximateReceiveCount`. A worker sees it only if it asks.

```python
resp = sqs.receive_message(
    QueueUrl=queue_url,
    MessageSystemAttributeNames=["ApproximateReceiveCount"],
    WaitTimeSeconds=20,                    # long poll: wait for a message instead of returning empty at once
)
for msg in resp.get("Messages", []):       # an empty receive has no "Messages" key
    attempt = int(msg["Attributes"]["ApproximateReceiveCount"])   # 1 on first delivery
```

**5. Too many receives sends the message to the DLQ.** A redrive policy on the queue names a [dead-letter queue](glossary.md#dlq-dead-letter-queue) and a `maxReceiveCount`. When a message has been received that many times without being deleted, SQS moves it to the DLQ instead of delivering it again. A FIFO queue's DLQ must also be FIFO. This stops one poison message from looping forever and blocking its group.

## Every message can arrive twice

AWS describes FIFO queues as exactly-once processing. That means the queue itself adds no copies and drops duplicate sends within the deduplication window. It cannot cover a worker that finishes half the work and then dies.

Walk through thread `abc`. The worker receives the message, queries SOURCE_A, writes three feed lines, and crashes before it deletes the message. The visibility timeout lapses. A second worker receives the same message and starts again. The SOURCE_A query runs twice, and the three feed lines are written again. Step 7a gives the replayed lines new slots and a key that comes out the same as the first time, so the reader shows each line once.

So from your code's point of view, every message can be delivered more than once. Any work a message triggers has to be safe to run again, with the same end state whether it ran once or three times. That property is [idempotency](glossary.md#idempotency). The queue does not provide it. Your writes have to, and conditional writes are the main tool for that.

**Principle · Make Operations Idempotent.** Assume every message arrives twice and every holder can be replaced while it still runs. Then make each write one the storage can refuse when it would undo someone else's. A feed line goes only into an empty slot, so a replaced worker cannot overwrite its successor's line. A claim is deleted only by the holder whose token it still carries. The `delete_item` at the top of this page broke that second rule.

## What Steps 6 and 7 build on top

You now have every piece the next two steps assemble.

[Step 6 · Distributed locks](step-6-distributed-locks.md) turns `attribute_not_exists` plus an expiry condition into a claim that only one process can hold. It then guards every renew and release with a condition on a per-tenure token. Its write fence is the conditional put on a feed slot from this page, with `ALL_OLD` used to tell a harmless replay from a zombie writer.

[Step 7 · Queue and worker execution](step-7-queue-and-worker-execution.md) uses `MessageGroupId=thread_id` for one worker per thread and extends the visibility timeout on each checkpoint as a heartbeat. It copies `ApproximateReceiveCount` onto the run-state row, and a depth alarm on the DLQ pages an operator. Because redelivery means replay, [Step 7a](step-7a-event-feed-and-idempotency.md) gives every feed line an idempotency key that comes out the same on the second attempt.

*Next: [Step 6 · Distributed locks](step-6-distributed-locks.md).*
