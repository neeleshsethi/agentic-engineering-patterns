---
summary: "Who this series is for, the four design decisions we made by default and what each one broke, in the order you face them, then the agent we built and the build order."
---

# Chapter 1 · Problem, design, and implementation plan

> **Read first if new to you:** Primers 3 to 9 in [Before you start](before-you-start.md).

A user's account default was Australia. They asked for a brand's sales without naming a country, so the agent's draft plan used the default. They changed the plan to Germany and approved it. The report came back about Australia. Nothing errored. While the plan ran, our middleware added the user's defaults to every model call, the change to Germany reached the model only as tool results, and nothing in the design said that a choice the user had already made outranks a default the system adds.

This series is for engineers designing an agent that real users will depend on. It teaches from the architecture mistakes we made building one.

Most of those mistakes were not exotic. Each was a design decision we did not know we were making, so we made it by default. The country bug was the decision "what outranks what in the prompt".

## Design in the order you face the decisions

Make these decisions in the order one turn's data flows through the agent:

1. **Shape the state.** Before any logic, list what the agent keeps between calls and what each value can mean, including "empty" and "missing".
2. **Draw the boundaries.** Decide where outside input enters the prompt, the user's own defaults included, and which source wins when two disagree.
3. **Give every piece of work an owner.** Decide which code is responsible for saving the result, and make sure nothing else can cancel it.
4. **Settle what runs share.** When two runs can touch the same record, decide how each write proves it still has the right to make it.

Each answer feeds the next. The context a turn injects is read from the state the last turn saved, so if state can't say "the user cleared this", no rule at the boundary can stop a stale value going in. And once you move work out of the request that started it, so that a closed browser can't cancel it, that work can also run longer than the lock it holds, which is where decision 4 starts. [Chapter 2](ch2-designing-a-deep-agent.md) asks these questions and more, one at a time.

Here is the map of the mistakes this series teaches from, in that order. Each row is a question you will face, the answer we gave without noticing, and what it broke. All four were caught in review before release, and none of them threw an error.

| # | Design question | The default we fell into | What broke | Where it is taught |
| --- | --- | --- | --- | --- |
| 1 | How does state tell "empty" apart from "absent"? | Save with `x or None`, skip writes of `None`, and scan back for the newest non-empty value | An explicit reset to "no entities" read back as "nothing was set" | [Step 1](step-1-state-and-checkpoints.md) |
| 2 | Where does context enter the prompt, and what outranks it? | Inject the account's defaults on every call, with no rule for which source wins | A default we injected kept overriding a country the user had already chosen | [Step 2](step-2-context-injection.md), [Step 8](step-8-orchestrator-prompt.md#the-case-that-has-to-be-both) |
| 3 | Which code owns work that must finish? | Save the turn inside the streaming response, after its last frame | The turn's save was cancelled when the browser closed the stream first | [Step 5](step-5-streaming-and-background-work.md) |
| 4 | When two runs share a lock, does every write prove ownership? | Release the lock with a plain delete | A finished run deleted a newer request's lock | [Step 6](step-6-distributed-locks.md) |

The steps follow the same order, with planning, approval and identifiers (Steps 3 and 4) between the second and third decisions. [Capstone 1](capstone-1-nine-silent-failures.md) tells these four and five more in full.

### 1 · Shape the state

After each turn, the agent saved the user's resolved entities (country, brand, time period) on the message record, and the next turn scanned back through history for the newest record that had them. When a user cleared their entities, three convenient lines lost the reset: `x or None` turned `[]` into `None`, the save skipped the `None`, and the backward scan skipped the empty turn and found an older value. The fix kept session state in a store that is overwritten directly, so `[]` and `None` stay two different answers.

