---
summary: "The storage ideas the series builds on: items found by key, writes the database can refuse, expiry times, object storage for big files, and enough SQL to read the case studies."
---

# Primer 8 · Storing data

[Primer 7](primer-7-processes-replicas-and-races.md) ended with a rule: anything that must outlive one request, or be seen by every replica, lives in shared storage. This page covers the kinds of storage the series uses and the feature its locks, approvals and feeds rely on.

The examples use SQLite, a small database that comes with Python and with Node 22.13 and later, so nothing needs installing. Node prints an "experimental feature" warning the first time you use it, which you can ignore here. The production systems in the series use DynamoDB, a cloud database from AWS, and the [DynamoDB and SQS bridge](bridge-dynamodb-and-sqs.md) shows the same ideas in its own syntax.

The examples need only five pieces of SQL, the language most databases use. `CREATE TABLE claims (thread_id TEXT PRIMARY KEY, holder TEXT)` makes a table with two text columns; `PRIMARY KEY` marks the column whose value names a row, so no two rows may share it. `INSERT INTO claims VALUES (?, ?)` adds a row. `UPDATE plans SET status = ? WHERE id = ?` changes the rows that match the `WHERE` condition. `SELECT` reads rows and has a section of its own at the end. Each `?` is a slot that the database fills from the values you pass alongside the query; the last section explains why.

## Items and keys

The simplest kind of database is a **key-value store**: you save an **item** (a record, much like a Python dict) under a **key**, and read it back by that key. Looking an item up by its key is fast however many items there are. Searching by anything else is slow or not allowed.

SQLite is a SQL database, but a table with a primary key, read and written by that key, works like a key-value store, which is how the first examples use it.

So a design starts by choosing keys. In the series, a conversation's checkpoint is found by its thread id, a run's status by its run id, and a lock by the name of the thing it guards. Many stores split the key into two parts: a **partition key** that groups related items, and a **sort key** that orders items within the group, such as a run's **activity feed**, the progress lines a user watches while a run works: the partition key is the thread id, and the sort key is the line number, so reading one thread's feed in order is one fast query.

## Writes the database can refuse

