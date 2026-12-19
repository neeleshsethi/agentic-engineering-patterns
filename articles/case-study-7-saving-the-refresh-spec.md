---
summary: "One small saved decision, whether a table can refresh, went wrong five ways across a design and its build. A walkthrough for any value you decide once and read for months: who writes it, when, from what, and who reads each field."
---

# Case study 7 · The refresh spec: a decision saved today, read next quarter

> **Read first if new to you:** [Primer 8](primer-8-storing-data.md) storing data.

> **Design questions:** [What are the nouns, and what states can they be in?](ch2-designing-a-deep-agent.md#nouns-and-states) · [Where are the boundaries, and who may write what?](ch2-designing-a-deep-agent.md#boundaries) · **Principle:** Prove It Works

!!! warning "Draft: two facts are missing"
    This page is a draft. The sections marked **Gap** need facts only the author has: what kept failing before the latest change to how the spec is saved, and how it is saved now. Nothing in a Gap box is invented; each one says what goes there. Remove this box once they are filled.

We opened one real turn's files and read every field. One table's saved refresh spec said `"anchor": "current_date"`. Its SQL did something else: it computed the window back from the latest month that had data. The field was wrong, and nothing had noticed, because refresh never read it. It sat in the saved record looking exactly as trustworthy as the fields that mattered.

The decision that field belongs to matters far more than the field. Every table the agent fetches gets a **refresh spec**: a short record, saved with the table, of whether the table can be re-run later and how. In the first build it was written once, in the second the table is fetched. It is read every time someone clicks refresh on a chart built from that table, for as long as the chat is kept, which is two years. A decision with that shape (made once, read for months, by code that was written later) broke four times across the design and the build, and a fifth risk was removed before it shipped, and the way it is saved has now changed again.

This page puts those five cases side by side, because each one is a mistake you can make with any value you decide once and read later: a cached classification, a feature flag snapshot, a "can this be retried?" bit on a job. It ends with the walkthrough I would follow to design such a save from scratch.

<!-- GAP: hook. Once the failure behind the latest change is known, consider opening on it instead, and moving the anchor story down to row 5. -->

## The words this page uses

A **pinned chart** is a chart the user saved to a dashboard so they can open it later. **Refresh** re-runs the queries behind a chart so it shows the newest months, without asking the model to draw it again.

A table can refresh only if the way it was made can be run again with the dates moved forward. The **recipe** is that way: the SQL and the source it ran on, or a script and its input tables. The **refresh spec** is the saved verdict on that recipe:

| Field | Values | Meaning |
| --- | --- | --- |
| `refresh.kind` | `rolling`, `open_period`, `static` (the build calls these rules) | `rolling`: the SQL already computes its own window, so run it as stored. `open_period`: the SQL has dates written into it that should move. `static`: this table can never be re-run (a provider's answer with no SQL, or SQL over a fixed period). Uploads and scripts with no inputs are recorded as `static` too, but they are used as stored, so they don't freeze a chart that also has a rolling table. |
| `spec.rewrite_strategy` | `reexecute`, or a rewrite | Run the stored SQL exactly as it is, or have a model rewrite its dates first. |
| `spec.is_relative` | `true`, `false` | `true` on the traced table. The build notes don't say what reads it. |
| `spec.anchor` | `current_date`, `latest_available_data` | What the window is counted back from. |

These live in `manifest.json`, the one file per chat that indexes every table and chart. [Case study 4](case-study-4-chart-agent-as-built.md#one-real-turn-field-by-field) shows a real one.

??? tip "New to this? A window that moves, and one that doesn't"

    A query that says "the last 6 months" in terms of the data rolls: run it next quarter and it covers the next 6 months, with no change. A query with dates typed into it is pinned to that period. To refresh it, someone has to move the dates. A tiny version of the check:

    === "Python"

        ```python
        import re

        def has_fixed_dates(sql):
            return bool(re.search(r"'\d{4}-\d{2}'", sql))

        rolling = "SELECT month, sales FROM s WHERE month_idx > (SELECT MAX(month_idx) FROM s) - 6"
        fixed = "SELECT month, sales FROM s WHERE month BETWEEN '2026-06' AND '2026-11'"

        print(has_fixed_dates(rolling), has_fixed_dates(fixed))   # False True
        ```

    === "JavaScript"

        ```javascript
        function hasFixedDates(sql) {
          return /'\d{4}-\d{2}'/.test(sql);
        }

        const rolling = "SELECT month, sales FROM s WHERE month_idx > (SELECT MAX(month_idx) FROM s) - 6";
        const fixed = "SELECT month, sales FROM s WHERE month BETWEEN '2026-06' AND '2026-11'";

        console.log(hasFixedDates(rolling), hasFixedDates(fixed));   // false true
        ```

    Real SQL is harder than this. A date can hide in a CTE, a join or a function call, and a rule that misses it gives the wrong verdict. That is why where and when the verdict is made matters so much.

## Five questions about one saved decision

Each row is from the design review or the build of the chart agent. None of them is exotic. Four broke something; the fifth was a risk the build removed before it shipped.

| # | What happened | The question nobody asked | What changed |
| --- | --- | --- | --- |
| 1 | The draft design judged a table at refresh time, from the question on the *current* turn. The same SQL over the same months was rolling when the user said "the last 3 months" and static when they said "combine turns 1 and 2". | **When** is it decided, and from what? | Decide once, when the table is fetched, and store the verdict with the table. |
| 2 | Rule detection at save time had a model tier. The build switched it off, because a model's verdict can't be reproduced: run it again and you may get a different answer. | **Who** decides, and can they decide the same way twice? | Code rules only at save time. A model still runs at refresh for SQL with written-in dates, behind a code check (step 4 below). |
| 3 | A model once rewrote the dates in SQL that already rolled. It moved the window to today and dropped months that had no data yet. | Does the reader **respect** the verdict, or redo the work? | SQL that already rolls runs as stored. |
| 4 | A new deployment went live before one source's settings were loaded. Refresh couldn't run the query and answered `static`. The backend saved `static` on the pin, which freezes its refresh for good. | Is a **permanent** state ever written from a **temporary** cause? | A separate answer, `unchanged` with a reason, for "can't refresh here, today". |
| 5 | `anchor` was saved with the table, was wrong on the table above, and nothing read it. | Does every saved field have a **reader**? | Found by reading one real turn's files. It was listed as a bug. |

Rows 1 and 2 are covered in [Case study 3](case-study-3-chart-agent.md) and [Case study 4](case-study-4-chart-agent-as-built.md). Row 4 opens Case study 4. This page puts them side by side because they are the same mistake seen from different ends: a decision that is written at one moment and read at another, with nothing checking that the two moments agree.

??? tip "New to this? Store the verdict, or work it out each time"

    You can save the answer to a question, or save what you need to answer it and work it out each time you need it. Saving the answer is fast and gives the same answer every time. Working it out sees today's facts, but can give a different answer when those facts change.

    === "Python"

        ```python
        def classify(sql, question):
            # A rule that wrongly looks at the question, like the draft design did.
            return "rolling" if "last" in question else "static"

        sql = "SELECT ... WHERE month > MAX(month) - 3"

        saved = {"sql": sql, "kind": classify(sql, "sales for the last 3 months")}

        later_question = "combine turns 1 and 2"
        print(saved["kind"])                       # rolling: decided once, kept
        print(classify(sql, later_question))       # static: same SQL, new answer
        ```

    === "JavaScript"

        ```javascript
        function classify(sql, question) {
          // A rule that wrongly looks at the question, like the draft design did.
          return question.includes("last") ? "rolling" : "static";
        }

        const sql = "SELECT ... WHERE month > MAX(month) - 3";

        const saved = { sql, kind: classify(sql, "sales for the last 3 months") };

        const laterQuestion = "combine turns 1 and 2";
        console.log(saved.kind);                     // rolling: decided once, kept
        console.log(classify(sql, laterQuestion));   // static: same SQL, new answer
        ```

    Saving the verdict fixed the flip-flop. It did not fix the rule, which still looks at the wrong input. A saved verdict is only as good as the moment and the inputs it was made from.

This is the old trade between **precomputing** a derived value when data is written (materializing it) and **computing it on read**. Moving the refresh verdict from refresh time to fetch time was a move from read to write. It bought one stable answer per table. It also means a verdict that was wrong at fetch time stays wrong, because nothing decides again. A rolling query that the rules failed to recognise is saved as `static`, and refresh freezes its pin for good, as in row 4. That follows from how the build works. Whether it happened is one of the gaps below.

The move also kept row 1's input. Case study 4 lists the save-time rules as pattern rules over "the SQL and question". The question is still read; it is now read once, at fetch, and its effect is frozen into the verdict. Two tables with the same SQL can still get different verdicts if they were fetched under differently worded questions, and nothing can check that later, because the question is not part of the recipe (step 3 below).

## What the latest change fixed

The spec was kept. In the author's words, the way it is saved was changed "to ensure more success": so that more refreshes succeed.

!!! warning "Gap: what kept failing before the change"
    Needs: which refreshes did not succeed, how it showed (a pin frozen as `static`, a query that errored, a window that came back wrong, something else), and how it was noticed. A count, even a rough one, would make this the page's evidence.

    Do not fill this with the frozen-pin risk from the section above unless that is what happened.

!!! warning "Gap: how the spec is saved now"
    Needs: what moved. For example: when the verdict is decided, who decides it, what is stored beside it (the verdict only, or the inputs it came from), whether it can be decided again later, and whether `anchor` is still saved.

!!! warning "Gap: options considered and what it cost"
    Needs: the other ways you considered, why this one won, and what it cost (extra storage, a slower refresh, a migration of old tables, a field nobody can trust until a backfill runs).

<!-- GAP: once the three boxes above are answered, write this section as: the failure (two or three sentences), the options table (option, what it fixes, why not), what was chosen, and its cost. Then add a scrubber or a before/after manifest snippet showing one table saved the old way and the new way. -->

## How I would design a saved decision from scratch

This is the walkthrough I would hand an intern before they add any value that is decided once and read later. It uses only facts from the build, and you can redo it for your own system with the code open.

**1. List every reader and what each one reads.** Open the code that consumes the saved record and write one row per reader. For the refresh spec, the readers are in Case study 4's [planner table](case-study-4-chart-agent-as-built.md#the-planner):

| Reader | Reads | Does with it |
| --- | --- | --- |
| Refresh planner | `refresh.kind`, `made_by.kind`, script inputs | Adds a query, adds a script, or stops as static |
| Query runner | `rewrite_strategy`, the SQL, its source | Runs as stored, or has the dates rewritten and checked |
| The table list in the prompt | `refresh.kind` | Tells the model whether a table can refresh |
| The backend pin | The refresh **status**, not the spec | Freezes the pin on `static` |

Then list the saved fields and look for a field with no row. `anchor` has none, and the build notes name no reader for `is_relative` either. A field with no reader is a trap, because the next engineer will trust it (row 5).

**2. For each field, name one writer and one moment.** The refresh spec has one writer, the code that saves a fetched table, and one moment, the fetch. If a second writer appears ("refresh could update the spec when it learns more"), write down which one wins.

**3. For each field, ask whether its inputs still exist when it is read.** The SQL and the source are stored, so a verdict about them could be worked out again at refresh time. The question that was asked on the turn is not part of the recipe, so a verdict that depends on it (row 1) can never be checked later.

**4. For each field, ask whether the same inputs always give the same value.** Code rules do. A model may not (row 2). If a model must decide, either save what it decided and treat that as the answer, or let it run each time behind a code check with a fallback. The build does the second for SQL with written-in dates: at refresh time a model decides whether the SQL is dynamic and rewrites its dates, and code checks the result is the same query with new dates, or uses its own rewrite.

**5. For each state a reader can write back, ask whether it is permanent and whether its cause is.** `static` on a pin is permanent. "This deployment can't reach the source" is not. Give the temporary cause its own state (row 4).

**6. Read one real record against the code.** Take a record the system produced and, for each field, find the line that reads it. This is how `anchor` was found.

**Principle · Prove It Works.** Steps 1 and 6 are the proof for a saved record. The reader table in step 1 is what turned `anchor` from a field that looked fine into a field with no row, and the same table leaves `is_relative` with no known reader today. No test of behaviour finds a field like that, because no behaviour depends on it. Only the inventory, checked against one real record, does.

<!-- GAP: add a second principle only if the new save fits one (for example Make Operations Idempotent, if a re-save now gives the same result). Do not force it. -->

## Review checklist

- Does every saved field have at least one reader in code?
- Is each field written by one writer, at one named moment?
- Are the inputs a verdict was made from stored with it, or can it never be checked again?
- Would the same inputs give the same verdict tomorrow?
- Is any permanent state written from a cause that could go away?
- Has someone read one real saved record against the code that reads it?

---

!!! check "You should now understand"
    - What a refresh spec is, who writes it and who reads it
    - Why deciding at fetch time fixed one bug and kept a wrong verdict wrong
    - Why a verdict a model makes can't be recomputed and checked later
    - Why a temporary cause must never write a permanent state
    - How to find a saved field that nothing reads

??? question "Try this"
    **A teammate proposes adding `last_refreshed_by` (the user id) to every table's refresh spec "for auditing". What do you ask before you approve it?**

    ??? success "Answer"
        Who reads it. If no code and no dashboard reads it, it will drift like `anchor` did, and someone will later trust it. If something does read it, ask who writes it and when: refresh writes it, but a failed refresh writes nothing, so the field shows the last *successful* refresh, not the last attempt. Write that down beside the field, or name it `last_successful_refresh_by`. Also ask whether a user id belongs in a file kept for two years.
