---
summary: "A plan that stayed locked after its report made every later turn look planned. Why locked has to outlive the report, and why 'running' needs its own name."
---

# Step 8c · Plan lifecycle

> **Read first if new to you:** [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph.

> **Design question:** [What are the nouns, and what states can they be in?](ch2-designing-a-deep-agent.md#nouns-and-states) · **Principles:** Model the Domain

A deep plan stayed `locked` after its report was written. From then on every turn on that thread looked like a turn inside a running plan. `run_python` was refused, the exit path took the planned-turn branch, and no charts came out ([Case study 2](case-study-2-files-across-turns.md#reactive-versus-deep-one-tool-set-two-harnesses) records it). Unlocking the plan would not have fixed it. The fix gave "running" its own explicit definition, `running_plan = locked and not yet reported`.

[Chapter 2](ch2-designing-a-deep-agent.md#fixing-it-for-real) met a cousin of this bug. A proposed gate on `plan["status"] == "locked"` would have dropped user defaults on every new question, because the plan keeps its old value across turns and does not say which phase a model call is in. Chapter 2 concluded that a smarter code gate would still be code reasoning about state shared across turns, and moved the rule into the prompt, where the model reads it beside the conversation. `running_plan` is that kind of gate. It is acceptable here for two reasons. Its readers are a tool refusal and an exit branch, which are code with no prompt to move into. And the fact it adds, whether the report went out, is written by the exit path itself rather than guessed from the plan.

> Terms used below ([gate](glossary.md#gate), [plan_id](glossary.md#plan-plan_id-interrupt_id)) are in the [Glossary](glossary.md).

## One status, readers that want different things

[Chapter 2](ch2-designing-a-deep-agent.md#nouns-and-states) and [Step 3](step-3-planning-and-human-approval.md) draw the plan's lifecycle with four states:

```text
DRAFT --(refine)--> DRAFT (modification_count + 1)
      --(approve)--> LOCKED --> EXECUTING --> COMPLETE
```

The plan stores two status values, `proposed` while it is a draft and `locked` after approval, and code makes that one stored transition. The bug shows that nothing changed `locked` after the report. The source notes describe the later states by what enforces them rather than by a stored value: EXECUTING is concurrent execution blocked by the worker's claim on the thread ([Step 6](step-6-distributed-locks.md)), and COMPLETE is a final checkpoint. Nothing on the plan itself said "this plan's report has been written."

Three things depend on `locked`, and they want different things from it:

| What depends on it | What it asks | What it needs after the report |
|---|---|---|
| New-cycle detection in `submit_plan` (code) | Does this submit start a new question? It checks `prior.status == "locked"`. | `locked`, so the next question gets a fresh `plan_id`. |
| Additions and answers to a source's question (the model, under the prompt's follow-up rule) | Is there an approved plan to retrieve under? | The locked plan and its `plan_id`, so new evidence joins the current cycle. |
| The `run_python` refusal and the exit path's branch choice (code) | Is research running right now? | Not running. |

The first two need the plan to stay `locked` after the report. The third read `locked` as "running", which stopped being true the moment the report was written.

## Fixes you might reach for

| Fix | What it costs |
|---|---|
| Change the status after the report | Breaks the first two. New-cycle detection no longer sees the prior as locked, and an addition has no locked plan to run under. [Step 3](step-3-planning-and-human-approval.md#a-plan-that-outlives-its-turn) turned down clearing the plan channel for a related bug, because an addition or a source answer runs under the current plan. |
| Store a new status such as `reported` | Every reader of `status`, new-cycle detection included, has to learn the new value, and every exit branch has to write it. |
| Define `running_plan = locked and not yet reported`, and switch only the "is it running?" readers to it | The readers that want "approved" keep reading `status` unchanged. Any new code that means "running" has to ask `running_plan`, because `locked` alone no longer says it. The `running_plan` formula is the fix that shipped. |

The case study gives the fix only as that one line. It does not say where "reported" is read from. The exit path already stores `reported_cycle`, the `plan_id` and evidence ids of the last report it delivered, to stop a redelivered run from writing the same report twice ([Step 4](step-4-identifiers.md#the-evidence-set-behind-a-report)). That is one existing record that can answer "has this plan been reported?" without a new field, and the box below uses it.

??? tip "New to this? Computing a fact instead of storing a flag"

    When a fact can be worked out from data you already keep, compute it where you need it instead of storing a separate flag. A stored flag has to be updated by every piece of code that changes the data under it, and the one place that forgets leaves the flag wrong. This sketch assumes "reported" comes from `reported_cycle`.

    === "Python"

        ```python
        plan = {"plan_id": "plan-thread-123-1", "status": "locked"}
        reported_cycle = None    # written by the exit path when a report goes out

        def looks_running(plan):              # the bug: locked read as running
            return plan["status"] == "locked"

        def running_plan(plan):
            reported = reported_cycle is not None and reported_cycle["plan_id"] == plan["plan_id"]
            return plan["status"] == "locked" and not reported

        print(looks_running(plan), running_plan(plan))   # True True
        reported_cycle = {"plan_id": "plan-thread-123-1", "provenance_ids": ["SOURCE_A:..."]}
        print(looks_running(plan), running_plan(plan))   # True False
        print(plan["status"])                            # locked, still
        ```

    === "JavaScript"

        ```javascript
        const plan = { planId: "plan-thread-123-1", status: "locked" };
        let reportedCycle = null;   // written by the exit path when a report goes out

        const looksRunning = (plan) => plan.status === "locked";   // the bug

        const runningPlan = (plan) => {
          const reported = reportedCycle !== null && reportedCycle.planId === plan.planId;
          return plan.status === "locked" && !reported;
        };

        console.log(looksRunning(plan), runningPlan(plan));   // true true
        reportedCycle = { planId: "plan-thread-123-1", provenanceIds: ["SOURCE_A:..."] };
        console.log(looksRunning(plan), runningPlan(plan));   // true false
        console.log(plan.status);                             // locked, still
        ```

**Principle · Model the Domain.** Encode the domain in a structure instead of scattered conditionals. The domain had a fact with no name, "approved and its research still going", and two pieces of code each approximated it with `status == "locked"`. Adding a third stored status would have meant a new transition that every exit branch must remember to make. Naming the fact as a predicate, over `reported_cycle` if that is where "reported" comes from, gives every "is it running?" reader one definition, and leaves the readers that mean "approved" alone.

## What a turn does with a locked plan

[Step 3](step-3-planning-and-human-approval.md) has the full table of which turns open the plan workflow. A new question after the report goes through `submit_plan`, which sees the `locked` prior and mints a fresh `plan_id`. An addition ("also pull New Zealand") and an answer to a source's question ([Step 8b](step-8b-clarifications.md)) retrieve under the current locked plan, so the evidence already fetched stays in the cycle, which is filtered by `plan_id` ([Step 4](step-4-identifiers.md#facts-and-their-provenance)).

An addition after the report raises a case the sources do not settle. The plan is still locked and research is running again, but a report for this `plan_id` has already gone out. If "not yet reported" compares only the plan id, as the sketch above does, `running_plan` is false during the addition, so the exit path would take the branch for an unplanned turn while research runs under a plan. That is the original bug in reverse. Comparing the whole stamp, plan id and evidence ids, as the redelivery check in Step 4 does, would see the new evidence. Which one the shipped code does is not recorded.

## A new question or an addition to the old one

The addition row is also the path a mistake takes. Retrieving under a locked plan needs no approval, so a new question treated as an addition skips the human entirely. The prompt notes give this as the reason for its follow-up rule. Without the rule, models treated a new question after the report as a continuation of the approved plan and went straight to retrieval, running research nobody approved.

The rule says a new question after the report starts a new cycle with the same workflow as the first question. It also addresses what the notes call the most common follow-up defect, passing `submit_plan` only the entity that changed:

```text
Turn 1: "Compare BRAND_A sales in Germany and France."    plan-thread-123-1
Turn 2: "What about Canada?"                               plan-thread-123-2
        entities passed: {brand: BRAND_A, country: CANADA}  (the full set, not the change)
```

If the model passes only `{country: CANADA}`, the saved entity row loses the brand, and the next follow-up ("and the year before?") has nothing to carry the brand from. The new cycle also resets the plan's entity groups, so the old question's countries cannot leak onto the new plan.

---

!!! check "You should now understand"
    - Why the plan stays `locked` after its report, and what depends on it
    - Why "is research running?" needs its own definition instead of reading `status`
    - Why a new stored state was not the only way to model it
    - Which turns reuse the locked plan, and why
    - Why the addition path is also the path an unapproved question can take

??? question "Try this"
    **You add a new tool that may only run while research is in progress. A teammate writes `if plan.status == "locked": allow()`. What happens on the turn after the report, and what should the check read instead?**

    ??? success "Answer"
        The plan is still `locked` after its report, so the tool keeps running on every later turn on that thread, as if research were still going. The check should read `running_plan`, which is `locked and not yet reported`. Do not change the stored status to fix it, because new-cycle detection and the addition path both need `locked` to survive the report.

*Next: [Step 8d · Carryover and the data manifest](step-8d-carryover-and-data-manifest.md), what a turn keeps from earlier turns and how the model finds it.*
