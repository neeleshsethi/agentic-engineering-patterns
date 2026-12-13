---
summary: "Let a user add a message to an answer that is already running. Four obvious designs fail; the one that works claims a queued row by conditional write and injects it before the next model call."
---

# Case study 5 · Send now: steering a running answer

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and the agent loop · [Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md).

> **Design questions:** [What happens when two things happen at once?](ch2-designing-a-deep-agent.md#two-at-once) · [Where does the human come in?](ch2-designing-a-deep-agent.md#where-the-human-comes-in) · **Principles:** Separate Before Serializing Shared State, Make Operations Idempotent, Model the Domain

A user asks *"Sales for Brand X in 2024."* While the data fetch runs, they type *"also split by region"*. Today that second message waits in a queue as a grey bubble, and runs after the first answer finishes. The user gets two answers one after the other, and the first one is already out of date by the time they read it.

**Send now** puts a button on the waiting bubble. Clicking it adds the message to the answer that is already running, so the user gets one answer covering both asks. If it is too late to join, the message simply runs next, as it does today. The aim is that no message is lost or answered twice; two cases where the first draft of this design misses that aim are under [Still open](#still-open).

This page is a design, written before any code. It is useful for the same reason [Case study 3](case-study-3-chart-agent.md) was: every obvious way to build this feature is wrong in a way you can name, and naming them is most of the design.

The safe mental model is:

> A steer is a **new message**; nothing the model already acted on is edited. It lives in the shared queue table, where every server can see it. The running loop **claims** it with a conditional write, just before its next model call, and never between a tool call and its result.

??? tip "New to this? Claiming a row with a conditional write"
    A **conditional write** changes a row only if a condition still holds when the write happens, and the database checks and writes as one step. Two servers that try to claim the same row both send the same write; one condition passes, the other fails. The failure isn't an error. It means someone else took it. Checking in your own code first and then writing is two steps, and both servers can pass the check before either writes.

    === "Python"

        ```python
        import threading

        table = {"MSG#a1": {"status": "queued"}}
        db_step = threading.Lock()   # stands in for the database doing check and write as one step

        def claim(key):
            with db_step:
                if table[key]["status"] != "queued":
                    return False          # someone else claimed it: a normal outcome
                table[key]["status"] = "placed"
                return True

        print(claim("MSG#a1"), claim("MSG#a1"), table["MSG#a1"]["status"])
        ```

        This prints `True False placed`. The second claim, from a replay or another server, adds nothing.

    === "JavaScript"

        ```javascript
        const table = { "MSG#a1": { status: "queued" } };

        // In the real system the database runs this check and write as one step.
        function claim(key) {
          if (table[key].status !== "queued") return false;   // someone else claimed it
          table[key].status = "placed";
          return true;
        }

        console.log(claim("MSG#a1"), claim("MSG#a1"), table["MSG#a1"].status);
        ```

        This prints `true false placed`.

## What already exists

Three shipped pieces make this possible:

| Piece | What it does |
| --- | --- |
| Message queue | A message sent mid-turn becomes a row `PK=QUEUE#<chat>`, `SK=MSG#<ms>#<uuid>` in the checkpoints table. Status goes `queued → placed → done` (or `unanswered` / `failed`). A `deliver` field is `"after_turn"`. A `claim_oldest` function places the next row and writes its user-history row in one transaction. |
| Reattach | A reopened tab streams the running turn, and the queued turns after it. |
| Queue button | While an answer streams, the send button reads **Queue**, and waiting messages show as grey bubbles. |

The quick answer is an agent loop with middleware:

```text
think (model call) → fetch data (tool call) → think → … → think → write the answer
```

Middleware runs at fixed points of that loop. The quick agent already has a few, described in [Capstone 3](capstone-3-pull-dont-push.md): the call cap, the turn-start rule, and the blocks of carried data and earlier turns put in front of the question before each call. Send now plugs into one point: **just before every think step** (`abefore_model`), the same hook the call cap uses.

## Four designs that don't work

Start here. Each one is what you'd build first.

| Obvious design | Why it fails |
| --- | --- |
| **Glue the text onto the original question.** | It rewrites a question the model already acted on. It breaks history, and it changes text already sent to the model and the screen. |
| **Cancel the running turn and restart with both questions.** | It throws away the finished data fetch, and the user waits for it again. |
| **Write the message into the running thread's state from the API.** | The running loop never sees a write it didn't make, and the message can land on an orphaned branch of the checkpoint. |
| **Keep steer requests in server memory.** | The app runs many workers across several tasks. The click and the running turn are often on different servers. |

The fourth row is the one that sets the shape. The click lands on whichever server the load balancer picks. So the only place both servers can see is the queue table, and the only safe way for two of them to agree on who takes a row is a conditional write. That is [Step 6](step-6-distributed-locks.md)'s lesson in a new place.

## The design

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API (any server)
    participant D as Queue table (DynamoDB)
    participant L as Running turn (another server)
    B->>A: POST send, when_busy=steer, same request_id
    A->>D: update row: deliver=this_turn (status still queued)
    Note over L: next think step
    L->>D: read this_turn rows
    L->>D: claim (conditional: status = queued) → placed, history row steered=true
    L->>L: add HumanMessage(steered), emit steer_applied
    L-->>B: SSE steer_applied
    B->>B: move bubble into the running turn
    Note over L,D: turn ends: unclaimed this_turn rows → after_turn
```

**1 · The button.** Each waiting bubble gets **Send now**. Clicking it sends the message again with `when_busy=steer` and the **same `request_id`**, so the server updates the existing row instead of adding a second one. On the `steer_applied` stream event, the bubble leaves the grey area and shows as a question inside the running turn. Deep runs don't get the button; deep keeps the queue only.

**2 · The send path.** The queue row's `deliver` field gains a second value, `"this_turn"`. The row stays in the table, never in server memory, so the click can land on any server.

**3 · The middleware.** Before every think step of the running quick turn:

```python
async def abefore_model(self, state, runtime):
    chat_id, lease = runtime.context.chat_id, runtime.context.lease   # this run's chat and lease
    rows = waiting_for_this_turn(chat_id)              # deliver=this_turn, status queued
    claimed = [r for r in rows if claim(r, lease)]     # conditional write: only if still queued
    if not claimed:
        return None                                    # nothing to add; the loop carries on
    emit_steer_applied(claimed)
    return {
        "messages": [HumanMessage(r.text, additional_kwargs={"steered": True}) for r in claimed],
        "steer_consumed": [r.msg_id for r in claimed],
    }
```

This is a sketch. `steer_consumed` has to be declared in the middleware's state schema with a reducer that appends, or the update fails or overwrites the list. The table calls should be async, so they don't block the server's event loop.

Four rules sit inside that function:

- **Where the message lands.** After the tool results, never between "the model calls a tool" and that tool's result. Model APIs reject that order. The hook fires only after every tool in the round has finished, so the order is always valid. It also fires before the very first think step, where a steer simply sits after the original question.
- **A new message.** The original question is never rewritten. The model already acted on it, and what was already streamed must not change.
- **Claimed once.** The claim is a conditional write on `status = queued`, the same pattern `claim_oldest` uses. Two servers racing, or a crash and replay, can't add the message twice. (A crash can still drop it; see [Still open](#still-open).) `steer_consumed` on the state records what was added.
- **The history row.** The claim writes the user-history row in the same transaction, with `steered: true` and a timestamp after the original question. The answer row is saved later, so history sorts as question, steered question, answer.

**Principle · Make Operations Idempotent.** A crash replay and a second server both run the same claim. The conditional write makes the second run add nothing, and reusing the `request_id` makes a second click update the row instead of adding one.

What the model sees:

```text
You:          Sales for Brand X in 2024
AI:           query_data(Brand X, 2024)
Tool result:  <data>
You:          also split by region            ← added here, steered
AI thinks:    sees both asks, may fetch by region, writes one answer
```

Step through one steer, then one that arrives too late:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">t = 0 · the turn runs</span>
      <div class="scrubber-caption">The quick turn has made its first model call and is fetching data. The user types a second message; it becomes a queued row and a grey bubble.</div>
      <pre class="scrubber-item">turn: think → query_data(Brand X, 2024) …
queue: MSG#…a1  "also split by region"  deliver=after_turn  status=queued</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 3 s · Send now</span>
      <div class="scrubber-caption">The click reaches whichever server the load balancer picks. It updates the same row by request_id. Nothing is held in memory.</div>
      <pre class="scrubber-item">server B: update MSG#…a1  deliver=this_turn   <span class="ok">← same row, not a second one</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 6 s · the fetch finishes</span>
      <div class="scrubber-caption">The tool round ends. Before the next think step, the middleware on server A reads this_turn rows for the chat.</div>
      <pre class="scrubber-item">server A: abefore_model → rows: [MSG#…a1]</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 6 s · the claim</span>
      <div class="scrubber-caption">A conditional write moves the row from queued to placed and writes the history row in the same transaction. If a replay or another server got there first, the condition fails and nothing is added.</div>
      <pre class="scrubber-item">claim MSG#…a1  if status = queued → placed   <span class="ok">← exactly once</span>
history: + "also split by region"  steered=true</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">t = 6 s · the model sees both</span>
      <div class="scrubber-caption">The message goes in after the tool result. The browser gets steer_applied and moves the bubble into the running turn.</div>
      <pre class="scrubber-item">messages: … tool result, HumanMessage("also split by region", steered)
SSE: steer_applied   <span class="ok">← one answer for both asks</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Too late · a click during writing</span>
      <div class="scrubber-caption">Another time, the user clicks after the last think step, while the answer is being written. No think step remains, so nothing claims the row.</div>
      <pre class="scrubber-item">turn: … think → writing the answer
queue: MSG#…b2  deliver=this_turn  status=queued   <span class="warn">← unclaimed</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Too late · turn end</span>
      <div class="scrubber-caption">At turn end, any this_turn row nobody claimed flips back to after_turn, so it runs next as a normal queued message. Nothing is lost.</div>
      <pre class="scrubber-item">turn end: MSG#…b2  deliver=after_turn   <span class="ok">← runs next, as today</span></pre>
    </div>
  </div>
</div>

**4 · Turn slicing: the bug you would ship.** Several parts of the code find "where this turn starts" by looking for the latest user message. A steered message looks like a new turn. Without a fix it would silently reset the call cap and drop carried data mid-turn, and the carried-data block would move in front of *"also split by region"*. One helper treats a steered `HumanMessage` as part of the turn before it, and every turn-start lookup must use it: the call cap, the streaming question id, turn start, carryover, held data, and the follow-up refresh, which picks "the question" as the latest user row before an answer. With a steer, that row would be only *"also split by region"*. It must join the original question with its steered rows.

To find them, list every `isinstance(..., HumanMessage)` in the codebase, and every check of a message's type or role, front end and back end. Cover each with a test, then make the helper the only way to ask where a turn starts. This is the [Model the Domain](ch2-designing-a-deep-agent.md#nouns-and-states) failure in miniature. The code had "a turn starts at the latest user message" as an unwritten assumption in six places, and a new kind of user message breaks all six.

**Principle · Model the Domain.** "The turn" was never a thing in the code, only a guess at where it starts, repeated in six backend places and two frontend ones. One helper gives it one definition, so the next new kind of message has one place to be taught.

**5 · Turn end.** Any `this_turn` row nobody claimed flips back to `after_turn`. This is the "too late" path. It happens when the click comes after the last think step: during answer writing, or on a turn that made no data call. Measured on 196 production quick turns over 14 days, 31% made no tool call, and answer writing after the last tool took a median of 24 seconds. Over a typical turn there is room to join for about half its length.

**6 · Stop.** Stop withdraws a steered message that was not claimed yet. It ends `unanswered` with reason `stopped`, the same as a queued one. A message already added to the turn is answered, or stopped, with that turn.

## History reload

The history read path needs no backend change. It returns rows sorted by timestamp, as they are, with no question-and-answer pairing, so the `steered` field reaches the frontend unchanged. The frontend draws history as a flat list, so question, question, answer renders fine. Two spots in the frontend need changes, both found by reading the history code rather than by testing:

| Spot | Problem | Fix |
| --- | --- | --- |
| The duplicate-user-message rule | It drops a user bubble when the one before it is also a user message in the same chat with the same text. So steering with identical text ("yes" then "yes") hides one. | Skip the rule when the row has `steered: true`. |
| Turn attachments and the latest-question lookup | Both look one user bubble back. With a steer, that is the steered one, so a file on the original question isn't linked to the answer, and a mid-turn refresh could latch onto the steered message. | Treat a steered bubble as part of the turn before it. |

Both are the frontend copy of the turn-slicing bug. Any code that assumes *one user message per turn* needs to learn the new rule.

## Edge cases

| Case | Result |
| --- | --- |
| Click during a data fetch | Joins after the fetch finishes. The fetch is not wasted. |
| Click during answer writing | Runs next, as queued. |
| Turn with no data call | Runs next, as queued. |
| Two steers in one tool round | Both added, once each, in send order. |
| Send now on the second of two waiting bubbles | Only that one joins. The first stays queued. |
| Stop after Send now, before it is claimed | Ends `unanswered`, reason `stopped`. |
| Server crash mid-turn | The replay sees the row already claimed and doesn't add it twice. |
| Click lands on another server | Works, because the row is in the table. |
| Refresh while a steered turn runs | Reattach streams the turn; the steered bubble shows as part of it. |
| Two tabs | Both see `steer_applied` and move the bubble. |
| Deep run | No Send now button. |

## Still open

- **A crash between the claim and the checkpoint.** The claim is saved in the table before the graph saves its new state. If the server dies between the two, the replay runs the hook again, the claim fails because the row is already placed, and the message is added zero times. One fix is to record which run claimed the row and, on every hook call, add any row this run placed that `steer_consumed` doesn't list yet. The same gap means `steer_applied` can reach the browser for a message the turn never kept.
- **Tying a steer to one turn.** The send marks the row `this_turn` without saying which turn. A click that lands just after the turn-end flip leaves a `this_turn` row with no running turn, and the next turn could pick it up as part of a different question. The send and the turn-end flip both need to name the turn they mean.
- **A framing line.** Should the steered message carry a short prefix such as *"Sent while you were working. Answer this together with the earlier question."*? A live A/B decides. It must not flip the answer's language in a non-English chat, so the test includes one. Whichever version gives one combined answer more reliably wins.

## How it will be checked

- **Unit tests:** a steer before the tool round ends, a steer after the last tool, the data-call budget unchanged by a steer, the call cap, and a crash replay that doesn't add the message twice.
- **Live lanes, backend:** no steer (regression), steer during the data fetch, steer during answer writing, a no-tool turn, two steers, steer then Stop, the next turn after a steered turn, history shows the steered question once, a non-English steer stays in its language, and the trace shows the injected message before the second model call.
- **Live lanes, frontend:** queue only (regression), Send now during the fetch, during writing, on the second of two bubbles, then Stop, reload, two tabs, keyboard, phone width, and the button hidden on deep runs.
- **Added after reading the history code:** reload after steering with the same text as the original; the original question has a file attached; a follow-up or refresh after a steered turn sees both questions.
- **Performance:** a turn with no steer stays within 5% of today. A steered turn is no slower than the same two asks queued. Click to `steer_applied` on screen stays under 500 ms at p50.

**What it costs.** One extra read of the queue table before every think step of every quick turn, steered or not. That is why the no-steer regression budget exists. The turn-slicing rule touches six backend call sites and two frontend ones, and any future code that finds "the latest user message" has to know about steers. And a steer can only join at a think step: during answer writing, a median of 24 seconds, it always falls back to the queue, as it does on the 31% of turns with no data call.

**Names for it.** **Mid-run steering**, also called **interrupt-and-inject** or **human-in-the-loop input during execution**. The claim is a **compare-and-set** on a shared row, which makes the claim **at most once** across retries and servers. Exactly once also needs the claim tied to the checkpoint, as Still open describes. Updating the row by `request_id` instead of adding one is an **idempotency key**.

**Principle · Separate Before Serializing Shared State.** The click and the running turn may be on different machines. The design gives them one shared row and one conditional write, and nothing else they both touch.

## Review checklist

- Is the new input a new message, never an edit of one the model already acted on?
- Does it live where every server can see it, not in one server's memory?
- Is it claimed by a conditional write, so a replay or a race can't add it twice?
- Is it injected only where the model API allows a user message: after a tool round, before a model call?
- Does every "find the latest user message" call site know about the new message kind?
- Is there a fallback when it's too late to join, and does it lose nothing?
- Is there a regression budget for turns that never use the feature?

---

!!! check "You should now understand"
    - Why the four obvious designs (glue, restart, write to state, keep in memory) each fail
    - Why the queue row, not the server, is the meeting point, and why the claim is a conditional write
    - Why the message is injected before a model call and never between a tool call and its result
    - How one new kind of user message breaks every "where does this turn start" lookup, front and back
    - What happens when a steer arrives too late, and why nothing is lost

??? question "Try this"
    **A teammate proposes a simpler claim: read the row, check `status == "queued"` in Python, then write `status = "placed"`. What goes wrong, and when?**

    ??? success "Answer"
        It is read-then-write, so two actors can both read `queued` before either writes. That happens when a replay starts while the first attempt is still running (a worker that was presumed dead but wasn't), or when two servers check the same chat's queue at once. Both pass the check, both add the message, and the model sees "also split by region" twice. The claim must be one conditional write: `update … condition status = :queued`. A failed condition is a normal outcome meaning someone else took it, as in [Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md). Because this claim also writes the history row in the same transaction, DynamoDB reports the failure as a cancelled transaction whose reason is `ConditionalCheckFailed`, so catch that.

*Next: [Case study 6 · Exporting an answer as a shareable artifact](case-study-6-export-artifacts.md) designs turning a finished answer into a branded page, deck or PowerPoint, built as a background job.*
