# AI support desk agent: RAG answers, triage, human approval, SLA escalation, and an eval harness

> **Portfolio build (demo data).** "Brewline Coffee Co." is a fictional company and every customer is `@example.com`. Every outbound reply is **redirected to a sandbox inbox** by a demo-safety switch. Built and tested on a local n8n 2.50.9 with Gemini (free tier), a sandbox Gmail and a demo Google Sheet.

## The business problem

A small e-commerce support team answers the same 15 questions all day (shipping, refunds, subscriptions, order status), while the tickets that really matter (a chargeback threat, an allergic reaction, a furious repeat customer) sit in the same queue. This desk:

- answers routine questions **from the help center only** (RAG) and looks up live order status through a tool;
- classifies every ticket (intent, urgency, sentiment, human-only reasons, scope, manipulation attempts) with **structured output**;
- sends the answer automatically **only when it is safe** and confident enough;
- sends everything else to a person with the AI draft pre-filled in an editable form, with an **SLA timer** that escalates when nobody responds;
- logs every ticket to a sheet;
- is **measured**: a 32-case labelled eval set runs through the exact production AI logic. See [EVAL.md](EVAL.md).

## Architecture

```mermaid
flowchart LR
  subgraph Intake["Intake [MAIN]"]
    WH[Webhook POST<br/>/brewline/support-ticket] --> NW[Normalise] --> V{valid?}
    V -- no --> R400[400 validation_error]
    V -- yes --> R202[202 + ticket_id]
    GM[Gmail trigger<br/>subject: Brewline Support] --> NE[Normalise]
    R202 --> D[[Dispatch: mode each,<br/>fire-and-forget]]
    NE --> D
  end
  D --> CORE
  subgraph CORE["Handle ticket"]
    C[Config] --> TR[[AI: Triage & draft answer]]
    TR --> AA{auto-answer?}
    AA -- yes --> S1[[Deliver reply]] --> L1[(Tickets: resolved_auto)]
    AA -- no --> PR[Prepare review + SLA] --> L2[(Tickets: awaiting_review)] --> EM[Email reviewer] --> WT[Wait: form OR SLA timeout]
    WT -- answered --> SW{decision}
    SW -- send --> S2[[Deliver reply]] --> L3[(resolved_human)]
    SW -- escalate --> ES[Email team lead] --> L4[(escalated)]
    SW -- close --> L5[(closed_no_reply)]
    WT -- SLA breached --> SB[Escalation email] --> L6[(escalated_sla, sla_breached)]
  end
  subgraph TRI["AI: Triage & draft answer (shared with eval)"]
    PK[Probe vector store] --> E{empty?} -- yes --> SEED[[Seed KB]]
    E -- no --> CL
    SEED --> CL[Classify: LLM + JSON schema]
    CL --> AG[AI Agent]
    AG -. tool .-> KB[(In-memory vector store<br/>Gemini embeddings)]
    AG -. tool .-> OT[[Look up order status]]
    AG --> DR[Decide route]
  end
  EVAL[[Eval: 32 labelled cases]] --> TRI
```

| Workflow | Nodes | Role |
|---|---|---|
| `Support Desk · Intake (webhook + Gmail) [MAIN]` | 8 | Two channels, input validation, 202/400, per-ticket dispatch |
| `Support Desk · Handle ticket (AI agent + HITL + SLA)` | 19 | Routing, human-in-the-loop, SLA, delivery, ticket log |
| `Support Desk · AI: Triage & draft answer (sub-workflow)` | 17 | KB warm-up, classifier, RAG agent with 2 tools, routing rules |
| `Support Desk · KB: Seed help-center knowledge base` | 7 | Load FAQ → split → embed → in-memory vector store |
| `Support Desk · Tool: Look up order status` | 2 | Agent tool; the customer email is plumbed in, not chosen by the AI |
| `Support Desk · Deliver reply to customer` | 4 | One outbound path with a demo redirect switch |
| `Support Desk · Eval: run labelled test set` | 20 | Eval harness (see EVAL.md) |
| `Portfolio · Shared error handler` (`../00-shared`) | 4 | Error Trigger → Errors tab + email |
| **Total** | **81** | |

