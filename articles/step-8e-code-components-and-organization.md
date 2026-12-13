---
summary: "A check has to sit where it sees every writer, and a limit has to be sized in the unit it actually counts. The package map, the middleware order, and the limits that bound a run."
---

# Step 8e · Code components and organization

> **Read first if new to you:** [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) LangGraph · [Primer 7](primer-7-processes-replicas-and-races.md) replicas and races · [Primer 9](primer-9-queues-workers-and-retries.md) queues and retries.

> **Design question:** [How will the next engineer find their way?](ch2-designing-a-deep-agent.md#finding-your-way) · **Principles:** Minimize Reader Load

Two bugs in this agent came from where a check sat and what a limit counted, not from wrong logic.

The first showed every table twice after the agent read a slide deck twice. The duplicate check lived inside the read tool, and two reads in the same model message run in parallel, so each saw the state from before the other wrote. The check moved to the reducer that merges tool results, the one place that sees both writes, and the same function now also runs on the stream path ([Case study 2](case-study-2-files-across-turns.md#dedup-and-identity-the-bug-family-that-took-longest) walks through the race).

The second crashed deep mode at about nine model calls, far below the agent's model-call cap. A run config passed in at the call site overrode the graph's recursion limit, and that limit fired first. The record says the fix raised it and aligned it with the model-call cap, but not to what value ([Case study 2](case-study-2-files-across-turns.md#bug-catalog-symptom-cause-fix-lesson) lists it). The two limits were set in different places, and they do not even count the same thing. The model-call cap counts model calls. LangGraph's recursion limit counts super-steps, and one model call costs several of them.

So a check has to sit in a component that sees every writer, and a limit has to be sized in the unit it actually counts. The sections below give the package map, the middleware order, and each limit with the thing it counts.

> Terms used below ([middleware](glossary.md#middleware), [checkpoint](glossary.md#checkpoint), [super-step](glossary.md#super-step)) are in the [Glossary](glossary.md).

## The package map

The `agent/deep/` package is grouped by the boundary each group owns, for the reason [Chapter 2](ch2-designing-a-deep-agent.md#finding-your-way) gives. Middleware and prompts are the exceptions, grouped by kind, so the sufficiency check sits in one group and its prompt in another:

| Group | Modules | Owns |
|---|---|---|
| Graph and control flow | `graph.py`, `gate.py`, `plan.py`, `contract.py` | Graph assembly, plan approval, the todos-to-plan projection, and shared names. |
| Middleware | `proposal_context.py`, `manifest.py`, `sufficiency.py`, `retrieval_budget.py`, `exit_path.py` | Context injection, the held-data manifest, completeness checks, loop bounds, and report writing. |
| Execution and analysis | `analyst.py`, `interpreter.py` | Bounded code analysis and sandboxed interpreter calls. |
| Async worker plumbing | `run_queue.py`, `run_state.py`, `worker_lock.py`, `resume_claim.py`, `resume_decision.py`, `checkpointer.py`, `token_escrow.py` | Queue, run status, locks, double-resume prevention, pending resume writes, shared checkpoints, and worker credentials. |
| Event feed | `curator.py`, `event_log.py`, `events_table.py` | Stable user-facing events, idempotent writes, and the table behind the SSE tail. |
| Provenance, citations and charts | `provenance.py`, `citations.py`, `chart_tool.py`, `chart_state.py`, `chart_anchors.py`, `chart_adapter.py` | Retrieval identity, citation joins, source cards, chart specs, and report-cycle anchoring. |
| Prompts | `orchestrator_prompts.py`, `report_prompts.py`, `sufficiency_prompts.py`, `analyst_prompts.py` | Planning and follow-up routing, report writing, sufficiency grading, and code-analysis behavior. |

A few of these exist for reasons that are not obvious from the name:

- `gate.py` owns `submit_plan`, the one `interrupt()`, the plan status transitions, `cycle` and `entity_groups` ([Step 3](step-3-planning-and-human-approval.md)).
- `plan.py` is the pure projection from the model's todos to a typed plan. The same todos give the same plan, so a resumed run rebuilds the same plan from the same todos.
- `contract.py` holds tool, node and event names that both the graph and the curator use, so neither side carries its own copy of a string the other must match.
- `token_escrow.py` exists because the worker, not the browser request, ends up calling the data sources, so the credentials have to reach a process the user never talked to.
- `provenance.py` owns `provenance_id`, the current-cycle filter, `pending_elicitation()` and the report stamp. Citations, cards and charts join on `provenance_id`, never on display order ([Step 4](step-4-identifiers.md)).

## The middleware and the order it runs in

Seven custom middlewares run in deep mode, alongside the ones the framework adds itself, registered in this order:

| # | Middleware | Job |
|---|---|---|
| 1 | `UserContextMiddleware` | Injects the user's defaults and context into model calls. |
| 2 | `DataManifestMiddleware` | Shows the model the data it already holds ([Step 8d](step-8d-carryover-and-data-manifest.md)). |
| 3 | `AllowedToolsMiddleware` | Removes tools the model must not see ([Step 8](step-8-orchestrator-prompt.md)). |
| 4 | `PlaybookReadGuard` | Limits `read_file` to approved playbook paths. |
| 5 | `DeepExitPathMiddleware` | Writes the report and its charts, only when the evidence can be reported. |
| 6 | `SufficiencyGateMiddleware` | Checks completeness and may send the agent back for one gap-fill round. |
| 7 | `RetrievalBudgetMiddleware` | Counts retrieval rounds. |

The exit path is registered before the sufficiency gate, yet the gate has to run first. LangChain runs `before` hooks in registration order and `after` hooks in reverse, so the gate's `after_agent` hook runs before the exit path's. Registering them in reading order, gate then writer, would run the writer's hook first, and it would write a report before the gate could ask for the missing piece.

??? tip "New to this? Why after-hooks run in reverse"

    Middleware wraps the thing it guards. The first one registered is the outermost layer, so it is the first in and the last out. "Before" hooks run in registration order, and "after" hooks run in reverse, the way nested function calls return innermost first.

    === "Python"

        ```python
        registered = ["exit_path", "sufficiency"]   # registration order

        def run_agent(middlewares):
            order = []
            for m in middlewares:              # before hooks: in order
                order.append(f"before:{m}")
            order.append("agent")
            for m in reversed(middlewares):    # after hooks: in reverse
                order.append(f"after:{m}")
            return order

        print(run_agent(registered))
        # ['before:exit_path', 'before:sufficiency', 'agent', 'after:sufficiency', 'after:exit_path']
        ```

    === "JavaScript"

        ```javascript
        const registered = ["exit_path", "sufficiency"];   // registration order

        function runAgent(middlewares) {
          const order = [];
          for (const m of middlewares) order.push(`before:${m}`);                 // in order
          order.push("agent");
          for (const m of [...middlewares].reverse()) order.push(`after:${m}`);   // in reverse
          return order;
        }

        console.log(runAgent(registered).join(" "));
        // before:exit_path before:sufficiency agent after:sufficiency after:exit_path
        ```

## The limits that bound a run

Each limit below counts something different, and they are set in different places:

| Limit | Counts | Where it is set |
|---|---|---|
| Retrieval rounds | Model turns that call a data source, default 6. One turn with several parallel calls is one round, so parallelism is not punished. This is the one per-tool budget left, because each source call can take minutes. The others (two picture views, four `run_python` calls) starved deck reproduction and were removed ([Case study 1](case-study-1-file-uploads.md)). | `retrieval_budget.py` |
| Model-call cap | Model calls, 30 in reactive mode and 60 in deep mode | The agent's configuration |
| Gap-fill rounds | Times the sufficiency gate sends the agent back, at most one | `sufficiency.py` |
| Graph recursion limit | LangGraph super-steps | The graph, and any run config that overrides it |
| Queue receives | Deliveries of one run message | The worker and `run_queue.py` |

Only two of them end the run outright. The recursion limit raises an error, and it is meant as a backstop. The third queue receive is the last, and if it fails the run is marked failed and the message deleted. The model-call cap ends the loop gently, because on the last allowed call the model gets no tools and answers from what it found. The other two end one kind of work and let the run go on.

The recursion limit is the one that needs arithmetic. In a LangGraph agent the model call is one super-step, the tool calls that follow are another, and middleware hooks that run as their own graph nodes add more. A recursion limit sized as if it counted model calls fires at a fraction of the intended call count. For it to stay a backstop, it has to be at least the model-call cap times the super-steps one call costs, plus a margin, and it has to be set in one place so that a run config cannot quietly replace it. That is the rule to apply when you size it, whatever value the original fix used.

## Where to look first

When something fails silently, these are the first files to open:

| If the bug is about... | Look first in... |
|---|---|
| A plan proposed, approved, refined or locked incorrectly | `gate.py`, `plan.py` |
| A stale default or held-data inventory changed model behavior | `proposal_context.py`, `manifest.py` |
| A report written too early, too late or over no evidence | `sufficiency.py`, `exit_path.py`, `provenance.py`, and the middleware order |
| A run stopped too early or ran too long | `retrieval_budget.py`, the model-call cap, and any run config that sets the recursion limit |
| A run executed twice or did not resume after approval | `resume_claim.py`, `resume_decision.py`, `run_queue.py`, `worker_lock.py` |
| Progress duplicated, disappeared or rendered oddly | `curator.py`, `event_log.py` |
| Duplicate tables or results | The reducer that merges them, and the stream path that reads them |
| Citations, cards or charts attached to the wrong evidence | `provenance.py`, `citations.py`, `chart_anchors.py`, `chart_state.py` |

**Principle · Minimize Reader Load.** Count the layers between a reader's question and its answer, and the hidden state they must hold, then cut both ([Chapter 2](ch2-designing-a-deep-agent.md#finding-your-way)). Here it shapes two rows. A run that stops too early can be stopped by limits set in different files, so the row names the three a reader would not find in one place. Duplicates are found where results merge, not in the tool that produced them, so the row points at the reducer and the stream path. The middleware order costs reader load the other way, because the writer is registered before the gate it runs after. That is the hidden state a reader has to carry, and a test that asserts the hook order is the cheap way to make it fail loudly instead.

---

!!! check "You should now understand"
    - Why a duplicate check has to sit where every writer meets
    - Which module group owns which boundary
    - Why the exit path is registered before the sufficiency gate
    - Which limits bound a run, what each counts, and how to size the recursion limit
    - Where to look first for each kind of silent failure

??? question "Try this"
    **You add a middleware that redacts sensitive figures from the report after it is written. You register it last. Does it see the report?**

    ??? success "Answer"
        No. Registered last, it is the innermost layer, so its `after_agent` hook runs before `DeepExitPathMiddleware` has written anything. To run after the report is written, it has to be registered before the exit path, so that it wraps it. If the exit path has already streamed or saved the report inside its own hook, no hook can take it back, so redaction that must hold belongs in the writer. Add a test that asserts the hook order, so a later reordering fails loudly.

*Next: [Capstone 1 · Nine silent failures in one agent](capstone-1-nine-silent-failures.md), nine bugs from one review, each traced to the step that prevents it.*
