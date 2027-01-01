# 🤖 CodeAgent

A serverless AI coding assistant that lives directly inside your Gmail inbox.

CodeAgent turns an email into a persistent coding job: it reads your instructions and attached source files, sends the work to the Groq API, processes the job through a durable state machine, generates a finished HTML artifact, and emails the result back with a live Web App preview.

> **Current release: v10** — intake and privacy hardening: the preview endpoint only serves CodeAgent artifacts, transient model failures are retried instead of failing a job, and a single unreadable attachment can no longer stall the queue.

## ✨ Features

- **📨 Gmail → AI → Gmail** — Send an email labeled `CodeAgent`; CodeAgent processes it and sends the finished result back to you.
- **💾 Persistent job queue** — Jobs are stored in Google Drive as JSON state files, so work can continue across multiple executions instead of depending on one long-running script execution.
- **🧩 Chunked processing** — Large source files can be split into smaller persisted parts and processed over multiple worker runs.
- **🛠️ Multi-stage state machine** — Jobs move through durable stages such as `SUMMARY`, `PROCESS`, `FINALIZE`, and `SEND_RESULT`.
- **🌐 Live HTML previews** — Completed HTML is saved to Drive and exposed through the Apps Script Web App deployment.
- **📎 Result attachments** — Completion emails include the generated HTML file as an attachment.
- **🔁 Automatic trigger recovery** — The project maintains two managed triggers and can recreate a missing polling or worker trigger when the agent is enabled.
- **🧯 Safe recovery tools** — Existing jobs can be recovered without deleting their generated artifacts.
- **✅ Output validation** — CodeAgent checks generated standalone HTML for required document structure and attempts a repair pass when the model truncates its output.
- **🧠 Safer prompting** — CodeAgent explicitly tells the model not to invent personal contact details, credentials, employers, hobbies, or other personal facts.
- **🔎 Queue diagnostics** — `inspectQueuedJobs()` exposes job state, retry timestamps, delivery and failure-notice attempts, result-lookup failures, and recorded errors.
- **📬 Reliable failure notices** — failures are emailed to the persisted recipient, then the sender of the original message, then the script owner, so a job never dies silently and never reaches an unrelated thread participant.
- **♻️ Orphan recovery** — a result file that cannot be read is retried, then reported instead of waiting forever; `recoverStuckJobs()` requeues it for another attempt.
- **🚫 No duplicate jobs** — delivered message IDs are remembered, so a failed `markRead()` cannot make the same email run twice.
- **⏳ Bounded queue lifetime** — jobs that stay unfinished for seven days are failed with a notice instead of occupying the queue.
- **🔒 Preview-scoped Web App** — the preview endpoint only serves CodeAgent artifacts, so a file ID from elsewhere in Drive cannot be read through it.
- **🌐 Retried model transport errors** — network failures and unreadable Groq responses back off and retry instead of failing the job.
- **📎 Tolerant attachment intake** — an attachment that cannot be read is skipped and named in the prompt, instead of blocking the message.
- **✉️ Validated recipients** — a sender that is not a real address is replaced before delivery, so no job retries a malformed address forever.
- **⚡ Batched intake** — one poll handles up to five unread requests instead of one, within the execution budget.

## 🧠 How It Works

```text
Gmail
  │
  │ email labeled "CodeAgent"
  ▼
processCodeEmails
  │
  │ create persistent JSON job
  ▼
Google Drive job queue
  │
  ▼
resumeJobs
  │
  ├── SUMMARY
  ├── PROCESS
  ├── FINALIZE
  └── SEND_RESULT
          │
          ├── completed HTML → Drive
          └── result email → Gmail
```

The Gmail poller and worker are intentionally separated. The poller only finds and queues work. The worker processes persisted jobs independently. This makes the system much more resilient to execution limits, rate limits, and temporary failures.

## 🚀 Setup

### 1. Create the Apps Script project

