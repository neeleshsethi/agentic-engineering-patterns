# Agentic Engineering Patterns

**A series for engineers designing agents, taught from the architecture mistakes we made building one.**

The agent drafts a research plan, waits for a human to approve it, then runs that plan for up to forty minutes and writes a sourced report. It is built on LangGraph and Deep Agents, with DynamoDB for state and SQS for the work queue, but most of the lessons carry over to any stack.

Most of those mistakes were small. A user's reset to "no entities" was saved as "nothing was set". A default we injected kept overriding a country the user had already chosen. A save placed one line after the last streamed frame could be cancelled by the browser. A lock release deleted a newer request's lock. Each was a design decision we did not know we were making, so we made it by default.

The series takes them in the order you face them when you design an agent: its state, then what enters the prompt, then who owns the work, then what concurrent runs share.

Each step page takes one of those decisions. It starts from what went wrong, lays out the options, says what we chose and what it cost, and names the technique in the words the rest of the field uses. Where a known framework solves the same problem, the page compares our choice with it.

It is written for an engineer who has built ordinary Python web APIs and is now designing an agent. You do **not** need to know LangGraph going in. If you know basic Python but have not built a web service, start with [Before you start](before-you-start.md): short primers on everything else the series assumes.

## How to read this

There is one path. Start at [Chapter 1](ch1-problem-and-plan.md), or at [Before you start](before-you-start.md) if you are new to backend work, and follow the **Next** link at the bottom of each page. The chapters follow the order you would build the system in, so read them as if you are implementing it. The two **Bridge** pages are short primers placed right before the pages that need them.

The appendix is optional. Every term is defined in the [Glossary](glossary.md), which is worth keeping open beside you. The interactive lessons replay the same material as step-through decks. The source notes go deeper than the chapters and are best left until you have finished the main path.

<!-- reading-order -->

---

*This is a teaching series. If a passage loses you, that is a bug in the writing. [Open an issue](https://github.com/neeleshsethi/agentic-engineering-patterns/issues) and it gets fixed.*
