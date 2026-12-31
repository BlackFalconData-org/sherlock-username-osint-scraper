# Sherlock Username Search

Run a Sherlock-style username search across hundreds of social media, forum and developer sites. Get the public profile URL and an evidence score from 0 to 1 for each match, plus a summary per username. A matching username does not prove identity. Unofficial: not affiliated with the Sherlock project.

**[Sherlock Username Search on Apify →](https://apify.com/blackfalcondata/sherlock-username-osint-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Result cap** — Choose how many profiles to return. Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare profiles across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured profiles from public websites on a schedule. Export to CSV, JSON, or directly to your database.

**Market research**
Monitor profiles, track trends, and analyze market dynamics with structured, deduplicated data from public websites.

**AI / LLM training data**
Structured JSON per profile is ready for RAG pipelines, embeddings, and agent workflows.

---

## Quick start

```json
{
  "usernames": [
    "torvalds"
  ],
  "topSites": 100
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `maxResults` | integer | `0` | Maximum profile records to return across all usernames, including checked-but-not-found records when requested. 0 = unlimited. Unbilled per-username dossiers are additional rows. The search stops when this limit is reached. |
| `usernames` | array | — | One or more usernames to search for across sites. |
| `topSites` | integer | `500` | Select this many top-ranked site entries per username. Unavailable or username-incompatible sites are skipped; related sites can also be checked. The dossier reports the actual number checked. Lower is faster and cheaper. |
| `sites` | array | — | Restrict the search to specific site names (case-insensitive). Related sites can also be checked, such as GitHub Gist when selecting GitHub. Leave empty to use the broader site selection. |
| `tags` | array | — | Only check sites tagged with these categories (e.g. coding, gaming, music). |
| `excludeTags` | array | — | Skip sites tagged with these categories. |
| `minConfidence` | number | `0` | Only return found matches at or above this evidence score (0–1). It measures confidence in account presence, not whether accounts belong to the same person. Leave at 0 to include weak matches; requested not-found checks are not filtered by this score. |
| `extractData` | boolean | `true` | Pull profile details (display name, bio, location, avatar, linked accounts) from each match when available. |
| `includeNotFound` | boolean | `false` | Also return not-found profile records for completed checks. These records are never billed and do not count as found profiles. Blocked or inconclusive checks are not proof of absence. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each output record instead of including them. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token from @BotFather. Required for Telegram notifications of profiles found in this run. |
| `telegramChatId` | string | — | Chat ID (from @userinfobot) or channel ID (starts with -100). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord channel webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. Slack App → Incoming Webhooks → Add New Webhook. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API access token from Meta Business Manager. The recipient must have messaged your business number within the last 24 hours. |
| `whatsappTo` | string | — | Recipient phone number in E.164 format without + (e.g. "33612345678"). Recipient must have messaged your business number within the last 24 hours. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Compatible with n8n, Make, Zapier, and custom HTTP backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom HTTP headers for the webhook POST (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

The full schema lists 19 fields. Output depends on your settings and the data available for each profile.

- `recordType`
- `username`
- `siteName`
- `profileUrl`
- `siteMainUrl`
- `status`
- `httpStatus`
- `rank`
- `tags`
- `confidence`
- `verifiedBy`
- `detectionMethod`
- `fullName`
- `bio`
- `location`
- `image`
- `extractedIds`
- `foundAt`
- `scanComplete`

---

## Sample output

One object per profile. Example record:

```json
{
  "recordType": "profile",
  "username": "torvalds",
  "siteName": "GitHub",
  "profileUrl": "https://github.com/torvalds",
  "siteMainUrl": "https://www.github.com/",
  "status": "found",
  "httpStatus": 200,
  "rank": 10,
  "tags": [
    "coding"
  ],
  "confidence": 0.88,
  "verifiedBy": [
    "engine-a",
    "engine-b"
  ],
  "detectionMethod": "status_code"
}
```

*Truncated — this record has 18 fields. See Output fields for the complete list.*

**[Try Sherlock Username Search now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/sherlock-username-osint-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.00005 |
| Profile Found | $0.0014 |

See the [actor on Apify](https://apify.com/blackfalcondata/sherlock-username-osint-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Username Search & Checker](https://apify.com/blackfalcondata/username-osint-scraper?fpr=1h3gvi) — Public profiles for a username across many sites

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Sherlock Username Search](https://apify.com/blackfalcondata/sherlock-username-osint-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
