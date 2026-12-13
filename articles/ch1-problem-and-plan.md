---
summary: "Who this series is for, the mistakes it teaches from, the agent we built, and the build order."
---

# Chapter 1 · Problem, design, and implementation plan

This series is for engineers designing an agent that real users will depend on. It teaches from the architecture mistakes we made building one, and from the small things behind them that nobody warned us about.

Most of those mistakes were not exotic. Each was a design decision we did not know we were making, so we made it by default:

| What went wrong | The decision we made by default | Where it is taught |
| --- | --- | --- |
| A default we injected kept overriding a country the user had already chosen | Where context enters the prompt, and what outranks it | [Step 2](step-2-context-injection.md) |
| An explicit reset to "no entities" read back as "nothing was set" | How state tells "empty" apart from "absent" | [Step 1](step-1-state-and-checkpoints.md) |
| The turn's save was cancelled whenever the browser closed the stream | Which code owns work that must finish | [Step 5](step-5-streaming-and-background-work.md) |
| A finished run deleted a newer request's lock | Whether every write to a lock proves ownership | [Step 6](step-6-distributed-locks.md) |

[Capstone 1](capstone-1-nine-silent-failures.md) tells all nine in full. Each page in the series takes one of these decisions, lays out the options, says what we chose and what it cost, and names the technique in the words the rest of the field uses.

## The agent we built

You need a concrete agent to make these decisions about, so the series follows one.

A user asks a business question. The agent drafts a research plan. A human reads the plan and approves it before any expensive tool runs. Then the agent carries the plan out over many tool calls and up to forty minutes, and produces a sourced report.

This is a **deep agent**: one that drafts a multi-step plan, waits for a human to approve it, then carries it out over many tool calls and many minutes. Its working state lives in a database, not in one process, so the run can pause and resume. The contrast case is a one-pass agent that calls a tool once and answers, which this series calls reactive mode ([Step 8a](step-8a-reactive-mode-prompt.md)).

The tutorial loop (call the model, run a tool, return the answer) hides most of the decisions in the table above. They appear the moment the agent has to wait for a person, run longer than one request, or be resumed by a different process. That is where our mistakes came from.

## The design decisions

Six decisions shape the implementation. [Chapter 2](ch2-designing-a-deep-agent.md) argues each one as the answer to a design question, so here they get one line each.

