# AI Support Ticket Automation (n8n)

An n8n workflow that receives support tickets from a web form, classifies them with an LLM, logs them to Google Sheets, alerts the team on Telegram when something is urgent, and emails the customer an AI-drafted acknowledgement.

![workflow canvas](docs/canvas.png)
<!-- Add: a canvas screenshot and a demo GIF/Loom link here -->

## What it does

1. **Webhook intake** (`POST /webhook/support-ticket`) accepts name, email, phone, WhatsApp, subject, message.
2. **Validation + honeypot**: rejects submissions with missing fields or a filled hidden `website` field (bot trap).
3. **Normalisation**: trims names, lowercases emails, adds a timestamp.
4. **AI classification** (Groq, `gpt-oss-20b`, temp 0): returns category, urgency, sentiment and a one-line summary as JSON.
5. **Safe parsing** (Code node): strips markdown fences, checks every value against an allow-list, and falls back to safe defaults if the model returns bad output.
6. **Ticket ID** generated as `TKT-YYYYMMDD-XXXX`, status set to `Open`.
7. **Logged to Google Sheets**, then the caller gets an immediate JSON response with the ticket ID.
8. **Escalation**: a Telegram alert fires if urgency is high, the category is complaint, or the AI step failed.
9. **Reply email** drafted by a second LLM (`gpt-oss-120b`) with tone rules per category, sent via Gmail. If drafting fails, a static acknowledgement template is sent instead.

## Design choices

- **Prompt-injection guard**: both prompts treat ticket text as untrusted data.
- **Fail-safe defaults**: bad AI output never breaks the flow; it routes to manual review.
- **Constrained replies**: the reply prompt forbids promising refunds, prices or policies.

## Stack

n8n, Groq (LLMs), Google Sheets, Telegram Bot API, Gmail

## Setup

1. Import `workflow.json` into n8n (Workflows → Import from file).
2. Create credentials: Groq API, Google Sheets OAuth2, Gmail OAuth2, Telegram bot (see `.env.example`).
3. Create a Google Sheet with columns: `Ticket_ID, Time, Name, Email, Whatsaap, Subject, Message, Category, urgency, Sentiment, Summary, Status`, then select it in the Sheets node.
4. Set your Telegram chat ID in the Telegram node and your recipient in the Gmail node.
5. Activate the workflow and test:

```bash
curl -X POST https://YOUR-N8N-HOST/webhook/support-ticket \
  -H "Content-Type: application/json" \
  -d '{"name":"Asha","email":"asha@example.com","subject":"Charged twice","message":"I was billed twice for my order today.","website":""}'
```

Expected response:

```json
{ "status": "success", "ticket_id": "TKT-20261201-AB12", "message": "Your ticket has been received. Please check your email." }
```

## Run n8n locally

```bash
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```
