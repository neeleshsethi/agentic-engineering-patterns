---
summary: "Type hints, with blocks, functions that wrap other functions, dataclasses and Pydantic models, subclasses, and the handful of idioms the series' code uses without stopping to explain."
---

# Primer 2 · The Python this series uses

The code in this series is ordinary Python, but it leans on a few features a first course often skips. This page covers them so that each section only uses what came before it.

## Type hints

A **type hint** is a note on a variable, argument or return value saying what type it should hold.

```python
from typing import Any

def greet(name: str, times: int = 1) -> str:
    return " ".join([f"hi {name}"] * times)

def find_email(user: dict[str, Any]) -> str | None:
    return user.get("email")

print(greet(42))      # prints "hi 42": hints are not checked when the code runs
```

Python ignores hints when it runs the code. A separate tool, a **type checker** such as `mypy` (`pip install mypy`, then `mypy file.py`), reads them and reports mistakes before you run anything. On the file above it reports that `greet` expected a `str` and got an `int`. Some libraries also read hints while the program runs, to decide how to treat a field. LangGraph is one of them.

You will meet these forms:

| Hint | Means |
|---|---|
| `str \| None` | a string, or `None` |
| `list[str]` | a list of strings |
| `dict[str, Any]` | a dict with string keys and values of any type |
| `Literal["draft", "approved"]` | exactly one of these strings |
| `TypedDict` | a dict with a fixed set of named keys, each with its own type |
| `NotRequired[...]` | inside a `TypedDict`: this key may be absent |
| `Annotated[list[str], operator.add]` | a `list[str]`, plus an extra note that some library reads |

```python
import operator
from typing import Annotated, Literal, NotRequired, TypedDict

Status = Literal["draft", "approved", "running", "done"]   # a reusable name for a type

class Run(TypedDict):
    run_id: str
    status: Status
    notes: NotRequired[list[str]]     # this key may be missing

class State(TypedDict):
    log: Annotated[list[str], operator.add]

run: Run = {"run_id": "r1", "status": "draft"}
print(type(run))                      # <class 'dict'>
```

A `TypedDict` uses `class` syntax only as a way to write down the list of keys and their types. The values you make are ordinary dicts.

The note in `Annotated` does nothing in plain Python. LangGraph reads it. In a LangGraph program, several steps can each return an update to the same key. Say one step returns `{"log": ["planned"]}` and a later one returns `{"log": ["queried"]}`. With a plain `list[str]`, the second update replaces the first and `log` ends as `["queried"]`. With `operator.add` attached, LangGraph joins them with `+`, and `log` ends as `["planned", "queried"]`. A function used this way to combine an old value with an update is called a **reducer**. [Step 1](step-1-state-and-checkpoints.md) builds on this, and [Primer 4](primer-4-langgraph-graphs-state-and-checkpoints.md) shows it running.

JavaScript has no type hints. TypeScript is JavaScript with hints added, and the series does not use it.

## `with`, and `finally`

A `try` block can end with `finally:`, whose code runs however the block ends: normally, by `return`, or by an exception.

A `with` block wraps that pattern up. It runs setup code, then your block, then cleanup code that runs even if your block raises. You have probably used it as `with open(path) as f:`. The series also uses it for **locks**, markers that say "this code is using that resource, everyone else wait", which must always be released.

You can write your own with `@contextmanager` (the `@` line is a decorator, explained in the next section). The function runs up to its `yield`. The value it yields becomes the name after `as`, and your `with` block runs at that point. When the block ends, the function carries on after the `yield`.

=== "Python"

    ```python
    from contextlib import contextmanager

    @contextmanager
    def claimed(name):
        print(f"take {name}")
        try:
            yield name                  # the with-block runs here, with c = name
        finally:
            print(f"release {name}")    # runs even if the block raises

    try:
        with claimed("thread-1") as c:
            print(f"working under {c}")
            raise RuntimeError("model call failed")
    except RuntimeError as err:
        print(f"run failed: {err}")
    # take thread-1 / working under thread-1 / release thread-1 / run failed: ...
    ```

=== "JavaScript"

    ```javascript
    // JavaScript has no `with`. try/finally does the same job.
    function withClaim(name, body) {
      console.log(`take ${name}`);
      try {
        return body(name);
      } finally {
        console.log(`release ${name}`);
      }
    }

    try {
      withClaim("thread-1", (c) => {
        console.log(`working under ${c}`);
        throw new Error("model call failed");
      });
    } catch (err) {
      console.log(`run failed: ${err.message}`);
    }
    ```

