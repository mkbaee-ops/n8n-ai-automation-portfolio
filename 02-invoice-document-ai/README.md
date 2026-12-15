# Invoice / Document AI: PDF to validated accounting row

> **Portfolio build (demo data).** Every company, invoice and amount is fictional. The workflows ran on a local n8n 2.50.9 against a sandbox Gmail and Google Sheets account. Nothing here is client work.

## The business problem

Accounts-payable teams retype invoices from PDFs and email attachments into a spreadsheet or ERP. It is slow, and the costly mistakes come from paying a duplicate, paying a total that doesn't match the line items, or approving an invoice with no invoice number. This pipeline reads the PDF, pulls the fields out with AI into a strict schema, and then lets **deterministic code** decide whether the invoice is safe to book. The AI never decides. Clean invoices are written on their own. Anything doubtful goes to a person through a pre-filled form.

## Architecture

```mermaid
flowchart LR
  subgraph Intake["Intake [MAIN]"]
    W[Webhook upload<br/>multipart PDF] --> P{PDF?}
    P -- no --> R415[415 response]
    P -- yes --> T[Tag doc_id] --> R202[202 accepted]
    G[Gmail trigger<br/>has:attachment invoice] --> K[Keep first PDF]
    R202 --> EV
    K --> EV
  end
  EV[[Extract & validate<br/>sub-workflow, waits]] --> RR[[Route, dedup & review<br/>sub-workflow, fire-and-forget]]
  subgraph X["Extract & validate (binary in, JSON out)"]
    E1[Extract PDF text] -->|no text layer / error| U[Mark unreadable]
    E1 --> L[LLM chain + strict JSON schema<br/>auto-fixing parser] --> V[Validate: required fields,<br/>line math, totals, dates, currency,<br/>confidence floor, dedup key]
    U --> V
  end
  subgraph Y["Route, dedup & human review"]
    D[Find existing invoice<br/>by vendor|no|total] --> S{route}
    S -- clean --> A[Upsert Invoices tab]
    S -- duplicate --> B[Log blocked + email AP]
    S -- review --> F[Log pending + email AP] --> WF[Wait: pre-filled form<br/>3-day timeout]
    WF -- approve --> A2[Upsert corrected invoice]
    WF -- reject/expired --> LG[Review log]
  end
```

Workflows (node counts exclude sticky notes):

| Workflow | Nodes | Role |
|---|---|---|
| `Invoice AI · Intake (upload webhook + Gmail attachments) [MAIN]` | 9 | Two entry points, input check, 202/415 responses, dispatch |
| `Invoice AI · Extract & validate invoice PDF` | 10 | Stateless: PDF text, AI extraction, validation |
| `Invoice AI · Route, dedup & human review` | 17 | Stateful: duplicate check, routing, human-in-the-loop, sheet writes |
| `Portfolio · Shared error handler` (in `../00-shared`) | 4 | Error Trigger: upserts to the Errors tab, then emails ops |
| **Total** | **40** | |

## How it flows, node by node

**Intake.** `Upload webhook` (POST `/webhook/invoices/upload`, multipart field `file`). `Is it a PDF?` checks the mime type of the first binary. Anything else gets `Respond 415 not a PDF`. `Tag upload` adds `doc_id`, `source`, `file_name` and `received_at` and **keeps the binary** (Set node with `stripBinary: false`). `Respond 202 accepted` answers the caller straight away. The Gmail path (`AP inbox (Gmail)`, polling every minute for unread mail with `has:attachment filename:pdf subject:invoice`) uses `Keep first PDF attachment`, which picks the first `application/pdf` attachment from Gmail's dynamic `attachment_N` keys. Both paths run `Extract & validate`, which waits for its result, and then `Dispatch to Route & review` (`mode: each`, `waitForSubWorkflow: false`).

**Extract & validate.** `Extract PDF text` reads whatever binary key arrived (`Object.keys($binary)[0]`). If it errors, or `Has a text layer?` finds 40 characters or fewer (a scanned PDF), `Mark unreadable` sends an empty extraction forward, so the invoice still reaches a human. `Extract invoice fields` is a Basic LLM Chain at temperature 0 with an `Invoice schema` (manual JSON Schema: vendor, invoice no, dates, ISO currency, line items, subtotal/tax/total, confidence) and `autoFix` through a second Gemini model. The prompt tells it to **copy, not correct**: a wrong printed total must stay wrong so validation can catch it. `Validate invoice` is a Code node, justified in the node because it has to emit a list of human-readable issues. It checks required fields, qty × unit price per line, Σ lines = subtotal, subtotal + tax = total (±0.02), valid and non-future dates, due ≥ invoice date, ISO currency and an AI-confidence floor of 0.85. It also builds the dedup key `vendor|invoice no|total`.

