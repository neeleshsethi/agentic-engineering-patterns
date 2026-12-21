---
summary: "Reactive mode, the one-pass contrast case, and why two modes over one tool set must be checked exit path by exit path."
---

# Step 8a · Reactive mode and its prompt

> **Read first if new to you:** [Primer 3](primer-3-model-calls-tools-and-the-agent-loop.md) model calls and tools · [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph.

> **Design question:** [Do I need a deep agent at all?](ch2-designing-a-deep-agent.md#do-you-need-a-deep-agent) · **Principles:** Laziness Protocol

A user uploaded a slide deck in deep mode and asked the agent to reproduce each slide. The answer came back as markdown tables with no charts. Reactive mode already drew charts from a turn's file tables. Deep mode's exit node, the code that writes the final answer, had its own report code, and that code drew no charts on a turn with no plan. The fix was to run reactive mode's chart assembly over the turn's file tables ([Case study 2](case-study-2-files-across-turns.md#bug-catalog) lists it).

It was not the only chart failure on a deep exit branch. A plan that stayed `locked` after its report made every later turn look planned, so the wrong exit branch ran and again no charts came out ([Step 8c](step-8c-plan-lifecycle.md) is about that bug). Both times reactive mode was fine and one deep exit branch was not.

This agent runs two modes over one tool set, and each mode has more than one way to finish a turn. Checking that "deep mode draws charts" was not enough. Each exit path had to be checked on its own. For each job the two modes share, decide whether they call one function or keep two, and write down why when it is two.

> Terms used below ([middleware](glossary.md#middleware), [gate](glossary.md#gate)) are in the [Glossary](glossary.md). This page is the contrast case for [Step 8 · Orchestrator prompt](step-8-orchestrator-prompt.md).

## What reactive mode is

Reactive mode is a one-pass router. It has no plan, no approval pause and no long research steps:

```text
decide whether to call a data source, call it at most once, answer
```

The one-call limit is on the data-source tool. File tools such as `read_attachment` and `run_python` can loop, so reactive mode caps a turn at 30 model calls, against 60 in deep mode. [Chapter 2](ch2-designing-a-deep-agent.md#do-you-need-a-deep-agent) explains why the agent has two modes at all, and how a decision model picks one for each new question. Most questions need no plan, so they get none.

The agent was later redesigned around pulling context instead of pushing it: each turn starts from a cleared transcript, big results go to files, held tables are read by reference, and most middlewares were deleted. [Capstone 3](capstone-3-pull-dont-push.md) covers that redesign. Where this page and Capstone 3 differ, Capstone 3 is current.

## What the reactive prompt carries

Reactive mode has no gate to hold the model inside a workflow, so its prompt carries more judgment than deep mode's. It is one template, assembled in a fixed order:

| Prompt layer | Job |
|---|---|
| Role and one-pass mandate | Tell the model this is not a research loop. |
| Persona context | The user's profile. |
| Tool decision rule | Use carried data, query, ask, or rebuild charts. |
| Source routing guidance | The source catalog and its routing rules. |
| User context | Default brand and country, access, market rules. |
| Memory | Memory, glossary, business rules. |
| Shared rule blocks | Entity resolution, clarification, source routing, carryover reuse, elicitation relay, chart rebuild. |
| Action branches | Exactly one of: data query, direct answer, clarification, chart rebuild. |
| After-tool and fidelity rules | Keep tables, caveats and footnotes from the source. |
| Final answer schema | The required JSON response. |

Earlier turns are not in the template. Each turn starts from a cleared transcript, and middleware puts the `[Carried data]` and earlier-turns blocks in front of the user's message on every call ([Capstone 3](capstone-3-pull-dont-push.md#5-what-the-prompt-sees-of-earlier-turns)).

The first job on a data question is deciding whether to call a data source at all:

| Situation | What the prompt says to do |
|---|---|
| The user asks to refresh | Query. |
| No carried data | Query. |
| Carried data fully covers the ask and is recent enough | Answer from it, quoting stored values with `read_result_rows`, and say how old it is. |
| Carried data covers part of the ask | Query for the whole ask. |
| An entity or metric is missing and has no safe default | Ask one question. |
| Only the presentation changes | Rebuild the charts once. |

"How old it is" comes from the `[Carried data]` block, and that block once labelled data from the current turn as coming from earlier turns. [Step 8d](step-8d-carryover-and-data-manifest.md#a-mislabelled-turn-in-the-reactive-path) tells that bug.

## What the modes share, and what they don't

| Job | Reactive | Deep | One function or two |
|---|---|---|---|
| Source routing rules | Rendered into the prompt | Rendered into the orchestrator prompt | One. Both prompts call the same rendering function. |
| Memory and the previous turn's entities | `prepare_memory()` | Reuses `prepare_memory()` | One. A deep follow-up to a reactive turn must see the same memory. |
| Charts from a turn's file tables | Reactive assembly | Was its own exit code, now calls reactive assembly | Two, until the deck bug made it one. |
| Held data from earlier turns | `[Carried data]` block | Held-data manifest | Two. |
| Rebuild with a bare chart type, such as "make it a bar" | Redraws every chart shown | Refuses when several are shown, and lists them | Two. The sources do not say whether the difference is intended. |
| Saving the user's message | Saved at once | Saved at the end of the run | Two, on purpose. A deep plan may never be approved, and a saved question with no answer would leave an orphan row. |
| A source asks the user a question | The prompt tells the model to relay it | Code blocks the report until it is answered | Two. See [the last section](#source-elicitation-in-reactive). |

Sharing has a cost too. One function spreads a bug to both modes as readily as it spreads a fix. The carried-data label bug stayed in reactive mode because deep mode's manifest is separate code whose header makes no claim about earlier turns. So "always share" is not the rule. The rule is that each "two" in the right-hand column should be a decision someone made, and the rebuild row is one nobody wrote down.

??? tip "New to this? One function, two callers"

    When two pieces of code need the same rule, you can copy it into both or write it once and call it from both. Copies drift apart the first time someone fixes only one of them. A shared function cannot drift, though a bug in it reaches both callers.

    === "Python"

        ```python
        SOURCES = {"SOURCE_A": {"AU", "DE"}, "SOURCE_B": {"CA"}}
        BLOCKED = {"DE"}   # a country SOURCE_A may no longer serve

        # Two copies. Someone fixed only the reactive one.
        def reactive_routing():
            return {s: c - BLOCKED for s, c in SOURCES.items()}

        def deep_routing():
            return {s: set(c) for s, c in SOURCES.items()}

        print(reactive_routing() == deep_routing())   # False: the modes disagree

        # One function, called by both modes.
        def routing():
            return {s: c - BLOCKED for s, c in SOURCES.items()}

        reactive_routing = deep_routing = routing      # both modes call it
        print(reactive_routing() == deep_routing())    # True
        ```

    === "JavaScript"

        ```javascript
        const SOURCES = { SOURCE_A: ["AU", "DE"], SOURCE_B: ["CA"] };
        const BLOCKED = new Set(["DE"]);   // a country SOURCE_A may no longer serve

        // Two copies. Someone fixed only the reactive one.
        const reactiveRouting = () => Object.fromEntries(
          Object.entries(SOURCES).map(([s, c]) => [s, c.filter((x) => !BLOCKED.has(x))]));
        const deepRouting = () => Object.fromEntries(
          Object.entries(SOURCES).map(([s, c]) => [s, [...c]]));

        console.log(JSON.stringify(reactiveRouting()) === JSON.stringify(deepRouting()));   // false

        // One function, called by both modes.
        const routing = () => Object.fromEntries(
          Object.entries(SOURCES).map(([s, c]) => [s, c.filter((x) => !BLOCKED.has(x))]));

        const reactiveRouting2 = routing, deepRouting2 = routing;   // both modes call it
        console.log(JSON.stringify(reactiveRouting2()) === JSON.stringify(deepRouting2()));   // true
        ```

## Clarifications in reactive mode

Reactive mode leaves clarifications to the prompt. The shared `clarification` rule block covers a missing entity or metric, and the model decides whether this turn should ask. The one piece of code involved is in turn start: when a turn clears the transcript, it keeps a turn that asked a clarifying question, so the user's answer arrives with the question still in view ([Capstone 3](capstone-3-pull-dont-push.md#3-fewer-middlewares-each-with-one-job)). The first version also had a guard middleware that stopped the model asking twice in a row. Capstone 3 keeps four guards and that guard isn't one of them, so "never two questions in a row" now rests on the prompt, and only replays or evals show whether it holds. Deep mode spreads the same decision over the gate, the source clients and the report checks, and [Step 8b](step-8b-clarifications.md) covers all four kinds.

## Source elicitation in reactive { #source-elicitation-in-reactive }

Sometimes a data source answers with a question of its own, such as "in-store or online?". Detecting that is deterministic in both modes, because the source adapter marks the result before either mode sees it. What happens next differs:

| Mode | What stops an answer that ignores the source's question |
|---|---|
| Reactive | The `elicitation_relay` prompt rule tells the model to relay the question. |
| Deep | `pending_elicitation()` blocks the report in code. |

In reactive mode no code checks that the model relayed the question. That is a known gap. Deep mode's predicate is keyed on plan steps, which reactive mode does not have, so reactive mode would need its own check over the turn's results. None was built. Deep mode needs the gate more, because a polished multi-step report written over an open question looks like success.

**Principle · Laziness Protocol.** Put each repeated choice behind one source of truth. Here that meant one routing function for both modes and, after the deck bug, reactive mode's chart assembly on the deep exit path that had none. Where the modes still differ, the difference should be written down as a decision, so the next person can tell a choice from drift.

---

!!! check "You should now understand"
    - When a one-pass router is enough
    - Why the reactive prompt carries more judgment than the deep prompt
    - Why parity between modes has to be checked per exit path
    - Which jobs the two modes share, which they split on purpose, and what sharing costs
    - Why deep mode can block a report on a source's question and reactive mode relies on the prompt

??? question "Try this"
    **You add a new rule: a source must never be queried for a country it is not licensed for. Reactive and deep both route queries. Where do you put the rule?**

    ??? success "Answer"
        In the one function both modes already share for routing, so a single change reaches both prompts. If you also want code to enforce it, put that check in the retrieval tool, which both modes call, rather than in either mode's own code. Then test it once per way a turn can end in each mode, not once per mode.

*Next: [Step 8b · Clarifications](step-8b-clarifications.md), the four kinds of clarification and what enforces each.*
