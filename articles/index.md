# Agentic Engineering Patterns

**A series for engineers designing agents, taught from the architecture mistakes we made building one.**

Most of those mistakes were small. A default we injected kept overriding a country the user had already chosen. A lock release deleted a newer request's lock. A save placed one line after the last streamed frame never ran. Each was a design decision we did not know we were making, so we made it by default.

Every page takes one of those decisions. It starts from what went wrong, lays out the options, says what we chose and what it cost, and names the technique in the words the rest of the field uses, with a comparison to how a known framework does it.

It is written for an engineer who has built ordinary Python web APIs and is now designing an agent. You do **not** need to know LangGraph going in.

## How to read this

There is one path. Start at [Chapter 1](ch1-problem-and-plan.md) and follow the **Next** link at the bottom of each page. The chapters follow the order you would build the system in, so read them as if you are implementing it. The two **Bridge** pages are short primers placed right before the pages that need them.

The appendix is optional. The [Glossary](glossary.md) is worth keeping open beside you: every term is defined there. The interactive lessons replay the same material as step-through decks. The source notes go deeper than the chapters and are best left until you have finished the main path.

<!-- reading-order -->

---

*This is a teaching series. If a passage loses you, that is a bug in the writing. Ask, and it gets fixed.*
