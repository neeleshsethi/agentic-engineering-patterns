---
summary: "You are asked to design a deep agent. The questions to ask, in order, the mistake each first answer caused, and what replaced it."
---

# Chapter 2 · Designing a deep agent

> **Read first if new to you:** Primers 3 to 9 in [Before you start](before-you-start.md).

You have been asked to build an agent for a retail business. Commercial leaders will ask it multi-step sales questions, such as "compare BRAND_A sales in Germany and France, and tell me which channel drove the gap." It answers from four data sources, SOURCE_A through SOURCE_D, licensed per market. One requirement is fixed from the start. A human approves the research plan before anything expensive runs, because the plan spends real money on queries.

[Chapter 1](ch1-problem-and-plan.md) set out the problem and the mistakes this series is built on. This chapter is the thinking you do before you draw a single box.

It asks eleven questions in the order a careful engineer would ask them. For most of them we reached for an answer first, usually the one a tutorial or a single-process prototype teaches, and it broke something real. Each section says why that answer looked right, what it broke, and what replaced it. Where an engineering principle explains the decision, the section names it and defines it in one sentence. Each section ends with the Step where you build the answer.

## What does "done" mean, and how will I know? { #what-done-means }

**The first answer.** Done means the run finished. The endpoint returned `200`, the stream closed, and a report arrived. That is what a web service measures, so it is what your dashboards and your first tests check.

**What it broke.** A run with a clean `200` produced a confident report about Australia when the user had asked about Germany. Nothing threw, so nothing alerted. The evaluation had the same blind spot one layer up. Between two evaluation snapshots, the non-pass rate fell sharply, and it looked like a clean win. When the team paired the cases that appeared in both runs and looked at each case's verdict, clarifying questions had almost disappeared, and confident wrong answers had gone up. The agent had not become more certain. It had stopped saying when it was unsure.

**The decision.** Done means the user got what they asked for, built from rows the agent actually retrieved. Write that down before any code, then build the checks that can see it: tests that read state back across turns, and an evaluation with stable case ids and a verdict per case that you compare as pairs.

**Explain the Number.** Before you trust or act on a number you measured, name what limits it and rule out everything else it could be measuring. The "non-pass rate fell" number was measuring two things at once. The case sets differed between snapshots, and a clarifying question was counted as a failure, so trading questions for confident errors looked like progress. The fix compares only shared cases and keeps every verdict:

```python
def transitions(before: dict[str, str], after: dict[str, str]) -> Counter:
    shared = before.keys() & after.keys()
    return Counter((before[c], after[c]) for c in shared)

# The cell to watch: ('clarify', 'incorrect'), questions that became confident errors.
```

**Prove It Works.** Check the real artifact, not a proxy or a self-report. One production failure looked like a weak model ignoring an output-language instruction. Language detection worked. The instruction never reached the model. What found it was opening the generation span in the trace and reading the exact prompt the model received, instead of the request span or the code that was supposed to build it. The regression test now asserts that the instruction is present at the model boundary.

