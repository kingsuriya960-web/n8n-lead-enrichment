# Setup & Credential Guide: n8n Automated Lead Enrichment & ICP Scoring Workflow

This document details all required API keys, environment variables, and authentication configurations needed to run this n8n automation.

## 🗝️ Required Credentials

| Service / API | Environment Variable / Credential Name | Description |
| :--- | :--- | :--- |
| **CLEARBIT** | `CLEARBIT_API_KEY` | Clearbit API key for person & company enrichment. |
| **HUBSPOT** | `HUBSPOT_ACCESS_TOKEN` | HubSpot token for contact upsert. |
| **SLACK** | `SLACK_BOT_TOKEN` | Slack token for Tier A alert notifications. |

---

## ⚙️ Step-by-Step Configuration

1. **Create API Keys**: Obtain credentials for each service listed above.
2. **Add Credentials in n8n**:
   - Go to **Credentials** in n8n.
   - Add new credentials matching the service types.
3. **Testing**:
   - Execute each node individually to verify payload responses.
   - Trigger the workflow via test payload.