??? tip "New to this? Empty versus missing"
    **Empty** means a value was set and holds nothing, such as `[]` after the user clears a filter. **Missing** means nobody set a value at all. They call for different actions: empty must overwrite what was there, missing must leave it alone. The shortcut `x or None` turns empty into missing, because an empty list counts as false.

    === "Python"

        ```python
        saved = {"countries": ["Germany"]}

        def save_shortcut(update):
            value = update.get("countries") or None     # [] becomes None
            if value is not None:
                saved["countries"] = value

        def save_kept_apart(update):
            if "countries" in update:                    # [] is a real answer
                saved["countries"] = update["countries"]

        save_shortcut({"countries": []})
        print(saved)
        save_kept_apart({"countries": []})
        print(saved)
        ```

        This prints `{'countries': ['Germany']}` and then `{'countries': []}`. The shortcut lost the reset.

    === "JavaScript"

        ```javascript
        const saved = { countries: ["Germany"] };

        function saveShortcut(update) {
          const value = update.countries?.length ? update.countries : null;   // [] becomes null
          if (value !== null) saved.countries = value;
        }

        function saveKeptApart(update) {
          if ("countries" in update) saved.countries = update.countries;      // [] is a real answer
        }

        saveShortcut({ countries: [] });
        console.log(saved);
        saveKeptApart({ countries: [] });
        console.log(saved);
        ```

        This prints `{ countries: [ 'Germany' ] }` and then `{ countries: [] }`. In JavaScript an empty array counts as true, so the shortcut has to check the length; the trap is the same.

### 2 · Draw the boundaries

The context the system adds to a call is outside input, like the user's message, and the two can disagree. That is the country bug from the top of this page. We decided where the defaults entered the prompt and never decided what outranks them. The obvious code fix, stop injecting once the plan is locked, would have broken the next turn: the plan key keeps last turn's locked plan, so a new planning call would read "locked" and lose the defaults it needs. That is decision 1 coming back. The shipped fix is text: the context block's own label says that a locked plan's entities win over its defaults, so the model reads the rule right beside the approval. A plan-time version of the same gap, where a default sometimes beat the country typed in the same message, is fixed by a priority rule in the prompt. Both stayed in the prompt, because deciding which entity in a conversation overrides a default is a reading of language.

### 3 · Give every piece of work an owner

A run finished, and the server streamed a final `end` frame to the browser and then saved the turn:

```python
yield end_event
await save_to_database(...)
```

Our frontend closes the stream the moment it sees `end`, which is correct client behaviour. The server framework cancels the response when the client leaves, so the save was cancelled too. The user saw the whole answer, the request returned `200 OK`, and the turn was missing from history. The response owned the save, and the browser decided when the response ended. The fix was to start the save as its own task before sending `end`. Any write placed after a stream's last frame runs only as long as the client allows, so work that must finish has to start before that frame.

### 4 · Settle what runs share

Before resuming a run, a request takes a lock on the conversation, which we call the claim. The claim expires after 30 minutes (its lease), so a run that dies can't hold the conversation forever. When a run finished, it released the claim with a plain delete. A run that outlived its lease had already lost the claim without knowing it, and a second request could take it and start its own run. When the first run finished, its delete removed the second request's claim, leaving the conversation unlocked while the second run was still going. The fix was one condition on the delete, so the database refuses it unless the claim is still the caller's.

## The agent we built

You need a concrete agent to make these decisions about, so the series follows one.

A user asks a business question. The agent drafts a research plan. A human reads the plan and approves it before any expensive tool runs. Then the agent carries the plan out over many tool calls and up to forty minutes, and produces a sourced report. Its working state lives in a database, not in one process, so the run can pause and resume. We call this a **deep agent**. The contrast case is a one-pass agent that calls a tool once and answers, which this series calls reactive mode ([Step 8a](step-8a-reactive-mode-prompt.md)).

The tutorial loop (call the model, run a tool, return the answer) hides most of the decisions in the table above. They appear the moment the agent has to wait for a person, run longer than one request, or be resumed by a different process.

## The design decisions

