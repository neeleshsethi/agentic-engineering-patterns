---
summary: "What a process is, why a production server runs as several copies that share nothing in memory, and how a check followed by an action goes wrong when two requests run it at once."
---

# Primer 7 · Processes, replicas and races

On your laptop, your server is one program and every request passes through it. In production it is several copies of that program, on several machines, any of which can be stopped at any moment. Several of the hard bugs in this series come from code that was correct for one copy and wrong for several.

## Processes and memory

A running program is a **process**. Each process has its own memory. A variable, a dictionary used as a cache, or a lock object exists only inside the process that created it, and no other process can see it, even another copy of the same program on the same machine.

Inside one process, a **thread** is a separate line of execution that shares the process's memory. An async Python server runs your code on one thread with an event loop ([Primer 5](primer-5-async-python.md)), handing some slow calls to other threads. JavaScript runs your code on one thread.

## Replicas, load balancers and deploys

A production server runs as several identical processes called **replicas**, usually each in its own **container**, a packaged copy of the program with everything it needs to run. A **load balancer** in front sends each incoming request to one replica. Two requests from the same browser tab, a second apart, can reach different replicas.

Replicas also come and go:

- **Deploys.** A new version usually replaces replicas a few at a time, so for a while old code and new code run side by side and serve the same users.
- **Scaling.** Replicas are added when traffic rises and removed when it falls.
- **Crashes and restarts.** A replica that runs out of memory, or fails a **health check** (a regular request the platform sends to see whether it still answers), is killed and replaced.

A process that is stopped loses everything in its memory. So anything that must outlive one request, such as a conversation's saved state, a run's status or a lock, lives in shared storage that every replica reads: a database, a queue, an object store. [Primer 8](primer-8-storing-data.md) and [Primer 9](primer-9-queues-workers-and-retries.md) cover those.

## Races

A **race condition** is a bug whose result depends on the order in which two things happen to run. The most common one in a server is **check-then-act**: read some state, decide, then change it. If anything can run between the check and the act, two requests can both pass the check.

You do not need two machines to see it. One process with an `await` between the check and the act is enough:

=== "Python"

    ```python
    import asyncio

    approved = False
    runs_started = 0

    async def approve(request_name):
        global approved, runs_started
        if not approved:                    # check
            await asyncio.sleep(0.01)       # a database write, say: other requests run here
            approved = True                 # act
            runs_started += 1
            print(request_name, "started the run")
        else:
            print(request_name, "refused: already approved")

    async def main():
        await asyncio.gather(approve("click 1"), approve("click 2"))
        print("runs started:", runs_started)

    asyncio.run(main())
    ```

=== "JavaScript"

    ```javascript
    const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
    let approved = false;
    let runsStarted = 0;

    async function approve(requestName) {
      if (!approved) {                      // check
        await sleep(10);                    // other requests run here
        approved = true;                    // act
        runsStarted++;
        console.log(requestName, "started the run");
      } else {
        console.log(requestName, "refused: already approved");
      }
    }

    await Promise.all([approve("click 1"), approve("click 2")]);
    console.log("runs started:", runsStarted);
    ```

Both print:

```text
click 1 started the run
click 2 started the run
runs started: 2
```

Click 1 checks, sees `approved` is false, and pauses at the `await`. Click 2 runs, checks, also sees false, and also pauses. Both then start the run.

Inside one process the fix is to make the check and the act happen with no `await` between them. The event loop switches only at an `await`, so nothing can slip in:

```python
import asyncio

approved = False
runs_started = 0

async def approve(request_name):
    global approved, runs_started
    if approved:
        print(request_name, "refused: already approved")
        return
    approved = True                     # check and act with no await between them
    await asyncio.sleep(0.01)           # the slow part comes after
    runs_started += 1
    print(request_name, "started the run")

async def main():
    await asyncio.gather(approve("click 1"), approve("click 2"))
    print("runs started:", runs_started)

asyncio.run(main())
```

```text
click 2 refused: already approved
click 1 started the run
runs started: 1
```

Click 1 sets the flag and then waits on its slow write. Click 2 runs during that wait, sees the flag and refuses at once, so its line prints first. If the slow write fails, the code must set the flag back, or the plan stays approved with no run.

When the check and the act need an `await` between them, an `asyncio.Lock` makes other tasks wait outside until the current one is done:

```python
import asyncio

approved = False
lock = asyncio.Lock()

async def approve(request_name):
    global approved
    async with lock:                    # one task at a time inside this block
        if approved:
            print(request_name, "refused: already approved")
            return
        await asyncio.sleep(0.01)       # the slow write
        approved = True
        print(request_name, "started the run")

async def main():
    await asyncio.gather(approve("click 1"), approve("click 2"))

asyncio.run(main())
```

 Neither helps across replicas, because each replica has its own `approved` and its own lock.

## Check and act in one step, across processes