Remove the `try`/`finally` from `claimed` and run it again: "release" never prints, because the exception leaves the function at the `yield`. A lock written that way stays taken after the first failure.

`finally` protects you from an exception. It does not protect you from the whole program dying: if the machine is switched off between "take" and "release", the release never runs. That gap is why [Step 6](step-6-distributed-locks.md) gives every lock an expiry time.

## Functions that wrap other functions

A **wrapper** is a function that takes a function and returns a new function. The new one runs some code of its own, calls the original, and can change the input on the way in or the result on the way out.

The inner function can still use `fn` after the outer one has returned, because Python keeps the variables an inner function refers to alive for as long as the inner function exists. An inner function holding on to its outer variables is called a **closure**.

Python's `@` syntax, called a **decorator**, is a shortcut for wrapping a function where it is defined.

=== "Python"

    ```python
    import functools
    import time

    def call_model(prompt):
        return f"answer to {prompt!r}"    # !r puts quotes around the string

    def with_timing(fn):
        @functools.wraps(fn)              # keep fn's name on the wrapper
        def wrapper(*args, **kwargs):
            start = time.perf_counter()   # a clock for measuring durations
            try:
                return fn(*args, **kwargs)
            finally:                      # runs after the return, so it can time it
                print(f"{fn.__name__} took {(time.perf_counter() - start) * 1000:.3f} ms")
        return wrapper

    timed = with_timing(call_model)
    print(timed("hello"))                 # call_model took ... ms, then: answer to 'hello'

    @with_timing                          # same as: call_tool = with_timing(call_tool)
    def call_tool(name):
        return f"ran {name}"

    print(call_tool("search"))            # call_tool took ... ms, then: ran search

    # A wrapper that changes the input before passing it on.
    def with_context(fn, context):
        def wrapper(prompt):
            return fn(f"[user is in {context}] {prompt}")
        return wrapper

    print(with_context(call_model, "France")("sales last month"))
    # answer to '[user is in France] sales last month'
    ```

=== "JavaScript"

    ```javascript
    function callModel(prompt) {
      return `answer to '${prompt}'`;
    }

    function withTiming(fn) {
      return (...args) => {
        const start = performance.now();  // a clock in milliseconds
        try {
          return fn(...args);
        } finally {
          console.log(`${fn.name} took ${(performance.now() - start).toFixed(3)} ms`);
        }
      };
    }

    const timed = withTiming(callModel);
    console.log(timed("hello"));          // callModel took ... ms, then the answer

    // A wrapper that changes the input before passing it on.
    function withContext(fn, context) {
      return (prompt) => fn(`[user is in ${context}] ${prompt}`);
    }

    console.log(withContext(callModel, "France")("sales last month"));
    // answer to '[user is in France] sales last month'
    ```

`*args, **kwargs` in a definition means "accept any arguments", and in a call it means "pass them all on". JavaScript's `...args` does the same for positional arguments; JavaScript has no keyword arguments.

`with_context` is a small version of what the series calls **middleware**: code that runs around every model call and can add to the prompt or check the result, without the agent's own code changing. Frameworks expose middleware so you can change what every call does in one place. The [middleware box in Chapter 2](ch2-designing-a-deep-agent.md) takes it from here.

## Dataclasses and Pydantic models

A **dataclass** is a class for holding named fields. `@dataclass` writes `__init__`, a readable `__repr__` and a field-by-field `__eq__` for you. With `frozen=True`, the fields cannot be reassigned after creation, and you make a changed copy instead.

```python
from dataclasses import FrozenInstanceError, dataclass, replace

@dataclass(frozen=True)
class Step:
    source: str
    question: str

s = Step("sales", "Q3 revenue?")
t = replace(s, question="Q4 revenue?")   # a changed copy; s is untouched
print(s)                                 # Step(source='sales', question='Q3 revenue?')
print(t.question)                        # Q4 revenue?

try:
    s.question = "x"
except FrozenInstanceError as err:
    print("refused:", err)               # refused: cannot assign to field 'question'
```

Frozen only stops reassigning a field. If a field holds a list, the list itself can still be changed.

A **Pydantic model** looks similar, and it also checks the data when it is created. A wrong type fails where the data entered your program, not three functions later where it is first used. The series uses three of its methods:

