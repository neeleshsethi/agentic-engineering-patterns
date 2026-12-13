---
summary: "Who this series is for, the mistakes it teaches from, the agent we built, and the build order."
---

# Chapter 1 · Problem, design, and implementation plan

> **Read first if new to you:** Primers 3 to 9 in [Before you start](before-you-start.md).

This series is for engineers designing an agent that real users will depend on. It teaches from the architecture mistakes we made building one.

Most of those mistakes were not exotic. Each was a design decision we did not know we were making, so we made it by default:

| What went wrong | The decision we made by default | Where it is taught |
| --- | --- | --- |
| A default we injected kept overriding a country the user had already chosen | Where context enters the prompt, and what outranks it | [Step 2](step-2-context-injection.md) |
| An explicit reset to "no entities" read back as "nothing was set" | How state tells "empty" apart from "absent" | [Step 1](step-1-state-and-checkpoints.md) |
| The turn's save was cancelled whenever the browser closed the stream | Which code owns work that must finish | [Step 5](step-5-streaming-and-background-work.md) |
| A finished run deleted a newer request's lock | Whether every write to a lock proves ownership | [Step 6](step-6-distributed-locks.md) |

[Capstone 1](capstone-1-nine-silent-failures.md) tells these four and five more in full.

Here is the third one in a few sentences, because it shows the shape of most of them. A run finished, and the server streamed a final `end` frame to the browser and then saved the turn:

```python
yield end_event
await save_to_database(...)
```

Our frontend closes the stream the moment it sees `end`, which is correct client behaviour. The server framework cancels the response when the client leaves, so the save was cancelled too. The user saw the whole answer, the request returned `200 OK`, and the turn was missing from history. The fix was to start the save as its own task before sending `end`. The general lesson is that any write placed after a stream's last frame runs only as long as the client allows, so work that must finish has to start before that frame.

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
Case studies 1 to 4: file uploads, files across turns, the chart agent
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
    - What a deep agent is, and why its decisions stay hidden in the tutorial loop
    - The design decisions that shape the implementation
    - The step-by-step build plan for the rest of the chapters

??? question "Try this"
    **Your team builds a request handler that calls an LLM, lets it pick tools, and returns the result, all in one HTTP request. They want to add human approval before any expensive tool runs. A colleague says: "Easy, just interrupt the function, wait for the approval callback, then resume." What breaks with that design, and what has to change?**

    ??? success "Answer"
        The approval can take minutes or days, because a human reads and approves asynchronously. Holding an HTTP connection open that long is not possible in practice (timeouts, load balancers, client disconnects). So approval splits the run across requests. The first request produces the plan and returns, the human approves later, and the run continues somewhere else. That needs (1) durable checkpointed state, so any process can pick up the run, (2) a pause mechanism (`interrupt()`) that saves the graph to storage rather than blocking a thread, (3) an endpoint that receives the human's decision, and (4) a way to run the long work outside that request. The approve request stores the decision, queues the run and returns `202`, and a worker resumes it. Running the forty-minute execution inside the approve request would tie it to one HTTP response, which is the mistake [Chapter 2](ch2-designing-a-deep-agent.md#where-the-human-comes-in) describes.

*Next: [Chapter 2 · Designing a deep agent](ch2-designing-a-deep-agent.md). You have been handed this problem; work out the questions to ask before drawing any boxes.*
