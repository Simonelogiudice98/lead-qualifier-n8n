# Lead Qualifier — N8N Workflow

An automated lead qualification workflow built with N8N. Receives lead data via webhook, evaluates the contact's role, and returns a prioritized response in real time.

## How It Works

```
Webhook (POST) → If [role = CEO?] → Edit Fields (qualified / not qualified) → Merge → Respond to Webhook
```

1. **Webhook** — Receives a POST request with lead data (e.g. `{ "ruolo": "CEO" }`)
2. **If** — Checks two conditions (AND):
   - `ruolo` field is not empty
   - `ruolo` contains "CEO"
3. **Edit Fields (true branch)** — Tags the lead as high priority: `"Lead qualificato - alta priorità"` → `"Contattare entro 24 ore"`
4. **Edit Fields (false branch)** — Tags the lead as low priority: `"Lead non qualificato"` → `"Inserire in nurturing automatico"`
5. **Merge** — Reunites both branches into a single output
6. **Respond to Webhook** — Returns the result as JSON to the caller

## Example Request

```bash
curl -X POST https://your-n8n-instance/webhook/aaf300f9-22b2-4605-bc7a-3a5f97a9d04a \
  -H "Content-Type: application/json" \
  -d '{"ruolo": "CEO"}'
```

## Example Response

**Qualified lead (CEO):**
```json
{
  "status": "Lead qualificato - alta priorità",
  "messaggio": "Contattare entro 24 ore"
}
```

**Unqualified lead:**
```json
{
  "status": "Lead non qualificato",
  "messaggio": "Inserire in nurturing automatico"
}
```

## Tech Stack

- [N8N](https://n8n.io) — workflow automation
- Webhook trigger (HTTP POST)
- Conditional logic (If node)
- JSON response

## Setup

1. Import `Lead_qualifier.json` into your N8N instance
2. Activate the workflow
3. Copy the webhook URL and use it as your POST endpoint

## Possible Extensions

- Add an AI node (e.g. Claude) to evaluate the role semantically instead of exact string matching
- Connect to a CRM (HubSpot, Salesforce) to automatically create or update contacts
- Send a Slack/email notification for high-priority leads
- Log all executions to a Google Sheet or database