```python
from pydantic import BaseModel, ValidationError

class Plan(BaseModel):
    plan_id: str
    steps: list[str]
    approved: bool = False

plan = Plan.model_validate({"plan_id": "p1", "steps": ["a", "b"]})  # check a dict, then build
print(plan.model_dump())         # {'plan_id': 'p1', 'steps': ['a', 'b'], 'approved': False}
print(plan.model_copy(update={"approved": True}).approved)   # True: a changed copy

try:
    Plan.model_validate({"plan_id": "p1", "steps": "not a list"})
except ValidationError as err:
    print(err.errors()[0]["msg"])  # Input should be a valid list
```

`Plan(plan_id="p1", steps=["a"])` also checks its arguments. `model_validate` takes a dict, which is the shape data has when it arrives in a request or is read from a file. `model_dump()` turns the model back into a plain dict to store or send.

Two details catch people. Pydantic converts values it can make sense of, so `"yes"` becomes `True` for a `bool` field and `"5"` becomes `5` for an `int`. And `model_copy(update=...)` does **not** check the update, so `model_copy(update={"approved": "banana"})` succeeds. When the new values come from outside, build a fresh model with `model_validate` instead. Pydantic is a library: `pip install pydantic`.

## Classes that extend other classes

Frameworks often give you a class and ask you to **subclass** it: write your own class that inherits from theirs and replaces one method. `super()` calls the parent's version, so you can add behaviour before and after it.

=== "Python"

    ```python
    class Handler:
        def handle(self, request: str) -> str:
            return f"handled {request}"

    class LoggingHandler(Handler):
        def handle(self, request: str) -> str:
            print(f"before {request}")
            result = super().handle(request)   # run the parent's version
            print(f"after {request}")
            return result

    print(LoggingHandler().handle("r1"))
    # before r1 / after r1 / handled r1
    ```

=== "JavaScript"

    ```javascript
    class Handler {
      handle(request) { return `handled ${request}`; }
    }

    class LoggingHandler extends Handler {
      handle(request) {
        console.log(`before ${request}`);
        const result = super.handle(request);
        console.log(`after ${request}`);
        return result;
      }
    }

    console.log(new LoggingHandler().handle("r1"));
    ```

This is a wrapper again, written as a class. When the series subclasses a framework's middleware or its checkpoint saver (the part that writes the agent's progress to a database), this is the whole mechanism.

## Small idioms

```python
import logging

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("worker")
run_id, err = "r1", TimeoutError("model call timed out")
log.warning("run %s failed: %s", run_id, err)
# WARNING:worker:run r1 failed: model call timed out

def newest(items, *, limit=2):   # after *, arguments must be named: newest(xs, limit=3)
    return items[::-1][:limit]   # reverse, then take the first `limit`

print(newest([1, 2, 3, 4, 5], limit=3))   # [5, 4, 3]

rows = [{"id": "a", "n": 1}, {"id": "b", "n": 2}, {"id": "a", "n": 3}]
latest = {r["id"]: r["n"] for r in rows}  # dict comprehension: a later row wins
ids = {r["id"] for r in rows}             # set comprehension
print(latest, sorted(ids))                # {'a': 3, 'b': 2} ['a', 'b']

x = None
print((x or {}).get("city"))   # None: `or` swapped in {} for None
```

Logging calls pass the values separately (`"run %s", run_id`) rather than as an f-string. The logging library fills them in only if the line is actually written, and log tools can group every line that came from the same template.

The last line is convenient and has a catch, covered in [Primer 1](primer-1-javascript-for-python-programmers.md#where-javascript-disagrees-with-python): `or` swaps in the default for every falsy value, so it cannot tell "missing" from "empty".

!!! check "You should now understand"
    - That type hints are checked by tools, not by Python, and how to read `TypedDict`, `NotRequired`, `Literal` and `Annotated`
    - What a reducer is
    - What a `with` block guarantees, and what it cannot
    - How a wrapper or decorator runs code around a function, and why that is the shape of middleware
    - What a frozen dataclass and a Pydantic model add over a plain dict
    - What `super()` does in a subclass

??? question "Try this"
    **Write a decorator `retry_once` that calls the function, and if it raises, calls it one more time before giving up. What could go wrong if the function sends an email?**

    ??? success "Answer"
        ```python
        import functools

        def retry_once(fn):
            @functools.wraps(fn)
            def wrapper(*args, **kwargs):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    return fn(*args, **kwargs)
            return wrapper
        ```
        If the email was sent and the function failed afterwards, the retry sends it again. A retry is only safe for work that gives the same result when it runs twice. That property is called **idempotency**, and much of the series is about getting it.

*Next: [Primer 3 · Model calls, tools and the agent loop](primer-3-model-calls-tools-and-the-agent-loop.md).*
