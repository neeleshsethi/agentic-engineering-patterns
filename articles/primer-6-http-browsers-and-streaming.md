---
summary: "How a browser and a server talk: requests, endpoints, status codes and JSON, then a response that keeps sending (Server-Sent Events) and how a dropped stream picks up where it stopped."
---

# Primer 6 · HTTP, browsers and streaming

Every agent in this series sits behind a web server. The browser sends a question, the server runs the agent, and progress and answers flow back. All of that travels over **HTTP**, the protocol web browsers and servers use to talk. This page covers the parts of it the series leans on.

## Requests and responses

The browser (or any program) is the **client**. It sends a **request** to the **server** and gets back one **response**.

A request has:

- a **method**: what kind of action. `GET` reads something, `POST` creates something or starts an action, `PUT` replaces, `DELETE` removes.
- a **path**: what it is about, such as `/runs/r1`. A method and a path together, like `POST /runs`, are called an **endpoint**, and a server's set of endpoints is its **API**.
- **headers**: named text fields with extra details, such as `Content-Type: application/json` to say what format the body is in.
- an optional **body**: the data sent, usually **JSON**, the text format for nested data that `json.dumps` and `JSON.stringify` produce.

A response has a **status code**, headers and a body.

Below, both languages start a small server, call it three times as a client, and stop it. Neither needs anything installed. The series' own servers use FastAPI, a Python library where an endpoint is a function with a decorator such as `@app.post("/runs")`; the work underneath is the same.

=== "Python"

    ```python
    import json, threading, urllib.request, urllib.error, uuid
    from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

    RUNS = {"r1": {"status": "done", "answer": "France sales rose"}}

    class Handler(BaseHTTPRequestHandler):
        def send_json(self, status, body):
            data = json.dumps(body).encode()
            self.send_response(status)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(data)))
            self.end_headers()
            self.wfile.write(data)

        def do_GET(self):                              # GET /runs/r1
            run_id = self.path.removeprefix("/runs/")
            if run_id in RUNS:
                self.send_json(200, RUNS[run_id])
            else:
                self.send_json(404, {"error": "no such run"})

        def do_POST(self):                             # POST /runs with a JSON body
            length = int(self.headers["Content-Length"])
            body = json.loads(self.rfile.read(length))
            run_id = f"r-{uuid.uuid4().hex[:8]}"        # random, so two requests never clash
            RUNS[run_id] = {"status": "queued", "question": body["question"]}
            self.send_json(202, {"run_id": run_id, "status": "queued"})

        def log_message(self, *args):                  # keep the output short
            pass

    server = ThreadingHTTPServer(("127.0.0.1", 8000), Handler)
    threading.Thread(target=server.serve_forever, daemon=True).start()

    def call(method, path, body=None):
        data = json.dumps(body).encode() if body else None
        req = urllib.request.Request(f"http://127.0.0.1:8000{path}", data=data, method=method,
                                     headers={"Content-Type": "application/json"})
        try:
            with urllib.request.urlopen(req) as resp:
                return resp.status, json.loads(resp.read())
        except urllib.error.HTTPError as e:            # urllib raises on 4xx and 5xx
            return e.code, json.loads(e.read())

    print(call("GET", "/runs/r1"))
    print(call("GET", "/runs/r9"))
    print(call("POST", "/runs", {"question": "sales in France?"}))
    server.shutdown()
    ```

