# n8n AI Automation Portfolio: 4 production-style workflows

> **Portfolio build (demo data).** Every company, customer, invoice and lead is fictional. Everything was built and tested on a local n8n 2.50.9 with Google Gemini (free tier), a sandbox Gmail account and a demo Google Sheet. No real customer was contacted, nothing was posted publicly, and no client results are claimed.

| # | Project | What it shows | Nodes* | Tested |
|---|---|---|---|---|
| 1 | [AI support desk agent](01-ai-support-desk-agent/) | RAG agent (in-memory vector store + Gemini embeddings) with an order-lookup tool; structured triage; auto-answer only when safe; human approval form with editable AI draft; per-urgency **SLA escalation**; ticket log; **eval harness with before/after numbers** ([EVAL.md](01-ai-support-desk-agent/EVAL.md)) | 81 | 9 live tickets (webhook + Gmail), HITL approve, SLA breach, 400; 2 × 32-case eval runs |
| 2 | [Invoice / document AI](02-invoice-document-ai/) | PDF → text → strict-schema AI extraction → **deterministic** validation (line math, totals, dates, required fields) → duplicate check → clean / review / duplicate routing; pre-filled review form | 40 | 5 sample PDFs + Gmail attachment: auto-booked, rejected, approved-with-corrections, 2 duplicates blocked, 415 |
| 3 | [Lead research agent](03-lead-research-agent/) | 3 triggers, 3-layer dedup, one-at-a-time loop with rate limiting and per-lead error isolation; **robots.txt-aware** fetcher reused as an agent tool; rubric scoring with evidence; Gmail **drafts only** | 56 | 14 leads submitted, 11 researched: 2 A-tier drafts, robots block, 3 fetch failures handled, dedup across runs |
| 4 | [Content repurposing pipeline](04-content-repurposing-pipeline/) | Free YouTube transcript / article text → 3 channel writers (separate prompts + schemas) → approve/edit/schedule form → content queue → scheduled "publisher" (log only) | 49 | 2 YouTube + 1 article runs, approve / reject, publisher before/after due, idempotent |

\*Nodes = all nodes in the project's main workflow + sub-workflows + the shared error handler, excluding sticky notes.

## Patterns used across all four

- **Main workflow + typed sub-workflows.** Inputs are declared with "Define Below", each sub-workflow is named and documented as a contract, sub-workflows double as **AI-agent tools**, and work is split by input shape (binary vs JSON).
- **Structured output everywhere AI is used.** Manual JSON Schemas (enums, nullable fields, length limits) with auto-fixing parsers backed by a second model.
- **AI proposes, rules decide.** Validation, routing and dedup are deterministic and explain themselves.
- **Human-in-the-loop** through n8n Wait forms that are **pre-filled with the AI output and editable**, with timeouts that escalate or expire visibly.
- **Error handling:** webhooks return 202/400/415 with a JSON body; per-node error outputs where one item must not kill a batch; retries on every network/AI node; one shared **Error Trigger** workflow (sheet + email).
- **Idempotent writes.** All sheet writes are upserts on a natural key. A real bug (slow Google Sheets responses + retries made `append` write each row 3 times) was found during testing and fixed across all projects.
- **Safety switches for demos:** outbound mail redirected to a sandbox inbox, Gmail drafts instead of sends, a publisher that only logs.
- **Every canvas has a Config node** and sticky notes per section.

## Repository layout

```
portfolio-n8n/
  00-shared/            shared error handler + one-off sheet setup
  01-ai-support-desk-agent/   README, EVAL.md, eval-set.json, eval CSVs, FAQ, workflows/, screenshots/
  02-invoice-document-ai/     README, sample-invoices/ (5 fictional PDFs), workflows/, screenshots/
  03-lead-research-agent/     README, demo-sites/ (fictional sites), workflows/, screenshots/
  04-content-repurposing-pipeline/  README, workflows/, screenshots/
```

## Importing

Workflow JSON files have credentials removed, the sheet id replaced with `YOUR_GOOGLE_SHEET_ID`, the reviewer inbox replaced with `reviewer@your-company.example`, and sub-workflow references shown as `SET_ID_OF: <workflow name>`. Import, attach your own Gemini / Gmail / Google Sheets credentials, re-point the sub-workflow references, publish the sub-workflows first, then the main workflows. Each project README has the exact steps and a test command.

## Honest limits

- Built on the Gemini **free tier**. `gemini-flash-lite-latest` was used everywhere after measuring `gemini-flash-latest` at about 2 minutes per call with a 20-request/day quota. Latency numbers include free-tier throttling.
- The YouTube transcript uses an unofficial public endpoint (documented). Google Drive and Google Sheets *trigger* nodes were not used because they need extra OAuth scopes the sandbox doesn't have; the README of each project says what replaced them.
- Every test number in these READMEs comes from executions on 2026-12-14. Sample sizes are small (for example, 32 eval cases × 2 runs) and are labelled as such.
