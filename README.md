# n8n-chatwoot-inbound-router

Scheduled workflow that reads active leads from **Bitrix24 CRM**, cross-references them with Chatwoot contact data, and routes inbound conversations to the correct pipeline stage.

## How it works

1. **Schedule Trigger** — runs on a set interval
2. Reads leads and contacts from a Bitrix24 funnel stage via API
3. Extracts WhatsApp numbers from Bitrix custom fields
4. Loops through each contact and matches them to Chatwoot conversations
5. Routes / updates conversations based on CRM data

## Stack

- [n8n](https://n8n.io) — workflow automation
- [Bitrix24](https://bitrix24.com) — CRM
- [Chatwoot](https://chatwoot.com) — customer support / WhatsApp messaging
- JavaScript (Code nodes)

## Setup

1. Import workflow.json into your n8n instance
2. Set your credentials:
   - Bitrix24 API endpoint and token
   - YOUR_CHATWOOT_INSTANCE → your Chatwoot URL
   - YOUR_CHATWOOT_API_TOKEN → your Chatwoot API token
3. Activate the workflow