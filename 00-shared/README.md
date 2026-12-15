# Shared pieces

> Portfolio build (demo data).

| Workflow | Nodes | What it does |
|---|---|---|
| `Portfolio · Shared error handler` | 4 | **Error Trigger** → builds a clean alert (workflow, failing node, message, link to the execution; no stack trace) → **upserts** it into the `Errors` tab keyed by execution URL (so a retried write can't create duplicates) → emails the ops inbox. The email node continues on error, so a Gmail outage still leaves the sheet row. Every portfolio workflow has it set as its **Settings → Error workflow**. |
| `Portfolio · Setup demo spreadsheet (one-off)` | 5 | Creates the demo Google Sheet with every tab and writes the header rows through the Sheets API (HTTP Request using the Sheets OAuth credential). Run once. |

## Tested

- A real bug during development (a Code node returning the wrong shape in the order-lookup tool) fired the handler: the row and the email arrived with the exact node and message.
- A deliberate `Stop and Error` test workflow fired it on purpose.
- **Bug found:** with node-level `retryOnFail` on a plain Sheets `append`, slow Google Sheets responses produced **3 identical rows per error**. One execution, one item, three rows: the API call was retried after the write had already landed. The fix was to make the write idempotent (`appendOrUpdate` keyed by `execution_url`). The same fix was applied to every append across the portfolio, and a re-test produced exactly one row.

## Tabs in the demo spreadsheet

`Tickets`, `Invoices`, `Invoice Review Log`, `Leads CRM`, `Content Queue`, `Publish Log`, `Errors`, `Eval Results`, `Eval Runs`.