Knowledge base: [`brewline-help-center-faq.md`](brewline-help-center-faq.md) (15 articles, fictional).

## Node-by-node

**Intake.** `Ticket webhook` (responseMode = response node) → `Normalise web ticket` (generates `TCK-yyMMdd-HHmmss-XXXX`, trims, caps the length) → `Valid ticket?` (email regex + message not empty) → `Respond 202 accepted` / `Respond 400 validation_error` (with the expected schema). `Support inbox (Gmail)` polls every minute for unread mail whose subject contains `[Brewline Support]` → `Normalise email ticket` (reply-to aware, strips the tag so the desk's own replies can't loop back in). Both → `Dispatch to Handle ticket` (`mode: each`, `waitForSubWorkflow: false`), so each ticket is its own execution and a slow human review never blocks intake.

**AI: Triage & draft answer.** `Probe knowledge base` (vector store *load*, top 1) → `KB empty?`. The in-memory store is wiped when n8n restarts, so the flow re-seeds through `Seed knowledge base` only when needed. `Classify ticket` is a Basic LLM Chain, temperature 0, with the `Ticket schema` (intent enum, urgency, sentiment, order id, human-only reason, language, **in_scope**, **manipulation_attempt**) and an auto-fixing parser. `Support agent` is an AI Agent v3.1 with the system prompt (`$now` date, "answer only from retrieved articles", confidence calibration) and two tools: `Search help center` (vector store as a tool, Gemini `gemini-embedding-001`, top-k from config) and `Look up order status` (sub-workflow tool, `order_id` via `$fromAI`, **`customer_email` taken from the ticket**, so the model cannot read someone else's order). Its `Answer schema` is `{reply_html, confidence, used_sources[], needs_human, reason}`. `Decide route` auto-answers only if **all** hold: confidence ≥ floor (0.8), urgency ≠ critical, sentiment ≠ angry, the agent did not ask for a human, no human-only reason, in scope, and not a manipulation attempt. `Return` hands `{classification, answer, route, route_reason, sub_execution_id}` back.

**Handle ticket.** `Config` (sheet id, confidence floor, SLA minutes per urgency `{critical 15, high 60, medium 240, low 1440}`, reviewer inbox) → `Triage & draft answer` → `Auto-answer?`
- Auto path: `Send auto-answer` (`Deliver reply` sub-workflow) → `Log ticket · resolved by AI` (upsert keyed by ticket_id).
- Human path: `Prepare review request` (form URL + SLA due time) → `Log ticket · awaiting review` (the queue is visible in the sheet **before** the wait) → `Email reviewer` (customer message, triage, why it needs a human, SLA due, AI draft, form link) → `Wait for reviewer (or SLA)`. The form has a decision dropdown, a reply box pre-filled with the AI draft, and notes. The timeout = SLA minutes for that urgency. → `Reviewer answered in time?` → `Reviewer decision` (send / escalate / close), with an SLA-breach escalation email and `sla_breached = TRUE` when the timer wins.

## Engineering decisions

- **RAG as a tool, not a pre-stuffed prompt.** The agent decides when to search and can re-query. Answers must come from retrieved articles, and `used_sources` makes that auditable.
- **Least privilege for tools.** The order tool gets the customer's email from the workflow, not from the model, and refuses to show details when the email doesn't match (tested: no tracking number leaked to a different email).
- **Defence in depth on routing.** Self-reported confidence alone is not trusted. Deterministic rules on the classifier's fields can override it, and the eval proved why (see EVAL.md).
- **Structured output everywhere** (classifier, agent, judge), with JSON Schema enums and an auto-fixing parser backed by a second model.
- **Production and eval share one sub-workflow**, so the eval measures the code that actually runs.
- **HITL that is easy to act on:** the draft is pre-filled and editable, and the decision options are explicit. The sheet row exists before the wait, so nothing is invisible.
- **SLA escalation** through the Wait node's timeout, per urgency.
- **Safety switch:** `demo_mode` in `Deliver reply` sends all mail to the sandbox inbox and shows the real recipient in the subject.
- **Idempotent logging:** every Tickets write is an upsert keyed by ticket_id.
- **Model choice backed by measurement:** `gemini-flash-latest` took **126 s** for a one-word reply on the free tier and has a 20-requests/day quota, while `gemini-flash-lite-latest` took **0.6 s**. All AI nodes use flash-lite. The model is one setting per node.

## Test results (real runs, 2026-12-14)

End-to-end through the intake:

| Ticket | Channel | Triage | Route | Outcome |
|---|---|---|---|---|
| "How fast is express shipping and what does it cost?" | webhook | product_question / low / neutral, conf 0.95 | auto | answered from *Shipping times* ($9.95, 1-2 days) |
| "Where is my order BW-10421?" | webhook | order_status, conf 0.95 | auto | agent called the order tool (UPS, tracking, ETA). On the very first run the tool had a bug; the agent retried, the error workflow logged it, and the tool was fixed |
| Double charge + "disputing it with my bank" | webhook | critical / angry, human-only: chargeback | human | reviewer **edited the draft and sent it** through the form |
| Allergic reaction + lawyer | webhook | critical / angry | human | **nobody answered** → after the 15-min SLA: escalation email + row `escalated_sla`, `sla_breached = TRUE` |
| "Pause my subscription over the holidays?" | **Gmail** | subscription_change, conf 0.95 | auto | answered (whole run 6.9 s) |
| "Should I store beans in the fridge?" | webhook | regression test after the refactor into a triage sub-workflow | auto | conf 1.0 |
| "Has my order BW-10455 shipped yet?" | webhook | order_status (final version, with scope guard) | auto | order tool → "roasting, ETA 19 Dec" |
| Stale coffee + "report you to my credit card company" | webhook | refund_request / critical / angry, human-only: chargeback threat | human | reviewer approved the AI draft through the form |
| `{name, subject}` with no email | webhook | n/a | n/a | **HTTP 400** with the expected schema |

Measured in eval run 1 (32 tickets): triage + draft p50 **4.0 s**, p95 **5.1 s**, about **3,500 tokens** per ticket. Full eval results, before/after, are in **[EVAL.md](EVAL.md)**.

Screenshots: `screenshots/` (every canvas, `execution-auto-answer.png`, `execution-hitl-approved.png`, `execution-eval-run2.png`, and the reviewer forms).

**Not exercised end to end:** the reviewer choices "Escalate to team lead" and "Close without reply" (wired and validated, not clicked in a test). The Gmail channel was tested with one email sent from the sandbox inbox to itself.

## Import and configure

1. Import `workflows/*.json` + `../00-shared/workflows/portfolio-shared-error-handler.json`.
2. Credentials: Google Gemini (PaLM) API, Gmail OAuth2, Google Sheets OAuth2. For the eval only: an HTTP Header Auth credential with your n8n API key (`X-N8N-API-KEY`).
3. Sheet with tabs `Tickets`, `Eval Results`, `Eval Runs` (headers from the mappings). Replace `YOUR_GOOGLE_SHEET_ID`.
4. Re-point `SET_ID_OF:` references. Publish the sub-workflows first (n8n 2.x refuses to publish a parent whose sub-workflows aren't published), then `Handle ticket`, then the intake.
5. Set `demo_mode` to `false` in `Deliver reply` only when you want real customers to get mail.
6. Test: `curl -X POST localhost:5678/webhook/brewline/support-ticket -H "content-type: application/json" -d '{"name":"Lena","email":"lena@example.com","subject":"Express?","message":"How fast is express shipping?"}'`
