---
summary: "Turn a finished answer into a branded page, deck, PDF or PowerPoint: why an LLM writes the HTML, why charts go in as markers, and why it runs as a background job rather than a tool call."
---

# Case study 6 · Exporting an answer as a shareable artifact

> **Read first if new to you:** [Primer 9](primer-9-queues-workers-and-retries.md) queues and workers · [Step 7](step-7-queue-and-worker-execution.md) the deep-run worker.

> **Design questions:** [Where are the boundaries, and who may write what?](ch2-designing-a-deep-agent.md#boundaries) · [How much should the model see?](ch2-designing-a-deep-agent.md#how-much-the-model-sees) · **Principles:** Boundary Discipline, Prove It Works, Experience First

A user gets a good answer: three charts, a table of accounts, two paragraphs of findings. Then they do what everyone does with a good answer. They screenshot it, paste it into a slide, retype the table, and send it to their manager. Somewhere in that retyping, a number changes.

This page designs an **export**: turn a finished answer, or a whole deep-mode report, into a polished, branded HTML page, an HTML slide deck, a PDF, or a PowerPoint file. Like [Case study 5](case-study-5-send-now.md), it is a design written before the code, after a week of comparing how other chat products produce documents.

One constraint shaped everything: **the priority is adoption, ahead of cost.** A cheaper export that nobody forwards is worth nothing. The constraint that kept that from turning reckless: **one wrong number in a forwarded deck hurts adoption more than anything else.**

The safe mental model is:

> **The model designs the page; code supplies every number in it.** Charts and big tables go in as markers that code swaps for the real thing. The whole export runs as a background job on the existing worker, never inside the chat turn.

??? tip "New to this? Markers instead of data"
    A **marker** is a placeholder the model writes where real content belongs, such as `{{chart:c2}}`. Code swaps each marker for the real thing after the model is done, so the model never copies the content and can't change it. A second check scans the model's own words for numbers that the source never said.

    === "Python"

        ```python
        import re

        source = "Sales fell 12% after June, to 4.1M."
        page = "<h2>Sales fell 2% after June</h2>{{chart:c2}}<p>Revenue reached 4.6M.</p>"
        cards = {"c2": "<div class='chart'>chart c2, version 1</div>"}
        MARKER = r"\{\{(?:chart|table):([\w.]+)\}\}"
        NUMBER = r"\d+(?:\.\d+)?[%M]?"

        def numbers_not_in_source(page, source):
            words = re.sub(r"<[^>]+>", " ", re.sub(MARKER, " ", page))   # text only: no markers, no tags
            known = set(re.findall(NUMBER, source))                       # whole numbers, not pieces of them
            return [n for n in re.findall(NUMBER, words) if n not in known]

        def fill(page):
            return re.sub(MARKER, lambda m: cards[m.group(1)], page)

        print(numbers_not_in_source(page, source))
        print(fill(page))
        ```

        This prints `['2%', '4.6M']`, then the page with the real chart card where the marker was. `2%` is caught even though "12%" contains it, because the check compares whole numbers. Run the check before the swap, or the chart card's own text gets checked too. A real check also has to treat "4.1M", "4.1 million" and a decimal comma as the same number.

    === "JavaScript"

        ```javascript
        const source = "Sales fell 12% after June, to 4.1M.";
        const page = "<h2>Sales fell 2% after June</h2>{{chart:c2}}<p>Revenue reached 4.6M.</p>";
        const cards = { c2: "<div class='chart'>chart c2, version 1</div>" };
        const MARKER = /\{\{(?:chart|table):([\w.]+)\}\}/g;
        const NUMBER = /\d+(?:\.\d+)?[%M]?/g;

        function numbersNotInSource(page, source) {
          const words = page.replace(MARKER, " ").replace(/<[^>]+>/g, " ");   // text only
          const known = new Set(source.match(NUMBER) || []);                  // whole numbers
          return (words.match(NUMBER) || []).filter((n) => !known.has(n));
        }

        const fill = (page) => page.replace(MARKER, (_, id) => cards[id]);

        console.log(numbersNotInSource(page, source));
        console.log(fill(page));
        ```

        This prints `[ '2%', '4.6M' ]`, then the filled page.

## Nine decisions

| # | Decision | Why |
| --- | --- | --- |
| 1 | The artifact is the whole answer or report, never a single chart. | That is what users want to share. |
| 2 | An LLM writes the HTML from the final answer or report. No code template. | Design quality drives adoption. |
| 3 | Charts and large tables go in as **markers** (`{{chart:ID}}`, `{{table:ID}}`). Code swaps in the real chart card or the stored rows. | The model never sees chart data, so it can't redraw a chart correctly. Retyping big tables is slow ([Case study 4](case-study-4-chart-agent-as-built.md#why-the-old-chart-agent-was-slow)). |
| 4 | A code check on numbers runs after generation. Every number in the page must appear in the source answer. A mismatch is logged, sent back for one repair round, and the page is shown either way. | Measure first. Delete the check if it never fires; gate on it if it does. |
| 5 | The brand goes in the system prompt, plus a fixed `<head>` written by code. | A brand "skill" is just text and files. No agent is needed to load it. |
| 6 | No third-party slide tool. The LLM writes slides as HTML too. | A tool would need patching (CDN loading, chart rendering, global state) and would earn little. |
| 7 | Not a tool call, and not a subagent. A **background job** that runs after the answer is finished. | A tool call would make the chat model retype the answer. A subagent loop isn't needed for one transform. |
| 8 | The best model at high effort, plus a screenshot self-review, up to 2 rounds. | Adoption comes ahead of cost. |
| 9 | PowerPoint ships in v1, built with python-pptx in the `run_python` sandbox on the company template. | That is where business users live. |

Three of these go against the obvious choice.

**A template is the obvious choice for decision 2.** It is cheap, fast and deterministic. But a template gives every answer the same layout, and the comparison of other products suggested that layout quality is what makes people forward a document. That is a belief the prototype below has to test. So the model writes the page. Code keeps the parts that must not vary: the `<head>`, fonts, CSS variables, the logo, the numbers.

**A tool call is the obvious choice for decision 7.** *"Prepare a presentation"* sounds like something the chat agent should do. But a tool call means the chat model writes the export inside its own turn, retyping the answer it just wrote, while the user waits. A background job reads the stored answer, and the chat stays usable.

**Letting the model see the data is the obvious choice for decision 3.** If it sees the rows, it can draw a nicer chart. But then it is retyping data again, with every risk [Capstone 3](capstone-3-pull-dont-push.md) described. A marker costs the model nothing and guarantees the chart in the deck is the chart the user saw.

## The flow

```text
user: "Prepare a presentation" / Export button / auto after the answer
        │
Chat agent or API ──▶ create job {chat_id, turn_ids, format}      (IDs only, never content)
        │                       │
   job accepted                 ▼
        │          SQS (the deep-run stack, a new job type) ──▶ worker
chat stays usable               │
                                ▼
            Export graph (LangGraph + checkpointer, resumable)
              load     : final answer/report + chart/table IDs from storage
              generate : top-tier model + brand prompt → HTML (or python-pptx in run_python)
              check    : markers, numbers, brand rules → one repair round
              review   : headless browser screenshot → model critique → fix (≤ 2 rounds)
              finalize : swap markers, sanitize, nonce + CSP, stamp provenance
              store    : object storage + a row (id, version, status, format, turn_ids)
                                │
            job status + progress events in DynamoDB
              queued → writing → reviewing → done | failed
                                │
Frontend: GET /exports/{job_id}/events   (reconnects from any tab, or after reload)
  → an "Open as report" card → side panel iframe, served through the CSP route
  → Download HTML / PDF / PPTX: owner check + short-lived presigned URL
```

Step through one export:

<div class="scrubber" data-scrubber markdown="0">
  <div class="scrubber-stage">
    <div class="scrubber-step">
      <span class="scrubber-time">1 · the request</span>
      <div class="scrubber-caption">The user says "prepare a presentation". The chat agent calls a cheap tool that only enqueues a job. The payload is IDs, never content: queue messages have a size cap, and the worker reads the answer from storage anyway.</div>
      <pre class="scrubber-item">enqueue_export(chat_id, turn_ids=[4], format="deck")   <span class="ok">← a few hundred bytes</span>
chat: "I'm preparing the deck; it'll appear here when ready."</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">2 · load</span>
      <div class="scrubber-caption">The worker loads the final answer text and the IDs of its charts and tables. It does not load chart data; the model will never need it.</div>
      <pre class="scrubber-item">answer: 2 paragraphs · charts: c1, c2, c3 · tables: t4.1 (412 rows)</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">3 · generate</span>
      <div class="scrubber-caption">The model writes the deck as HTML from the answer and the brand prompt. Where a chart or a big table belongs, it writes a marker.</div>
      <pre class="scrubber-item">&lt;section class="slide"&gt;&lt;h2&gt;Sales fell 12% after June&lt;/h2&gt;
  {{chart:c2}}
&lt;/section&gt;
&lt;section class="slide"&gt;{{table:t4.1}}&lt;/section&gt;</pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">4 · check</span>
      <div class="scrubber-caption">Code checks every marker resolves, every number in the page appears in the source answer, and the brand rules hold. Errors go back to the model for one repair round.</div>
      <pre class="scrubber-item">markers: c2 ✓ t4.1 ✓
numbers: "12%" in source ✓   "4.6M" in source ✗   <span class="warn">← logged, sent back for one repair</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">5 · review</span>
      <div class="scrubber-caption">A headless browser renders the deck. The model looks at the screenshots and fixes what it sees, at most twice: overflow, a cramped slide, a chart too small to read.</div>
      <pre class="scrubber-item">round 1: "slide 3 title wraps to 3 lines; table overflows" → fix
round 2: no issues   <span class="ok">← stop</span></pre>
    </div>
    <div class="scrubber-step">
      <span class="scrubber-time">6 · finalize and store</span>
      <div class="scrubber-caption">Code swaps each marker for the real chart card or the stored rows, sanitizes, adds a nonce and CSP, and stamps provenance. Then it stores a new version and marks the job done.</div>
      <pre class="scrubber-item">{{chart:c2}} → chart card c2 v1   {{table:t4.1}} → 412 stored rows
footer: question · sources · filters · period · data as of · owner
status: done   <span class="ok">← "Open as report" appears in chat</span></pre>
    </div>
  </div>
</div>

## Triggers and formats

| Trigger | When |
| --- | --- |
| Deep mode, automatic | Right after the final report streams. The report itself isn't slowed down. |
| Quick mode, automatic | In the background for answers that have a chart or a table. An "Open as report" card appears when it's ready. |
| Chat request | "Prepare a presentation" makes the agent call a cheap tool that only enqueues the job. |
| Export button | Calls the same endpoint without going through the agent. |
| Edits (later) | `edit_artifact(artifact_id, instruction)` saves a new version through the same job. |

| Output | Built by |
| --- | --- |
| Report page (HTML, in-app panel) | Top-tier model + brand prompt + self-review |
| Slides (HTML deck) | The same generator, with a deck prompt |
| PowerPoint | The model writes python-pptx code in the `run_python` sandbox, on the company template |
| PDF | A headless browser prints the page |

PowerPoint and HTML are two pipelines. PowerPoint runs in the sandbox and, in this design, takes chart *images*; HTML embeds live chart cards. (python-pptx can also build native, editable charts from rows; this design doesn't use them yet.) The headless-browser review can't open a .pptx, so the PowerPoint path needs its own render check. Plan for both.

## What already exists, and what's missing

The chart agent from [Case study 4](case-study-4-chart-agent-as-built.md) already does most of the hard parts. Each card is served with a sandboxed iframe and a strict CSP, data goes in by reference when the page is served, and a headless browser screenshot runs as a self-check. The deep-run stack already has an SQS queue, a dead-letter queue and a worker service ([Step 7](step-7-queue-and-worker-execution.md)).

Four gaps:

- Deep reports are markdown only, and the report prompt forbids HTML. Keep that rule: the artifact is a separate step.
- The `run_python` sandbox drops `.html`, `.pdf` and `.pptx` output. It needs to return those files to storage.
- The stream's event keys are a closed list. A new key needs a schema export, a contract test update and a frontend note.
- The backend has no WebSocket support, and the chat's stream closes when the turn ends. Progress has to come from stored job status plus reconnectable events, like the deep-mode gate reload ([Step 5](step-5-streaming-and-background-work.md)).

## Reviewing the first sequence diagram

The first diagram for this feature had the right overall flow: an async job, the chat stays usable, validate and fix, a presigned download. A review found ten changes. They make a good checklist for any "generate a file in the background" feature:

1. **A "skills and brand kit" service is not a service.** It is a prompt plus assets inside the worker. If the diagram means a vendor's hosted skills API, check whether it is reachable through your model gateway at all, and whether it would send data outside.
2. **The job payload is IDs only.** Queue messages have a size cap. Define "session context" exactly: the last answer, selected turns, or the whole chat.
3. **No WebSocket, and the chat stream is closed by then.** Use job status in a table plus reconnectable events.
4. **Add a failure path:** `failed` with a reason, a timeout, and dead-letter queue handling.
5. **Reuse the existing queue and worker.** Jobs must be safe to retry, keyed on `chat_id + turn_ids + format`.
6. **Show HTML in the in-app panel through the CSP route.** Serve downloads with `Content-Disposition: attachment`. Never open model-written HTML straight from object storage.
7. **Check the owner on every download.** Exports get forwarded; a link must not be a key.
8. **PowerPoint and HTML are two pipelines.** PowerPoint runs in the sandbox with chart images, and the headless browser currently lives in the API task, not the worker.
9. **Spell out "validate and fix":** markers, numbers, brand, render check, one repair.
10. **Trace the job,** linked to the chat session.

## Patterns borrowed from persistent-agent designs

v1 takes four ideas that are common in designs for long-running agents:

- **Background run.** The agent stays available while the job runs. Here that is the existing queue and worker; no hosted agent server is needed.
- **Decoupled streaming.** Progress events are stored against the job id, so the client can reconnect from any tab.
- **Durable execution.** A checkpointed graph, so after a deploy's `SIGTERM` the job restarts at the step it was in, instead of from the beginning. That step runs again from its start, so a generate call that was cut off is paid for twice. Deep runs have already been lost this way, before they had a checkpointer.
- **Deterministic checks as middleware:** markers, numbers, brand.

Planned for v2, as adoption boosters: **user-scoped memory** of export preferences ("always PowerPoint", "executive summary first"; brand rules stay organisation-scoped and read-only); **scheduled refresh** ("every Monday": re-run the queries under the user's *current* access, save a new version, notify, with a clear stop link); and **steering mid-job**, reusing the queue rows from [Case study 5](case-study-5-send-now.md).

## Known gaps to design for

| Gap | What to do |
| --- | --- |
| **Output length.** Big deep reports may exceed one call's output limit. | Generate section by section, and lean on markers. Test this first. |
| **Language.** | Keep the answer's language, including generated headings. Add CJK fallback fonts, because brand fonts often lack those glyphs. |
| **Provenance.** | Stamp it in code on every export: the question, sources, filters, period, "data as of" date, citations. |
| **Prompt injection** from source or upload text | Sanitize, strip outside URLs, and allow only your own scripts. |
| **Offline downloads** | They must inline their data and chart images. The panel view and the download are built differently, so test both. |
| **Files escape row-level security once downloaded.** | A confidentiality footer, the owner and date stamped in, and every export and download logged. Confirm with data governance. |
| **Retention** | A lifecycle rule, and delete exports when their chat is deleted. |
| **Font licensing** for files people download and forward | Check with brand or legal before you embed. |
| **Edits and versions** | Define which version a download gives, and whether a job can be cancelled. |
| **Model fallback** | If the router can fall back to another model, either test that model or pin exports to one. |
| **Evals** | 10–15 real answers and reports across languages and sizes. Code checks plus an LLM judge for design; rerun on every prompt or model change. |
| **Alarms and capacity** | Failure rate, latency and dead-letter depth, alarming to someone who reads them. Cap concurrent jobs so exports don't starve deep runs on the shared worker. |

Row six matters most for an export. Inside the app, every read goes through the user's access grant. A downloaded PDF has no grant. It goes wherever email goes. An export feature turns access-controlled data into a file, so the controls that remain are the ones you stamp into the file and the logs you keep.

**Principle · Boundary Discipline.** Model-written HTML reaches a browser through one route that sandboxes it, and a file leaves the app through one download path that checks the owner and logs it. Each rule sits at the one crossing every export passes through, so no page or link can skip it.

## Next step: a prototype

- **Inputs:** 2–3 real deep reports and 1 quick answer.
- **Outputs:** a report page, an HTML deck and a PowerPoint for each.
- **Models:** the top-tier model at high effort against another provider's top model, both with self-review.
- **Report back:** the files themselves, to judge the design; latency per export; whether long reports hit the output limit; whether the number check fires.

Build the prototype as the checkpointed export graph, so it carries into production instead of being thrown away.

**Principle · Prove It Works.** The design rests on a belief that a model can lay out a deck well enough that people forward it. The prototype tests that belief on real reports before the pipeline is built, and the number check never blocks a page until its firing rate says whether to gate.

**What it costs.** A top-tier model at high effort, plus up to two screenshot-review rounds, per export, and automatic exports for every deep report and every quick answer with a chart. That is a deliberate spend on adoption, and the capacity cap keeps it from starving deep runs. The number check is logged rather than enforced in v1, so a wrong number can still reach a page until the data says to gate. And two pipelines (HTML and PowerPoint) are two things to test on every change.

**Names for it.** **Asynchronous job processing** with **durable execution**. **Placeholder substitution** for the markers. **Self-critique with visual feedback**, bounded to two rounds. **Data loss prevention** for anything that leaves the app as a file.

**Principle · Experience First.** The design spends money where the user notices (layout quality, polish, a deck in the format they live in) and saves nothing there. It is strict about numbers because a wrong one is the experience failure that ends adoption.

## Review checklist

- Does the model write the design while code supplies every number and every chart?
- Is the job payload IDs only, with the content read from storage by the worker?
- Does the chat stay usable while the export runs, with progress the client can reconnect to?
- Is the job retry-safe, keyed on what it exports, with a failure path and a dead-letter queue?
- Is model-written HTML only ever served through a sandboxed, CSP-protected route?
- Is the owner checked on every download, and is provenance stamped in code?
- Do you know what happens to access control once the file leaves the app?

---

!!! check "You should now understand"
    - Why an LLM writes the page but never the numbers or the charts in it
    - Why markers beat letting the model see chart data
    - Why export is a background job and not a tool call or a subagent
    - What a review of a "generate a file in the background" design should check
    - Why a downloaded file escapes your access controls, and what you can still do about it

??? question "Try this"
    **A product manager asks for the export to happen inside the chat turn, as a tool call, "so the user sees it immediately". What do you say?**

    ??? success "Answer"
        The user would see it later. A tool call means the chat model writes the whole deck inside its own turn, retyping the answer it just wrote, and with self-review that is minutes of the chat blocked. The answer streams first and the export arrives as a card when it's ready, so the user reads the answer while the deck builds. The tool call also loses durability: a deploy mid-export kills it, where the checkpointed job resumes. Offer what the PM actually wants instead: an "Open as report" card that appears automatically, plus progress events the user can watch.

*Next: [Case study 7 · The refresh spec: a decision saved today, read next quarter](case-study-7-saving-the-refresh-spec.md) follows one small saved decision through five mistakes, and how to design any value you decide once and read for months.*
