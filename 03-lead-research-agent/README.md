# Lead research agent: research, score, draft (never send)

> **Portfolio build (demo data).** All leads and contacts are fictional (`@example.com`). The "company websites" are small fictional sites served locally from `demo-sites/` (Harbor & Pine Catering, Maple Lane Dental, Tidewater Bike Repair, Quiet Pixel, Private Co) plus public scraping-sandbox sites (`books.toscrape.com`, `scrapethissite.com`, `example.com`). Emails are saved as **Gmail drafts in a sandbox account only**. Nothing is sent.

## The business problem

Sales teams waste hours opening every inbound lead's website to decide whether it is worth a personal email. This agent does the first pass. It reads the lead's site (politely: it respects robots.txt, with timeouts and retries), scores fit against a **written rubric** with evidence for every point, and drafts a specific first email for the good fits only. A human still presses Send.

## Architecture

```mermaid
flowchart LR
  F[Form trigger] --> N[Normalise]
  W[Webhook batch<br/>202/400] --> N
  S[Hourly schedule<br/>CRM rows status=new] --> CFG
  N --> SP[Split leads] --> C[Clean + valid email/site] --> D1[Remove in-batch duplicates]
  D1 --> CMP[Compare Datasets<br/>vs finished CRM rows]
  D1 --> RC[Read CRM] --> FL[Only finished leads] --> CMP
  CMP -- new only --> CFG[Config] --> Q[CRM upsert: queued] --> LOOP{{One lead at a time}}
  LOOP --> R[[Research, score & draft<br/>sub-workflow]]
  R -- ok --> P[Pause 4 s<br/>rate limit] --> LOOP
  R -- error output --> E[CRM: error] --> LOOP
  subgraph R1["Research, score & draft ONE lead"]
    H[[Fetch homepage]] --> OK{fetched?}
    OK -- no --> CF[CRM: fetch_failed / blocked_by_robots]
    OK -- yes --> AG[AI agent: rubric scoring<br/>tool = Fetch web page<br/>strict JSON + auto-fix]
    AG --> G{score ≥ 60?}
    G -- yes --> EM[LLM: first email<br/>structured subject/body] --> DR[Gmail DRAFT] --> CR[CRM: draft_ready]
    G -- no --> NF[CRM: not_a_fit]
  end
  subgraph T["Tool: Fetch web page (robots-aware)"]
    RB[GET /robots.txt] --> RR[Check rules] --> AL{allowed?}
    AL -- yes --> PG[GET page<br/>10 s, 3 tries] --> HX[HTML extract] --> RET[Return page]
    AL -- no --> BL[Return blocked]
  end
```

| Workflow | Nodes | Role |
|---|---|---|
| `Lead Research · Intake, dedup & batch [MAIN]` | 24 | 3 triggers, validation, dedup, batching, rate limit, per-lead error capture |
| `Lead Research · Research, score & draft one lead` | 17 | Agent scoring, email writing, Gmail draft, CRM upserts |
| `Lead Research · Tool: Fetch web page (robots-aware)` | 11 | Used by the main flow **and** as the agent's tool |
| `Portfolio · Shared error handler` (in `../00-shared`) | 4 | |
| **Total** | **56** | |

## How it flows

1. **Three ways in.** `New lead form` (n8n Form), `Batch webhook` (`POST /webhook/leads/batch {leads:[...]}` → **202**, or **400** with the expected schema), and `Hourly CRM check` (a person adds a row with `status = new` to the CRM sheet).
2. **Clean and dedup.** `Split leads` → `Clean lead` (lower-case email, trim) → `Valid email + website` (Filter) → `Remove in-batch duplicates` (native node, by email) → `Compare Datasets` against CRM rows that are already finished (`draft_ready / not_a_fit / blocked_by_robots / fetch_failed`). Leads in `queued` or `error` are **retried**, not skipped.
3. **Queue and loop.** `CRM · queued` upsert → `One lead at a time` (Loop Over Items, batch 1) → `Research, score & draft`, with its **error output wired** to `CRM · error`, so one bad lead never stops the batch → `Pause (rate limit)` 4 s (Gemini free tier).
4. **Research (sub-workflow).** `Fetch homepage` calls the robots-aware fetcher: `Read robots.txt` (8 s, 2 tries, missing = allowed), then `Check robots rules` (Code: user-agent groups, longest-prefix Allow/Disallow), then `Fetch page` (10 s timeout, 3 tries 5 s apart, max 3 redirects, honest bot User-Agent), then `Extract readable content` (title, meta description, headings, body text without nav/footer/scripts, max 3,000 chars).
5. **Score.** `Score lead against rubric` (AI Agent v3.1, max 6 iterations). It gets the homepage in the prompt, plus the **same fetch sub-workflow as a tool** so it can open `/about` or `/services` when the homepage is thin (at most 2 extra pages, which the tool description states). Output parser: score 0-100, tier A-D, per-criterion `{points, max, evidence}`, reasons, recommended angle, disqualifiers, pages used. Rubric: business model 25 · manual-work signals 25 · size fit 15 · digital maturity 15 · reachability 10 · evidence quality 10, with hard disqualifiers (parked, under construction, blocked).
6. **Draft.** If the score is ≥ `min_fit_score` (60, set in Config), `Write first email` (its own prompt + `{subject, body}` schema, 70-120 words, must reference something real from the site, no invented numbers) → `Save Gmail draft` (resource *draft*, never *send*) → `CRM · draft ready` with the draft id.
7. **CRM.** Every outcome is an **upsert keyed by email**: status, score, tier, rubric JSON, reasons, angle, subject, draft id, robots flag, pages fetched, error.

