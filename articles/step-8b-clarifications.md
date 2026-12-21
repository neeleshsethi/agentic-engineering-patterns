---
summary: "When the agent should ask, and why the check that stops a report over an open question has to read the right record."
---

# Step 8b · Clarifications

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph.

> **Design question:** [Where does the human come in?](ch2-designing-a-deep-agent.md#where-the-human-comes-in) · **Principles:** Never Block on the Human

The model tended to ask questions it could have answered itself. It asked "Which country did you mean?" when the country was in the conversation or in the user context attached to the message. It treated a source the user had named as something to clarify, when the user had already said which source. In deep mode each of those questions uses up the user's one look at the plan, so the prompt tells the model to ask last.

Asking less has its own failure. [Chapter 2](ch2-designing-a-deep-agent.md#what-done-means) describes an evaluation where the non-pass rate fell sharply and looked like a win. When the shared cases were compared one by one, clarifying questions had almost disappeared and confident wrong answers had gone up. The agent had traded questions for confident errors, and the metric counted that as progress. The prompt's answer is a middle path. When the model is unsure, it does not stop and it does not guess quietly. It plans under an assumption and shows that assumption on the plan card.

That covers the questions the agent chooses to ask. A source can also ask a question back in the middle of research, and then the risk is a report written over a question nobody answered. Whether that report may be written is a fact code can check, and most of this page is about one small part of that check that is easy to get wrong, which is how the code decides a question is still open.

> Terms used below ([`interrupt()`](glossary.md#interrupt), [resume](glossary.md#resume-commandresume), [middleware](glossary.md#middleware), [gate](glossary.md#gate)) are in the [Glossary](glossary.md).

## When the agent asks

The orchestrator prompt sets an order. Resolve entities from the question, then from earlier turns, then from the user context block, and ask only when all three fail. Two more rules cut out questions that should never be asked:

| Situation | What the prompt tells the model |
|---|---|
| The country or brand is missing but the conversation or user context has it | Fill it in. Do not ask. |
| The user named a source | Route to that source. There is nothing to clarify. |
| Two sources report the same metric at different grains, and the question does not say which | Plan the most standard reading and state the assumption as a one-line question on the plan card. |
| A required entity or metric has no safe default | Ask one question before writing any plan. |

The third row is the middle path. The model writes the plan under a stated assumption, and the question rides on the plan card the user was going to see anyway:

```text
User: "Compare sales performance across available sources."

Plan card:
  Step 1: Pull sales by market from SOURCE_A
  Step 2: Pull sales by channel from SOURCE_B

Clarification:
  "SOURCE_A and SOURCE_B use different market definitions. I will align on
   retail market unless you refine the plan."
```

The user approves the assumption or refines the plan. A separate question round would add a second interrupt and a second HTTP request.

Since the redesign, the planner reads which sources hold the data, and at what grain, before it writes the plan ([Step 8](step-8-orchestrator-prompt.md#source-metadata)). An assumption about grain then comes from that table instead of a guess, and "available sources" means the ones it lists for that country or brand. A source can still ask back in the middle of research ("in-store or online?"), because the table covers only source and grain.

The fourth row is the only case where the agent stops for a question on its own. That question must come before `write_todos`, because a plan that still holds an unknown asks the human to approve something they cannot judge.

**Principle · Never Block on the Human.** Proceed on reversible work, present the result, and save confirmation for actions that cannot be undone. A wrong assumption on the plan card costs the user one refinement, so the agent proceeds and shows it. A missing entity with no safe default would send paid research the wrong way, so that one gets a question.

## The four kinds of question

The agent meets four kinds of question, and each lives at the seam that already sees it:

- **Plan-gate question.** Passed as `submit_plan(clarification=...)`. The user's approve or refine resumes the `interrupt()`. This is the only real pause.
- **Terminal question.** Asked before any plan exists, when an entity or metric has no safe default. The next user turn starts planning with the answer.
- **Source elicitation.** A source asks back mid-retrieval. The next user turn re-queries only the step that asked.
- **Zero-retrieval guard.** At exit, with no current-cycle evidence, the exit path writes conversation text instead of a report.

[Chapter 2](ch2-designing-a-deep-agent.md#do-you-need-a-deep-agent) shows the single clarification middleware we considered for all four and why we did not build it.

## When a source asks back

A source elicitation happens after retrieval starts. One step returns data and another returns a question:

```text
Step 1: query promotion lift   -> returns data
Step 2: query regional sales   -> asks "in-store or online?"
```

The agent did not choose to ask here, so stopping is not blocking on the human by choice. The source asked, and it cannot return data until someone answers.

The flag is set by code, before either mode sees the result. No second model guesses whether a reply was a question:

| How the source replies | How `is_elicitation` gets set |
|---|---|
| It signals elicitation natively | The client stamps `is_elicitation: true` on the result. |
| It uses a status code | A fixed classifier maps `input-required` to elicitation. |
| It replies only in prose | A narrow ladder of fixed rules catches clarification phrases and question-shaped replies with no table. |

What happens next differs by mode. Reactive mode relies on a prompt rule to relay the question ([Step 8a](step-8a-reactive-mode-prompt.md#source-elicitation-in-reactive) explains that gap). Deep mode asks the model to word the question, but does not trust it to decide whether a report may be written:

1. The source client stamps `SourceResult.is_elicitation`.
2. `provenance.py` owns `pending_elicitation()`, which asks whether any step in the current cycle still has an open source question.
3. `DeepExitPathMiddleware` skips report generation while that is true. This is the real guard.

The exit path needs a code check because a multi-step report written over an open "in-store or online?" reads like a finished answer to a question the user never got to settle.

## Which record says the question is still open { #which-record-says-the-question-is-open }

`pending_elicitation()` looks like a one-liner. It is easy to write it so that it reads the wrong record.

A step can have several results over a cycle: the question, a failed retry, the real data after the user answers. They all land in the `source_results` channel, which only appends (it uses an `operator.add` reducer), so results sit in the order they were appended. A re-query always lands after the result it replaces. The check has to pick one result per step as that step's current state. There are three obvious ways to pick:

| Check | After the user answers and the re-query returns data | After the user answers and the re-query fails |
|---|---|---|
| Any result in the cycle was ever an elicitation | Still blocked. The answer never clears it. | Blocked |
| The step's latest result is an elicitation | Clear | Clear. The failure erases the open question, and a report can be written without the user's answer. |
| The step's latest **successful** result is an elicitation | Clear | Blocked, until real data replaces the question. |

The predicate uses the third. It groups the current cycle's successful results by `step_id`, keeps the latest one for each step, and asks whether any of those still carries `is_elicitation`.

The third check has two costs. It depends on every result recording whether it succeeded and which step it belongs to. And it cannot tell "the user has not answered yet" from "the user answered and the source then failed". Both block the report. In the second case the step is waiting on the source, not on the user, so whatever the turn shows instead of a report has to explain that, and this check alone does not say which case it is.

A step that never succeeded at all has no successful result, so this check does not block on it. Whether a report may go ahead without that step is a different question, and this predicate does not answer it.

??? tip "New to this? Keeping the latest item per key"

    A list of events often has several entries for the same thing, and you want only the newest one for each. Walk the list in the order the events were added and overwrite a dictionary entry each time you see the key again. Whatever is left is the latest per key. Skip the events that should not count before you overwrite.

    === "Python"

        ```python
        # Results in the order they were added. s1 returned data. s2 asked a question first.
        answered_ok = [
            {"step": "s1", "status": "ok", "asked": False},
            {"step": "s2", "status": "ok", "asked": True},
            {"step": "s2", "status": "ok", "asked": False},     # the re-query returned data
        ]
        answered_fail = [
            {"step": "s1", "status": "ok", "asked": False},
            {"step": "s2", "status": "ok", "asked": True},
            {"step": "s2", "status": "error", "asked": False},  # the re-query failed
        ]

        def any_ever(results):
            return any(r["asked"] for r in results)

        def latest_result(results):
            latest = {}
            for r in results:
                latest[r["step"]] = r["asked"]
            return any(latest.values())

        def latest_successful(results):
            latest = {}
            for r in results:
                if r["status"] == "ok":          # a failure never overwrites
                    latest[r["step"]] = r["asked"]
            return any(latest.values())

        for check in (any_ever, latest_result, latest_successful):
            print(check.__name__, check(answered_ok), check(answered_fail))
        # any_ever True True             blocks forever
        # latest_result False False      a failed re-query clears the question
        # latest_successful False True   right in both cases
        ```

    === "JavaScript"

        ```javascript
        // Results in the order they were added. s1 returned data. s2 asked a question first.
        const answeredOk = [
          { step: "s1", status: "ok", asked: false },
          { step: "s2", status: "ok", asked: true },
          { step: "s2", status: "ok", asked: false },     // the re-query returned data
        ];
        const answeredFail = [
          { step: "s1", status: "ok", asked: false },
          { step: "s2", status: "ok", asked: true },
          { step: "s2", status: "error", asked: false },  // the re-query failed
        ];

        const anyEver = (results) => results.some((r) => r.asked);

        const latestResult = (results) => {
          const latest = new Map();
          for (const r of results) latest.set(r.step, r.asked);
          return [...latest.values()].some(Boolean);
        };

        const latestSuccessful = (results) => {
          const latest = new Map();
          for (const r of results) {
            if (r.status === "ok") latest.set(r.step, r.asked);   // a failure never overwrites
          }
          return [...latest.values()].some(Boolean);
        };

        for (const check of [anyEver, latestResult, latestSuccessful]) {
          console.log(check.name, check(answeredOk), check(answeredFail));
        }
        // anyEver true true              blocks forever
        // latestResult false false       a failed re-query clears the question
        // latestSuccessful false true    right in both cases
        ```

## One source answers and another asks back

When one source returns data and another asks back, deep mode does not ship a partial report. `pending_elicitation()` covers the whole cycle, so if any step is still waiting, the whole report waits.

The data that did arrive stays in `source_results`, and the question to the user says so:

```text
"I have the promotion lift figures. For regional sales, the source asks:
in-store or online?"
```

## Answering a source's question

The run that relayed the question finished normally and left no `interrupt()` behind, so the user's answer is a fresh graph run on the same `thread_id`, not a `Command(resume=...)`. The plan stays locked, the finished result is reused, and only the asking step is re-queried. Its new `provenance_id` comes from the changed sub-question, so the evidence set changes and the turn can report. [Step 8c](step-8c-plan-lifecycle.md) explains why reopening the plan here would drop the data already fetched.

## The zero-retrieval guard

The exit path refuses to write a report when the current cycle has no evidence to report on. That happens in two cases:

- Retrieval produced no usable result.
- The queue delivered a run again whose evidence was already reported (`reported_cycle` matches).

An open source question is a separate block. The cycle may already hold evidence from other steps, and `pending_elicitation()` stops the report anyway.

This check lives in the exit path code, not in the prompt, so a report over nothing or the same report twice cannot depend on the model noticing.

## Review checklist

- Does the prompt fill entities from the conversation and user context before it asks?
- When the model is unsure between two readings, does it state its assumption on the plan card instead of guessing silently?
- Does an entity or metric gap get one question before `write_todos`?
- Is `is_elicitation` set by code before any model sees the result?
- Does the report path refuse to run while `pending_elicitation()` is true?
- Does that check read each step's latest successful result, so a failed re-query does not clear the question?
- Does the user's answer enter as a fresh run on the same `thread_id`, with the plan still locked and only the open step re-queried?

---

!!! check "You should now understand"
    - Why the agent asks last, and states its assumption instead of guessing silently
    - The four kinds of question and which one is a real `interrupt()`
    - Why "is a question still open" must read each step's latest successful result
    - What that check cannot tell apart
    - Why the answer to a source's question is a fresh run and not a resume

??? question "Try this"
    **A source asked "in-store or online?". The user answered "in-store", and the re-query timed out. The model has data from the other step and writes a confident report. Which check should have stopped it, and what did it read?**

    ??? success "Answer"
        `pending_elicitation()` in the exit path. It groups the cycle's successful results by step and keeps the latest for each. The timeout was not a success, so the step's latest successful result is still the question, and the report is blocked. If the check had read the latest result of any kind, the timeout would have cleared the question and the report would have gone out without the user's answer.

*Next: [Step 8c · Plan lifecycle](step-8c-plan-lifecycle.md), when to replan, extend the locked plan, or skip planning.*