=== "JavaScript"

    ```javascript
    import http from "node:http";
    import { randomUUID } from "node:crypto";

    const RUNS = { r1: { status: "done", answer: "France sales rose" } };

    function sendJson(res, status, body) {
      res.writeHead(status, { "Content-Type": "application/json" });
      res.end(JSON.stringify(body));
    }

    const server = http.createServer(async (req, res) => {
      if (req.method === "GET" && req.url.startsWith("/runs/")) {
        const run = RUNS[req.url.slice("/runs/".length)];
        return run ? sendJson(res, 200, run) : sendJson(res, 404, { error: "no such run" });
      }
      if (req.method === "POST" && req.url === "/runs") {
        let text = "";
        for await (const chunk of req) text += chunk;   // read the request body
        const body = JSON.parse(text);
        const runId = `r-${randomUUID().slice(0, 8)}`;   // random, so two requests never clash
        RUNS[runId] = { status: "queued", question: body.question };
        return sendJson(res, 202, { run_id: runId, status: "queued" });
      }
      sendJson(res, 404, { error: "not found" });
    });
    await new Promise((resolve) => server.listen(8001, "127.0.0.1", resolve));

    async function call(method, path, body) {
      const res = await fetch(`http://127.0.0.1:8001${path}`, {
        method,
        headers: { "Content-Type": "application/json" },
        body: body ? JSON.stringify(body) : undefined,
      });
      return [res.status, await res.json()];          // fetch does not throw on 4xx or 5xx
    }

    console.log(await call("GET", "/runs/r1"));
    console.log(await call("GET", "/runs/r9"));
    console.log(await call("POST", "/runs", { question: "sales in France?" }));
    server.close();
    ```

The Python prints the following. The run id is random, so yours will differ.

```text
(200, {'status': 'done', 'answer': 'France sales rose'})
(404, {'error': 'no such run'})
(202, {'run_id': 'r-3f9c2a1b', 'status': 'queued'})
```

The JavaScript prints the same values in its own format, such as `[ 202, { run_id: 'r-3f9c2a1b', status: 'queued' } ]`.

A few details of the Python server, which uses only the standard library. `ThreadingHTTPServer` calls the handler's `do_GET` or `do_POST` method, by name, for each request, and gives each request its own thread. `self.rfile` and `self.wfile` are the incoming and outgoing streams of the connection. They carry bytes, not text, so `.encode()` turns a string into bytes and `json.loads` reads bytes. `Content-Length` tells the other side how many bytes the body has, so it knows when the body ends. The last part starts the server in a background thread (`daemon=True` means it stops when the script ends), makes the calls, then shuts it down.

`127.0.0.1` is your own machine, and `8000` is the **port**, a number that picks one server among those running on it. Python's `urllib` raises an exception for 4xx and 5xx codes, while JavaScript's `fetch` returns them like any other response. Code that checks `fetch`'s result must look at `res.status` or `res.ok` itself.

## Status codes

The first digit says who the problem belongs to: 2xx worked, 4xx the client asked for something wrong, 5xx the server or something behind it failed. These are the ones the series uses:

| Code | Name | What it means here |
|---|---|---|
| 200 | OK | Here is the answer. |
| 202 | Accepted | Your work is queued and will run later. Ask again, or watch the stream, for the result. |
| 400 | Bad Request | The request itself is malformed. |
| 401 | Unauthorized | The server does not know who you are: no valid login or key. |
| 403 | Forbidden | The server knows who you are, but you are not allowed to do this. |
| 404 | Not Found | Nothing exists at that path, or nothing you may see. |
| 409 | Conflict | The request clashes with the current state: someone else approved the plan first, or the plan you are approving is no longer the latest. |
| 429 | Too Many Requests | Slow down. Model providers send this when you pass your **rate limit**, the number of requests or tokens your account may use per minute. |
| 500 | Internal Server Error | The server's own code failed. |
| 502, 504 | Bad Gateway, Gateway Timeout | A server in the middle got a bad answer, or no answer in time, from the server behind it. |
| 503 | Service Unavailable | The server is overloaded or restarting. Try again shortly. |

Two of these carry design decisions. **202** is how a server says "I took the job" without holding the connection open for minutes: it puts the work on a queue (see [Primer 9](primer-9-queues-workers-and-retries.md)) and answers at once. **409** is how a server refuses a second, conflicting change instead of quietly letting whichever request writes last overwrite the other; [Primer 8](primer-8-storing-data.md) shows the conditional write that produces it.

Whether a failed request is safe to send again depends on the code and on whether the server may already have done the work. [Primer 9](primer-9-queues-workers-and-retries.md) covers that.

## Streaming with Server-Sent Events

A normal response arrives in one piece at the end. An agent run takes seconds or minutes, and users want to watch it work. **Server-Sent Events** (SSE) is a response that stays open and sends small text **frames** as things happen. Each frame is a few `field: value` lines followed by a blank line:

```text
id: 3
data: Drawing chart

```

`data:` carries the content. `event:` (optional) gives the frame a type, such as `token` or `end`. `id:` labels the frame. It is a string, and the series uses increasing numbers.

The `id` is what makes a stream survive a dropped connection. A browser reading a stream remembers the last `id` it received. If the connection breaks, it reconnects and sends that number in a `Last-Event-ID` header, and the server can start from the next frame. This example drops the connection after frame 2 and reconnects. It uses the same standard-library server, with one thread per request, so `time.sleep` holds up only this request's thread. `flush()` pushes each frame out at once instead of letting it wait in a buffer, and looping over the response with `for raw in resp` gives one line at a time:

```python
import threading, time, urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

EVENTS = ["Querying sales", "Got 412 rows", "Drawing chart", "end"]

class Stream(BaseHTTPRequestHandler):
    def do_GET(self):
        start = int(self.headers.get("Last-Event-ID", 0))    # resume after this id
        self.send_response(200)
        self.send_header("Content-Type", "text/event-stream")
        self.send_header("Cache-Control", "no-cache")            # never store a stream
        self.end_headers()
        for seq in range(start + 1, len(EVENTS) + 1):
            frame = f"id: {seq}\ndata: {EVENTS[seq - 1]}\n\n"  # a blank line ends a frame
            try:
                self.wfile.write(frame.encode())
                self.wfile.flush()
            except (BrokenPipeError, ConnectionResetError):
                return                     # the client has gone: stop sending
            time.sleep(0.05)

    def log_message(self, *args):
        pass