[Chapter 2](ch2-designing-a-deep-agent.md) works out the design as answers to eleven questions, from what "done" means to how you fix a bug for real. [The design on one page](ch2-designing-a-deep-agent.md#the-design-on-one-page) lists each question with the decision we made.

## The implementation plan

We will build the system in this order:

```text
Chapter 1   Problem, design, and implementation plan
Chapter 2   Designing a deep agent
Chapter 3   End-to-end architecture and orchestrator flow
Step 1      State and checkpoints
Step 2      Context injection
Step 3      Planning and human approval
Step 4      Identifiers
Step 5      Streaming and background work
Bridge      DynamoDB conditional writes and SQS
Step 6      Distributed locks
Step 7      Queue and worker execution (7a: the event feed)
Step 8      Orchestrator prompt (8a to 8e: reactive mode, clarifications,
            plan lifecycle, carryover, code layout)
Capstone 1  Nine silent failures
Bridge      Evaluation
Capstone 2  What the model sees, and what it may do
Capstone 3  Pull, don't push: an agent that holds big data
Case studies 1 to 6: file uploads, files across turns, the chart agent,
            steering a running answer, exporting an answer
```

The order is chosen so each step has what it needs. Identifiers, locks and prompt design each make more sense after you have seen, in turn, a plan pause and resume, a browser double-click approval, and code take ownership of the boundaries.

## The lifecycle of a single run

Here is the full system we are going to build:

```mermaid
flowchart LR
    A[Question] --> B[Context<br/>injection]
    B --> C[Orchestrator<br/>drafts plan]
    C --> D{Human<br/>approval}
    D -->|approved| E[Queue<br/>FIFO]
    E --> F[Worker<br/>picks up]
    F --> G[Agent works<br/>through the plan]
    G --> H[Checkpoint<br/>after each super-step]
    G --> I[Streamed progress<br/>to the browser]
    H --> J[Final report<br/>persisted]
```

Here is what happens at each stage and what can go wrong at each boundary.

**Question.** The user's intent arrives as text. It is not yet enough to act on. The agent also needs to know who the user is, what they are permitted to see, and what defaults apply to their account.

**Context injection.** Before any model call, the system attaches what the model cannot derive from the message alone: account context, user permissions, locale, relevant business rules. The system has to keep "what the user typed" and "what the system added" apart on purpose. [Step 2](step-2-context-injection.md) covers this.

**Orchestrator drafts a plan.** The model reads the enriched question and produces a structured sequence of steps a human can read and evaluate: "query this source, verify that figure, draft this section" instead of "do research." [Step 3](step-3-planning-and-human-approval.md) covers this together with approval.

**Human approval.** The plan pauses at a gate. A human reads it and approves or rejects it. Only after approval does any expensive execution begin. This single gate means the run spans two or more HTTP requests, not one. [Step 3](step-3-planning-and-human-approval.md) covers this.

**Queue.** The approved plan is handed to a FIFO queue, keyed on the conversation thread. The API process returns immediately; the queue holds the intent durably until a worker is ready. [Step 7](step-7-queue-and-worker-execution.md) covers this.

**Worker.** A background worker dequeues the job and begins executing the plan. The worker is independent of the API process. It may run on a different machine, across a deploy boundary, or restart after a crash without the user knowing anything changed. [Step 7](step-7-queue-and-worker-execution.md) covers this.

**The agent works through the plan.** The worker resumes the agent's LangGraph graph. The approved plan steps are the model's to-do list, and the model works through them with its tools, reading from state and writing results back. [Step 1](step-1-state-and-checkpoints.md) covers how that state works.

**Checkpoint after each super-step.** LangGraph saves a checkpoint, a complete snapshot of state, after each super-step of the graph. One super-step can hold several model calls. If the worker dies, a new one reloads the last checkpoint and re-runs only the work since then. [Step 1](step-1-state-and-checkpoints.md) covers checkpoints, and [Step 7](step-7-queue-and-worker-execution.md) covers what a crash re-runs.

**Streamed progress.** As the graph runs, it emits progress events over SSE (server-sent events). The browser shows the report being built section by section. The SSE connection is ephemeral, and closing the browser must not stop the work. [Step 5](step-5-streaming-and-background-work.md) covers this.

**Final report persisted.** When the run completes, the finished report is written to durable storage, so the user can reload the page or come back a week later. [Step 7](step-7-queue-and-worker-execution.md) covers how the worker finishes a run.

## Where one component hands off to another

Each stage of that run happens in a different place:

- The **API process** handles the question and the approval.
- The **queue** holds the approved run until a worker is free.
- The **worker** executes the plan.
- The **checkpoint store** keeps state across crashes and deploys.
- The **stream** shows the browser live progress without keeping the work alive.

Every hand-off between two of these is a decision about who owns what. Most of our mistakes sat at one of those hand-offs, and most of them did not throw an error. The rest of the series takes the hand-offs one at a time.

## Terms you'll meet

Chapters 2 and 3 use these words before the steps that teach them. One sentence each is enough to keep reading. Each links to its glossary entry and names the page that teaches it properly.

- **[Checkpoint](glossary.md#checkpoint).** The saved copy of the graph's state after each step. Any process can reload it and continue the run. Taught in [Step 1](step-1-state-and-checkpoints.md).
- **[Interrupt](glossary.md#interrupt).** The `interrupt()` call that pauses the graph to wait for a human. The pause is written into the checkpoint, so the HTTP request can end. Taught in [Step 3](step-3-planning-and-human-approval.md).
- **[SQS FIFO queue](glossary.md#fifo-queue).** An AWS queue that will not hand out a second message for a conversation while the first is still being worked on. Step 7 shows why a lock still backs it, because a run that outlives the queue's timeout can be handed to a second worker. Introduced in the [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md), used in [Step 7](step-7-queue-and-worker-execution.md).
- **[DynamoDB](glossary.md#dynamodb-terms) and [conditional write](glossary.md#conditional-write).** DynamoDB is the AWS database that holds checkpoints, run-state, locks and events. A conditional write succeeds only if a condition is true at that instant, so two racing writers get exactly one winner. Introduced in the bridge, used for locks in [Step 6](step-6-distributed-locks.md).
- **[Worker](glossary.md#worker).** A background process that takes an approved run off the queue and executes it, separate from the API process that handled the request. Taught in [Step 7](step-7-queue-and-worker-execution.md).
- **[Carryover](glossary.md#carryover).** Reusing what an earlier turn already resolved or retrieved, instead of asking or querying again. Taught in [Step 8d](step-8d-carryover-and-data-manifest.md).
- **[Data manifest](glossary.md#data-manifest).** A short index of the results the agent already holds, shown to the model in place of the data itself. Taught in [Step 8d](step-8d-carryover-and-data-manifest.md).

---

!!! check "You should now understand"
    - Why most of our mistakes were decisions made by default
    - The order to make the four decisions in: state, boundaries, ownership of work, what runs share
    - What a deep agent is, and why its decisions stay hidden in the tutorial loop
    - The design decisions that shape the implementation
    - The step-by-step build plan for the rest of the chapters

??? question "Try this"
    **Your team builds a request handler that calls an LLM, lets it pick tools, and returns the result, all in one HTTP request. They want to add human approval before any expensive tool runs. A colleague says: "Easy, just interrupt the function, wait for the approval callback, then resume." What breaks with that design, and what has to change?**

    ??? success "Answer"
        The approval can take minutes or days, because a human reads and approves asynchronously. Holding an HTTP connection open that long is not possible in practice (timeouts, load balancers, client disconnects). So approval splits the run across requests. The first request produces the plan and returns, the human approves later, and the run continues somewhere else. That needs (1) durable checkpointed state, so any process can pick up the run, (2) a pause mechanism (`interrupt()`) that saves the graph to storage rather than blocking a thread, (3) an endpoint that receives the human's decision, and (4) a way to run the long work outside that request. The approve request stores the decision, queues the run and returns `202`, and a worker resumes it. Running the forty-minute execution inside the approve request would tie it to one HTTP response, which is the mistake [Chapter 2](ch2-designing-a-deep-agent.md#where-the-human-comes-in) describes.

*Next: [Chapter 2 · Designing a deep agent](ch2-designing-a-deep-agent.md). You have been handed this problem; work out the questions to ask before drawing any boxes.*