## Engineering decisions

- **Robots.txt and rate limits by design.** The fetcher checks robots first, sends a self-identifying User-Agent, uses short timeouts and a bounded number of retries, and the main loop processes leads one at a time with a pause between them.
- **One fetcher, two callers.** The robots-aware fetch is a typed sub-workflow (`url` → page object) used by the deterministic flow and exposed to the agent as a tool (`$fromAI('url')`). The politeness rules can't be bypassed by the model.
- **The agent shows its evidence.** The rubric is in the system prompt and the structured output demands evidence per criterion, so a salesperson can check *why* a lead scored 90.
- **Draft, never send.** Gmail `draft:create` only. The send decision stays with a person.
- **Dedup in three layers:** within the batch (Remove Duplicates), across runs (Compare Datasets vs the CRM), and the CRM itself is keyed by email (upsert).
- **Failure isolation.** The Execute Workflow node uses `continueErrorOutput`, so a failing lead is logged as `error` and the loop continues. The shared Error Trigger catches anything else.

## Test results (real runs, 2026-12-14)

**Batch 1 (webhook, 7 leads):** 1 dropped by validation (`not-an-email`), 1 in-batch duplicate removed (`Amelia.Stone@` vs `amelia.stone@`), 5 researched: `books.toscrape.com` 50 (C, not a fit: a scraping sandbox), `scrapethissite.com` 20 (D), `example.com` 0 (D, placeholder). The 2 httpbin.org leads came back `fetch_failed` because httpbin.org did not answer at the time (both retried 3x, logged, batch continued). Batch run: 63 s.

**Batch 2 (webhook, 5 leads, local fictional sites):** `Books to Scrape` skipped as already finished (CRM dedup). Harbor & Pine Catering scored **90 (A)** → Gmail draft created. Private Co → `blocked_by_robots` (its path is `Disallow`ed in `demo-sites/robots.txt`). Quiet Pixel ("Coming soon") 10 (D). Offline Ltd (nothing listening on the port) → `fetch_failed` after retries. Batch run: 85 s.

**Form trigger:** Maple Lane Dental scored **75 (A)** → draft created. **Sheet-row trigger:** Tidewater Bike Repair (row added with `status=new`, schedule temporarily set to every minute for the test, then set back to hourly) scored 10 (D, too little evidence on the site).

Per-lead research + scoring + draft: **12-15 s** (3 measured runs: 14.7 s, 14.7 s, 12.4 s).

Example agent output (Harbor & Pine): every criterion had evidence, e.g. *manual_work_signals 25/25: "Quote requests pile up in December and office manager Jenna replies to every request personally… 2-3 business days."* Draft subject: *"Handling Harbor & Pine quote requests"*.

**Bugs found and fixed in testing:** the HTML extractor read `body`, but a full-response HTTP node puts the page in `data` (fixed; the error workflow logged each failure). A first test against port 8765 hit another local app. That run was cancelled, and the demo sites were moved to a free port (8791).

**Not covered:** a Google Sheets *trigger* node (it needs a separate Drive-scoped OAuth credential), so the sheet path is a schedule plus filtered read instead.

## Import and configure

1. Import `workflows/*.json` and the shared error handler. Credentials: Gemini, Gmail OAuth2 (for drafts), Google Sheets OAuth2.
2. Sheet tab `Leads CRM` with the header row from the CRM nodes. Replace `YOUR_GOOGLE_SHEET_ID`.
3. Re-point `SET_ID_OF:` references (Execute Workflow nodes and the agent's `Fetch company web page` tool) to the imported sub-workflows.
4. Adjust `Config`: `min_fit_score`, `sender_name`, `sender_offer`, `pause_seconds_between_leads`.
5. To replay the demo sites: `py -m http.server 8791 --bind 127.0.0.1` inside `demo-sites/`, then POST leads that point to `http://127.0.0.1:8791/harborpine/index.html` and similar.
