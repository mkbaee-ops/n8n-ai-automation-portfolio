# Content repurposing pipeline: one URL, three channels, human approval, scheduled queue

> **Portfolio build (demo data).** Test sources: a public YouTube video (3Blue1Brown, "But what is a neural network?") and a Wikipedia article. Drafts went to a sandbox inbox and a demo Google Sheet. **Nothing was posted anywhere.** The "publisher" only writes a log line.

## The business problem

A team publishes one long video or article and then has to rewrite it by hand into a LinkedIn post, an X thread and a newsletter blurb. Each channel has different rules (length, hook, format). This pipeline gets the source text for free, writes all three with **separate prompts and schemas**, puts them in front of an editor who can tick, edit and schedule them in one form, and queues what was approved. A scheduler then "publishes" items when they come due (to a log, in this demo).

## Architecture

```mermaid
flowchart LR
  F[Form trigger] --> CFG
  W[Webhook 202] --> CFG[Config]
  CFG --> Y{YouTube link?}
  Y -- yes --> YT[[Get YouTube transcript]]
  Y -- no --> AR[[Get article text]]
  YT --> SR[Source ready<br/>same shape]
  AR --> SR
  SR --> EN{≥ 300 chars?}
  EN -- no --> NO[Email requester: unusable]
  EN -- yes --> L[LLM: LinkedIn<br/>+ schema] & X[LLM: X thread<br/>tweets ≤ 280] & N[LLM: Newsletter<br/>+ schema]
  L --> J[Merge by position]
  X --> J
  N --> J
  J --> A[Assemble + length check] --> E[Email drafts + link] --> WT[Wait: form<br/>tick channels, edit, pick time<br/>2-day timeout]
  WT --> OK{anything approved?}
  OK -- yes --> B[Build queue items] --> SO[Split Out] --> Q[(Content Queue<br/>upsert item_id)]
  OK -- no / timeout --> RJ[Log rejected / expired]
  S[Schedule every 5 min] --> RD[Read status=scheduled] --> DUE[Filter: due now] --> PL[(Publish Log)] --> MK[Mark published_log_only]
```

| Workflow | Nodes | Role |
|---|---|---|
| `Content Repurposing · URL to drafts to approval [MAIN]` | 28 | Intake, routing, 3 writers, approval, queue |
| `Content · Get YouTube transcript` | 8 | Free transcript; falls back to the description |
| `Content · Get article text` | 4 | Article paragraphs, same output shape |
| `Content Repurposing · Publish due items (schedule, log only)` | 5 | Scheduler, idempotent |
| `Portfolio · Shared error handler` (in `../00-shared`) | 4 | |
| **Total** | **49** | |

## How it flows

- **Intake:** `Repurpose form` (URL, audience, tone, publish date) or `Repurpose webhook` (`POST /webhook/content/repurpose`, answers **202** immediately). `Config` holds the batch id, sheet, reviewer inbox, brand, minimum source length and review timeout, and detects YouTube.
- **Sources (sub-workflows with one shared contract `{ok, source_type, source_quality, title, author, text}`):**
  - *YouTube:* `Get video id` → `Ask YouTube for caption tracks` (the public player endpoint the mobile app uses; no API key) → `Pick best caption track` (human English, then auto English, then any) → `Download captions` (parses JSON3 **or** timedtext XML) → `Return transcript`. No captions → `Return description only`, labelled `description_only`.
  - *Article:* `Download article` (15 s timeout, 3 tries) → `Extract article parts` (`article p, main p` with a fallback to all `<p>`, plus og:title and author) → `Return article`.
