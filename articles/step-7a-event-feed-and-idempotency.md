---
summary: "Writing every thinking delta to the feed hit a database limit, and sharing their counter would show a checkmark twice on replay. Live model deltas are their own kind of event, in the key and in the write."
---

# Step 7a · The event feed and idempotency

> **Read first if new to you:** [Primer 6](primer-6-http-browsers-and-streaming.md) HTTP and streaming · [Primer 8](primer-8-storing-data.md) storing data · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

> **Design question:** [What happens when it crashes halfway?](ch2-designing-a-deep-agent.md#crash-halfway) · **Principles:** Make Operations Idempotent, Model the Domain

A long reasoning trace stopped a run partway through. The feed table had hit DynamoDB's write limit for a single partition. The model streamed its thinking as deltas, each delta carried the full text so far, and we wrote every one to the feed. N deltas of growing size is O(N²) bytes, all under one partition key.

The same stream held a second trap. The reader drops a replayed line by its key, and the key was built from a counter of lines per step. A replayed model call streams a different number of thinking deltas, so if the deltas share that counter, the status line and the checkmark after them get new keys on replay, and the user sees the step ticked twice.

Both come from treating live model deltas like every other event. **A stream of thinking deltas replaces itself frame by frame, and its length changes on replay, so it needs its own counter in the key and its own rule for what gets written.** This page builds the feed around that.

The **event feed** is the activity log the user watches while a deep run executes: *Querying SOURCE_A… · SOURCE_A returned 412 rows · Querying SOURCE_B… · Report ready.* It is streamed to the browser over Server-Sent Events. [Step 7](step-7-queue-and-worker-execution.md) gets the run onto a worker; this page makes each line appear once, even though the worker may write it more than once.

## Two sources of duplicates

- **Redelivery.** The run message rides an SQS FIFO queue. If a worker stalls past the visibility timeout or dies before deleting the message, SQS delivers it to another worker, which resumes from the last checkpoint.
- **Replay inside a run.** On resume, any node that started but did not finish runs again from the top and emits the feed lines it already emitted before the crash.

A feed that appends a row per event shows both kinds twice. The fix gives every row two values that behave in opposite ways on replay.

## Two values: order and identity

| Value | Question it answers | On replay | Derivation |
|---|---|---|---|
| `seq` | *In what order?* | New every write | In-process counter, seeded once per pickup from the thread's current max, incremented per line |
| `idem_key` | *Have I shown this already?* | Identical | `"{task_id}#{n}"`, from position in the run, never from `seq`, never random |

`seq` is the reader's cursor and the browser's `Last-Event-ID`. Gaps are fine, but it must keep increasing. `idem_key` is the identity the reader deduplicates on. The scheme works because exactly one of the two changes on replay.

We learned the split the hard way. Our first reader had no dedup beyond the `seq` cursor. After a crashed worker's replacement emitted its progress lines again, the replayed rows carried new `seq` values, the cursor let them through, and those lines appeared twice.

## How `idem_key` survives a replay

`idem_key = "{task_id}#{n}"`:

- **`task_id`** identifies one node executing in one super-step. A parallel fan-out of three retrievals in one super-step has three `task_id`s. The keyer reads it from the checkpoint namespace in each event's metadata from `astream_events`, where it is the part after the node name. With subgraphs the namespace is nested, one `node:id` segment per level, so take the segment for the node that emits the line. Reading it per event means parallel tasks never borrow each other's id.
- **`n`** counts the lines that task has emitted (`#0`, `#1`, `#2`), starting from zero each time the keyer is built.

It works because LangGraph derives `task_id` from the checkpoint the node **started from**, not the one it writes:

- **Replay after a crash** re-runs the unfinished node from the same input checkpoint, so it gets the same `task_id` and the same keys.
- **A real loop iteration** runs the node again from a newer checkpoint, so it gets a new `task_id`, and its lines count as new.

This leans on how LangGraph computes task ids, not on a documented contract, so pin the version and test replay after upgrades. Anything that writes a new checkpoint before the resume, such as an `update_state` call or resuming with input other than `None`, also gives the re-run node new ids and shows its lines again.

**Principle · Make Operations Idempotent.** Ask "what if this runs twice?" A key built from where the work sits in the run, not from when it ran or a random value, gives the same answer both times.

## Live deltas need their own counter

If one node emits two kinds of frame whose counts behave differently on replay, they must count separately. One node calls a reasoning model and streams both at once:

- **Live thinking deltas**, the panel filling as the model thinks. Their count changes on replay, because the model is called again and streams a different number of deltas, and the writer's 2-second coalescing (below) adds timing variance.
- **Deterministic frames**: a thinking summary, a step status, a plan checkmark. Their count does not change, and the reader deduplicates them by `idem_key`.

Put both on one counter and the deltas shift the other frames' numbers:

| Shared counter | Attempt 1 (5 deltas) | Attempt 2 replay (3 deltas) |
|---|---|---|
| `#0`–`#2` | live delta | live delta |
| `#3` | live delta | **status** |
| `#4` | live delta | **plan tick** |
| `#5` | **status** | |
| `#6` | **plan tick** | |

The status frame is `taskB#5` on attempt 1 and `taskB#3` on the replay. To the reader that is a new line, so the checkmark renders twice.

The fix gives the deltas their own suffix, `"{task_id}~cs"`, so the deterministic frames count from `#0` however many deltas went by:

| Split counters | Attempt 1 (5 deltas) | Attempt 2 replay (3 deltas) |
|---|---|---|
| `taskB~cs#…` | `~cs#0` to `~cs#4` | `~cs#0` to `~cs#2` |
| `taskB#0` | status | status |
| `taskB#1` | plan tick | plan tick |

The rule reaches past this one stream: **a counter-based key may only count events whose count is the same on replay.** Anything else gets its own counter.

The deltas are still deduplicated by their own keys. On a replay the reader skips any `~cs#n` it already showed, so the panel can keep the first attempt's reasoning while the report comes from the second. If that matters, add the attempt to the delta key, or let delta frames skip dedup; showing a replace frame twice is harmless.

**Principle · Model the Domain.** A live delta and a deterministic frame are two kinds of event with different guarantees. Giving each its own counter in the key puts that difference in the data, where a later edit to the emitter cannot lose it.

## Replace frames: write the latest, not every one

Each delta carries the *full* reasoning text so far, not the new tokens. That is **replace semantics**: the newest frame makes every earlier one obsolete. We persisted every delta anyway. N deltas, each holding everything before it, is O(N²) bytes written into one partition, and a long trace hit DynamoDB's per-partition limit of about 1,000 write units a second in the middle of a run.

There were two ways out:

| Option | What it costs |
| --- | --- |
| Write only the new tokens (append frames) | Bytes grow linearly, but the reader and browser must stitch frames together, and a dropped frame leaves a hole in the text. |
| Keep full-text frames and coalesce (chosen) | The browser sees the reasoning update every 2 seconds instead of every token. Each frame still holds the full text. |

The writer now persists a live frame at most once every 2 seconds per step. The last frame of a step has to be written whatever the timer says, or the panel can miss the end of the reasoning. Coalescing caps the write rate, not the frame size: a very long trace still grows each item, and a DynamoDB item cannot exceed 400 KB.

Find out which semantics a stream has before you decide what to persist. Dropping frames from an append stream loses text. Keeping every frame of a replace stream multiplies the bytes.

## The writer: a conditional put

Every line is written to its exact `(thread_id, seq)` slot, only if the slot is empty:

```python
event_table.put_item(
    Item={"thread_id": tid, "seq": seq, "idem_key": key, "event": payload, "ttl": ttl},
    ConditionExpression="attribute_not_exists(thread_id)",   # this exact slot must be empty
    ReturnValuesOnConditionCheckFailure="ALL_OLD",
)
```

`seq` is seeded once per pickup with a strongly consistent read of the current max, then incremented in memory. That is safe only because one worker writes a thread at a time (one FIFO group per thread, plus the [run lock](step-6-distributed-locks.md)) and the writer awaits each put before the next. When the condition fails, the writer runs the three-way branch from [Step 6](step-6-distributed-locks.md#the-write-fence-when-even-the-lock-check-races).

A clean redelivery seeds `seq` above the current max, so its replayed lines get fresh slots and never collide. Removing those duplicates is the reader's job.

## The reader

The reader is the API's SSE generator. It knows nothing about queues, locks or workers; it polls one table and forwards lines.

```python
cursor = int(request.headers.get("Last-Event-ID", 0))
seen: set[str] = set()               # per connection, in API memory
first_pass = True
while True:
    for item in query_events(tid, seq_gt=cursor, consistent=first_pass):  # pages through
        cursor = item["seq"]                 # advance even on a skipped row
        if item["idem_key"] in seen:
            continue
        seen.add(item["idem_key"])
        yield sse(id=item["seq"], data=item["event"])
    first_pass = False

    run = get_run_state(tid)
    if run.status in ("failed", "completed"):
        yield terminal_frame(run.status, run.reason)
        return
    await asyncio.sleep(0.25)
```

The first query is strongly consistent, so a reconnecting browser cannot miss a row that was just written. Later polls use cheaper eventually consistent reads, because anything a poll misses is picked up by the next one.

Two mechanisms remove duplicates:

- **The cursor** skips rows the browser already received. An `EventSource` that reconnects on its own sends the last `id` it saw as `Last-Event-ID`, so a reconnect and a live tail are the same query. A brand-new `EventSource`, after a page reload, sends none and starts from zero, and `seen` fills up as it reads.
- **The `seen` set** skips replayed lines within one connection. They carry new `seq` numbers, so the cursor lets them through, and only the repeated `idem_key` catches them.

The code as shown has a gap. `seen` starts empty on every connection. If the browser reconnects at cursor 4 and the replay then writes the same lines at seq 5 and 6, the new connection has never seen their keys and shows them again. Seeding `seen` on connect, with the keys of the rows at or below the cursor, closes it.

The table keeps the duplicate rows on purpose. Dedup happens at read time, so the database never has to remember what each user has seen.

Step through a crash and replay to see the writer climb while the reader collapses:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">Attempt 1 · writes</span>
      <div class="scrubber-caption">Node A then node B emit four feed lines. seq climbs; each line's idem_key is its position in the run.</div>
      <pre class="scrubber-item">seq 1  taskA#0  Querying SOURCE_A...
seq 2  taskA#1  SOURCE_A returned 412 rows
seq 3  taskB#0  Querying SOURCE_B...
seq 4  taskB#1  SOURCE_B returned 88 rows   <span class="warn">crash before commit</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Attempt 2 · replays</span>
      <div class="scrubber-caption">A new worker resumes and re-runs node B from the same input checkpoint. seq is seeded above the max, so the replayed lines get new seqs but the same idem_keys.</div>
      <pre class="scrubber-item">seq 5  taskB#0  Querying SOURCE_B...        <span class="warn">same line, new seq</span>
seq 6  taskB#1  SOURCE_B returned 88 rows   <span class="warn">same line, new seq</span>
seq 7  taskC#0  Report ready</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Reader · collapses</span>
      <div class="scrubber-caption">seen already holds taskB#0 and taskB#1, so seq 5 and 6 are skipped, and the cursor still moves past them. The user sees each line once.</div>
      <pre class="scrubber-item">seen: {taskA#0, taskA#1, taskB#0, taskB#1}
seq 5 taskB#0  <span class="bad">skip</span>    seq 6 taskB#1  <span class="bad">skip</span>
seq 7 taskC#0  <span class="ok">show</span></pre>
    </div>
  </div>
</div>

??? tip "New to this? SSE ids and reconnecting"

    Server-Sent Events is a long HTTP response made of text frames. A frame can carry an `id:` line. The browser's `EventSource` remembers the last id it received, and when the connection drops it reconnects on its own and sends that id in a `Last-Event-ID` header, so the server can continue from there. A new `EventSource`, such as one created after a page reload, starts with no id.

    === "Python"

        ```python
        rows = [(1, "Querying SOURCE_A..."), (2, "SOURCE_A returned 412 rows"),
                (3, "Querying SOURCE_B..."), (4, "Report ready")]

        def stream(last_event_id=0):            # the server: each frame carries its seq as id
            for seq, text in rows:
                if seq > last_event_id:
                    yield f"id: {seq}\ndata: {text}\n\n"

        def frame_id(frame):
            return int(frame.split("\n")[0].removeprefix("id: "))

        last_id = 0                             # what the EventSource remembers
        for frame in stream():
            last_id = frame_id(frame)
            print("got", last_id)
            if last_id == 2:
                break                           # the connection drops

        for frame in stream(last_event_id=last_id):   # reconnect sends Last-Event-ID: 2
            print("got", frame_id(frame))       # got 3, got 4
        ```

    === "JavaScript"

        ```javascript
        const rows = [[1, "Querying SOURCE_A..."], [2, "SOURCE_A returned 412 rows"],
                      [3, "Querying SOURCE_B..."], [4, "Report ready"]];

        // the server: each frame carries its seq as id
        function* stream(lastEventId = 0) {
          for (const [seq, text] of rows) {
            if (seq > lastEventId) yield `id: ${seq}\ndata: ${text}\n\n`;
          }
        }

        const frameId = (frame) => Number(frame.split("\n")[0].slice("id: ".length));

        let lastId = 0; // what the EventSource remembers
        for (const frame of stream()) {
          lastId = frameId(frame);
          console.log("got", lastId);
          if (lastId === 2) break; // the connection drops
        }

        for (const frame of stream(lastId)) {
          console.log("got", frameId(frame)); // got 3, got 4
        }
        ```

## What goes over the wire

Each SSE message is an `id:` line (the `seq`) and a `data:` line (a JSON envelope). The `idem_key` stays on the server; the reader uses it and strips it. Live thinking deltas go out as `artifact` frames with `operation: "replace"`, each holding the full text so far.

```text
# Attempt 1: one model call (taskB) streams 3 live deltas, then 2 deterministic frames
id: 43
data: {"type":"artifact","data":{"artifact":"model_thinking","operation":"replace",
       "value":["...final reasoning so far"]}}                                  taskB~cs#2
id: 44
data: {"type":"status","data":{"message":"SOURCE_B returned 88 rows","state":"completed"}}  taskB#0
id: 45
data: {"type":"plan","data":{"plan_id":"plan-1","steps":[{"id":"step-2","status":"done"}]}}  taskB#1

# Attempt 2: crash and replay; the model streams only 2 deltas this time
id: 58 ...artifact...         taskB~cs#0  (already seen: skipped)
id: 59 ...artifact...         taskB~cs#1  (already seen: skipped)
id: 60 {"type":"status",...}  taskB#0     (same idem_key as id 44: skipped)
id: 61 {"type":"plan",...}    taskB#1     (same idem_key as id 45: skipped)
```

The status is not shown again and the checkmark is not drawn twice, even though the delta count changed from 3 to 2. The same rule, identity from inputs and order from the write, shapes every id in the run; see [Step 4 · Identifiers that hold a run together](step-4-identifiers.md).

## Guardrails

- Never deduplicate on the ordering value; `seq` is new on every write by design
- Build the identity from position in the run, never from the clock or a random value
- Keep the durable log tolerant of duplicates, and seed the reader's `seen` set on reconnect
- Give any stream whose count changes on replay its own counter in the key
- Know whether a stream appends or replaces before you persist it, and always write a step's last frame
- End the stream on run status, not on a "done" event a crashed worker never writes