server = ThreadingHTTPServer(("127.0.0.1", 8002), Stream)
threading.Thread(target=server.serve_forever, daemon=True).start()

def read(last_id=None, stop_after=None):
    headers = {"Last-Event-ID": str(last_id)} if last_id else {}
    req = urllib.request.Request("http://127.0.0.1:8002/feed", headers=headers)
    seen = None
    with urllib.request.urlopen(req) as resp:
        for raw in resp:
            line = raw.decode().strip()
            if line.startswith("id: "):
                seen = int(line[4:])
            elif line.startswith("data: "):
                print(f"  {seen}: {line[6:]}")
                if seen == stop_after:
                    return seen              # pretend the connection dropped here
    return seen

print("first connection")
last = read(stop_after=2)
print("reconnect with Last-Event-ID:", last)
read(last_id=last)
server.shutdown()
```

```text
first connection
  1: Querying sales
  2: Got 412 rows
reconnect with Last-Event-ID: 2
  3: Drawing chart
  4: end
```

The server found out the first client had left only when a write failed. In an async server the framework notices sooner and cancels the code producing the stream, which is the bug [Primer 5](primer-5-async-python.md#rule-3-cancellation-is-not-an-ordinary-exception) and [Step 5](step-5-streaming-and-background-work.md) are about.

The same server in JavaScript, with a client that asks to resume after id 2:

```javascript
import http from "node:http";

const EVENTS = ["Querying sales", "Got 412 rows", "Drawing chart", "end"];
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const server = http.createServer(async (req, res) => {
  const start = Number(req.headers["last-event-id"] ?? 0);   // header names arrive lowercased
  res.writeHead(200, { "Content-Type": "text/event-stream", "Cache-Control": "no-cache" });
  for (let seq = start + 1; seq <= EVENTS.length; seq++) {
    res.write(`id: ${seq}\ndata: ${EVENTS[seq - 1]}\n\n`);
    await sleep(50);
  }
  res.end();
});
await new Promise((resolve) => server.listen(8003, "127.0.0.1", resolve));

const res = await fetch("http://127.0.0.1:8003/feed", { headers: { "Last-Event-ID": "2" } });
console.log(await res.text());
server.close();
```

```text
id: 3
data: Drawing chart

id: 4
data: end
```

In a web page, the browser's built-in `EventSource` does the reading, the reconnecting and the `Last-Event-ID` header for you:

```html
<script>
  const feed = new EventSource("/runs/r2/feed");
  // Frames with no "event:" line arrive here.
  feed.onmessage = (event) => console.log(event.lastEventId, event.data);
  // A frame with "event: end" goes only to a listener for "end".
  feed.addEventListener("end", () => feed.close());   // or the browser reconnects forever
</script>
```

That reconnect only helps if the frame numbers mean the same thing on every connection, to every copy of the server that might answer it ([Primer 7](primer-7-processes-replicas-and-races.md) explains why there are several). [Step 7a](step-7a-event-feed-and-idempotency.md) builds a feed where they do.

## Words you will meet

**Polling.** The other way to get a result later: the client asks `GET /runs/r2` every few seconds until the status says done. Simpler than a stream, slower to show progress.

**Load balancer.** A server in front of several copies of your server that sends each request to one of them. Two requests from the same browser can reach different copies, which is why the series keeps all run state in a shared store. [Primer 7](primer-7-processes-replicas-and-races.md) covers what that means.

**iframe and sandbox.** An `<iframe>` is a web page shown inside another page. Its `sandbox` attribute takes away abilities, such as running scripts or reaching the parent page, unless you grant them back one by one. The case studies draw each chart in a sandboxed iframe so chart code cannot touch the rest of the app.

!!! check "You should now understand"
    - What a method, path, endpoint, header, body and status code are
    - What 202 and 409 tell a client, and why a server would send them
    - That `fetch` does not throw on a 4xx or 5xx response
    - How an SSE frame is written, and how `id` and `Last-Event-ID` let a stream resume
    - Why a load balancer means the next request may reach a different server

??? question "Try this"
    **A user double-clicks "Approve". Two `POST /runs/r2/approve` requests arrive a few milliseconds apart. What should the second one get back, and why not 200?**

    ??? success "Answer"
        In this series, 409 Conflict. The first request approved the plan, so the second asks for a change from a state that no longer holds. The server must not act on it, or the run could be queued twice. Another common design answers 200 with the current state, treating the second click as a repeat of the first; either works as long as the work happens once. The server needs a way to tell the two requests apart even when they land on different machines at the same moment, which is the conditional write in [Primer 8](primer-8-storing-data.md).

*Next: [Primer 7 · Processes, replicas and races](primer-7-processes-replicas-and-races.md). What changes when your server runs as many copies at once.*
