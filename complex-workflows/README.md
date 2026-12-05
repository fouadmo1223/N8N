# Complex workflows

Import any file in n8n (Workflows > Import from file). Each one has a "Setup notes" sticky note on the canvas.

| File | What it does | Needs |
|------|--------------|-------|
| 01 - AI Support Ticket Triage | Webhook tickets classified by AI, urgent replies wait for approval | OpenAI, Telegram, Gmail, data table |
| 02 - Invoice Processing With Approval | Reads PDF invoices from Gmail, validates, skips duplicates, approval above a limit | Gmail, OpenAI, Telegram, Sheets, data table |
| 03 - WhatsApp Restaurant Ordering Agent | Takes orders on WhatsApp, prices them from the menu, notifies the kitchen | Evolution API, OpenAI, Telegram, data tables |
| 04 - Website Uptime Monitor With Incidents | Alerts on down/recovery only, plus a daily report | Telegram, data table |
| 05 - RSS To Social Content With Approval | Drafts posts from RSS and publishes after approval | OpenAI, Telegram, Sheets |

Replace every `YOUR_...` value and connect your own credentials before activating.
