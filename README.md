# n8n Workflows

My collection of [n8n](https://n8n.io) workflows: AI agents, RAG chatbots, Telegram and WhatsApp bots, restaurant operations and everyday automations, plus a Docker setup for self-hosting.

## Workflows

### AI agents and chatbots

| File | What it does | Main services |
|------|--------------|---------------|
| [Ai Agent Rag alnojoom](Ai%20Agent%20Rag%20alnojoom%20.json) | Website chat assistant for a recruitment office, answering from its live site API | OpenAI |
| [NourSceine](NourSceine.json) | Arabic Telegram sales assistant that saves leads and books calendar events | OpenAI, Telegram, Google Calendar, Sheets |
| [Telegram Assistant (text + voice)](Telegram%20Assistant%20%28text%20%2B%20voice%29.json) | Personal assistant that handles text and voice messages | OpenAI, Telegram |
| [Evolution API](evlotionn%20api.json) | WhatsApp auto-reply assistant | Evolution API, OpenAI |

### RAG (chat with documents)

| File | What it does | Main services |
|------|--------------|---------------|
| [RAG Chatbot (Drive files)](31-%20RAG%20Chatbot%20Accurate%20drive%20files%20.json) | Indexes Drive files and answers questions about quarterly financial reports | Google Drive, Pinecone, OpenAI |
| [RAG (CV assistant)](RAG.json) | Answers visitors in first person from CVs stored in Drive | Google Drive, Supabase, Gemini, OpenRouter |

### Restaurant

| File | What it does | Main services |
|------|--------------|---------------|
| [Ai Workflow](Ai%20Workflow.json) | Takes orders on Telegram, sends them to the kitchen, collects ratings and reviews | Telegram, OpenRouter, Gmail, data tables |
| [Restaurant Work](Restrunt%20Work.json) | Telegram assistant for orders and questions, backed by the restaurant's documents | Gemini, Supabase, Telegram, Sheets |
| [Restaurant Stock](Restrunt%20Stock.json) | Tracks stock, takes orders through a form and deducts ingredients | Telegram, Google Sheets |

### Automation

| File | What it does | Main services |
|------|--------------|---------------|
| [Jobs](jobs.json) | Searches job listings, finds contact emails, sends or drafts applications and reports daily | Jooble, Firecrawl, Gmail, data tables |

### [Complex workflows](complex-workflows/)

| File | What it does |
|------|--------------|
| [01 - AI Support Ticket Triage](complex-workflows/01%20-%20AI%20Support%20Ticket%20Triage.json) | Classifies tickets with AI; urgent replies wait for approval |
| [02 - Invoice Processing With Approval](complex-workflows/02%20-%20Invoice%20Processing%20With%20Approval.json) | Reads PDF invoices, skips duplicates, asks approval for large or inconsistent ones |
| [03 - WhatsApp Restaurant Ordering Agent](complex-workflows/03%20-%20WhatsApp%20Restaurant%20Ordering%20Agent.json) | Takes WhatsApp orders, prices them from the menu, notifies the kitchen |
| [04 - Website Uptime Monitor](complex-workflows/04%20-%20Website%20Uptime%20Monitor%20With%20Incidents.json) | Alerts on outages and recovery, sends a daily report |
| [05 - RSS To Social Content](complex-workflows/05%20-%20RSS%20To%20Social%20Content%20With%20Approval.json) | Drafts posts from RSS feeds and publishes after approval |

See the [complex workflows notes](complex-workflows/README.md) for what each one needs.

## Importing a workflow

1. In n8n, create a new workflow.
2. Open the menu and choose **Import from file**, then pick the `.json` file.
3. Connect your own credentials on the nodes that need them.
4. Replace any `YOUR_...` placeholders, and the sheet, folder, table and chat IDs, with your own.
5. Read the sticky notes on the canvas, if any, then test before activating.

API keys are not stored in this repository. `evlotionn api.json` needs `YOUR_EVOLUTION_API_KEY` and `jobs.json` needs `YOUR_JOOBLE_API_KEY` filled in.

## Self-hosting with Docker

The [`n8nwithdocker`](n8nwithdocker/) folder runs n8n with PostgreSQL and optional HTTPS through Caddy.

```bash
cd n8nwithdocker
cp .env.example .env    # then edit the values
docker compose up -d
```

Full instructions, including backups, are in its [README](n8nwithdocker/README.md).
