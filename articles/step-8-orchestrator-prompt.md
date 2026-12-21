---
summary: "Decide which rules code enforces and which the prompt holds, check the signal any code gate reads, and word the prompt rules by how the model broke them."
---

# Step 8 · Orchestrator prompt

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph.

> **Design question:** [Where are the boundaries?](ch2-designing-a-deep-agent.md#boundaries) · **Principles:** Attack the Premise, Encode Lessons in Structure

In this agent, a plan the human approved for Germany could produce a report about Australia, the default country in the user's profile. Nothing raised an error. The obvious fix was a few lines of code that stopped injecting the defaults once the plan was locked. That fix read a field that outlives the turn, and it would have stripped the defaults from every follow-up question on the same thread.

Most rules in this agent moved out of the prompt and into code. Before you move one, ask two questions. Can code enforce it? And what would that code read to decide? A code gate that reads the wrong signal is worse than a prompt rule, because it fails the same way on every run.

The running example is a research orchestrator over retail sales data. Identifiers are generic: `BRAND_A`, `SOURCE_A` to `SOURCE_D`, and `query_source` for retrieval.

> Terms used below ([gate](glossary.md#gate), [middleware](glossary.md#middleware), [ToolMessage](glossary.md#toolmessage), [grounding](glossary.md#grounding), [entity resolution](glossary.md#entity-resolution)) are in the [Glossary](glossary.md). This page builds on [Step 3 · Planning and human approval](step-3-planning-and-human-approval.md).

## Where each rule lives

| Rule | Where it lives |
|---|---|
| The model may not call the subagent tool | Middleware removes the tool from each request. |
| Plan status and the refine count | Fields only the gate writes, with `model_copy`. |
| `plan_id` and owner checks, one resume at a time | Endpoint checks and a DynamoDB claim ([Step 3](step-3-planning-and-human-approval.md)). |
| No retrieval before the plan is approved | Prompt, and the gate's reply after a refine. No code blocks it. |
| Resolve the entities before choosing a source | Prompt. |
| An entity named in the question beats a default | Prompt. |
| Approved entities beat defaults during execution | Prompt. The code fix read the wrong signal. |
| Every number in the report comes from a tool result | Prompt, with checks afterwards. |

The fourth row is the one to remember. It is covered at the end of the next section.

## What code enforces, and what it does not

The agent framework, Deep Agents, adds several tools by default. One of them, `task`, starts a subagent, and a subagent runs its retrievals outside the approval gate. Writing "Do not use `task`" in the prompt is fragile, because models occasionally use a tool they can see even when told not to. Middleware removes the tool from each model request instead:

```python
class AllowedToolsMiddleware(AgentMiddleware):
    def __init__(self, *, allowed: frozenset[str]) -> None:
        self._allowed = allowed

    def _filter(self, request):
        tools = [t for t in request.tools if t.name in self._allowed]
        return request.override(tools=tools)   # the model is never offered the rest

    def wrap_model_call(self, request, handler):
        return handler(self._filter(request))
```

Seven tools stayed visible. The two retrieval tools are shown here as one, `query_source`.

```text
write_todos        write the plan steps, then tick them off during execution
submit_plan        the approval gate
query_source       retrieval from one data source
run_analysis       analysis over data already held
rebuild_artifacts  redraw charts from evidence already held
read_file          playbooks only, fenced by a guard middleware
```

**Principle · Encode Lessons in Structure.** A lesson is a mistake you have already made once. The principle says to keep the rule that prevents it in code that runs, not in text the model has to obey.

- **The mistake:** the framework offered the model `task`, and a subagent's retrievals skip the approval gate.
- **Where the rule lived:** a prompt line, "Do not use `task`".
- **Where it lives now:** the middleware above, which takes the tool out of every model request.

This filter controls what the model is offered, not what the graph will run. My reading of the framework is that the removed tools stay registered, so a call written by name alone could still execute. We did not add a check for that. A guard that rejects unlisted tool names where tool calls run would close it. [Step 8e](step-8e-code-components-and-organization.md) lists all seven middlewares and why their order matters.

`query_source` is in that list in every phase. No code stops the model from calling it before the human approves. The gate's `interrupt()` pauses the graph only when the model calls `submit_plan`. What holds the order is the prompt ("Never call `query_source` before the plan is approved") and, after each refine, the gate's reply, "Do not start any retrieval yet." The gate guarantees that the human sees a plan when the model submits one. It does not guarantee that the model submits before it retrieves. A tool list that depends on the plan's phase would move this rule into code. Like the gate in [the section on the Australia bug](#the-case-that-has-to-be-both), it would have to read a signal for the current turn, not the plan's status.

## What only the prompt can hold

### Name the phases

The workflow is written as five numbered steps, not as prose:

```text
1 PLAN       break the question into steps with write_todos
2 SUBMIT     call submit_plan; the graph pauses for the human
3 REFINE     on feedback, edit the todos, then call submit_plan again
4 EXECUTE    the plan is locked and its entities are final; retrieve, then report
5 FOLLOW-UP  a new question starts again at step 1
```

Each step's wording is there because of a failure. Without "edit the todos, then call submit_plan again", the model sometimes resubmitted unchanged todos, so the user saw their feedback ignored. Other times it edited the todos and never resubmitted, and the run stalled with nothing waiting for approval. Without "a new question starts again at step 1", the model treated a follow-up as part of the approved plan and retrieved with no approval for the new question. A small addition to the same question is the exception, and [Step 8c](step-8c-plan-lifecycle.md) covers how an extension keeps the current plan.

### Order the model's reasoning

A source may cover some countries and not others, so routing depends on the entities. The prompt fixes the order:

> Resolve the entities FIRST, filling any missing country or brand from context, BEFORE deciding routing and BEFORE asking any clarification.

```text
Question: "Give me my sales"

Wrong order
  route:    "sales" questions go to SOURCE_A
  resolve:  "my" means the user's default, CANADA
  result:   SOURCE_A does not cover CANADA, so the plan cannot be served

Right order
  resolve:  "my" means CANADA and BRAND_C
  route:    SOURCE_B covers CANADA and BRAND_C
```

Only the prompt can set the order of the model's reasoning. Code could still check the result, though ours does not. `submit_plan` receives both the resolved entities and each step's `[source:]` tag, so it could refuse a plan that routes a country to a source that does not cover it.

### Tell the planner what the sources hold { #source-metadata }

Routing by coverage only works if the planner knows what each source covers. In the first design it learned that from source cards in the system prompt, the same text for every question. So it wrote plans without knowing what the sales and ROI sources actually held for this country or brand: which of them had the data, and at what grain, such as territory level. A doubt about source or grain could only be a guess stated on the plan card ([Step 8b](step-8b-clarifications.md#when-the-agent-asks)), or come later, when a source asked back in the middle of research.

The redesign looks it up first. Before the sales or ROI source is called, one call reads a metadata table for the country or brand. It returns the sources that can answer and the grain each one has. The planner gets that before it writes the plan, so each step can name a source that has the data, and a question about source or grain can be asked before the user approves anything.

```text
Question: "Sales for BRAND_C in CANADA by territory"      (an illustration)

Planning from the source cards alone
  step 1: [source: SOURCE_A] sales by territory    ← nothing says SOURCE_A has territory data here

Metadata first
  metadata(CANADA, BRAND_C): SOURCE_A national only · SOURCE_B territory
  step 1: [source: SOURCE_B] sales by territory
```

This is the order rule above, applied to sources: resolve the entities, look up what the sources hold for them, then route. It also makes the `submit_plan` check above cheap to build, since the lookup already names which sources may serve the plan. The cost is one more call before every plan, and a table that has to stay current. A stale row fails quietly: if it says a source lacks territory data that it now has, no plan routes there, so no ask-back ever shows the gap.

### Say which input wins { #the-priority-stack }

> Entities named explicitly in the question always win over defaults.

Without this line, a user whose defaults said Australia asked for sales in Germany and occasionally got a plan for Australia. [Step 2](step-2-context-injection.md#a-correct-default-can-still-beat-the-user) tells that bug. Deciding which entity in a sentence overrides a default is a reading of language, so this rule stays in the prompt. It works at plan time. After approval it does not help when the country arrived through refine feedback, as the next section shows.

## A default that came back after approval { #the-case-that-has-to-be-both }

Context middleware attaches the user's defaults to the latest message the user wrote, on every model call. It does not know which phase the run is in. Refine feedback comes back to the model as the gate's tool result, not as a user message. Step through one way that leaves the wrong country in charge:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">Planning · the default fills the gap</span>
      <div class="scrubber-caption">The question names no country, so the model takes the default, Australia. That is correct.</div>
      <pre class="scrubber-item">[user] [User context] defaults: AUSTRALIA [/User context]
       "Give me sales for BRAND_A"

plan country = AUSTRALIA   <span class="ok">default used as a fallback</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Refine · Germany arrives as a tool result</span>
      <div class="scrubber-caption">The human asks for Germany. The feedback reaches the model as the gate's reply, and the model edits the plan.</div>
      <pre class="scrubber-item">[tool] The user requested changes to the plan: make it Germany

plan country = GERMANY</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Approval · Germany is final</span>
      <div class="scrubber-caption">The human approves. The gate locks the plan and tells the model to execute it.</div>
      <pre class="scrubber-item">[tool] Plan approved and locked. Execute the research steps now, exactly as planned.

locked plan: country = GERMANY   <span class="ok">final for this run</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Execution · the block is injected again</span>
      <div class="scrubber-caption">On every execution call, middleware attaches the defaults to the user's message again. That message still names no country. Germany appears only in tool results.</div>
      <pre class="scrubber-item">[user] [User context] defaults: AUSTRALIA [/User context]   <span class="warn">injected again</span>
       "Give me sales for BRAND_A"
[tool] ... make it Germany
[tool] Plan approved and locked ...</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">Without a rule · wrong report</span>
      <div class="scrubber-caption">"The question wins" does not help, because the user's message names no country. The model resolves the entities again and writes a normal-looking report.</div>
      <pre class="scrubber-item">model resolves again from the user's message
country = AUSTRALIA

report country = AUSTRALIA   <span class="bad">no error</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">With the rule · correct report</span>
      <div class="scrubber-caption">The block itself says that a locked plan's entities win over its defaults.</div>
      <pre class="scrubber-item">block rule: a locked plan's entities win over these defaults

report country = GERMANY   <span class="ok">correct</span></pre>
    </div>
  </div>
</div>

### The code fix we did not ship

The obvious fix was a gate in code: skip the injection once `plan["status"] == "locked"`. Code can skip an injection, and the plan's status is right there in state.

The status was the wrong signal. The `plan` channel keeps its value across turns. When the user asks a new question on the same thread, the channel still holds the previous question's locked plan. The new question is in planning and needs its defaults, and the gate would have dropped them because it read "locked". The status says what happened to the last plan. It does not say which phase the current model call is in. [Chapter 2](ch2-designing-a-deep-agent.md#fixing-it-for-real) writes this out as a premise that a two-turn test proves false.

**Principle · Attack the Premise.** When a fix reads state to decide something, write down what it assumes that state means, and test that before you trust the fix. Here the premise was "plan status tells a model call which phase it is in", and one follow-up question on the same thread disproves it.

### The options, and what we chose

| Option | What it reads | Outcome |
|---|---|---|
| Skip injection when the plan is locked | `plan.status` | Rejected. The field outlives the turn. |
| Skip injection when an approval came after the user's latest message | Message order, or a per-cycle stamp | Possible. Not built. |
| Take each step's entities from the locked plan in code, not from the model | The locked plan | Possible. It removes the chance to re-resolve at all. Not built. |
| Put the rule in the block the model reads | Nothing. The model applies it | Shipped. |

We chose the prompt rule. Our reasoning was that a code gate which has to reason about state shared across turns had just been wrong in the obvious way, and a rule placed next to the defaults travels with them. The rendered block:

```text
[User context]
(entities named explicitly in the question always win over anything below, and once a research
 plan is approved and locked, the locked plan's entities win over these defaults)
User defaults: Country: AUSTRALIA, Brand: BRAND_A. Use these when the question says "my" or omits
 country/brand.
```

The EXECUTE step in the system prompt says it a second time:

```text
The locked plan's entities are FINAL — never re-resolve entities from the [User context] block during execution.
```

The cost is that no code checks it. Those two sentences are the whole enforcement. If you build this, keep a regression test that approves a plan for one country, with a different default in the profile and the change made through refine feedback, and checks the country in the report. The third option in the table would move the guarantee into code.

## How a prompt rule gets its wording { #grounding-the-purely-prompt-invariant }

Grounding means every number in the report comes from a tool result. Code can check numbers against logged tool results after the report is written. Only the prompt can stop the model from writing a number from memory in the first place.

The framework pushes the other way. The Deep Agents base prompt, added after ours, tells the agent to keep working until the task is done. After a failed retrieval, the model can read that as "find the number another way", and the other way is its own memory. A remembered market share placed next to retrieved figures looks exactly like data.

The rule as shipped:

> Ground the final report ONLY in `query_source` results. If a call returns `success=false`, mark that step `completed` with `write_todos` and state plainly in the report that this step's retrieval failed. Never fill the gap from your own knowledge, and never state, estimate, or approximate metrics not present in a tool result. If every retrieval fails, report that and stop.

Most of that wording records a way the model got around an earlier version. The plan-format rules were built the same way. The closing "report that and stop" is different: it is there to counter the base prompt's pressure to keep going.

| Wording | What the model did before it |
|---|---|
| "state, estimate, or approximate" | Told not to state a figure, it estimated one ("approximately 40%"). Told not to estimate, it gave a range. |
| "mark that step `completed`" | It wrote a `failed` status, which the plan format does not have. |
| "exactly ONE source ID, never `+`, never `BOTH`" | It wrote `[source: SOURCE_A + SOURCE_B]` and `[source: BOTH]`. The parser reads one word after `source:`. |
| "do NOT create a step, never write `[source: NONE]`, never invent a source ID" | When no source covered part of a question, it tried all three. |

The `failed` row hid. One pure function, `project_plan`, turns the model's todos into the typed plan. The gate uses it for the plan it saves, and the event stream uses it on every `write_todos` call, reading the tool's arguments, so the user sees the plan build step by step. Its status map translated the three known statuses and mapped anything else to `pending`. A step that had finished, and failed, showed as one that had never started, in the saved plan and in the live view, and nothing raised an error.

??? tip "New to this? A fallback value can hide a bad input"

    Code that reads model output often maps anything unexpected to a safe-looking default. The default is valid, so nothing downstream notices that the input was not. A strict reader refuses the value, and the mistake shows up where it happened. In a typed schema, the same check is a `Literal["pending", "in_progress", "completed"]` field, and the validation error goes back to the model as the tool's result so it can try again.

    === "Python"

        ```python
        VALID = {"pending", "in_progress", "completed"}

        def status_lenient(raw):
            return raw if raw in VALID else "pending"   # "failed" now looks unstarted

        def status_strict(raw):
            if raw not in VALID:
                raise ValueError(f"unknown step status: {raw!r}")
            return raw

        print(status_lenient("failed"))   # pending
        try:
            status_strict("failed")
        except ValueError as e:
            print(e)                      # unknown step status: 'failed'
        ```

    === "JavaScript"

        ```javascript
        const VALID = new Set(["pending", "in_progress", "completed"]);

        function statusLenient(raw) {
          return VALID.has(raw) ? raw : "pending";   // "failed" now looks unstarted
        }

        function statusStrict(raw) {
          if (!VALID.has(raw)) throw new Error(`unknown step status: ${raw}`);
          return raw;
        }

        console.log(statusLenient("failed"));   // pending
        try {
          statusStrict("failed");
        } catch (e) {
          console.log(e.message);               // unknown step status: failed
        }
        ```

The prompt line fixed the status the model had invented. A reader that refuses unknown statuses would also catch the next one. In a projection that runs during streaming, refusing should not mean raising and killing the run. Mark the step invalid where the user can see it, and have the gate refuse to submit a plan that contains one, so the model hears about it in the tool result.

When the prompt writes a format that code reads, the prompt and the reader are one contract. Our fix for `failed` went only into the prompt. Unless the reader also refuses unknown statuses, the next invented status will hide the same way.

## Deliver the next instruction as a tool result

After the human decides, the model has to know what to do next. The system prompt explains each phase, but it sits at the start of a long context. The gate's reply to `submit_plan` arrives as a [ToolMessage](glossary.md#toolmessage), the last thing the model reads before it chooses its next call:

```text
approve:  "Plan approved and locked. Execute the research steps now, exactly as planned."
refine:   "The user requested changes to the plan: {feedback}
           Update the todo list with write_todos to reflect this feedback, then call
           submit_plan again. Do not start any retrieval yet."
```

The numbered steps in the system prompt teach the model what "approved and locked" means. The tool result is the only signal it gets about which way the human decided. Clarifications follow different machinery. Only the plan gate leaves a pending `interrupt()`, and [Step 8b · Clarifications](step-8b-clarifications.md) covers the other three kinds.

## Guardrails

- Before you move a rule into code, write down the signal the code will read and test what it means on the next turn.
- Know which of your boundaries no code enforces, and list them.
- Keep a regression test for each prompt rule that no code checks.
- When the model finds a way around a rule, add that way to the rule's wording.
- When code reads what the model writes, make it refuse values outside the format.

---

!!! check "You should now understand"
    - Why a gate on plan status would have broken follow-up questions
    - Which boundary in this agent only the prompt holds, and what would move it into code
    - Why removing a tool from the request still leaves it callable by name
    - How the grounding rule's wording was built from the model's workarounds
    - Why a lenient parser can hide a prompt rule the model broke

??? question "Try this"
    **The agent writes step statuses, and code turns them into the progress view. The model starts writing `skipped` for steps it decides not to run. Do you fix the prompt or the code?**

    ??? success "Answer"
        First decide whether the user should see a skipped step. If they should, add `skipped` to the format, in the reader and in the prompt, and have the report say why each skipped step was not run. If they should not, make the reader refuse `skipped` and tell the prompt what to do instead. In both cases the reader stops mapping unknown values to `pending`, so the next new status shows up as an error and not as a step that looks unstarted.

*Next: [Step 8a · Reactive mode and its prompt](step-8a-reactive-mode-prompt.md), the one-pass contrast case, before the deep dives that build on this prompt.*