**Where you build it.** The [evaluation bridge](bridge-evaluation.md) teaches the minimum evaluation loop. [Case study 4](case-study-4-chart-agent-as-built.md#scores) shows the code scores the chart agent writes on every turn, and [Capstone 2](capstone-2-what-the-model-sees.md#3-evals-if-routing-was-right-and-the-answer-was-wrong-the-eval-was-wrong) explains why a routing score alone was the wrong target.

## Do I need a deep agent at all, and what is the smallest thing that works? { #do-you-need-a-deep-agent }

**The first answer.** The requirement says a human approves the plan, so the safe-looking reading is that every message goes through the gate. Every turn writes todos, submits a plan, pauses and waits. It needs no routing logic, and it is easy to defend in a review.

**What it broke.** Many turns are not new questions. A user answers a source's ask-back ("in-store or online?"), adds a market ("also pull New Zealand"), or asks to re-sort a table. If those turns reopen the gate, the system mints a new `plan_id`. Evidence in this agent is filtered by `plan_id`, so the results already fetched drop out of the current cycle, and the human is asked to approve the same question twice. The opposite mistake costs as much. A one-pass agent that calls a tool and answers cannot survive a forty-minute job or a human pause.

**The decision.** Build two modes. Reactive mode is a one-pass router:

```text
decide -> call at most the needed data tool once -> answer
```

Deep mode is for runs where planning, approval, attribution and durable execution matter more than speed. Inside deep mode, the gate opens only for the first question on a thread or a genuinely new topic. One routing table decides this for every turn:

| Turn type | Plan workflow? |
|---|---:|
| First question on a thread | Yes |
| New-topic follow-up | Yes |
| Entity or metric gap with no safe default | No, ask one terminal clarification |
| Source elicitation reply | No, re-query only the asking step |
| Extension of the current ask | No, retrieve under the locked plan |
| Evidence reply or presentation change | No, answer from held evidence or rebuild once |

**Laziness Protocol.** Make the smallest change that solves the problem, and put each repeated choice behind one source of truth. "Does this turn need a plan?" is a choice every code path could make on its own. The routing table makes it once. Reactive mode is the same principle applied to the whole system. Most questions need no plan, so they get none.

**How a question reaches a mode.** In the first design the request named the mode (`/chat/stream?mode=deep`), and the flows in [Chapter 3](ch3-architecture-and-flow.md) and [Capstone 1](capstone-1-nine-silent-failures.md) show that design. After the redesign, a decision model picks reactive (quick) mode or deep mode for a new question. A language detector runs alongside it, because the answer has to come back in the language the user asked in. The two calls don't depend on each other, so the turn waits for the slower of the two rather than both. The cost is one more model call per new question, and a wrong pick sends a research question into a one-pass mode, or a quick lookup through a plan and an approval.

**The same question for clarifications.** Deep mode has four kinds of clarification, the moments where the agent asks the user something instead of answering. The obvious design is one middleware that owns all four, because to the user they all look the same: the agent asks, and the user answers. Here is a sketch of what that would look like. We did not build it.

??? tip "New to this? Middleware and seams"

    **Middleware** is code that wraps another step and runs on every call to it, before and after. A logging middleware sees every model call, whether it cares about that call or not. A **seam** is a place where one kind of work already passes through, such as a function every plan is submitted to. Logic that belongs to that kind of work can live at its seam, and nowhere else has to know about it.

    === "Python"

        ```python
        def call_model(prompt):
            return f"answer to: {prompt}"

        def with_logging(next_step):           # middleware: wraps every call
            def wrapped(prompt):
                print("before:", prompt)
                result = next_step(prompt)
                print("after:", result)
                return result
            return wrapped

        def submit_plan(steps, clarification=None):   # seam: every plan passes here
            card = {"steps": steps}
            if clarification:                         # plan questions live here only
                card["question"] = clarification
            return card

        model = with_logging(call_model)
        model("sales in France")
        print(submit_plan(["pull sales by market"], "Retail market or all markets?"))
        ```

    === "JavaScript"

        ```javascript
        const callModel = (prompt) => `answer to: ${prompt}`;

        function withLogging(nextStep) {            // middleware: wraps every call
          return (prompt) => {
            console.log("before:", prompt);
            const result = nextStep(prompt);
            console.log("after:", result);
            return result;
          };
        }

        function submitPlan(steps, clarification = null) {  // seam: every plan passes here
          const card = { steps };
          if (clarification) card.question = clarification; // plan questions live here only
          return card;
        }

        const model = withLogging(callModel);
        model("sales in France");
        console.log(submitPlan(["pull sales by market"], "Retail market or all markets?"));
        ```

```python
class DeepClarificationMiddleware:           # the design we did not build
    def after_model(self, state):
        kind = self.which_kind(state)        # first, work out which of the four this is
        if kind == "terminal":
            ...                              # no plan yet: ask one question and stop
        elif kind == "plan_gate":
            ...                              # pause on interrupt() and wait for approval
        elif kind == "source_elicitation":
            ...                              # a source asked back: relay it, keep the plan
        elif kind == "report_check":
            ...                              # at exit: block the report while a question is open
```

The trouble starts on the first line. To pick a branch, the middleware has to rebuild a fact that some other part of the agent already holds. Then each branch has to manage a different lifetime:

| Kind | When it happens | Who already knows | What the user's next message does |
|---|---|---|---|
| Terminal | Before planning, no todos yet | The turn classifier | Starts planning with the missing value |
| Plan gate | While the plan is submitted | `submit_plan(clarification=...)` | Resumes the paused `interrupt()` |
| Source elicitation | Mid-run, after a source replies with a question | The source client, which stamps `is_elicitation` | Starts a fresh run on the same thread that re-queries only the asking step |
| May a report be written? | At exit | `pending_elicitation()` in the exit path | Nothing; it only blocks a report while a source question is open |

Four lifetimes in one class means four sets of rules a reader has to hold at once, and a fifth place that must stay in sync with the four that already know. So the agent has no clarification middleware. Each kind lives at the seam that already sees it.

This is the Laziness Protocol again, applied to layers instead of choices. Do not add a layer that the existing seams already cover.

**Where you build it.** [Step 8a](step-8a-reactive-mode-prompt.md) builds reactive mode. [Step 8c](step-8c-plan-lifecycle.md) builds the turn routing. [Step 8b](step-8b-clarifications.md) builds the four clarification kinds.

## What are the nouns, and what states can they be in? { #nouns-and-states }

**The first answer.** One `run` record with one UUID, a few booleans (`approved`, `is_running`), and a state dict that each node reads and writes as it likes. That is the shape of most CRUD apps, and it is enough while every request starts from nothing.

**What it broke.** Two bugs in this agent were shape bugs. First, LangGraph state keys default to `LastValue`, which keeps the old value when a turn does not write the key. Nothing stopped a route from writing only `messages`, which would leave last turn's `raw_question` in place and answer a question about France with a report about Germany. Second, a crashed worker's replacement re-emitted progress events. The reader deduplicated on the sequence number `seq`, which takes new values on replay, so every section appeared twice. One UUID could not say "this is the same event as before", because the replay was a new attempt at the same work.

**The decision.** List the nouns, and give each one its own identity and a stated behavior on replay:

```text
thread    thread_id                         the conversation, stable forever
turn      cycle                             the question number inside a thread
plan      plan_id = plan-{thread}-{cycle}   stable across replay and refinement
pause     interrupt_id                      new for every interrupt
attempt   run_id                            new for every execution attempt
event     idem_key = {task_id}#{n}          stable; seq only orders
tenure    claim_token                       new for every lock acquisition
fact      provenance_id                     {source}:{plan_id}:{step_id}:{hash}
```

Give every state key an explicit merge rule. Give the plan a state machine, and let code own its transitions.

**Foundational Thinking.** Get the data shapes right before writing logic, trace every access pattern, and ask what concurrent actors share. In LangGraph, graph structure and routing (here, how many tools the model calls in one message) decide which writes share a super-step, and a key with no reducer cannot take two writes in one super-step. So before any node exists, list what a turn carries and ask four questions of each key. Who writes it? Can two of those writes share a super-step? Should a write replace or add? Does the value live for one turn, one plan or the whole conversation? The answers pick the merge rule (excerpt):

```python
class DeepState(TypedDict):
    raw_question: NotRequired[str]                               # one writer, one turn: replace
    messages: Annotated[list[AnyMessage], add_messages]          # user, model, tools: add, update by id
    source_results: Annotated[list[SourceResult], operator.add]  # parallel retrievals: append
    step_status: Annotated[dict[str, str], operator.or_]         # one write per plan step: merge
```

`step_status` is where the answer is merge rather than append. Each retrieval in a round owns one plan step, so the value is one slot per step, and with no reducer two retrievals finishing in one round raise `InvalidUpdateError`. [Step 1](step-1-state-and-checkpoints.md#designing-the-schema) walks through every key, including the quieter failure where sequential writes replace each other with no error.

**Model the Domain.** Encode the domain in a structure, such as a state machine, a typed model or a lookup table, instead of scattered conditionals. The plan lifecycle is a state machine in code:

```text
DRAFT --refine--> DRAFT (modification_count + 1)
DRAFT --approve--> LOCKED --> EXECUTING --> COMPLETE
```

The model writes plan content only in DRAFT. The move to LOCKED happens in code, on approve. No prompt sentence says "only proceed if the plan is approved", because no branch anywhere needs to check. Model output gets the same treatment at the edge. The agent writes plain todos, and `project_plan` parses them into a typed `Plan` every time one is needed, so the model can write inconsistent todos but cannot produce an invalid plan.

**Where you build it.** [Step 1](step-1-state-and-checkpoints.md) builds the state channels. [Step 4](step-4-identifiers.md) builds the identifiers. [Step 3](step-3-planning-and-human-approval.md) builds the plan state machine.

## Where are the boundaries, and who may write what? { #boundaries }

**The first answer.** Give the model everything as plain text in its prompt. The user's defaults go in ("default country: Australia"), and so do the rules ("Do not use the `task` tool." "Only retrieve after the plan is approved."). The system prompt is the obvious home, because every model call already reads it and it takes no code. In a one-question demo it works, because nothing contradicts the default.

**What it broke.** Two things broke, and neither raised an error.

- **The default beat the user.** A user asked for sales in Germany. The block of context above that message said "default country: Australia", and the model occasionally planned for Australia. Where the default sat was not the problem. Nothing had told the model which one wins.
- **A visible tool got called.** The framework's built-in subagent tool stayed in the model's tool list, and the model sometimes called it. A subagent runs its retrievals outside the approval gate. A prompt sentence asking the model not to would only compete with the tool it can see.

There was a quieter risk too. Some text in the context block came from conversation summaries. If a summary ever contained the block's closing tag, `[/User context]`, everything after it would read as the user's own instruction.

**The decision.** Split every rule with one test: can code enforce it deterministically? If it can, code enforces it and the prompt spends no tokens on it. Which tools the model can see, the approval gate, plan status, owner checks and concurrency all go to code. The prompt keeps what needs judgment: reasoning order, grounding, and the rule that an entity the user names in the current message beats any default. Defaults stop being instructions and become labeled data, injected just before each model call, escaped, and never stored in the checkpoint. The system prompt was the wrong home for them. It is the same for every request, so the provider can cache it, and per-user text inside it would make the prompt differ for every user. Four places were compared:

```text
system prompt               rejected: per-user text lands in the cached prefix
checkpointed message        rejected: the block piles up in history across turns
tool call                   rejected: an extra round trip, and the model can skip it
middleware before the call  chosen:   injected after the checkpoint is read, never stored
```

**Encode Lessons in Structure.** A lesson is a mistake you have already made once. The principle says to keep the rule that prevents it in code that runs, not in text someone has to obey.

- **The mistake:** the model called the framework's subagent tool, whose retrievals skip the approval gate.
- **Where the rule lived:** one line in the system prompt, which the model could ignore.
- **Where it lives now:** a middleware that removes the tool from every request, so the model is never offered it.

```text
Before, in the system prompt:
  Do not use the `task` tool.
```

```python
# After, in code:
class AllowedToolsMiddleware(AgentMiddleware):
    def _filter(self, request):
        tools = [t for t in request.tools if t.name in self._allowed]
        return request.override(tools=tools)   # the model never sees the rest
```

**Boundary Discipline.** Guard the point where outside text enters, and keep the code that builds the prompt a pure function. The escape happens once, where the untrusted text crosses in:

```python
def compose_with_context(content: str, context: str) -> str:
    safe_context = context.replace("[/User context]", "[/user context]")
    return f"[User context]\n{safe_context}\n[/User context]\n\n{content}"
```

Because it is pure, you can test it without a model. The approve endpoint follows the same rule. It checks `owner_id`, `plan_id` and `interrupt_id` once, at the HTTP boundary, and the code after that trusts the result.

Some rules cannot become code. No code can tell whether a sentence came from a tool result or from the model's training data, so grounding stays a prompt rule. The prompt names every way the model had found around it: "Never state, estimate, OR approximate".

**Where you build it.** [Step 2](step-2-context-injection.md) builds the injection boundary. [Step 8](step-8-orchestrator-prompt.md) applies the code-or-prompt test to the whole orchestrator.

## Where does the human come in, and does anything wait on them? { #where-the-human-comes-in }

**The first answer.** Hold the request open while the human reads the plan, then resume when the approval arrives. That is how a function call looks in a notebook, and the exercise in [Chapter 1](ch1-problem-and-plan.md) puts it in a colleague's words: "just interrupt the function, wait for the approval callback, then resume."

**What it broke.** Approval can take minutes or days, and no load balancer holds a connection that long. Our first working approve request had a milder version of the same flaw. It streamed the whole execution back to the browser, which was handy for local testing, and it tied a forty-minute run to one HTTP response and one API process. A closed laptop or a deploy killed research the human had already approved. The browser caused trouble even when nobody was approving anything. It closes the stream the moment it sees the `end` frame, which cancelled the `await` that saved the turn, and nothing logged it.

**The decision.** `interrupt()` writes the pause into the checkpoint, and the request ends. Between the plan request and the approve request, nothing is running. Approval is a second request that validates the pause, stages the decision, queues the work and returns `202 queued`. The approve request carries `plan_id`, `interrupt_id` and `owner_id`, so it can prove it is approving the pause the human saw. The streaming version stayed only as a local testing path. Refinement is the agent's own loop: the tool returns the feedback as a `ToolMessage`, and the agent edits its todos and calls `submit_plan` again. Writes that must happen start before the stream's last frame, and the stream ends when the stored run state says the run is finished.

**Never Block on the Human.** Proceed on reversible work, present the result, and save confirmation for actions that cannot be undone. The agent stops only where the requirement demands, before research that spends real money, and even there no process waits:

```text
POST /chat/stream?mode=deep          -> plan streamed, interrupt() persisted, request ends
   ... minutes or days pass; no process is running ...
POST /deep/{thread_id}/approve/async -> validate, stage decision, queue, 202 queued
```

Inside a turn, it proceeds under a stated assumption instead of opening a separate question round:

```text
Clarification:
  "SOURCE_A and SOURCE_B use different market definitions. I will align on
   retail market unless you refine the plan."
```

On the reactive path, a middleware notices when the previous turn already asked a question and tells the agent to pick a default and say so, so it never asks twice in a row. The agent asks a question on its own only when a required entity or metric has no safe default.

**Where you build it.** [Step 3](step-3-planning-and-human-approval.md) builds the gate and the `202` path. [Step 5](step-5-streaming-and-background-work.md) builds streaming that the work outlives. [Step 8b](step-8b-clarifications.md) builds the clarification kinds.

## What happens when it crashes halfway? { #crash-halfway }

The approved run now executes on a background worker for tens of minutes. Assume the worker dies at the worst possible line.

**The first answer.** Retry the run from the start. Delete the queue message as soon as it arrives, so no other worker picks it up. Deduplicate feed lines by their sequence number. Each of these is what a queue tutorial or a single-run test suggests, and each one holds as long as nothing crashes.

**What it broke.** SQS delivers at least once, and LangGraph re-runs an interrupted node from its beginning. A Slack notification placed before `interrupt()` fires once on the proposal and again on every resume. A replayed node re-emits its feed lines with new `seq` values, so a `seq`-based reader shows them twice. A message deleted on receive is gone when the worker dies, and the approved run never happens.

**The decision.** Every step reads durable state and applies only what is missing. The approve path writes in a fixed order. Workers delete the queue message last. Every identity that has to be recognized after a crash comes from position in the run, not from a counter or the clock.

**Make Operations Idempotent.** Design each operation to reach the same end state no matter how many times it runs or where the previous run stopped. Ask "what if this runs twice?" and "what if the last run crashed at every possible point?" The approve path answers both through its write order:

```text
checkpoint resume decision -> run state queued -> queue message
```

The order matters because a lost queue message can be sent again from the `queued` run state, while a lost approval cannot be rebuilt. The feed answers the same questions with two values that behave in opposite ways on replay:

```text
Attempt 1   seq 3  taskB#0  Querying SOURCE_B...
            seq 4  taskB#1  SOURCE_B 88 rows      <- crash before commit
Attempt 2   seq 5  taskB#0  Querying SOURCE_B...  <- new seq, same idem_key: skipped
            seq 6  taskB#1  SOURCE_B 88 rows      <- new seq, same idem_key: skipped
            seq 7  taskC#0  Report ready          <- shown
```

The report gets the same treatment. The pair of `plan_id` and the sorted evidence ids is stored as `reported_cycle`, so a redelivery that reaches the exit with the same evidence writes nothing. Anything a crashed run leaves behind must also be recognizable as stale. A lock left by a dead worker carries `expires_at`, and the acquire condition compares it with the current time. DynamoDB's own expiry sweeper can run days late, so no lock logic depends on it.

**Where you build it.** [Step 7](step-7-queue-and-worker-execution.md) builds the worker and the write order. [Step 7a](step-7a-event-feed-and-idempotency.md) builds the replay-stable feed. [Step 4](step-4-identifiers.md) explains which ids must stay stable on replay.

## What happens when two things happen at once? { #two-at-once }

A user double-clicks Approve, and two API replicas receive the clicks fifty milliseconds apart.

**The first answer.** Put a `threading.Lock` around the resume, or one global lock around all runs. On a laptop with one process, it works every time.

**What it broke.** A `threading.Lock` lives in one replica's memory, and the other replica cannot see it. Both resumes run, the plan executes twice, and the checkpoint keeps whichever finished last. A global lock fixes that by serializing every thread, including the thousands that never touch each other.

**The decision.** First remove the sharing. Different threads share nothing, so they run fully in parallel, and each thread's lock lives under its own key. The checkpoint and the progress feed go in separate tables, so a failing feed write cannot stop a real run. Then, where one writer really is required, serialize in the infrastructure. LangGraph does not support two runs on one thread, so that rule gets a FIFO message group per thread, a conditional-write claim with a tenure token, and a write fence on the data itself.

**Separate Before Serializing Shared State.** When concurrent actors might write the same object, first ask whether they need the same object, and give each its own if not. Serialize only where one shared writer is a real rule. Where it is real, it lives in the queue and the database, not in a convention:

```python
sqs.send_message(QueueUrl=queue_url, MessageBody=body, MessageGroupId=thread_id)

table.put_item(
    Item={"PK": f"CLAIM#{thread_id}", "SK": "RESUME", "claim_token": token, "expires_at": now + 1800},
    ConditionExpression="attribute_not_exists(PK) OR expires_at < :now",
    ExpressionAttributeValues={":now": now},
)
```

The second click's write fails with `ConditionalCheckFailedException`, and the API returns `409`. Every renewal and release is conditional on `claim_token`. Our first release was not, and a run that outlived its claim deleted the next run's claim on the way out. [Step 6](step-6-distributed-locks.md) opens on that bug.

**Where you build it.** The [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md) teaches the two primitives. [Step 6](step-6-distributed-locks.md) builds the claim, the lease and the fence. [Step 7](step-7-queue-and-worker-execution.md) builds the two tables and the per-thread group.

## How much should the model see? { #how-much-the-model-sees }

A user asks "and how does that compare to last quarter?", and the sales it needs were pulled two turns ago.

**The first answer.** Paste the earlier results back into the context so the model can reuse them. The model then has everything, which sounds like what you want.

**What it broke.** One retrieval can be thousands of rows, and a long thread holds megabytes. Pasting them back buries the conversation, uses up the token budget and drowns the one line that matters. Reuse can also turn into invention, when the model works out new figures from a fading memory of old ones.

**The decision.** Show the model an index, never a copy. A middleware rebuilds a `[held data]` block on every model call. Each result gets one line of about 100 characters, the newest 30 first, with one rollup line for the rest. Reuse is a plan step the human can see, and it may reuse prose but never numbers. A lookup tool for held results was the other candidate. We chose against it because the model only calls a lookup when it suspects something is held, and it has no reason to suspect results it has never been shown.

**Guard the Context Window.** Keep summaries in the working context and route bulk payloads somewhere else. The rows stay in `state["source_results"]`, and the model sees this:

```text
[held data] - results already retrieved this thread. Prefer reusing a held result
over re-querying; check `retrieved` for staleness. Reference results by provenance id.
- SOURCE_A:plan-chat-1-1:step-1:a3f9c2d1 | ok=True | rows=412 | retrieved 2026-09-10 | sales by region, 2024
...plus 3 older result(s) held in state - ask the user before assuming their content.
[/held data]
```

`rows=412` tells the model that the data exists and can be retrieved again in a plan step. It does not put the rows in the window.

**Where you build it.** [Step 8d](step-8d-carryover-and-data-manifest.md) builds the manifest and the reuse rules.

## How will the next engineer find their way around the code? { #finding-your-way }

Picture the engineer who opens it six months from now because a report came back about the wrong country.

**The first answer.** Split the code by phase: load, plan, execute, save. It mirrors the flow diagram, so it feels organized.

**What it broke.** Starting a turn meant writing three `LastValue` channels together, and that rule had no owner. The hand-built input dict lived in one file, the channel declarations in another and the readers in a third. A caller that wrote only `messages` silently kept the previous turn's context. Phase-named modules made it worse, because every phase repeated the same rule in its own words.

**The decision.** Group modules by the boundary they own, so every silent failure has one obvious first file. Declare each state channel next to its only writer.

**Minimize Reader Load.** Count the layers between a reader's question and its answer, and the hidden state they must hold in their head, then cut both. The test is whether a new reader can answer "where does `raw_question` come from?" in under thirty seconds. Here the answer is one file:

```python
# proposal_context.py
class _UserContextState(AgentState):
    raw_question: NotRequired[str]
    user_context: NotRequired[str]

def build_proposal_graph_input(question: str, user_context: str) -> dict: ...
```

The channel declaration, its one writer and the middleware that reads it sit together. Every route that starts a graph now calls `build_proposal_graph_input`, so a forgotten key cannot happen. LangGraph merges this schema with `DeepState` at compile time, so keeping it close costs nothing at runtime. The package map then works as a review index:

| If the bug is about... | Look first in... |
|---|---|
| A plan approved, refined or locked incorrectly | `gate.py`, `plan.py` |
| A stale default changed model behavior | `proposal_context.py`, `manifest.py` |
| A run executed twice or did not resume | `resume_claim.py`, `resume_decision.py`, `run_queue.py`, `worker_lock.py` |
| Progress duplicated or disappeared | `curator.py`, `event_log.py` |

**Where you build it.** [Step 8e](step-8e-code-components-and-organization.md) maps every module group.

## In what order do I build it so each piece proves itself? { #build-order }

The rule is short. Build in small units that each end in a check anyone can rerun, and do not start the next unit until the current one passes. If the queue, the worker and the lock are already stacked on the gate when the gate's first test fails, you cannot tell which layer broke.

Step 3 lays out its build this way:

```text
1. Plan generation only. No interrupt. Check the content.
2. Add interrupt(). Resume from a test with Command(resume={"type": "approve"}).
3. Add the approve endpoint. Two real requests.
4. Add the refine path. Feedback returns as a ToolMessage.
5. Add plan_id and interrupt_id checks. Test the stale-tab case.
6. Add the async approve path. Stage, write queued, enqueue, return 202.
7. Add the claim. Two simultaneous approves give one run and one conflict.
```

Unit 5 is where idempotency and stale-state bugs both first show up, which is why it comes after the gate already works on its own. Each later Step has a check of the same kind. Step 5's closes the client right after the last frame and asserts the save still completes. Step 6's has worker A lose its lease to worker B, then asserts that A's release leaves B's claim alone. For the model's behavior, the check is the evaluation loop, and every production failure becomes a case before its fix lands.

The series runs in the same order. State comes before context, and context before approval. Identifiers come after you have seen a plan pause and resume. Locks come after the browser can double-click Approve. Prompt design comes after code already owns the boundaries.

**Where you build it.** [Step 3](step-3-planning-and-human-approval.md#an-implementation-path) gives the unit sequence for the gate. The [evaluation bridge](bridge-evaluation.md#the-minimum-evaluation-loop) gives the evaluation loop.

## When it breaks, how do I fix it for real? { #fixing-it-for-real }

Before one release, code review found nine bugs in this agent, and none of them crashed.

**The first answer.** Patch the line where the symptom showed up. If the model uses a stale default, stop injecting the default in that phase. It is the smallest diff, and it makes the failing case pass.

**What it broke.** During execution, middleware injected "default country: Australia" on every model call, including calls after the human had approved a plan for Germany. The block rode on the user's latest message, the approval reached the model only as a tool result, and the report came back about Australia. The obvious fix was to stop injecting once `plan["status"] == "locked"`. That fix would have broken multi-turn sessions.

**Attack the Premise.** When a fix fails, write down what it assumed and test that directly before writing another fix that assumes it. The status gate rested on one sentence:

```text
Premise: the plan channel tells a model call which phase it belongs to.
Test:    turn 2 asks a new question on the same thread.
         The plan channel still holds turn 1's LOCKED plan.
         Turn 2 is planning, but the gate reads "locked" and drops the defaults it needs.
Result:  premise false. plan keeps its old value across turns, and phase is not stored in it.
```

A smarter gate could compare the plan's turn with the current one. It would still be code reasoning about state shared across turns, and the lesson this bug left is that a prompt rule beats a code gate in that position. The rule moved into the context block's label, which the model reads alongside the conversation that shows the approval:

```python
"[User context - entities named explicitly in the question always win over these defaults, "
"and once a research plan is approved and locked, the locked plan's entities "
"win over these defaults]\n"
```

**Fix Root Causes.** Trace each symptom back to the first place the system did something wrong, and fix it there. A guard counts as a fix only when the state it handles is legitimate. Bug 9's symptom was a follow-up planned against an older topic's entities. The cause went three levels deep:

```text
entity_groups = values.get("entity_groups") or None   # [] reset becomes None
if md.entity_groups: item["entity_groups"] = ...       # None is not written
for msg in reversed(memory): if groups: return groups  # scan lands on an older turn
```

Patching the scan would have hidden it. The first wrong decision was storing session state inside message records, so the fix moved it to its own store with direct overwrite, where `[]` means reset and `None` means never set.

**Where you build it.** [Capstone 1](capstone-1-nine-silent-failures.md) walks through all nine bugs. [Step 8](step-8-orchestrator-prompt.md#the-case-that-has-to-be-both) steps through the Australia bug.

## The design on one page { #the-design-on-one-page }

| Question | Decision | Principles | Built in |
|---|---|---|---|
| [What does "done" mean?](#what-done-means) | The user got what they asked for from retrieved rows; compare eval cases in pairs with a verdict per case | Explain the Number, Prove It Works | [Evaluation bridge](bridge-evaluation.md), [Case study 4](case-study-4-chart-agent-as-built.md#scores) |
| [Do I need a deep agent at all?](#do-you-need-a-deep-agent) | Reactive mode for one-pass answers; a decision model picks the mode for each new question, while a language detector runs alongside it; open the plan gate only for a new question; no clarification layer | Laziness Protocol | [Step 8a](step-8a-reactive-mode-prompt.md), [Step 8c](step-8c-plan-lifecycle.md), [Step 8b](step-8b-clarifications.md) |
| [What are the nouns and states?](#nouns-and-states) | One id per concept with a stated replay behavior; a merge rule per state key; the plan state machine in code | Foundational Thinking, Model the Domain | [Step 1](step-1-state-and-checkpoints.md), [Step 4](step-4-identifiers.md), [Step 3](step-3-planning-and-human-approval.md) |
| [Where are the boundaries?](#boundaries) | Code enforces tools and the gate; defaults are labeled, escaped data injected per call; prompts keep only judgment | Encode Lessons in Structure, Boundary Discipline | [Step 2](step-2-context-injection.md), [Step 8](step-8-orchestrator-prompt.md) |
| [Where does the human come in?](#where-the-human-comes-in) | `interrupt()` saves the pause; approve returns `202 queued`; proceed under stated assumptions | Never Block on the Human | [Step 3](step-3-planning-and-human-approval.md), [Step 5](step-5-streaming-and-background-work.md), [Step 8b](step-8b-clarifications.md) |
| [What happens when it crashes halfway?](#crash-halfway) | Fixed write order; delete the message last; identity from position in the run | Make Operations Idempotent | [Step 7](step-7-queue-and-worker-execution.md), [Step 7a](step-7a-event-feed-and-idempotency.md) |
| [What happens when two things happen at once?](#two-at-once) | Nothing shared between threads; FIFO group, token-checked claim and write fence where one writer is required | Separate Before Serializing Shared State | [Step 6](step-6-distributed-locks.md), [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md) |
| [How much should the model see?](#how-much-the-model-sees) | An index of held results, capped at 30 lines; reuse prose, re-fetch numbers | Guard the Context Window | [Step 8d](step-8d-carryover-and-data-manifest.md), [Capstone 2](capstone-2-what-the-model-sees.md) |
| [How will the next engineer find their way?](#finding-your-way) | Modules grouped by boundary; each channel declared beside its only writer | Minimize Reader Load | [Step 8e](step-8e-code-components-and-organization.md) |
| [In what order do I build it?](#build-order) | Small units that each end in a rerunnable check | Sequence work into verifiable units | [Step 3](step-3-planning-and-human-approval.md#an-implementation-path), [evaluation bridge](bridge-evaluation.md#the-minimum-evaluation-loop) |
| [How do I fix it for real?](#fixing-it-for-real) | Test the premise of a failed fix; fix at the first wrong decision | Attack the Premise, Fix Root Causes | [Capstone 1](capstone-1-nine-silent-failures.md) |

## From answers to architecture

Put the eleven answers next to each other and the system takes shape. Durable state and explicit identities give you a checkpoint that any process can reload. The human's pause is a record in that checkpoint, so approval becomes a second request that stages a decision and queues a pointer. A per-thread queue group and a fenced claim give each thread one writer. The run's state and its progress feed get separate homes, so the worker writes progress to its own table and the browser follows it. Chapter 3 draws that system end to end, with the four durable records, the order approval writes them, and the worker that resumes with no input.

---

!!! check "You should now understand"
    - The eleven design questions, and why they come in this order
    - Why the first answer to each looked right, and what it broke in this agent
    - The principle behind each decision, where one applies
    - Which Step builds each answer

??? question "Try this"
    **A teammate proposes adding a line to the orchestrator prompt: "Never call query_source before the plan is approved." Which design question does this belong to, and what do you tell them?**

    ??? success "Answer"
        It belongs to the boundaries question. Code can enforce this rule, so code is where it should live. In this agent it did not. The prompt already carries that sentence, and the retrieval tool is visible in every phase, because the gate's `interrupt()` pauses the graph only when the model calls `submit_plan`. Tell them the stronger fix is a tool list that depends on the plan's phase, and that it must read a signal for the current turn. [Step 8](step-8-orchestrator-prompt.md) shows why plan status is the wrong one.

*Next: [Chapter 3 · End-to-end architecture and orchestrator flow](ch3-architecture-and-flow.md). The architecture these answers produce, traced from the first question to the worker's last write.*