1. **Make state durable**, so a run survives a different request, worker, or deploy. See [what the nouns are and what states they can be in](ch2-designing-a-deep-agent.md#nouns-and-states).
2. **Inject context at a controlled boundary.** See [where the boundaries are](ch2-designing-a-deep-agent.md#boundaries).
3. **Plan before execution**, with a human approving the plan. See [where the human comes in](ch2-designing-a-deep-agent.md#where-the-human-comes-in).
4. **Name every moving part.** See [what the nouns are](ch2-designing-a-deep-agent.md#nouns-and-states).
5. **Separate progress from truth.** See [what happens when two things happen at once](ch2-designing-a-deep-agent.md#two-at-once).
6. **Use code for boundaries and prompts for judgment.** See [where the boundaries are](ch2-designing-a-deep-agent.md#boundaries).

## The implementation plan

We will build the system in this order:

```text
Chapter 2   Designing a deep agent: the questions to ask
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
Capstones   Nine silent failures; when the score passes
```
Identifiers make more sense after you have seen a plan pause and resume. Locks make more sense after the browser can double-click approval. Prompt design makes more sense after code already owns the boundaries.

## The lifecycle of a single run

Here is the full system we are going to build:

```mermaid
flowchart LR
    A[Question] --> B[Context<br/>injection]
    B --> C[Orchestrator<br/>drafts plan]
    C --> D{Human<br/>approval}
    D -->|approved| E[Queue<br/>FIFO]
    E --> F[Worker<br/>picks up]
    F --> G[Graph runs<br/>step by step]
    G --> H[Checkpoint<br/>after each step]
    G --> I[Streamed progress<br/>→ browser]
    H --> J[Final report<br/>persisted]
```

Here is what happens at each stage and what can go wrong at each boundary.

**Question.** The user's intent arrives as text. It is not yet enough to act on. The agent also needs to know who the user is, what they are permitted to see, and what defaults apply to their account.

**Context injection.** Before any model call, the system attaches what the model cannot derive from the message alone: account context, user permissions, locale, relevant business rules. The system has to keep "what the user typed" and "what the system added" apart on purpose. [Step 2](step-2-context-injection.md) covers this.

**Orchestrator drafts a plan.** The model reads the enriched question and produces a structured sequence of steps a human can read and evaluate: "query this source, verify that figure, draft this section" instead of "do research." [Step 3](step-3-planning-and-human-approval.md) covers this together with approval.

**Human approval.** The plan pauses at a gate. A human reads it and approves or rejects it. Only after approval does any expensive execution begin. This single gate means the run spans two or more HTTP requests, not one. [Step 3](step-3-planning-and-human-approval.md) covers this.

**Queue.** The approved plan is handed to a FIFO queue, keyed on the conversation thread. The API process returns immediately; the queue holds the intent durably until a worker is ready. [Step 7](step-7-queue-and-worker-execution.md) covers this.

**Worker.** A background worker dequeues the job and begins executing the plan. The worker is independent of the API process. It may run on a different machine, across a deploy boundary, or restart after a crash without the user knowing anything changed. [Step 7](step-7-queue-and-worker-execution.md) covers this.

**Graph runs step by step.** The worker runs the plan as a LangGraph graph, one node per step. Each node reads from state, does its work, and writes results back. [Step 1](step-1-state-and-checkpoints.md) covers how that state works.

**Checkpoint after each step.** After every node, LangGraph persists a checkpoint: a complete snapshot of state at that point. If the worker crashes at step 4, a new worker reads the checkpoint and resumes from step 4 instead of starting over. [Step 1](step-1-state-and-checkpoints.md) covers checkpoints.

**Streamed progress → browser.** As the graph runs, it emits progress events over SSE (server-sent events). The browser shows the report being built section by section. The SSE connection is ephemeral, and closing the browser must not stop the work. [Step 5](step-5-streaming-and-background-work.md) covers this.

**Final report persisted.** When the graph completes, the finished report is written to durable storage. The user can reload, share the link, or return a week later.

## Where the decisions hide

Each stage of that run happens in a different place:

- The **API process** handles the question and the approval.
- The **queue** holds the approved run until a worker is free.
- The **worker** executes the plan.
- The **checkpoint store** keeps state across crashes and deploys.
- The **stream** shows the browser live progress without keeping the work alive.

Every hand-off between two of these is a decision about who owns what. Most of our mistakes sat at one of those hand-offs, and most of them did not throw an error. The run finished, and the answer was still wrong. The rest of the series takes the hand-offs one at a time.

## Terms you'll meet

Chapters 2 and 3 use these words before the steps that teach them. One sentence each is enough to keep reading. Each links to its glossary entry and names the page that teaches it properly.

- **[Deep agent](glossary.md#deep-agent).** An agent that plans, pauses for approval, then executes over many steps with its state in a database. Defined above.
- **[Checkpoint](glossary.md#checkpoint).** The saved copy of the graph's state after each step. Any process can reload it and continue the run. Taught in [Step 1](step-1-state-and-checkpoints.md).
- **[Interrupt](glossary.md#interrupt).** The `interrupt()` call that pauses the graph to wait for a human. The pause is written into the checkpoint, so the HTTP request can end. Taught in [Step 3](step-3-planning-and-human-approval.md).
- **[SQS FIFO queue](glossary.md#fifo-queue).** An AWS queue that will not hand out a second message for a conversation while the first is still being worked on. That gives one worker per conversation. Introduced in the [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md), used in [Step 7](step-7-queue-and-worker-execution.md).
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
        The approval can take minutes or days, because a human reads and approves asynchronously. Holding an HTTP connection open that long is not possible in practice (timeouts, load balancers, client disconnects). Approval changes the system topology: the first request produces the plan and returns; the human approves out-of-band; a second request resumes the run. This requires (1) durable checkpointed state so any replica can pick up the run, (2) a pause mechanism (`interrupt()`) that serializes the graph to storage rather than blocking a thread, and (3) a separate resume endpoint that delivers the human's decision. The single-function model doesn't survive crossing an HTTP boundary.

*Next: [Chapter 2 · Designing a deep agent](ch2-designing-a-deep-agent.md). You have been handed this problem; work out the questions to ask before drawing any boxes.*
