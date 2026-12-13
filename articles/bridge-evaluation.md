---
summary: "What an evaluation measures, and the ways a passing score can still be wrong."
---

# Bridge · Evaluating an agent

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools.

> **Principles:** Explain the Number

We graded each test question as `correct`, `incorrect` or `clarify` (the agent asked the user a question instead of answering), and tracked the **non-pass rate**: the share of cases that were not `correct`. Between two evaluation snapshots that rate fell sharply, and it looked like a clean win. Then we paired the cases that appeared in both runs and read each case's verdict. Clarifying questions had almost disappeared, and wrong answers had gone up. The agent had stopped saying when it was unsure ([Chapter 2](ch2-designing-a-deep-agent.md#what-done-means)).

Two things let the rate fall anyway. Some of the dropped questions became right guesses, which count as passes, while the wrong guesses count as failures just as the questions did, so the trade could lower the rate and never raise it. And the case set itself had changed between the snapshots.

Nothing in that story is a bug in the agent's code. Every run finished, every tool returned rows, every answer streamed. The tests you write for a web API check exactly those things, so they passed too. What failed was the number we used to decide whether the agent got better. This page covers enough evaluation to build that number and to check what it measures.

The running example is the same retail analytics agent. A user asks a question about BRAND_A, the agent plans which of SOURCE_A through SOURCE_D to query, and it answers with figures from the rows it got back.

## What a passing run cannot tell you