**Route, dedup & review.** `Find existing invoice` looks the dedup key up in the Invoices tab. `Decide route` → `Route` (Switch) sends each invoice to **clean**, **duplicate** or **review**.
- clean → `Write to accounting sheet` (upsert on `doc_id`, status `auto_approved`).
- duplicate → `Log blocked duplicate` + `Notify AP: duplicate blocked`.
- review → `Prepare review` (gets the form URL) → `Log pending review` (so the queue is visible in the sheet) → `Email AP reviewer` (issues list + extracted table + link) → `Wait for AP decision`. This is a form whose fields are **pre-filled with the AI's values** and can be edited, with a 3-day timeout. → `AP decision`: approve → `Write approved invoice` (uses the reviewer's corrections and recomputes the dedup key) + `Log decision: approved`. Reject → `Log decision: rejected`. Timeout → `Log review expired`.

## Engineering decisions

- **The AI extracts, code decides.** The LLM is told not to fix numbers. Every accept/reject rule is deterministic and explains itself in `issues[]`, which is what an auditor wants to see.
- **Strict structured output.** A manual JSON Schema with nullable fields (`null` instead of a made-up invoice number), plus an auto-fixing parser backed by a second model.
- **Split by input shape (binary vs JSON).** The first version handed the PDF to a fire-and-forget sub-workflow. In testing the child failed with `File not found`, because the parent execution finished and its binary went out of scope. The fail-safe path still caught it: the document was routed to human review as "missing all fields" instead of being silently dropped. The fix was to split the work. A **stateless binary-in/JSON-out** sub-workflow is called with wait (while the file still exists), and a **stateful JSON-in** sub-workflow is dispatched fire-and-forget, so a 3-day human review never blocks intake.
- **Idempotent writes.** Sheet writes are upserts keyed by `doc_id`. While building the support-desk eval, slow Google Sheets responses plus node-level retries were seen writing the same `append` row 3 times. Every write here was switched to `appendOrUpdate` so a retry can never double-book an invoice.
- **Dedup on business identity** (vendor + invoice number + total), not on file hash, so a re-sent PDF with a "REMINDER" stamp is still caught.
- **Retries** on Gemini, Gmail and Sheets nodes (3 tries, 3-5 s apart). A shared **Error Trigger** workflow logs and alerts anything that escapes.
- **HTTP semantics:** 202 for accepted async work, 415 for wrong media type.

## Test results (real runs on the local instance, 2026-12-14)

Sample PDFs are in `sample-invoices/` (generated for this build; all fictional).

| File | Channel | What the validator found | Route | Outcome |
|---|---|---|---|---|
| `01-northwind-clean.pdf` | webhook | 0 issues; AI confidence 1.0; total 483.84 USD, 3 line items | clean | written as `auto_approved` |
| `02-bluepeak-math-error.pdf` | webhook | `subtotal + tax = 2201.51 but invoice total says 1980` | review | reviewer **rejected** via the form |
| `03-harbor-pine-missing-fields.pdf` | webhook | `missing invoice_number`; `due_date 2026-11-20 is before invoice_date 2026-12-05` | review | reviewer **approved with corrections** (invoice no + due date) → written as `approved_after_review` |
| `04-northwind-duplicate.pdf` | webhook | matches doc of file 01 (`northwindofficesupplyltd\|inv20260412\|483.84`) | duplicate | blocked + AP email |
| `04-northwind-duplicate.pdf` | **Gmail attachment** | same | duplicate | blocked + AP email |
| `05-northwind-new-order.pdf` | webhook | 0 issues | clean | written (re-test after the idempotent-upsert change) |
| a Markdown file | webhook | not a PDF | n/a | **HTTP 415** |

Measured: `Extract & validate` took 1.1-3.2 s per invoice. The clean-path `Route` run took 2.9 s.

Execution screenshots are in `screenshots/` (the review-approved run and an extract run).

**Not tested / not included:** a Google Drive trigger (it needs a separate Drive OAuth credential, which this sandbox doesn't have, so the Gmail and webhook entry points cover the same pattern); scanned/image-only PDFs through OCR (the build detects them and routes them to a human, but does not OCR them); multi-PDF emails (only the first PDF attachment is processed, as documented in the node).

## Import and configure

1. Import the three JSON files from `workflows/` (plus `../00-shared/workflows/portfolio-shared-error-handler.json`).
2. Create credentials: **Google Gemini (PaLM) API**, **Gmail OAuth2**, **Google Sheets OAuth2**, and select them on the Gemini, Gmail and Sheets nodes.
3. Create a Google Sheet with tabs `Invoices` and `Invoice Review Log` and the header rows used in the column mappings (or run `../00-shared/workflows/portfolio-setup-demo-spreadsheet-one-off.json`). Replace `YOUR_GOOGLE_SHEET_ID` in each Config / Sheets node.
4. Re-point the Execute Workflow nodes that show `SET_ID_OF: <name>` to the imported sub-workflows.
5. Set **Settings → Error workflow** to the shared error handler. Publish the sub-workflows first, then the intake.
6. Test: `curl -F "file=@sample-invoices/01-northwind-clean.pdf;type=application/pdf" http://localhost:5678/webhook/invoices/upload`