Across processes, the check and the act have to happen inside something they all share, in one step that the shared thing guarantees. Here two processes stand in for two replicas. The first round uses a variable, which each process has its own copy of. The second asks the operating system to create a claim file only if it does not exist yet, which it checks and does as one step:

```python
import os, tempfile
from multiprocessing import Process

approved = False                         # each process gets its own copy

def approve_in_memory(name):
    global approved
    if not approved:
        approved = True
        print(name, "started the run (in-memory check)")

def approve_with_claim(name, claim_path):
    try:
        # Create the file only if it does not exist yet. The operating system
        # checks and creates in one step. os.open returns a file descriptor,
        # the number the system uses for an open file.
        fd = os.open(claim_path, os.O_CREAT | os.O_EXCL | os.O_WRONLY)
    except FileExistsError:
        print(name, "refused: someone holds the claim")
        return
    os.write(fd, name.encode())
    os.close(fd)
    print(name, "started the run (claim)")

def run_two(target, *args):
    procs = [Process(target=target, args=(f"replica {i}", *args)) for i in (1, 2)]
    for p in procs:
        p.start()                        # start both processes
    for p in procs:
        p.join()                         # wait for both to finish

if __name__ == "__main__":               # each new process imports this file again;
    run_two(approve_in_memory)           # this line keeps them from starting more
    run_two(approve_with_claim, os.path.join(tempfile.mkdtemp(), "run-r2.claim"))
```

`os.O_CREAT | os.O_EXCL | os.O_WRONLY` combines three flags with `|`: create the file, fail if it exists, open it for writing. `*args` passes the claim path through to the target when there is one.

```text
replica 1 started the run (in-memory check)
replica 2 started the run (in-memory check)
replica 1 started the run (claim)
replica 2 refused: someone holds the claim
```

Which replica wins the claim changes from run to run. Exactly one always does. The same in JavaScript, where the `"wx"` flag means "create for writing, fail if it exists":

```javascript
import { fork } from "node:child_process";
import { openSync, writeSync, closeSync, mkdtempSync } from "node:fs";
import { join } from "node:path";
import { tmpdir } from "node:os";

if (process.argv[2] === "child") {
  const [, , , name, claimPath] = process.argv;
  try {
    const fd = openSync(claimPath, "wx");    // "wx": create, fail if it exists
    writeSync(fd, name);
    closeSync(fd);
    console.log(name, "started the run (claim)");
  } catch (e) {
    if (e.code !== "EEXIST") throw e;
    console.log(name, "refused: someone holds the claim");
  }
} else {
  const claimPath = join(mkdtempSync(join(tmpdir(), "claims-")), "run-r2.claim");
  const children = ["replica 1", "replica 2"].map((name) =>
    fork(process.argv[1], ["child", name, claimPath]));
  await Promise.all(children.map((c) => new Promise((resolve) => c.on("exit", resolve))));
}
```

`fork` starts the same script again as a child process, here with `"child"` as an argument so it knows which part to run. `process.argv` is the path to Node, the path to the script, then the arguments, so `const [, , , name, claimPath]` skips the first three slots and names the next two. The parent wraps each child in a Promise that resolves when the child exits, and waits for both.

A file works only when the processes share a disk. Replicas on different machines use a database that offers the same guarantee, a **conditional write**: "write this only if no item with this key exists", or "only if the item's version number is still 7". [Primer 8](primer-8-storing-data.md) shows one.

## Locks that expire

A claim like the file above is a **lock**: while it exists, nobody else may do the guarded work. If the process holding it crashes, the claim stays and blocks everyone forever. So a lock across machines usually has a **lease**: it expires on its own after a set time unless its holder renews it.

Expiry brings its own problem. A lease ends silently. A holder that stalls, for example during a long model call, can keep working after its lease has expired and another process has taken the lock. [Step 6](step-6-distributed-locks.md) is about the writes such a holder makes after it has lost the lock without knowing.

One more thing to know about time: each machine has its own clock, and clocks drift apart by small amounts, called **clock skew**. Code that compares a time written by one machine with the clock of another should allow some slack.

!!! check "You should now understand"
    - That each process has its own memory, so a variable or lock in one is invisible to the others
    - What replicas and a load balancer are, and why two requests can reach different replicas
    - That during a deploy old and new code run together, and any process can stop at any moment
    - What check-then-act is, and why one `await` in the middle is enough to break it
    - Why a lock that works across replicas must live in shared storage, and why it needs a lease

??? question "Try this"
    **A developer caches each user's settings in a dictionary inside the server process. The user changes a setting, the request updates the cache and the database, and the next request still shows the old setting. Nothing failed. What happened?**

    ??? success "Answer"
        The next request reached a different replica, whose dictionary still held the old value. Each replica has its own cache, and only the one that handled the update knows about it. Read settings from the shared database, or give the cache a short expiry so stale copies disappear soon after a change.

*Next: [Primer 8 · Storing data](primer-8-storing-data.md). Key-value tables, conditional writes, expiry, object storage, and enough SQL to read the case studies.*