A run can finish cleanly and still fail the user. An agent that queries SOURCE_A when the question needed SOURCE_C finished cleanly. So did an agent that writes a paragraph about a table instead of returning the table. The series' rule for a good answer is that it is built from the rows the agent retrieved and not from the model's memory, which it calls [grounding](glossary.md#grounding). No log line or status code can tell you whether an answer was grounded or whether it answered the question asked. An evaluation can.

## What an eval is

An evaluation, or eval, has three parts.

**A dataset of cases.** Each case is an input plus a statement of what good output looks like. The input is often a question and some seeded conversation state. Each case has a stable id, so you can find the same case in next week's run.

```python
case = {
    "id": "brand_a_canada_q3",
    "question": "BRAND_A sales by market in Canada, last quarter",
    "expected_sources": {"SOURCE_C"},
    "expected_behavior": "answer",      # or "clarify" when the question is ambiguous
}
```

**A grader.** A grader is a function that takes one case and the agent's output and returns a verdict. The verdict can be pass or fail, a number, or a label such as `correct`, `incorrect` or `clarify`.

**A score.** The score summarizes the verdicts across the dataset, for example "82% correct."

The dataset says what you care about, and the grader says how you check it. The score is the part people read, and it holds the least information of the three.

## Two kinds of grader

**Code-based graders** check something a program can decide. Did the agent choose exactly the expected sources? Does every figure in the answer appear in the rows it retrieved? Did it return a table when one was asked for? These graders are cheap and fast, and they give the same verdict every time. They can only check what you can state precisely.

```python
def grade_sources(case, run) -> str:
    return "correct" if run.sources_called == case["expected_sources"] else "incorrect"
```

**LLM-as-judge graders** hand the case, the agent's output and a rubric to a second model and ask it for a verdict. Use one when the property is real but hard to write as code. Examples are whether the answer addresses the question that was asked, or whether it says plainly that SOURCE_B has no Canada coverage. A judge can read meaning, which code cannot. It also has its own failure modes. Its verdict can change between runs. It can favor answers that are long, fluent or confident, the answer shown first when it compares two, and text written by its own model family. And it grades only what you show it. A judge that sees the answer but not the retrieved rows cannot tell whether a figure was read from data or made up. It will often pass a plausible-looking number.

Use code where the check can be stated exactly, and a judge only for what is left. Before you trust a judge, have a person label a sample of outputs and measure how often the judge agrees with them, so you know it checks the thing you meant.

## What a score can hide

A score is an average, and an average throws information away. Four kinds of loss come up again and again. The last two are the ones that fooled us in the story at the top.

**The average hides a category.** Say the dataset has 80 single-market questions and 20 cross-market questions. A change lifts single-market accuracy from 85% to 95% and drops cross-market accuracy from 70% to 40%. The overall score rises from 82% to 84%. On 100 cases a two-point move is within noise, and it hides a large regression in one slice of the dataset.

**The score grades a decision but not the artifact.** A grader that checks "did the agent call SOURCE_C?" says nothing about whether the answer used SOURCE_C's rows correctly. [Capstone 2](capstone-2-what-the-model-sees.md#3-evals-if-routing-was-right-and-the-answer-was-wrong-the-eval-was-wrong) is the case where this happened.

**The verdict buckets hide a tradeoff.** If `clarify` and `incorrect` both count as "not pass," then an agent that stops asking questions and starts guessing can raise the pass rate and never lower it. The right guesses move into the pass bucket, and the wrong ones stay in the fail bucket where the questions were. The pass rate goes up while the agent gets less honest. You only see this if you keep the verdicts apart.

**The two runs did not test the same cases.** If cases were added or removed between runs, or expected labels changed, the two scores came from different datasets. Comparing them tells you about the datasets as much as the agent.

A judge can add a fifth problem on top of these. It can grade the wrong property consistently, and the score stays stable while measuring a property nobody chose.

??? tip "New to this? Comparing two runs case by case"
    Instead of subtracting two averages, keep only the cases present in both runs with the same expected label, and count how many moved from each verdict to each other verdict. Each pair `(before, after)` is a **transition**. The data below is made up to show the effect, and its labels did not change.

    === "Python"

        ```python
        from collections import Counter

        before = {"q1": "clarify", "q2": "clarify", "q3": "correct", "q4": "incorrect", "q5": "clarify"}
        after  = {"q1": "incorrect", "q2": "correct", "q3": "correct", "q4": "correct", "q6": "correct"}

        def pass_rate(run):
            return sum(v == "correct" for v in run.values()) / len(run)

        shared = before.keys() & after.keys()
        moves = Counter((before[c], after[c]) for c in sorted(shared))
        print(pass_rate(before), pass_rate(after))
        print(sorted(moves.items()))
        ```

        This prints `0.2 0.8`, then the four transitions: `clarify` to `correct`, `clarify` to `incorrect`, `correct` to `correct` and `incorrect` to `correct`, one each. The pass rate quadrupled, partly because `q5` was dropped and `q6` was added. On the four shared cases it went from 0.25 to 0.75, and one of those cases turned a question into a wrong answer. Only the cases whose verdict changed carry the comparison.

    === "JavaScript"

        ```javascript
        const before = { q1: "clarify", q2: "clarify", q3: "correct", q4: "incorrect", q5: "clarify" };
        const after = { q1: "incorrect", q2: "correct", q3: "correct", q4: "correct", q6: "correct" };

        const passRate = (run) =>
          Object.values(run).filter((v) => v === "correct").length / Object.keys(run).length;

        const shared = Object.keys(before).filter((c) => c in after).sort();
        const moves = {};
        for (const c of shared) {
          const key = `${before[c]} -> ${after[c]}`;
          moves[key] = (moves[key] ?? 0) + 1;
        }
        console.log(passRate(before), passRate(after));
        console.log(moves);
        ```

        This prints `0.2 0.8`, then the same four transitions, one each.

**Principle · Explain the Number.** Before you act on a score, name what else it could be measuring. The falling non-pass rate was measuring two things besides the agent: a case set that changed between runs, and a bucket that counted a clarifying question as a failure. Pairing the shared cases and keeping every verdict separated the agent's change from both. A claim that a change helped holds only once something re-runs it on the same cases.

## The minimum evaluation loop

Keep the loop small enough that someone reads what it produces. For an agent, the minimum is:

1. **Fix the dataset.** Version it, give each case a stable id, and record where each expected label came from.
2. **Run every case, more than once if you can.** The same agent can answer the same question two ways, so a single run per case mixes noise with signal. Keep each repeat's verdict, and report a case that flips between repeats as unstable rather than averaging it away.
3. **Grade each case and keep the per-case verdicts.** Store `case_id -> verdict`, not just the mean. Every analysis below needs the per-case rows.
4. **Compare against a baseline on the same cases.** Restrict to cases present in both runs with unchanged labels. Count how many moved from each verdict to each other verdict, rather than subtracting two averages. With pass and fail verdicts, McNemar's test is the standard check on whether the cases that changed lean one way by more than chance.
5. **Read the failures.** Open the transcripts of the cases that changed. The transcripts show why a verdict changed, and the score cannot.
6. **Add a case for every production failure.** When a user hits a bug, turn it into a case before you fix it. If the bug comes back, that case fails.

The story at the top came from skipping step 4.

## Where this shows up next

[Capstone 2 · What the model sees, and what it may do](capstone-2-what-the-model-sees.md) uses one idea from this page in its section on evals: a routing score grades a decision, and a turn can route correctly and still give the user the wrong thing. [Case study 4](case-study-4-chart-agent-as-built.md#scores) shows the scores that replaced it, one per real failure, computed by code on every chart turn.

*Next: [Capstone 2 · What the model sees, and what it may do](capstone-2-what-the-model-sees.md).*