[Primer 7](primer-7-processes-replicas-and-races.md#races) showed check-then-act going wrong when two requests both pass the check. The fix there was to make the check and the act one step. A **conditional write** is a database doing exactly that: "write this, but only if a condition holds right now", checked and written together so no other writer can get in between.

The first form is "create only if no item has this key". A primary key in SQL gives you that for free:

```python
import sqlite3

db = sqlite3.connect(":memory:")       # a database that lives only while this runs
db.execute("CREATE TABLE claims (thread_id TEXT PRIMARY KEY, holder TEXT)")

def claim(thread_id, holder):
    try:
        db.execute("INSERT INTO claims VALUES (?, ?)", (thread_id, holder))
        return True
    except sqlite3.IntegrityError:     # a row with that key already exists
        return False

print(claim("abc", "request 1"))       # True
print(claim("abc", "request 2"))       # False: the database refused it
```

```text
True
False
```

The second form is "update only if the item is still the version I read". Every item carries a `version` number, and every update adds one to it. A writer that read version 1 says "set this, but only where the version is still 1". If another writer got there first, the version is 2, nothing matches, and nothing changes:

=== "Python"

    ```python
    import sqlite3

    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE plans (id TEXT PRIMARY KEY, status TEXT, version INTEGER)")
    db.execute("INSERT INTO plans VALUES ('p1', 'draft', 1)")

    def set_status(plan_id, new_status, expected_version):
        cur = db.execute(
            "UPDATE plans SET status = ?, version = version + 1 "
            "WHERE id = ? AND version = ?",
            (new_status, plan_id, expected_version))
        return cur.rowcount == 1           # 0 rows changed: someone got there first

    # Two requests both read version 1, then both try to write.
    print(set_status("p1", "approved", 1))   # True
    print(set_status("p1", "rejected", 1))   # False: the version is now 2
    print(db.execute("SELECT status, version FROM plans").fetchone())
    ```

=== "JavaScript"

    ```javascript
    import { DatabaseSync } from "node:sqlite";   // built into Node 22.5 and later

    const db = new DatabaseSync(":memory:");
    db.exec("CREATE TABLE plans (id TEXT PRIMARY KEY, status TEXT, version INTEGER)");
    db.exec("INSERT INTO plans VALUES ('p1', 'draft', 1)");

    const update = db.prepare(
      "UPDATE plans SET status = ?, version = version + 1 WHERE id = ? AND version = ?");

    function setStatus(planId, newStatus, expectedVersion) {
      return update.run(newStatus, planId, expectedVersion).changes === 1;
    }

    console.log(setStatus("p1", "approved", 1));   // true
    console.log(setStatus("p1", "rejected", 1));   // false
    console.log(db.prepare("SELECT status, version FROM plans").get());
    ```

Both report success, then refusal, then the stored row: `approved`, version 2. This pattern is called **optimistic concurrency**: writers do not lock anything in advance, and the rare loser finds out at write time and decides what to do. A server usually turns that refusal into a [409 Conflict](primer-6-http-browsers-and-streaming.md#status-codes).

A refused conditional write is not an error to log and retry blindly. It is the database telling you, reliably, that someone else got there first.

The condition can test any field, not only a version. "Update the status to done only where it is still running." "Take the lock only if no lock exists, or the existing one's expiry time has passed." "Release the lock only if the owner token on it is mine." [Step 6](step-6-distributed-locks.md) builds its lock from conditions like the last two.

## Times and expiry

Computers store a moment in time most simply as **epoch time**: the number of seconds since midnight UTC on 1 January 1970. It is a plain number, so comparing two times is comparing two numbers, and it means the same thing on every machine in every time zone.

Many stores let you mark an item with an expiry time, called its **TTL** (time to live), and delete it some time after that. "Some time after" matters: cleanup can run hours or days late. Code that reads an item with an expiry must compare the time itself and treat an expired item as gone.

=== "Python"

    ```python
    import time

    now = int(time.time())                 # seconds since 1 January 1970, UTC
    claim = {"thread_id": "abc", "holder": "request 1", "expires_at": now + 30 * 60}

    def is_live(item, at):
        return item["expires_at"] > at     # check it yourself: cleanup runs late

    print(is_live(claim, now))             # True
    print(is_live(claim, now + 31 * 60))   # False, even if the item is still stored
    ```

=== "JavaScript"

    ```javascript
    const now = Math.floor(Date.now() / 1000);   // Date.now() is in milliseconds
    const claim = { threadId: "abc", holder: "request 1", expiresAt: now + 30 * 60 };

    const isLive = (item, at) => item.expiresAt > at;

    console.log(isLive(claim, now));             // true
    console.log(isLive(claim, now + 31 * 60));   // false
    ```

JavaScript's `Date.now()` counts milliseconds, Python's `time.time()` counts seconds, and mixing them up gives expiry times 1,000 times too far away or too soon.

## Reads that may be out of date

Large databases keep several copies of each item, on different machines, so one failure loses nothing. A write reaches one copy first and the others a moment later. A read that may be answered by any copy is called **eventually consistent**: it is cheap, and it may return the value from just before the latest write. A **strongly consistent** read is answered from the copy that has every write so far, and costs more. Code that reads a value and then decides something important with it, such as "is this lock still mine?", needs the strong kind, or a conditional write that the database checks for you.

## Object storage

Large things, such as uploaded files, query results with thousands of rows, and chart images, go in **object storage**, such as Amazon S3. It works like a huge key-value store for files: you put a file (an **object**) into a **bucket** under a key that looks like a path, such as `threads/abc/tables/t1.2.parquet`, and read it back by that key. Listing "everything whose key starts with `threads/abc/`" works, and that shared start is called a **prefix**. There are no real folders.

The database then holds a small item that points to the object, instead of the data itself. The case studies keep query results this way, as **parquet** files: a format that stores a table column by column, compressed, which is much smaller and faster to read than the same table as JSON or CSV.

## Enough SQL to read the case studies

Some data lives in a **relational database**, which stores tables with fixed columns, or a **data warehouse**, a database built for questions over very large tables of company data. You ask both questions in **SQL**. The case studies show a few queries. This is all you need to read them:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales (month TEXT, market TEXT, brand TEXT, amount INTEGER)")
db.executemany("INSERT INTO sales VALUES (?, ?, ?, ?)", [
    ("2026-09", "M1", "A", 100), ("2026-09", "M1", "B", 40), ("2026-09", "M2", "A", 70),
    ("2026-10", "M1", "A", 120), ("2026-10", "M1", "B", 50), ("2026-10", "M2", "A", 65),
])

rows = db.execute("""
    SELECT month, SUM(amount) AS total, COUNT(*) AS line_items
    FROM sales
    WHERE market = 'M1'
    GROUP BY month
    ORDER BY month
""").fetchall()
for row in rows:
    print(row)
```

```text
('2026-09', 140, 2)
('2026-10', 170, 2)
```

Read the query in this order: `FROM sales` names the table; `WHERE` keeps only the rows for market M1; `GROUP BY month` puts the remaining rows into one group per month; `SELECT` says what to return for each group, here the month, the `SUM` of `amount` and the `COUNT` of rows; `ORDER BY` sorts the result. `COUNT(*)` counts the rows in each group. `AS` names a result column. `BETWEEN '2026-06' AND '2026-11'` in a `WHERE` keeps values in that range, ends included. These months are text, compared letter by letter, so a full date such as `'2026-11-15'` sorts after `'2026-11'` and falls outside the range.

The `?` marks in the earlier examples are **parameters**: the database fills them in from the values you pass, and treats each value as data. Never build SQL by pasting user text into the string. If the code builds `"... WHERE market = '" + market + "'"` and a user sends `M1' OR '1'='1`, the quote closes early and the condition becomes true for every row. That attack is called SQL injection, and [Step 2](step-2-context-injection.md) shows the same idea aimed at a model.

!!! check "You should now understand"
    - Why a key-value design starts by choosing keys
    - The two forms of conditional write: create only if absent, and update only if a field still holds the value you expect
    - That a refused conditional write is a normal answer meaning someone else got there first
    - What epoch time is, and why code must check expiry itself
    - The difference between an eventually consistent and a strongly consistent read
    - What a bucket, a key and a prefix are in object storage
    - How to read a `SELECT ... WHERE ... GROUP BY` query, and why queries use parameters

??? question "Try this"
    **A run's status row holds `status: "running"`. When a run finishes, the worker sets it to `"done"`. A user can also press Cancel, which sets it to `"cancelled"`. The worker finishes a run at the same moment the user presses Cancel. Both writes are plain updates. What can the user end up seeing, and which conditional write would you use?**

    ??? success "Answer"
        Either status can be the last one written, so the user might see "done" after pressing Cancel, or "cancelled" for a run that finished. Make each write conditional on the status it expects: set `"done"` only where the status is still `"running"`, and the same for `"cancelled"`. Exactly one succeeds, and the other writer is told it lost and can report what actually happened.

*Next: [Primer 9 · Queues, workers and retries](primer-9-queues-workers-and-retries.md). Handing long work to a background process, and making work safe to run twice.*