- **Guard:** `Enough text?` If fewer than 300 usable characters come back, the requester is emailed and no AI tokens are spent.
- **Three writers in parallel:** `Write LinkedIn post` (`{hook, body, cta, hashtags≤5}`), `Write X thread` (`{tweets: 3-8 items, maxLength 280}`), `Write newsletter section` (`{headline, intro, bullets 3-5, try_this, cta}`). Each has its own system prompt. All share the rules "only ideas from the source, no invented stats/quotes/clients". Every parser has `autoFix` with a second model. `Join the three drafts` (Merge, combine by position, 3 inputs) → `Assemble drafts` (formats each channel and counts tweets over 280).
- **Approval:** `Email drafts to reviewer` (all three drafts plus a red warning if any tweet is too long) → `Wait for approval`. The form has checkboxes for which channels to approve, **text areas pre-filled with each draft** (edit in place), a publish time and a note. It times out after 2 days. → `Anything approved?` → `Build queue items` (one item per ticked channel, using the **edited** text) → `One row per channel` → `Add to content queue` (upsert on `item_id`). Nothing approved or timed out → `Log rejected / expired`.
- **Publisher:** `Every 5 minutes` → `Read scheduled items` (status = scheduled) → `Due now?` (`scheduled_for <= now`) → `Write publish log` (upsert `item_id`, note "log only - no real post") → `Mark as published` (status `published_log_only`). A row can only be picked while it is still `scheduled`, so the job is idempotent.

## Engineering decisions

- **Normalise early.** Both extractors return the same shape, so everything after them is source-agnostic. Adding a podcast-RSS source would be one new sub-workflow.
- **One prompt and schema per channel**, not one mega-prompt. The X schema enforces `maxLength: 280` and the assembler still counts long tweets and flags them to the editor.
- **Human-in-the-loop with editing.** The editor approves per channel and can rewrite text in place. The queue stores the edited version, not the AI draft.
- **Fail cheap.** Unusable sources stop before any LLM call.
- **Idempotent scheduler and queue writes** (upserts keyed by `item_id`). This came out of a real duplicate-row bug: slow Sheets responses plus retries made plain `append` write rows 3 times elsewhere in this portfolio.
- **Free transcript method with an honest fallback.** The endpoint is unofficial (documented in a sticky note). In production you would swap in the YouTube Data API captions endpoint for your own videos, or a transcript provider.

## Test results (real runs, 2026-12-14)

| Test | Result |
|---|---|
| YouTube URL via webhook | transcript fetched in **0.7 s**: **18,430 characters**, `source_quality: transcript`. 3 drafts generated, **0 tweets over 280**. |
| Approval form | approved LinkedIn + X thread, edited the LinkedIn text, set the time → **2 rows** in Content Queue (`scheduled`) |
| Publisher, before due | read 2 scheduled rows, **0 due** (scheduled 02:00, run at 01:56 local) → nothing published |
| Publisher, after due | 2 rows → Publish Log, queue rows flipped to `published_log_only` (run took 4.2 s). Later runs read **0** scheduled rows (idempotent). |
| Wikipedia article via the **form** | article extracted → 3 drafts → reviewer approved nothing → logged as `rejected` |
| Second YouTube run (`youtu.be` short link) | newsletter-only approval → 1 queue row → published by the next due run |
| First test (before a fix) | captions came back as timedtext **XML**, not JSON3, so the parser got 0 chars → the **"source unusable" guard fired** and emailed the requester (no AI spend). The parser was fixed to handle both formats. |

Note: when a form-triggered run reaches the Wait form, n8n shows the approval form to the same browser session (multi-page form). The reviewer link in the email works for anyone else.

## Import and configure

1. Import `workflows/*.json` and the shared error handler. Credentials: Gemini, Gmail OAuth2, Google Sheets OAuth2.
2. Sheet tabs `Content Queue` and `Publish Log` (headers from the mappings). Replace `YOUR_GOOGLE_SHEET_ID`.
3. Re-point `SET_ID_OF:` sub-workflow references. Publish the sub-workflows, then main + publisher.
4. To really publish, replace `Write publish log` in the publisher with LinkedIn / X / ESP nodes. Keep `Mark as published` after them.
