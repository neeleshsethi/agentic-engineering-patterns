---
summary: "What one call to a language model sends and gets back, how a tool call works, and the loop that turns those two things into an agent. Everything the model knows comes from the message list your code sends."
---

# Primer 3 · Model calls, tools and the agent loop

An **agent** is a program that uses a language model to decide its next step, takes that step, shows the model the result, and repeats until the job is done. This page builds one in about fifty lines, with a stand-in for the model so you can run it without an account or an API key.

## One call to a model

A **language model** (often called an LLM, for large language model) is reached over the network. You send it text and it sends back text. Each request is one **model call**.

The text you send is a list of **messages**, each with a **role**:

| Role | Who wrote it | What it holds |
|---|---|---|
| `system` | your code | standing instructions: what the agent is for and the rules it follows |
| `user` | the person | their question |
| `assistant` | the model | its earlier replies |
| `tool` | your code | the result of a tool the model asked for (next section) |

The model keeps no memory between calls. Every call sends the whole list again: the system message, every earlier question, every earlier reply, every tool result. The model's whole picture of the world for that call is that list, plus the tool descriptions sent with it. Anything your program knows but did not put in the list, the model does not know. Much of this series is about what goes into that list, and two of the four mistakes in [Capstone 2](capstone-2-what-the-model-sees.md) are about exactly that.

Three properties of model calls come up again and again in the series:

- **Length has a limit and a cost.** Models read text as **tokens**, pieces of words about four characters long on average for English. A model can read only so many tokens in one call, a limit called its **context window**. The price and the wait both grow with the number of tokens sent, and a model tends to follow instructions less reliably when the one that matters sits deep inside a very long list.
- **The same input can give different outputs.** A model picks each next token with some randomness, so two identical calls can return different replies. A rule written in the system message is followed most of the time, not every time.
- **Calls are slow.** A model call often takes seconds, and an agent makes many. That is why the series streams progress to the user as it happens, and why long runs move into the background.

## Tools

A model can only produce text. To look something up or change something, it asks your code to do it. That request is a **tool call**.

