---
summary: "Enough JavaScript to read every example in the series, taught by comparison with the Python you already know, plus the four places where the two languages disagree in ways that cause bugs."
---

# Primer 1 · JavaScript for Python programmers

Many boxes in this series show the same idea twice, once in Python and once in JavaScript. JavaScript is the language browsers run, and the frontend of an agent (the page the user types into) is written in it. To follow the series you need to read JavaScript. You will not need to write any.

This page teaches reading by comparison. Most JavaScript maps line for line onto Python you already know. The parts that do not map are where bugs come from, so the page spends its time there.

## Running the examples

Install [Node.js](https://nodejs.org/), which runs JavaScript outside a browser. Save a file with the `.mjs` extension and run it:

```bash
node tour.mjs
```

The `.mjs` extension tells Node the file is a **module**: a file that can `import` code from other files, and can use `await` outside any function. Recent versions of Node work this out from a plain `.js` file too, but older ones reject both features there. `.mjs` works on every version.

## The same program in both languages

Read the two tabs side by side. Each line has its twin in the other tab, and the comments show what it prints.

=== "JavaScript"

    ```javascript
    // Variables: const can't be reassigned, let can.
    const name = "Asha";
    let count = 0;
    count = count + 1;

    // Backticks make a template literal, the twin of a Python f-string.
    console.log(`hello ${name}, count is ${count}`);   // hello Asha, count is 1

    // Equality: always use ===. == converts types first.
    console.log(1 == "1", 1 === "1");                 // true false

    // Two "nothing" values. A missing key gives undefined, not an error.
    const user = { name: "Asha", team: null };
    console.log(user.team, user.email);               // null undefined

    // ?? uses the right side only for null or undefined.
    // ?. stops and gives undefined if the left side is null or undefined.
    console.log(user.email ?? "no email");             // no email
    console.log(user.address?.city);                  // undefined

    // Truthiness differs from Python: an empty array is TRUE here.
    console.log(Boolean([]), Boolean(""), Boolean(0)); // true false false

    // Functions: a declaration and an arrow function.
    function add(a, b = 1) { return a + b; }
    const double = (x) => x * 2;
    console.log(add(2), double(5));                   // 3 10

    // Arrays: filter and map instead of a list comprehension.
    const nums = [1, 2, 3, 4];
    console.log(nums.filter((n) => n % 2 === 0).map((n) => n * n)); // [ 4, 16 ]

    // Destructuring and spread.
    const [first, ...rest] = nums;
    const { name: who } = user;
    const copy = { ...user, team: "search" };
    console.log(first, rest, who, copy);   // 1 [ 2, 3, 4 ] Asha { name: 'Asha', team: 'search' }

    // for...of gives values. (for...in gives keys, so avoid it on arrays.)
    for (const n of nums) count += n;
    console.log(count);                               // 11

    // Set, and Map (like a dict; see below for why objects aren't enough).
    const seen = new Set(["a"]);
    const ages = new Map([["Asha", 31]]);
    console.log(seen.has("a"), ages.get("Asha"));     // true 31

    // Errors.
    try {
      throw new Error("boom");
    } catch (err) {
      console.log(err.message);                       // boom
    }
    ```

=== "Python"

    ```python
    name = "Asha"
    count = 0
    count = count + 1

    print(f"hello {name}, count is {count}")          # hello Asha, count is 1

    print(1 == "1")                                   # False

    user = {"name": "Asha", "team": None}
    print(user["team"], user.get("email"))            # None None

    print(user.get("email") or "no email")             # no email
    print((user.get("address") or {}).get("city"))    # None

    print(bool([]), bool(""), bool(0))                # False False False

    def add(a, b=1): return a + b
    double = lambda x: x * 2
    print(add(2), double(5))                          # 3 10

    nums = [1, 2, 3, 4]
    print([n * n for n in nums if n % 2 == 0])        # [4, 16]

    first, *rest = nums
    who = user["name"]
    copy = {**user, "team": "search"}
    print(first, rest, who, copy)   # 1 [2, 3, 4] Asha {'name': 'Asha', 'team': 'search'}

    for n in nums: count += n
    print(count)                                      # 11

    seen = {"a"}
    ages = {"Asha": 31}
    print("a" in seen, ages["Asha"])                  # True 31

    try:
        raise ValueError("boom")
    except ValueError as err:
        print(err)                                    # boom
    ```

A few lines need more than a twin:

- **`const` and `let`.** Python has one way to make a variable. JavaScript has two: `const` for a name you will not reassign, `let` for one you will. `const` does not freeze the value. A `const` array can still have items pushed into it. You may also see `var` in old code; it has looser scoping rules, and new code does not use it.
- **Objects.** `{ name: "Asha" }` is a JavaScript **object**, which plays the role of a Python dict. The keys do not need quotes, and you read them with a dot: `user.name`. An object's keys are always strings, so when the keys are something else, code uses a `Map` instead.
- **`new`.** `new Set(["a"])` and `new Error("boom")` create an object from a class. Python writes the same thing without the keyword: `set(["a"])`, `ValueError("boom")`.
- **Arrow functions.** `(x) => x * 2` is a short function, like a Python `lambda`, except it can hold a full body in braces: `(x) => { const y = x * 2; return y; }`. You will see arrows passed to other functions constantly, as in `nums.map((n) => n * n)`.
- **`...` (spread).** Inside brackets or braces it unpacks, like Python's `*` and `**`. `{ ...user, team: "search" }` copies `user` and overrides one key.
- **Destructuring.** `const [first, ...rest] = nums` is Python's `first, *rest = nums`. `const { name: who } = user` looks like building an object, but on the left of `=` it does the opposite: it reads `user.name` into a new variable called `who`. Without the rename, `const { name } = user` makes a variable called `name`.
- **`import`.** `import { randomUUID } from "node:crypto";` reads like Python's `from uuid import uuid4`: it brings one function in from a module. The `node:` prefix marks a module that ships with Node.
- **The three-part `for`.** `for (let i = 1; i <= n; i++)` means: start `i` at 1, keep going while `i <= n`, and add 1 after each pass (`i++` is `i += 1`). It is Python's `for i in range(1, n + 1)`.

## Where JavaScript disagrees with Python

Four differences catch Python programmers out.

**1. `==` converts types before comparing.** `1 == "1"` is `true`, and `0 == ""` is `true` too. `===` compares without converting, which is what Python's `==` does. Read `===` as "equals" and treat `==` as a mistake.

**2. There are two "nothing" values.** `null` means "deliberately empty", like Python's `None`. `undefined` means "never set", and it is what you get from a missing key or a missing argument. Python raises `KeyError` on `user["email"]`. JavaScript quietly returns `undefined`, so a typo in a key name does not fail where you made it. It fails later, somewhere else.

**3. An empty array and an empty object are truthy.** In Python, `if items:` skips an empty list. In JavaScript, `if (items)` runs for `[]`, because the only falsy values are `false`, `0`, `""`, `null`, `undefined` and `NaN` (and two rare numbers, `-0` and `0n`). Check `items.length > 0` instead.

**4. `||` and `??` are different fallbacks.** Python's `x or default` uses the default for *any* falsy `x`: `None`, but also `0`, `""` and `[]`. JavaScript has both behaviours. `x || default` works like Python's `or`, using JavaScript's truthiness rules from difference 3. `x ?? default` uses the default only when `x` is `null` or `undefined`.

=== "JavaScript"

    ```javascript
    const limit = 0;                       // the caller really asked for zero
    console.log(limit || 50, limit ?? 50); // 50 0
    ```

=== "Python"

    ```python
    limit = 0                              # the caller really asked for zero
    print(limit or 50)                     # 50, and the zero is lost
    print(50 if limit is None else limit)  # 0, the Python twin of ??
    ```

The same trap exists in Python. "The caller sent nothing" and "the caller sent an empty value" are different facts, and a fallback written with `or` merges them. [Capstone 1](capstone-1-nine-silent-failures.md) has a bug that is exactly this mistake in Python.

## Promises, `await` and async generators

Two more shapes appear in the examples. [Primer 5](primer-5-async-python.md) explains how they work. Here you only need to recognise them.

A **Promise** is an object standing for a result that is not ready yet, such as the reply to a network request. `await` pauses the current function until the result is ready. While it waits, the program is free to run other code, which is how one process serves many users at once. `await` is allowed inside a function marked `async`, or at the top level of a module.

A **generator** is a function that hands back values one at a time. It pauses at each `yield` and carries on from there when asked for the next value. An **async generator** can also `await` between yields, and the code that reads from it uses `for await` (JavaScript) or `async for` (Python). JavaScript marks a generator with a star: `async function*`.

=== "JavaScript"

    ```javascript
    // A Promise that is ready after ms milliseconds. You will not need to write one.
    const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

    async function fetchUser(userId) {
      await sleep(100);                 // stands in for a network call
      return { userId, name: "Asha" };  // { userId } is short for { userId: userId }
    }

    async function* frames() {
      yield "planning";
      await sleep(50);
      yield "done";
    }

    const user = await fetchUser(7);    // allowed: top level of a module
    console.log(user.name);             // Asha
    for await (const frame of frames()) console.log(frame);  // planning, then done
    ```

=== "Python"

    ```python
    import asyncio

    async def fetch_user(user_id):
        await asyncio.sleep(0.1)        # stands in for a network call
        return {"user_id": user_id, "name": "Asha"}

    async def frames():
        yield "planning"
        await asyncio.sleep(0.05)
        yield "done"

    async def main():
        user = await fetch_user(7)
        print(user["name"])             # Asha
        async for frame in frames():
            print(frame)                # planning, then done

    asyncio.run(main())                 # Python needs this to start async code
    ```

Python needs `asyncio.run(main())` to start async code. A JavaScript runtime starts its own, so the module can `await` at the top level.

## In the browser

The examples above run in Node. In a browser the language is the same, with one addition: the page exposes itself to JavaScript as the **DOM**, a tree of objects mirroring your HTML. `document.querySelector("#status").textContent = "done"` finds the element with `id="status"` and changes its text. A `<script>` tag runs JavaScript inside the page, and `window` is the object that holds the page's globals. That is all the browser JavaScript the series uses, apart from `EventSource`, which [Primer 6](primer-6-http-browsers-and-streaming.md#streaming-with-server-sent-events) covers.

!!! check "You should now understand"
    - How to read `const`, `let`, arrow functions, template literals, objects, destructuring and spread
    - Why `===` is the comparison to use
    - What `undefined` is and why a missing key does not raise
    - Why `[]` is truthy in JavaScript and falsy in Python
    - Why `??` and `or` are not the same fallback

??? question "Try this"
    **A JavaScript form handler does `const pageSize = request.pageSize || 20;`. A user asks for page size `0` to fetch only the total count. What do they get, and what is the fix?**

    ??? success "Answer"
        They get 20 rows, because `0` is falsy and `||` treats it as missing. Use `request.pageSize ?? 20`, which falls back only when the field is `null` or `undefined`. The Python version of the same bug is `request.get("page_size") or 20`; the fix there is an explicit `is None` check.

*Next: [Primer 2 · The Python this series uses](primer-2-the-python-this-series-uses.md). The series' Python goes past the basics in a few specific places: type hints, decorators, context managers and classes that wrap other code.*
