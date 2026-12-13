---
summary: "Nine bugs from one review of a deep agent. None crashed. Each was one part of the system assuming something another part never promised."
---

# Capstone 1 · Nine silent failures in one agent

> **Read first if new to you:** Primers 3 to 9 in [Before you start](before-you-start.md).

> **Design question:** [How do I fix it for real?](ch2-designing-a-deep-agent.md#fixing-it-for-real) · **Principles:** Attack the Premise, Fix Root Causes

A streaming endpoint sent its final `end` event to the browser and then awaited the database save. The browser did the right thing and closed the connection the moment it saw `end`. That cancelled the server's next `await`, so the answer was never saved, and nothing logged it ([Bug 6](#6-the-post-stream-database-write-got-cancelled-when-the-client-hung-up)).

That bug was one of nine that a single code review found before a release. This page puts all nine in one place. Each one recalls its mechanism in a few lines and links back to the step that teaches the fix, so read it as the review of everything the build path covered: state, context, planning, identifiers, streaming, locking, durability and prompt boundaries.

The nine look unrelated. They share one shape, and seeing it is the point of the page. In every case one part of the system assumed something about another part, and nothing enforced it. The generator assumed code after its last `yield` runs. The lock release assumed the claim was still its own. The persistence code assumed an empty list and a missing value mean the same thing. [What the nine have in common](#what-the-nine-have-in-common) lays them side by side.

The agent behind them is a research agent for business questions. It takes a question, proposes a multi-step research plan, pauses for a human to approve it, then runs the approved plan and writes a report. The stack is ordinary: LangGraph for orchestration, middleware for context injection, DynamoDB for persistence, and Server-Sent Events for streaming progress to the browser.

## The system in plain English

Imagine a business user asks:

```text
Give me my sales.
```

That sentence is not enough by itself. The system needs to know what "my" means: which country, which product, which time period, and which earlier conversation should carry forward.

So the agent does four things:

1. It adds user-specific context before the model sees the question.
2. It asks the model to propose a research plan.
3. It pauses and waits for a human to approve or refine that plan.
4. It resumes later, runs the research, streams progress, and saves the final answer.

These steps do not happen inside one function call. A single user turn spans several HTTP requests, may resume on a different API replica, and depends on checkpointed state in DynamoDB.

None of the bugs below are "the model hallucinated" stories. They are ordinary engineering bugs at the boundaries around the model.

The bugs use the series' terms as they were taught: `thread_id`, state, checkpoint, `interrupt()`, `Command(resume=...)`, `plan_id`, `interrupt_id` and `claim_token`. Each is defined once in the [Glossary](glossary.md).

## One user turn, several HTTP requests

Most backend systems map one user action to one request. Deep mode does not. A single research turn spans at least three separate HTTP requests, over 30 minutes or more:

```text
POST /chat/stream?mode=deep        <- proposal: fresh question, starts the graph
  -> streams plan as SSE
  -> closes at "interrupt" frame (graph pauses, no "end" sent)

POST /deep/{thread_id}/plan/refine <- optional: user wants changes
  -> Command(resume={type: refine, feedback: "..."})
  -> streams updated plan, closes at "interrupt" again

POST /deep/{thread_id}/approve/async <- user locks the plan
  -> validate plan_id + interrupt_id
  -> stage resume decision in checkpoint
  -> write run-state queued
  -> enqueue FIFO message
  -> return 202 queued

GET /deep/{thread_id}/events       <- browser watches research
  -> tail curated event log until run-state completed/failed
```

These are independent HTTP requests, possibly from different browser tabs, different API replicas, and minutes apart. What links them is the checkpoint, keyed by `thread_id`.

### How the checkpoint ties them together

Every LangGraph node that runs writes its output to the checkpoint. When `submit_plan` calls `interrupt()`, the graph pauses and LangGraph writes the interrupt payload, including the plan, the prompt, and gate metadata, to the checkpoint's pending writes. The HTTP request finishes and the SSE stream closes, but the graph state stays in DynamoDB, waiting.

```python
# gate.py - submit_plan tool
decision, feedback = _decision_of(
    interrupt({
        "kind": "plan_approval",
        "thread_id": thread_id,
        "owner_id": owner_id,
        "interrupt_id": f"{plan.plan_id}:{plan.modification_count}",
        "plan": plan.model_dump(),
        "prompt": prompt,
    })
)
# Everything above interrupt() re-runs on every resume.
# Everything below runs only after the human decision arrives.
```

The plan is therefore stored twice:

- As graph state in the `plan` channel, so later graph nodes can read it.
- As part of the pending interrupt payload, so the HTTP approval endpoint can check the exact plan before resuming.

That is why `read_pending_gate(thread_id)` can see the plan before the graph resumes. It reads the pending interrupt payload straight from the checkpointer, with no graph compile, to check preconditions. Reading and staging pending writes this way relies on how LangGraph stores them rather than on a documented API, so [Step 7](step-7-queue-and-worker-execution.md#persist-intent-before-you-enqueue) pins the LangGraph version and tests resume after every upgrade. A refine request may resume synchronously to produce another plan. The approve request stages the approval in the checkpoint, writes run-state as `queued`, enqueues a FIFO message, and returns `202 queued`.

```python
# deep.py router - approve endpoint
gate = read_pending_gate(thread_id)
if gate is None:
    raise HTTPException(404)
if gate["plan"]["plan_id"] != payload.plan_id:
    raise HTTPException(409, "plan_id_mismatch")
if gate["interrupt_id"] != payload.interrupt_id:
    raise HTTPException(409, "interrupt_id_mismatch")
if not acquire_resume_claim(thread_id):        # Step 6: a second click gets 409
    raise HTTPException(409, "already_resuming")

run_id = new_run_id()
persist_resume_decision(thread_id, {"type": "approve"})
put_run_state(thread_id, run_id, status="queued")
enqueue_deep_run(thread_id, run_id)
return {"status": "queued", "run_id": run_id}
```

The two ids do different jobs. `plan_id` names the logical plan and may stay the same across refinements, so it catches an approval aimed at a different plan. `interrupt_id` changes with every pause, so it catches the more common case, a stale tab:

```text
Tab A sees the plan at pause p1:0
Tab B refines it; the graph pauses again at p1:1
Tab A clicks approve with interrupt_id p1:0
API reads pending gate p1:1
API returns 409 interrupt_id_mismatch
```

[Step 3](step-3-planning-and-human-approval.md) explains why the id is built from the plan id and its revision count rather than a random UUID: the line that builds it runs again on resume.

Later, the worker receives the queue message and calls `agent.astream_events(None, config)`. The approval is not in the SQS message and not in an ordinary state channel. It is already staged in the checkpoint's pending writes.

### Why the checkpoint and the resume claim live in the same DynamoDB table

LangGraph does not support concurrent runs on a single thread. Two approve clicks racing, or two browser tabs both hitting approve, would run the research plan twice and leave the final checkpoint to whichever process finished last. To prevent this, we write a claim item to DynamoDB before every resume:

```text
DynamoDB table: agent-checkpoints
|- Checkpoint items  (LangGraph's own PK/SK scheme per thread + step)
\- Claim items       PK = "CLAIM#{thread_id}", SK = "RESUME"
                     Fields: claim_token, expires_at, ttl
```

The claim has to be visible to every API replica, so it cannot live in process memory. It sits in the checkpoint table, beside the state it protects. It is the acquire-with-expiry, token-guarded-release claim from [Step 6](step-6-distributed-locks.md). Bug 8 below is what happened before release checked the token.

## State channels and middleware

### What a LangGraph channel is

Each state key is a channel with its own update rule. The default, `LastValue`, replaces the value on each write. Like every checkpointed key, it keeps its old value when a turn does not write it, and [Step 1](step-1-state-and-checkpoints.md#merge-rule-and-lifetime-are-separate-choices) explains why that matters for keys that belong to one turn. `messages` appends instead.

Persisted channels in our agent included:

```text
messages          DeltaChannel    Full transcript: HumanMessage, AIMessage, ToolMessage
todos             LastValue       [{content, status}] managed by write_todos tool
plan              LastValue       Serialized Plan dict: plan_id, status, steps, modification_count
entity_groups     LastValue       [{country, brand, period}] written by submit_plan
raw_question      LastValue       User's verbatim question text
user_context      LastValue       Rendered context block (defaults + memory)
```

`DeltaChannel` is a LangGraph channel, marked beta in LangGraph 1.3, that appends through a reducer and saves each step's new writes instead of the whole list, rebuilding the list on load. [Step 1](step-1-state-and-checkpoints.md) shows the simpler `add_messages` form.

### Why we split state across two TypedDicts in two files

`create_deep_agent` builds the graph's state schema from `state_schema=` plus the `state_schema` that each middleware declares. We used that to put each channel declaration beside its only writer:

```python
# gate.py
class DeepState(DeepAgentState):
    plan: NotRequired[dict[str, Any]]
    entity_groups: NotRequired[list[dict[str, Any]]]

# proposal_context.py
class _UserContextState(AgentState):
    raw_question: NotRequired[str]
    user_context: NotRequired[str]

# graph.py
graph = create_deep_agent(
    ...,
    state_schema=DeepState,
    middleware=[UserContextMiddleware(), ...],
)
```

At build time, the two are merged: `DeepState` and `_UserContextState` become one checkpointed schema. At runtime they are indistinguishable, but in the source each channel declaration sits beside the code that writes it. What it costs: dropping `UserContextMiddleware` from the middleware list still compiles and runs, and the two channels disappear from the checkpoint without a word, the same kind of gap Bug 5 fell into. A startup check that the built schema has `raw_question` and `user_context` would turn that into an error.

### Where the context block goes

Before the model sees the user's question, the agent adds user-specific context: defaults and entities from earlier in the conversation. Four places could hold that block:

| Place | Why it was rejected or chosen |
|---|---|
| The system prompt | Rejected. The orchestrator prompt is the same for every request and is cached. |
| A message saved in the checkpoint | Rejected. The block would pile up in history, one copy per turn. |
| A tool the model calls | Rejected. It costs an extra model and tool round trip, and the model can skip it. |
| Middleware, just before each model call | Chosen. It runs after the checkpoint is read, on every call, and nothing it adds is saved. |

```python
class UserContextMiddleware(AgentMiddleware):
    state_schema = _UserContextState

    def wrap_model_call(self, request: ModelRequest, handler):
        return handler(self._inject(request))

    async def awrap_model_call(self, request: ModelRequest, handler):
        return await handler(self._inject(request))

    def _inject(self, request: ModelRequest) -> ModelRequest:
        context = str((request.state or {}).get("user_context") or "")
        if not context:
            return request
        ...
        return request.override(messages=messages)
```

`request.override(messages=...)` returns a new `ModelRequest`. It does not change state. The injected copy is gone after the model call, the checkpoint stays clean, and the middleware reads its own declared channels from `request.state`.

What it costs: the injection never appears in the saved transcript, so nobody reviewing a conversation sees it, and every assumption the injection code makes about the message list becomes a correctness risk. Bugs 2 and 3 are two of those assumptions failing.

## 1. Injected context kept overriding a decision the user already made

Middleware injected the user's default entities, country Australia, on every model call, including execution calls after a human had approved a plan for Germany. The model resolved Germany correctly at plan time, so this is neither Step 1's stale state nor Step 2's plan-time precedence bug. During execution the block was injected again on the user's latest message, the approval reached the model only as a tool result, and the report came back about Australia. [Step 8](step-8-orchestrator-prompt.md#the-case-that-has-to-be-both) steps through the bug and shows the shipped prompt text.

The obvious fix was to stop injecting once `plan["status"] == "locked"`. It would have broken multi-turn sessions.

**Principle · Attack the Premise.** The status gate rested on one sentence: the plan channel tells a model call which phase it belongs to. Test the sentence on its own. On turn 2 of the same thread the `plan` channel, a `LastValue`, still holds turn 1's locked plan, so a planning call would read "locked" and lose the defaults it needs. The premise is false, so any gate built on plan status fails the same way. [Chapter 2](ch2-designing-a-deep-agent.md#fixing-it-for-real) writes the premise test out.

The shipped fix moved the precedence rule into the context block's own label, where the model reads it beside the conversation that shows the approval. That makes a correctness rule, which country the report covers, depend on the model following text. A code gate would need a signal that belongs to one run rather than to the thread. The fourth production bug at the end of this page adds exactly such a signal, a run id stamped on the plan, for a different purpose.

## 2. A framework dependency inserted a synthetic HumanMessage

The context middleware attached its block to the latest `HumanMessage` in the request. `deepagents` installs a summarization middleware unconditionally, and near the context limit it replaces old history with a synthetic `HumanMessage` tagged `lc_source: "summarization"`. The original user message may already be gone. Our reverse scan found the summary, attached the context to it, and so labeled summarizer prose as the user's own words. The fix skips messages with that tag, and logs when the scan ends without finding a user message. [Step 2](step-2-context-injection.md#two-ways-it-goes-wrong) shows the corrected scan.

When your code looks for "the latest item of type X in a list," list every party that can insert an X. Framework middleware can insert objects that pass `isinstance(msg, HumanMessage)` without being user input.

## 3. A search loop continued past its target and decorated the wrong message

The injection code scanned backward through the message list looking for a `HumanMessage` with string content. The original condition:

```python
if isinstance(msg, HumanMessage) and isinstance(msg.content, str):
    # inject here
```

LangChain messages can carry list-form content for multimodal inputs such as images and documents. If the latest human message has list content, the condition fails and the loop **keeps going backward** until it finds an older string message.

```text
Message list (newest at the bottom):

  index 0  HumanMessage  "Give me Germany sales"     ← Turn 1 (string content)
  index 1  AIMessage     "Here are the results..."
  index 2  HumanMessage  [image, "Compare these"]    ← Turn 2 (LIST content, fails check)

Backward scan starts at index 2:
  index 2 → HumanMessage but content is list → FAIL → keep going
  index 1 → AIMessage → skip
  index 0 → HumanMessage with string → MATCH → inject here ✗ WRONG TURN
```

Turn 2's context block is attached to turn 1's question, which the model has already answered, and turn 2's own message reaches the model with no defaults at all.

The fix was to separate "not the target" from "the target exists but cannot be processed":

```python
for i in range(len(messages) - 1, -1, -1):
    msg = messages[i]
    if not isinstance(msg, HumanMessage):
        continue
    if msg.additional_kwargs.get("lc_source") == "summarization":
        continue
    if not isinstance(msg.content, str):
        logger.warning(
            "user_context not injected: latest human message has %s content",
            type(msg.content).__name__,
        )
        return request
    # inject and return
logger.warning("user_context not injected: no user message in request")
return request
```

In a backward search, failing the capability check should not quietly move the search to an older item. When you find the right item but cannot act on it, stop and log. The cost is that a turn with list content now gets no context, logged. Adding the block as an extra text part of the list would serve those turns too.

??? tip "New to this? Skip versus stop in a search"
    A search for "the latest X" has two kinds of miss. An item that is not an X should be skipped. An item that is the X, but one you cannot use, should end the search, because every older item is the wrong answer. Return why the search ended, so the caller can log the second case.

    === "Python"

        ```python
        messages = [
            {"role": "user", "content": "Give me Germany sales"},
            {"role": "assistant", "content": "Here are the results"},
            {"role": "user", "content": ["<image>", "Compare these"]},
        ]

        def latest_text_wrong(msgs):
            for m in reversed(msgs):
                if m["role"] == "user" and isinstance(m["content"], str):
                    return m["content"]
            return None

        def latest_text(msgs):
            for m in reversed(msgs):
                if m["role"] != "user":
                    continue                       # not the target: keep looking
                if not isinstance(m["content"], str):
                    return None, "latest user message is not text"   # stop
                return m["content"], "ok"
            return None, "no user message"

        print(latest_text_wrong(messages))  # Give me Germany sales
        print(latest_text(messages))        # (None, 'latest user message is not text')
        ```

    === "JavaScript"

        ```javascript
        const messages = [
          { role: "user", content: "Give me Germany sales" },
          { role: "assistant", content: "Here are the results" },
          { role: "user", content: ["<image>", "Compare these"] },
        ];

        function latestTextWrong(msgs) {
          for (const m of [...msgs].reverse()) {
            if (m.role === "user" && typeof m.content === "string") return m.content;
          }
          return null;
        }

        function latestText(msgs) {
          for (const m of [...msgs].reverse()) {
            if (m.role !== "user") continue; // not the target: keep looking
            if (typeof m.content !== "string") {
              return { text: null, why: "latest user message is not text" }; // stop
            }
            return { text: m.content, why: "ok" };
          }
          return { text: null, why: "no user message" };
        }

        console.log(latestTextWrong(messages)); // Give me Germany sales
        console.log(latestText(messages));      // { text: null, why: 'latest user message is not text' }
        ```

    The wrong version returns turn 1's question and looks like it worked. The right one returns nothing and says why.

## 4. User-influenced text inside a trusted block could forge its own closing delimiter

The context block closes with `[/User context]`, and part of the block comes from session summaries we do not fully control. If that text ever contained the literal delimiter, it would close the block early and the rest would pose as the user's words. The fix lowercases the delimiter inside injected text before embedding it. [Step 2](step-2-context-injection.md#two-ways-it-goes-wrong) shows what the model sees with and without the escape.

This is prompt injection through a delimiter. A model is not a parser, so a lowercased tag may still look like a boundary to it. What the escape guarantees is narrower: only your code ever writes the real closing tag.

## 5. A three-file invariant had no structural owner and no error on violation

Starting a new turn required writing three keys together: the message, and two `LastValue` keys, the raw question and the context block, even when the context is empty. The rule lived in a hand-built dict in one file, the channel declarations in another, and the readers in a third. A caller that wrote only `messages` would quietly keep the previous turn's `raw_question` and `user_context`. The fix was a factory function, `build_proposal_graph_input`, placed beside the channel declarations. This is the France and Germany bug from [Step 1](step-1-state-and-checkpoints.md#turn-the-convention-into-an-api).

A rule can be held by a type signature, a factory function, a documented convention, or someone's memory, in that order from strongest to weakest. [Step 1](step-1-state-and-checkpoints.md#turn-the-convention-into-an-api) goes one rung above the factory: it returns a `TypedDict` with `Required` keys, so the type checker flags a missing key in CI.

## 6. The post-stream database write got cancelled when the client hung up

A streaming endpoint sent its `end` event and then awaited the database save. The frontend correctly closes the SSE connection as soon as it sees `end`. In our server a client disconnect raised `CancelledError` at the generator's next `await`, and the save never ran. Since Python 3.8, `CancelledError` inherits from `BaseException`, so no `except Exception` block logged it. If the generator is closed at the `yield` instead, the save never runs and there is no exception at all.

The fix starts the save as a background task before yielding `end`. [Step 5](step-5-streaming-and-background-work.md) weighs the three places the save can run: await it before `end`, which is simple and correct when the write is fast; start it as a task before `end`, which survives the disconnect but not a deploy; or hand the whole run to a worker, which is where deep runs went next. [Primer 5](primer-5-async-python.md) shows cancellation itself.

Any `await` in an SSE generator after the terminal event is a race against the client disconnecting.

## 7. Writer and reader used different keys for the same record

Chat history is stored in DynamoDB under `chat_id`. The approval payload marked `chat_id` as optional.

The writer used a fallback:

```python
key = payload.chat_id or payload.session_id
```

but every reader used only `chat_id`:

```python
history = get_history(payload.chat_id or "")
```

When the frontend omitted `chat_id`, the write succeeded under `session_id`. The reader had no `chat_id`, so it loaded no history. Deep mode looked stateless for that traffic, with no error anywhere.

Quick mode kept writer and reader consistent by skipping the write when `chat_id` is absent:

```python
if not chat_id:
    logger.info("skipping persistence: no chat_id")
    return
```

That still drops history for those requests, but on purpose and with a log line. If a field is optional, some callers will omit it, and writer and reader must handle that absence the same way, or you create rows that no reader will ever find.

## 8. The lock release did not prove it still owned the lock

The resume claim expires after 30 minutes, and the run deleted it on completion with an unconditional `delete_item`. A run that outlived its lease could therefore delete a second request's newer claim and reopen the double-run window. The fix stores a per-claim token on acquire, makes release conditional on it, and logs a skipped release at info level. That is the token-guarded delete in [Step 6](step-6-distributed-locks.md#release-must-prove-ownership).

The token stops a late run from deleting someone else's claim. It does not stop the late run itself. Once a lease lapses while its run is still working, two runs are live, and [Step 6](step-6-distributed-locks.md#the-lease-must-be-short-the-work-is-long) handles that separately: the lease is renewed on every checkpoint write, and a write fence rejects the old run's saves.

## 9. Embedding stateful context in message records made an explicit reset invisible

After each completed turn, we saved session state, including resolved entities such as country, brand, and time period, as a field on the assistant message record in DynamoDB. The next turn scanned message history in reverse to find the most recent record with that field and injected it as context.

Three small conveniences combined to lose an explicit reset.

First, the state field was coerced before storage:

```python
entity_groups = values.get("entity_groups") or None
```

An explicit reset to `[]` became `None`.

Second, the persistence layer skipped `None` fields:

```python
if md.entity_groups:
    item["entity_groups"] = md.entity_groups
```

The reset turn was written with no `entity_groups` attribute at all.

Third, the read path scanned backward for the most recent non-empty value:

```python
for msg in reversed(memory):
    groups = msg.get("entity_groups", [])
    if groups:
        return groups
```

So the scan skipped the reset turn and landed on an older populated turn, bringing back stale state.

The fix moved session state, entity groups included, out of message records and into a store of its own, where each write replaces the last:

```python
# writer, at the end of a turn
state_value = values.get("session_state")
if state_value is not None:
    store.put(session_id, state_value)

# reader, at the start of the next turn
state_value = store.get(session_id)
```

`None` means the state channel was never set, and the stored row stays as it was. `[]` means an explicit reset and overwrites the stored value.

**Principle · Fix Root Causes.** The symptom showed up in the scan, and patching the scan looks like the small fix. It cannot work, because by the time the scan runs, a turn that reset the entities and a turn that never touched them have the same row, with no `entity_groups` attribute. Writing `[]` faithfully would fix this one case and still leave every reader scanning history for a value a direct lookup could give. The first wrong decision was storing session state inside message records, and the fix went there.

## What the nine have in common

None of the nine crashed or showed the user an error. Read each bug as one sentence: one part of the system assumed something, and another part, which never agreed to it, broke it.

| Bug | The assumption | Who broke it | What closes it |
| --- | --- | --- | --- |
| 1. Context overrode the plan | Defaults apply on every model call | The approval, which reached the model only as a tool result | A precedence rule in the context block's label |
| 2. Synthetic message | Only the user writes a `HumanMessage` | The framework's summarization middleware | Skip messages tagged as summaries |
| 3. Scan moved to an older turn | A failed check means "not the target" | A multimodal message with list content | Stop and log when the target cannot be used |
| 4. Forged delimiter | Text inside the block never contains its closing delimiter | Session summaries we do not fully control | Escape the delimiter before embedding |
| 5. Three-file invariant | Every caller writes all three turn keys | Any caller that wrote only `messages` | A factory beside the channel declarations |
| 6. Save cancelled | Code after the last `yield` runs | The browser, by closing on `end` | Start the save as a task before `end` |
| 7. Wrong key | Reader and writer agree on the key | The writer's fallback to `session_id` | One rule for a missing `chat_id`, followed by both |
| 8. Lock release | The claim is still ours | A second request after the lease expired | Release only with our `claim_token`; renewal and a write fence for the late run |
| 9. Invisible reset | Empty and absent mean the same thing | `x or None` and a skip-`None` write | A state store with overwrite |

Most of the "who broke it" column is not a bug in someone else's code. The framework, the browser, a second request and an optional field all did what they were allowed to do.

That gives a review habit that would have caught each of these, and it is the one the review used:

- At each boundary (your code and the framework, two files, two processes, two turns, a writer and its readers), write down what one side assumes about the other.
- For each assumption, list every party that can break it: the framework, another caller, the browser, a second replica, a later turn, an old tab.
- Read library source when your code depends on what the library inserts or raises. Bugs 2 and 6 came from behavior that is easy to miss in the docs.
- Check the effect, not the response. Read back the saved row, the prompt the model actually got, and the claim left in the table.

The agent runs on LangGraph, Python 3.11, DynamoDB, and Starlette SSE, but context injection targeting, lock ownership, async cancellation, and writer-reader key mismatch come up in any agent with these parts.

## Four more from production

The nine above came from a single pre-release review. These four arrived as production fixes in the following weeks. Not all were silent (the event-loop one failed loudly), but each is again an assumption one part of the system made about another.

### Quadratic writes from replace-semantics streaming

The persistence code assumed each streamed frame was new text. Reasoning reached the event log as `thinking.delta` events, and despite the name each one carried the *full* reasoning text so far (replace semantics). Persisting every delta means N deltas write O(N²) bytes into one DynamoDB partition key, which hit the per-partition limit of about 1,000 write units a second in the middle of a run.

The fix persists a live frame at most once every 2 seconds per step, and always writes a step's last frame. The SSE path to the browser is unchanged; only the durable-log write is coalesced. Each frame still grows with the trace, and a DynamoDB item cannot exceed 400 KB. [Step 7a](step-7a-event-feed-and-idempotency.md#replace-frames-write-the-latest-not-every-one) weighs this against writing only the new tokens.

Find out whether a stream appends or replaces before you decide what to persist, and do not trust the event's name to tell you.

### Async client bound to a per-job event loop

The worker assumed a cached client works on any event loop. Each worker job called `asyncio.run()`, which creates and closes a new event loop per job. A cached `httpx.AsyncClient` is bound to the loop that created it, so on the second job the first data-service call died with `Event loop is closed`.

The fix is one process-lifetime `asyncio.Runner`, with pooled clients closed at shutdown. The cached clients also remember, by weak reference, the loop that created them, and raise a named error if a job ever uses them on a different loop. [Step 7](step-7-queue-and-worker-execution.md#one-event-loop-per-process) has the code.

An async client must never cross event loops. In a worker that runs many jobs, give the process one loop.

### Burned timeout retried

The retry code assumed a timeout meant nothing happened. `ReadTimeout` was classified as retryable, so a call that had already spent its full 300-second timeout was sent again for another 300 seconds. Two exhausted attempts burned 600 seconds on work that had no reason to finish faster.

A `ReadTimeout` means the request was sent and no response arrived in time. The server may still be working on it, so retrying sends a duplicate with no guarantee the first copy did nothing. The fix retries only failures that happen before the request is sent (`ConnectError`, `ConnectTimeout`) and responses that say the server refused the work (`429`, `503`), with jittered exponential backoff. [Step 7](step-7-queue-and-worker-execution.md#retry-only-what-never-started) covers the weaker case of a `502`.

Decide retries by where the failure happened. A failure before the request left is safe to retry. A failure after the server had it is spent budget and maybe a duplicate.

### Stale plan re-persisted on a follow-up turn

The exit path assumed the value in the `plan` channel belonged to this turn. The channel is `LastValue`, and the exit path persisted the plan onto every completed turn's DynamoDB record, including follow-up turns that never called `submit_plan`. A stale plan from an earlier turn was stamped onto a follow-up row and later came back as the current plan.

The fix stamps `plan.minted_run_id = deep_run_id` when the plan is created and persists the plan only when `plan.minted_run_id` matches the current turn's `deep_run_id`. It fails open when either is absent.

A `LastValue` channel written only at plan time, combined with end-of-run persistence on every turn, re-persists the old value. Store which run wrote the value, and compare it with the run that is saving.

---

!!! check "You should now understand"
    - Why each of the nine bugs is one part of the system assuming something another part never promised
    - How to find who can break an assumption at a boundary: the framework, another caller, the browser, a second replica, a later turn, an old tab
    - Why a fix belongs at the first wrong decision, not where the symptom showed up
    - Which step teaches the fix for each bug

??? question "Final review"
    **Pick any one bug in the table above. Name the chapter that should have taught you to catch it, the assumption that failed, and the smallest test or review question that would expose it.**

    ??? success "Example answer"
        For "lock release," the chapter is [Step 6 · Distributed locks](step-6-distributed-locks.md). The failed assumption is that the claim is still ours when we release it. The review question is: "Does release prove ownership with the current claim token, or does it delete by thread id alone?" The test is a takeover scenario: A acquires, A's lease expires, B acquires, A attempts release, and B's claim must remain.

**Next:** [Bridge · Evaluating an agent](bridge-evaluation.md) covers what an evaluation measures and how a score can mislead. Capstone 2 then moves from infrastructure to design: what the model sees, and how much it may do.
