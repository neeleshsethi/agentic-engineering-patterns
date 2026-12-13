---
summary: "What you need to know before Chapter 1, and which primer each page leans on."
---

# Before you start

The series assumes you have built a small web service: a program on a server that answers requests from a browser. This section is for readers who have not.

It is written for someone who knows basic Python (functions, classes, lists and dicts, exceptions), basic data structures and basic HTML, and nothing else. No JavaScript, no web servers, no databases, no language models. If that is you, read the primers in order before Chapter 1. If you already know a topic, skip its primer. Each primer ends with a box titled *You should now understand*, which lists what it expects you to take away, so you can test yourself in a minute.

## Words every primer uses

The primers define each idea where it matters most, but a few words turn up everywhere, often before their own primer. Here they are in one line each.

- **Server and client.** A server is a program that waits for requests and answers them. A client is whatever sends the requests, usually a browser. The server side of an app is called the **backend**.
- **Request and response.** One message from client to server, and the one reply. [Primer 6](primer-6-http-browsers-and-streaming.md) covers them.
- **API.** The set of requests a server or service accepts, and what each one does.
- **JSON.** A text format for nested data: objects in `{}`, lists in `[]`, strings in double quotes. `{"country": "France", "sales": [120, 150]}` is JSON. Python's `json.dumps` and JavaScript's `JSON.stringify` turn data into JSON text, and `json.loads` and `JSON.parse` turn it back.
- **Process.** One running program, with its own memory. [Primer 7](primer-7-processes-replicas-and-races.md) covers what happens when there are many.
- **Thread.** This word has two meanings in the series. In LangGraph a **thread** is one saved conversation, named by a `thread_id`. In the operating system a thread is a second line of execution inside one process. The context always makes clear which.
- **Turn and run.** A turn is one question from the user and the agent's answer to it. A run is the agent's work on one turn, which can take seconds or many minutes.

## The primers

| Primer | What it covers | Why the series needs it |
|---|---|---|
| [Primer 1 · JavaScript for Python programmers](primer-1-javascript-for-python-programmers.md) | Reading JavaScript, and where it disagrees with Python | Most boxes show each idea in both languages |
| [Primer 2 · The Python this series uses](primer-2-the-python-this-series-uses.md) | Type hints, `with`, decorators, dataclasses and Pydantic | The series' code uses all of them without stopping |
| [Primer 3 · Model calls, tools and the agent loop](primer-3-model-calls-tools-and-the-agent-loop.md) | Messages, tokens, tool calls, and the loop that makes an agent | Every page is about an agent built from these |
| [Primer 4 · LangGraph: graphs, state and checkpoints](primer-4-langgraph-graphs-state-and-checkpoints.md) | Nodes, reducers, checkpoints, threads, `interrupt` | The agent is a LangGraph graph |
| [Primer 5 · Async Python](primer-5-async-python.md) | The event loop, tasks, cancellation, async generators | The server streams and runs work in the background |
| [Primer 6 · HTTP, browsers and streaming](primer-6-http-browsers-and-streaming.md) | Endpoints, status codes, JSON, Server-Sent Events | The browser and the agent talk over HTTP |
| [Primer 7 · Processes, replicas and races](primer-7-processes-replicas-and-races.md) | Many copies of one server, and check-then-act bugs | Most of the hard bugs come from this |
| [Primer 8 · Storing data](primer-8-storing-data.md) | Keys, conditional writes, expiry, object storage, basic SQL | Locks, runs and results all live in storage |
| [Primer 9 · Queues, workers and retries](primer-9-queues-workers-and-retries.md) | At-least-once delivery, idempotency keys, backoff | Long runs move to a background worker |

## Which page needs which primer

Every page with code also assumes Primers 1 and 2, so the table leaves them out.

| Page | Primers |
|---|---|
| [Chapter 1](ch1-problem-and-plan.md) | 3 to 9 |
| [Chapter 2](ch2-designing-a-deep-agent.md) | 3 to 9 |
| [Chapter 3](ch3-architecture-and-flow.md) | 3, 4, 6, 7, 8, 9 |
| [Step 1](step-1-state-and-checkpoints.md) | 4 |
| [Step 2](step-2-context-injection.md) | 3, 4 |
| [Step 3](step-3-planning-and-human-approval.md) | 3, 4, 6, 7, 8 |
| [Step 4](step-4-identifiers.md) | 4, 9 |
| [Step 5](step-5-streaming-and-background-work.md) | 5, 6 |
| [Bridge · DynamoDB conditional writes and SQS](bridge-dynamodb-and-sqs.md) | 7, 8, 9 |
| [Step 6](step-6-distributed-locks.md) | 7, 8, 9 |
| [Step 7](step-7-queue-and-worker-execution.md) | 5, 7, 9 |
| [Step 7a](step-7a-event-feed-and-idempotency.md) | 6, 8, 9 |
| [Step 8](step-8-orchestrator-prompt.md) | 3, 4 |
| [Step 8a](step-8a-reactive-mode-prompt.md) | 3, 4 |
| [Step 8b](step-8b-clarifications.md) | 3, 4 |
| [Step 8c](step-8c-plan-lifecycle.md) | 4 |
| [Step 8d](step-8d-carryover-and-data-manifest.md) | 3, 4 |
| [Step 8e](step-8e-code-components-and-organization.md) | 4, 7, 9 |
| [Capstone 1](capstone-1-nine-silent-failures.md) | 3 to 9 |
| [Bridge · Evaluating an agent](bridge-evaluation.md) | 3 |
| [Capstone 2](capstone-2-what-the-model-sees.md) | 3, 8 |
| [Case study 1](case-study-1-file-uploads.md) | 3, 6, 8 |
| [Case study 2](case-study-2-files-across-turns.md) | 3, 4, 8 |
| [Case study 3](case-study-3-chart-agent.md) | 3, 6, 8 |
| [Case study 4](case-study-4-chart-agent-as-built.md) | 3, 8 |

## How to read the rest of the series

**Boxes.** A box titled *New to this?* teaches one idea a page depends on. Click it open if the idea is new. A *Try this* box ends most pages with a question; answer it before you open the answer.

**Tabs.** Where a box shows code twice, the tabs labelled *Python* and *JavaScript* hold the same program. Read the one you know first, then the other. [Primer 1](primer-1-javascript-for-python-programmers.md) is enough to follow the JavaScript tab.

**Diagrams.** Most diagrams are drawn with a tool called Mermaid, and two kinds appear often. A **flowchart** has boxes joined by arrows; follow the arrows. A **sequence diagram** has one vertical line per participant (the browser, the server, the database), and time runs downward. A solid arrow is a message sent, a dashed arrow is a reply, and an arrow ending in `x` is a message that was lost or a connection that was closed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: send the question
    S-->>B: reply with the answer
    S-xB: a message that was lost on the way
```

**Running the code.** Python examples run with `python3 file.py` on Python 3.10 or later. JavaScript examples run with `node file.mjs` (Primer 1 explains the `.mjs`). Examples that need a library say which one.

*Next: [Primer 1 · JavaScript for Python programmers](primer-1-javascript-for-python-programmers.md). Start with the language you will see beside Python on almost every page.*