1. Go to [script.google.com](https://script.google.com/).
2. Create a new Apps Script project.
3. Copy `code.gs` from this repository into the Apps Script editor.

### 2. Deploy the preview Web App

1. In Apps Script, select **Deploy → New deployment**.
2. Choose **Web app**.
3. Configure access for the intended users.
4. Deploy it and copy the resulting Web App URL.

The Web App URL is used when CodeAgent creates the live preview link for completed HTML files.

The endpoint only serves files that CodeAgent created: a request for any other Drive file ID returns a generic "Preview expired or not found" page. That matters because a Web App deployed to run as the script owner can otherwise act as a read window into your whole Drive.

### 3. Add Script Properties

Open **Project Settings → Script properties** and add:

| Property | Value |
|---|---|
| `GROQ_API_KEY` | Your Groq API key |
| `WEB_APP_URL` | Your deployed Apps Script Web App URL |

Do not commit your API key to GitHub.

CodeAgent manages one additional property on its own: `PROCESSED_MESSAGE_IDS` records recently delivered Gmail messages so the same email cannot be queued twice. It is safe to delete, and it is rebuilt automatically.

### 4. Set up Gmail

Create a Gmail label named exactly:

```text
CodeAgent
```

Create a Gmail filter that applies the `CodeAgent` label to the messages you want CodeAgent to process. A simple approach is to send requests to yourself and use a keyword such as `[CODE]` in the subject.

When a job is created, CodeAgent stores the source message/thread identifiers and the recipient address in the persistent job state.

### 5. Initialize and enable CodeAgent

Run these functions from the Apps Script editor in this order:

```javascript
initializeCodeAgent();
```

This safely removes old CodeAgent-managed triggers and leaves the agent disabled.

Then run:

```javascript
enableCodeAgent();
```

This enables the agent and creates the two managed triggers:

- `processCodeEmails` — Gmail intake every **5 minutes**.
- `resumeJobs` — persistent worker every **1 minute**.

You do **not** need to manually create these triggers when using `enableCodeAgent()`.

### 6. Grant Drive permissions

Run this once manually if Apps Script requests Drive authorization:

```javascript
forceDriveAuth();
```

CodeAgent uses Google Drive to persist job state and store generated HTML artifacts.

## 🛠️ Usage

Send yourself an email with the `CodeAgent` label applied.

Put your coding instructions in the email body and attach source files when needed. CodeAgent can work with pasted code and supported text-based attachments such as HTML, CSS, JavaScript, JSON, Markdown, SVG, Vue, and Svelte files.

A normal job looks like:

```text
Email received
    ↓
Job created
    ↓
SUMMARY (when source needs summarization)
    ↓
PROCESS
    ↓
FINALIZE
    ↓
SEND_RESULT
    ↓
Completion email + HTML attachment + live preview
```

A waiting job does not block unrelated jobs behind it. This is especially important when a transient Groq or Gmail retry timestamp is active.

## 🔧 Useful Admin Functions

### Check system status

```javascript
showCodeAgentStatus();
```

Reports the enabled state, integration configuration, Gmail pause state, queue size, and managed triggers.

### Inspect queued jobs

```javascript
inspectQueuedJobs();
```

Prints the current queue state, including job stage, retry time, chunk progress, recipient, delivery attempts, failure-notice attempts, result-lookup failures, and recorded errors.

### Run one worker pass manually

```javascript
runWorkerOnce();
```

Useful for testing or immediately processing an existing queued job without waiting for the next scheduled worker execution.

### Recover stuck delivery jobs

```javascript
recoverStuckJobs();
```

Resets pending `SEND_RESULT` / failure-delivery jobs so the normal worker can inspect them again without deleting their generated artifacts. Orphaned results are requeued for another lookup attempt.

### Clear a temporary Gmail pause

```javascript
clearGmailPauseAndResume();
```

Use this when Gmail delivery has been paused because of a service/quota error and you intentionally want the worker to retry.

### Emergency stop

```javascript
emergencyStop();
```

Disables CodeAgent and removes the managed triggers while preserving existing Drive jobs.

## 🧪 v10 Reliability & Security Changes

v10 keeps the v9 architecture and closes the intake, transport, and privacy gaps that v9 could still hit. The most important changes are:

- The Web App preview endpoint only serves files that CodeAgent itself created (`CodePreview_*.html` with an HTML content type). Previously any Drive file ID could be rendered through the endpoint, which runs as the script owner, so a leaked ID exposed job state or unrelated documents.
- Transient model failures are retried. Network errors, unparseable Groq responses, and empty completions now back off and retry within the normal retry budget instead of failing the job on the first blip.
- An attachment that cannot be read is skipped and marked in the prompt, so job creation still succeeds. Before, the exception aborted job creation while the thread stayed unread, which re-polled the same message every five minutes and starved every thread behind it.
- Recipients are validated before delivery. A `From` header without a real address, or a persisted recipient from an older job, falls back to the original thread sender and then the script owner instead of retrying a malformed address forever.
- One Gmail poll now creates up to five jobs instead of one, within the same execution and lock budget. Throughput is no longer capped at one request per five-minute cycle.
- `inspectQueuedJobs()` reports failure-notice attempts alongside delivery attempts, so a stuck notice is visible.
- `initializeCodeAgent()` now always leaves CodeAgent disabled. It previously wrote the flag only when it was unset, so running it on an enabled agent deleted the triggers while leaving the flag on — an agent that reported itself enabled and could never run again.
- Unused `GITHUB_*` and `SLACK_*` script property names were removed from `CONFIG`. Those integrations remain roadmap items and never read a property.

### v9 changes carried forward

- Failure notices resolve a recipient from the persisted job state, then the sender of the original message, then the script owner. The previous release could call an undefined helper and retry the notice forever; the thread's latest participant is never used, so a forwarded thread cannot leak a partial result.
- A missing result file is retried up to three times before a job is marked orphaned, and an orphaned job now notifies the user instead of waiting silently.
- `recoverStuckJobs()` requeues orphaned results so a transient Drive problem can still end in a delivery.
- Delivered message IDs are stored in the `PROCESSED_MESSAGE_IDS` script property, which prevents duplicate jobs when `markRead()` fails after a successful delivery.
- Jobs older than seven days that have not produced a result are failed with a notice, which keeps the queue bounded.
- Retry handling is stage-aware: an incomplete model response can no longer rewind the state machine from `SUMMARY` or `PROCESS` back to `FINALIZE`.
- The state machine is covered by a Node test suite with an Apps Script shim (`npm test`).

### v8 changes carried forward

- Completion delivery uses the persisted `recipientEmail` instead of requiring the original Gmail thread to remain available.
- A waiting job no longer prevents later jobs from being inspected.
- Generated standalone HTML must contain the expected document structure before it is accepted as a finished result.
- Truncated HTML receives a repair pass rather than being immediately treated as a successful artifact.
- The coding prompt explicitly prohibits fabricated personal information.
- Queue inspection is available through `inspectQueuedJobs()`.
- Gmail quota failures are recorded in persistent state and retried instead of deleting the generated result.

## 🧪 Tests

The state machine and the Gmail/Drive edge cases are covered by a dependency-free Node test suite:

```bash
npm test
```

`tests/gas-shim.js` loads `code.gs` into a `vm` context with in-memory implementations of the Apps Script services CodeAgent uses (`PropertiesService`, `DriveApp`, `GmailApp`, `UrlFetchApp`, `ScriptApp`, `LockService`, `Session`). The tests then drive real CodeAgent functions; nothing in `code.gs` is mocked or stubbed.

The suite covers chunk splitting, HTML extraction and validation, job creation and dedupe, the full Gmail intake → `SUMMARY → PROCESS → FINALIZE → SEND_RESULT` → delivered preview pipeline, failure-notice routing, Gmail quota pauses, orphaned-result recovery, job expiry, queue diagnostics, preview-endpoint scoping, transient-error retries, unreadable attachments, recipient validation, batched intake, jobs persisted by an older release, and the enable/disable lifecycle.

## ⚠️ Quotas & Limitations

CodeAgent is designed around persistence rather than trying to eliminate platform limits.

- Google Apps Script execution, Gmail, Drive, and trigger quotas still apply.
- Groq rate limits can delay processing; the worker uses persisted retry timestamps instead of sleeping inside an execution.
- Gmail quota errors can temporarily pause email operations while Drive/Groq work remains independent.
- Live previews depend on the Apps Script Web App deployment and its access configuration. Preview artifacts are shared as anyone-with-link so the URL works for the recipient.
- The worker processes one job step per execution on purpose. Each model call is large, and the persisted `nextAttemptAt` backoff is what keeps the account under the Groq tokens-per-minute limit. More steps per run would trade that safety for latency.
- Result delivery and failure notices retry with a growing backoff and no attempt cap, because dropping the artifact is worse than a slow delivery. `inspectQueuedJobs()` shows the counters when you want to intervene.
- The project is not a production-grade multi-user SaaS system; it is a lightweight serverless coding assistant built around a personal Gmail workflow.

## 📁 Repository

The main Apps Script implementation is:

```text
code.gs               # the entire agent: intake, queue, worker, delivery
tests/codeagent.test.js
tests/gas-shim.js     # in-memory Apps Script services for the tests
package.json          # npm test
```

The GitHub repository is:

[TheMinescout/CodeAgent](https://github.com/TheMinescout/CodeAgent)

## 📄 License

See [`LICENSE`](LICENSE).