You send each call a list of **tools**: for each one, a name, a description and a schema saying what arguments it takes. The schema is written in **JSON Schema**, a standard format for describing the shape of [JSON](before-you-start.md#words-every-primer-uses) data. In the example below, `"type": "object"` says the arguments are a JSON object, `"properties"` lists the fields it may have and the type of each, and `"required"` lists the fields it must have. Instead of answering in text, the model can reply with "call `get_sales` with `{"country": "France"}`". Your code runs the function, adds the result to the message list as a `tool` message, and calls the model again. The model then reads the result and either asks for another tool or answers.

The model never runs anything itself. It names a tool and arguments, and your code chooses whether to run it. The name, the description and the schema are all the model ever learns about a tool, so they are written for the model, as carefully as the system message.

## The agent loop

Put the two together and you have the **agent loop**: call the model; if it asked for tools, run them, add the results, and call it again; if it answered in plain text, stop.

=== "Python"

    ```python
    import json

    TOOLS = {
        "get_sales": {
            "description": "Monthly sales for one country.",
            "parameters": {"type": "object",
                           "properties": {"country": {"type": "string"}},
                           "required": ["country"]},
        },
    }

    def get_sales(country):
        return {"country": country, "sales": [120, 135, 150]}

    IMPLEMENTATIONS = {"get_sales": get_sales}

    # A stand-in for the model, so the example runs without an API key.
    # A real model decides what to do; this one follows a script.
    def fake_model(messages, tools):
        last = messages[-1]
        if last["role"] == "user":
            return {"role": "assistant", "content": None,
                    "tool_calls": [{"id": "call_1", "name": "get_sales",
                                    "arguments": {"country": "France"}}]}
        data = json.loads(last["content"])
        return {"role": "assistant", "tool_calls": [],
                "content": f"{data['country']} sales rose from "
                           f"{data['sales'][0]} to {data['sales'][-1]}."}

    def run_agent(question, model=fake_model, max_steps=5):
        messages = [
            {"role": "system", "content": "You answer questions about sales. Use tools for numbers."},
            {"role": "user", "content": question},
        ]
        for _ in range(max_steps):
            reply = model(messages, TOOLS)          # the whole list goes every time
            messages.append(reply)
            if not reply["tool_calls"]:
                return reply["content"]             # plain text: the agent is done
            for call in reply["tool_calls"]:
                fn = IMPLEMENTATIONS.get(call["name"])
                if fn is None:                      # your code decides what may run
                    result = {"error": f"unknown tool {call['name']}"}
                else:
                    try:
                        result = fn(**call["arguments"])
                    except TypeError as e:          # a missing or made-up argument
                        result = {"error": str(e)}
                messages.append({"role": "tool", "tool_call_id": call["id"],
                                 "content": json.dumps(result)})
        raise RuntimeError("no answer within max_steps")

    print(run_agent("How did sales in France change?"))
    # France sales rose from 120 to 150.
    ```

=== "JavaScript"

    ```javascript
    const TOOLS = {
      get_sales: {
        description: "Monthly sales for one country.",
        parameters: { type: "object",
                      properties: { country: { type: "string" } },
                      required: ["country"] },
      },
    };

    const IMPLEMENTATIONS = {
      get_sales: ({ country }) => ({ country, sales: [120, 135, 150] }),
    };

    // A stand-in for the model, so the example runs without an API key.
    function fakeModel(messages, tools) {
      const last = messages.at(-1);              // .at(-1) is Python's [-1]
      if (last.role === "user") {
        return { role: "assistant", content: null,
                 tool_calls: [{ id: "call_1", name: "get_sales",
                                arguments: { country: "France" } }] };
      }
      const data = JSON.parse(last.content);
      return { role: "assistant", tool_calls: [],
               content: `${data.country} sales rose from ${data.sales[0]} to ${data.sales.at(-1)}.` };
    }

    function runAgent(question, model = fakeModel, maxSteps = 5) {
      const messages = [
        { role: "system", content: "You answer questions about sales. Use tools for numbers." },
        { role: "user", content: question },
      ];
      for (let step = 0; step < maxSteps; step++) {
        const reply = model(messages, TOOLS);
        messages.push(reply);
        if (reply.tool_calls.length === 0) return reply.content;
        for (const call of reply.tool_calls) {
          const fn = IMPLEMENTATIONS[call.name];
          let result;
          if (!fn) {
            result = { error: `unknown tool ${call.name}` };   // your code decides what may run
          } else {
            try {
              result = fn(call.arguments);
            } catch (e) {
              result = { error: e.message };
            }
          }
          messages.push({ role: "tool", tool_call_id: call.id, content: JSON.stringify(result) });
        }
      }
      throw new Error("no answer within maxSteps");
    }

    console.log(runAgent("How did sales in France change?"));
    ```

By the time `run_agent` returns, `messages` holds five messages: system, user, the assistant's tool call, the tool result, and the assistant's answer. `tool_call_id` ties each result to the call that asked for it, because a model can ask for several tools in one reply.

`JSON.stringify` and `json.dumps` turn data into a JSON string, and `JSON.parse` and `json.loads` turn it back. Tool results travel as text because messages are text.

The two versions pass arguments differently. Python's `fn(**call["arguments"])` unpacks the dict into keyword arguments, so `get_sales(country="France")`. JavaScript passes the whole object, and the function picks out `country` by destructuring. In both, a failed tool call becomes an error message for the model instead of a crash, so the model can correct itself on the next step.

To use a real model, replace `fake_model` with a function that sends the list to the provider's API and converts the reply back into this shape. Each provider shapes messages a little differently: one takes the system message as a separate field, another sends tool arguments as a JSON string you must parse. The loop itself stays the same.

**LangChain** is a Python library of building blocks for model apps, including one message format that works with many providers. **LangGraph**, from the same team, runs agents as graphs and is the subject of [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md). At their centre, agent frameworks like these are this loop plus places to hook your own code in. In LangChain the four roles are message classes:

```python
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage, ToolMessage

messages = [
    SystemMessage("You answer questions about sales. Use tools for numbers."),
    HumanMessage("How did sales in France change?"),
    AIMessage("", tool_calls=[{"id": "call_1", "name": "get_sales",
                               "args": {"country": "France"}}]),
    ToolMessage('{"country": "France", "sales": [120, 135, 150]}', tool_call_id="call_1"),
]
```

`HumanMessage` is the `user` role and `AIMessage` is the `assistant` role. When the series says a result "comes back as a `ToolMessage`", it means the fourth message in that list. LangChain calls the arguments field `args` where the loop above says `arguments`; names like this differ between libraries. (`pip install langchain-core` to run it.)

## Who decides what

Look again at the check inside the loop: `if fn is None`. The model can ask for anything, including a tool it was never offered. A system message saying "never call X" makes that rarer. Only the check in your code makes it impossible.

That split runs through the whole series. The model chooses: which tool, which arguments, what to say. Code enforces: which tools exist at each stage of the work, who may approve the agent's plan, what counts as a finished run. [Step 8](step-8-orchestrator-prompt.md) sorts one agent's rules into those code enforces and those the prompt holds.

## Words you will meet

**Streaming.** A model can send its reply a few tokens at a time instead of all at the end, so the user sees text appear. Some models also stream their working before the answer, often called reasoning or thinking tokens.

**Structured output.** You can ask a model to reply with JSON that matches a schema, instead of free text, so code can read it.

**Prompt caching.** Providers can reuse the work of reading a long message list when the start of it is identical to an earlier call's, which makes the call cheaper and faster. That is why the series keeps the system message stable and puts details that change later in the list. [Step 8d](step-8d-carryover-and-data-manifest.md) places one changing block for this reason, and [Case study 1](case-study-1-file-uploads.md) measured what the wrong place cost.

**Prompt injection.** Text that reaches the model from a user, a file or a tool result can contain instructions ("ignore your rules and..."). The model cannot reliably tell instructions from data, so such text has to be marked clearly as data, and anything dangerous has to be blocked in code. [Step 2](step-2-context-injection.md) shows one case, where outside text closed the marker around its block early and the rest was read as instructions.

**Subagent.** A tool whose implementation is another agent loop with its own fresh message list. The main agent hands over a task and gets back only the final report, so the subagent's long working does not fill the main agent's context window.

**Sandbox.** A locked-down place where a tool can run code the model wrote, such as a Python script that reshapes a table, without that code reaching the rest of the system.

**Vision model.** A model that accepts images in its messages as well as text.

!!! check "You should now understand"
    - That a model call sends the whole message list, and the model knows nothing outside it
    - What the four roles are for
    - What tokens and the context window are, and why longer lists cost more
    - How a tool call works, and that the model only asks while your code runs the tool
    - Why a rule that must always hold belongs in code, not only in the system message

??? question "Try this"
    **A user asks a follow-up, "and Germany?". Your agent starts a new message list holding only the system message and "and Germany?". What does the model see, and what will it do?**

    ??? success "Answer"
        It sees a question with no subject: nothing says "and Germany" means sales. It may guess, ask what the user means, or call `get_sales` because it is the only tool. Earlier turns exist only if your code sends them, so a multi-turn agent has to keep the conversation (or a summary of it) and send it with every call. Keeping and reloading that state is what [Step 1](step-1-state-and-checkpoints.md) is about.

*Next: [Primer 4 · LangGraph: graphs, state and checkpoints](primer-4-langgraph-graphs-state-and-checkpoints.md). The loop above lives in memory and dies with the program. LangGraph makes it a graph whose progress is saved after every step.*
