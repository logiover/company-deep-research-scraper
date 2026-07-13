# Company Deep Research Scraper — AI Company Intelligence & Enrichment API (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/company-deep-research-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/company-deep-research-scraper)
[![No login](https://img.shields.io/badge/No%20login-required-2ea44f)](https://apify.com/logiover/company-deep-research-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/company-deep-research-scraper)
[![MCP ready](https://img.shields.io/badge/MCP-agent%20ready-000000)](https://apify.com/logiover/company-deep-research-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/company-deep-research-scraper)

> ### ▶️ [**Run the Company Deep Research Scraper on Apify →**](https://apify.com/logiover/company-deep-research-scraper)
> Turn a company name or domain into a complete, structured **intelligence dossier** — tech stack, socials, contacts, firmographics, news and competitors — in one run. **No API key, no login, no headless browser.**

**Company Deep Research Scraper** turns a **company name or domain into a complete, structured intelligence dossier** in a single Actor run. Give it `stripe.com` (or just `"Stripe"`) and get back a clean JSON record with **website meta, tech-stack fingerprint, social profiles, contact emails & phones, SEO basics, recent news signals, competitor domains, firmographics (founded year, employee range, industry, HQ) and RSS/blog feeds** — aggregated from the company's own public homepage plus keyless public sources. **Batch up to 500 companies per run. No API key, no login.** It is the unofficial **company enrichment API alternative** for AI agents, sales / rev-tech, CRM enrichment and market mapping — one call replaces five separate scrapers.

Every company becomes one row — a **~40-field dossier** — that you can **export to CSV, JSON, JSONL, Excel or XML**, feed straight into an LLM prompt or vector DB, or push to a CRM. Three modes cover every input shape: enrich a **batch of domains**, resolve a list of **company names → website → dossier**, or run a **deep single dossier** for one company. The output schema is identical across all three.

---

## ✨ What you get

One row per company — a complete ~40-field dossier. Key fields:

| Field | Description |
|---|---|
| `input` | The original name/domain you passed |
| `resolvedDomain` / `websiteUrl` | Canonical domain and final website URL (after redirects) |
| `companyName` / `title` / `description` | Company name, page title, meta/OG description |
| `logo` / `favicon` | Logo image URL and favicon URL |
| `languages` / `ogType` | Detected page languages; Open Graph type |
| `techStack` / `categories` | Detected technologies and tech categories |
| `socials` | Array of `{ platform, url }` social profile objects |
| `emails` / `phones` | Contact emails and phone numbers (junk filtered) |
| `linkedinUrl` / `twitterUrl` / `githubUrl` | Direct social URLs (flattened for easy filtering) |
| `facebookUrl` / `instagramUrl` / `youtubeUrl` | Direct social URLs |
| `employeesRange` / `foundedYear` | Employee-count range and founding year (firmographics) |
| `industry` / `country` / `city` | Firmographics (industry, HQ country and city) |
| `seoTitleTag` / `seoMetaDescription` / `seoHeadings` | SEO title, meta description, H1/H2 headings |
| `robotsTxt` / `sitemapUrls` | Raw `robots.txt` and discovered sitemaps |
| `news` | Array of `{ title, url, publishedAt, source }` recent news items |
| `competitors` | Competitor / alternative domains |
| `rssFeeds` / `blogUrl` | Discovered feed URLs and blog URL |
| `httpsValid` / `redirectChain` | HTTPS validity flag; URL redirect chain |
| `scrapedAt` | Scrape timestamp (ISO 8601) |

## 💡 Use cases

- **CRM / lead enrichment** — feed a column of domains or company names and enrich each with industry, employee range, tech stack, LinkedIn and contact channels.
- **AI-agent grounding (RAG)** — give agents current, structured company facts instead of stale training-set knowledge; embed each dossier into a vector DB.
- **Sales & account research** — qualify accounts by stack, size and news momentum, then build a competitor set before outreach.
- **Market mapping** — build a landscape of hundreds of companies in a niche and cluster, filter and rank them as structured rows.
- **Vendor / tool evaluation** — compare candidate SaaS vendors by website, tech stack, docs and recent news in one pass.
- **Competitive & news monitoring** — schedule recurring runs over a watchlist and diff datasets to track tech, news and competitor movement.

## 🚀 Quick start

### 1) Apify Console (no code)
Open the **[Company Deep Research Scraper](https://apify.com/logiover/company-deep-research-scraper)** and click **Try for free**. With **empty input** it returns a full sample dossier for a popular default company. Pick a **Mode** (`domain`, `name` or `single`), paste your targets (a list of domains, a list of company names, or one domain), and optionally trim **sections**. Click **Save & Start** and export from the **Output** tab.

### 2) Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/company-deep-research-scraper --input-file=input.json
```

### 3) API / curl (run and get dataset items in one call)
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~company-deep-research-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "domain", "domains": ["stripe.com", "linear.app", "figma.com"] }'
```

### 4) JavaScript (apify-client)
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/company-deep-research-scraper').call({
  mode: 'domain',
  domains: ['stripe.com', 'notion.so', 'vercel.com'],
  sections: ['meta', 'techStack', 'socials', 'contacts', 'seo'],
  concurrency: 5,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.length, 'dossiers');
```

### 5) Python (apify-client)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/company-deep-research-scraper").call(run_input={
    "mode": "name",
    "companyNames": ["Notion", "Figma", "Linear"],
    "sections": ["meta", "techStack", "socials", "contacts", "news", "competitors"],
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["resolvedDomain"], item.get("industry"), item.get("employeesRange"))
```

More detailed snippets: [`examples/cli.md`](examples/cli.md) · [`examples/api-curl.md`](examples/api-curl.md) · [`examples/javascript.md`](examples/javascript.md) · [`examples/python.md`](examples/python.md).

## 📥 Input

Pick a `mode`, then provide targets for that mode. Everything else is optional. **Empty input works** and returns a sample dossier.

| Field | Type | Default | Description |
|---|---|---|---|
| `mode` | string (dropdown) | `domain` | `domain` (batch enrich), `name` (resolve names → website → enrich), `single` (one deep dossier) |
| `domains` | array | `[]` | Domains/URLs for `domain` mode (batch up to 500). Normalized automatically |
| `domain` | string | — | Single domain or URL for `single` mode |
| `companyNames` | array | `[]` | Free-text company names for `name` mode (resolved to a website first) |
| `sections` | array | all 8 | Sections to collect: `meta`, `techStack`, `socials`, `contacts`, `seo`, `news`, `competitors`, `rss`. Fewer = faster & cheaper |
| `maxNews` | integer | `10` | Max news items per company (0–50) |
| `maxCompetitors` | integer | `10` | Max competitor domains per company (0–30) |
| `concurrency` | integer | `5` | Parallel companies in batch modes (1–20). Lower for fragile targets |
| `useApifyProxy` | boolean | `true` | Route requests through the Apify proxy (recommended) |
| `proxyGroups` | array | `[]` | Override proxy group, e.g. `["RESIDENTIAL"]` for bot-walled targets |

> **Which mode?** Use `domain` when you already have websites (fastest, batch up to 500). Use `name` when you only have messy company names from a form or CRM. Use `single` for one company you want fully enriched at maximum depth. The **output schema is identical** across all three.

**Example — enrich a batch of domains (highest volume)**
```json
{
  "mode": "domain",
  "domains": ["stripe.com", "linear.app", "figma.com", "notion.so", "vercel.com"],
  "sections": ["meta", "techStack", "socials", "contacts", "seo"],
  "concurrency": 5
}
```

**Example — resolve company names → website → dossier**
```json
{
  "mode": "name",
  "companyNames": ["Notion", "Figma", "Linear", "Vercel", "Supabase"],
  "sections": ["meta", "techStack", "socials", "contacts", "news", "competitors"]
}
```

**Example — deep single dossier (all sections, max depth)**
```json
{ "mode": "single", "domain": "openai.com", "maxNews": 15, "maxCompetitors": 10 }
```

## 📤 Output

One row per company. Sample (trimmed) dossier:

```json
{
  "input": "stripe.com",
  "resolvedDomain": "stripe.com",
  "websiteUrl": "https://stripe.com/",
  "companyName": "Stripe",
  "title": "Stripe | Financial Infrastructure to Grow Your Revenue",
  "description": "Stripe is a suite of APIs powering online payment processing...",
  "techStack": ["Next.js", "React", "Cloudflare", "Stripe", "Google Analytics", "Segment", "Sentry"],
  "socials": [
    { "platform": "twitter", "url": "https://twitter.com/stripe" },
    { "platform": "linkedin", "url": "https://www.linkedin.com/company/stripe" },
    { "platform": "github", "url": "https://github.com/stripe" }
  ],
  "emails": ["support@stripe.com"],
  "phones": [],
  "linkedinUrl": "https://www.linkedin.com/company/stripe",
  "githubUrl": "https://github.com/stripe",
  "employeesRange": "5001-10000",
  "foundedYear": 2010,
  "industry": "Fintech",
  "country": "US",
  "city": "South San Francisco",
  "seoTitleTag": "Stripe | Financial Infrastructure to Grow Your Revenue",
  "seoHeadings": ["Payments", "Online payments", "In-person payments"],
  "sitemapUrls": ["https://stripe.com/sitemap.xml"],
  "news": [
    { "title": "Stripe announces new product...", "url": "https://...", "publishedAt": "2026-06-28", "source": "TechCrunch" }
  ],
  "competitors": ["paypal.com", "adyen.com", "braintreepayments.com", "square.com"],
  "rssFeeds": ["https://stripe.com/blog/feed"],
  "blogUrl": "https://stripe.com/blog",
  "httpsValid": true,
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

Tip: use the **Overview** dataset view to scan many companies at a glance, the **Social & contact** view for outreach lists, and the **News signals** view for monitoring.

## 🔌 Integrations & automation

- **Schedules** — re-run over a watchlist weekly and diff datasets to track tech, news and competitor movement.
- **Webhooks** — fire on run completion to push new dossiers to Slack or your own endpoint.
- **Google Sheets** — send results into a spreadsheet with the Apify → Google Sheets integration for a shared enrichment sheet.
- **Zapier / Make / n8n / Pipedream** — connect the Apify app to enrich CRM records (HubSpot, Pipedrive, Salesforce) as they're created.
- **Amazon S3 / vector DB / data warehouse** — export to S3, embed each dossier into a vector store for RAG, or load into BigQuery/Snowflake.
- **AI agents (MCP)** — the primary design target: expose it through the Apify MCP server so Claude, ChatGPT or any tool-calling agent passes a name/domain and gets structured JSON back — no browsing on the agent side.

## 📦 Export formats

Download from the dataset or fetch via API in **CSV, JSON, JSONL (JSON Lines), Excel (XLSX) and XML**.

## ❓ FAQ

### Is this a company enrichment / research API alternative?
Yes. Instead of paying for a closed enrichment API, this Actor aggregates a company's own public homepage plus keyless public sources into one structured dossier — an unofficial **company enrichment API alternative** that returns machine-readable JSON with **no API key**.

### Does this Actor need an API key or a login?
No. It uses only keyless public sources and direct fetches of company websites. You just need an Apify account — no company logins, no third-party API keys.

### How do I research a company when I only have its name, not the website?
Use `name` mode. Pass free-text names like `"Figma"` or `"Linear"` and the Actor resolves each to its website first, then enriches — perfect for messy CRM or form data.

### How many companies can I enrich per run?
`domain` mode accepts batches up to 500, and concurrency is capped at 20 to stay polite. A few hundred companies per run is comfortable; for thousands, split into batches. You're charged per dossier produced.

### How do I export the data to CSV or JSON?
Run the Actor, then export the dataset as **CSV, JSON, Excel or XML** from the Apify console or via the Apify API. Each row is one company dossier.

### How accurate is the tech-stack detection?
The fingerprint covers 40+ of the most common technologies from client-side signals and response headers. It will miss server-only tech (databases, backend languages) and deeply bundled apps, but for vendor reconnaissance and quick triage it's reliable.

### Will it work on sites behind a bot wall or login?
Homepages rarely block. If a target returns 403/503, the dossier is still produced with whatever fields could be collected, and the domain is recorded. For systematically walled targets, set `proxyGroups: ["RESIDENTIAL"]`.

### Does it find personal emails of employees?
No. It collects contact emails published on the company homepage (support, info, press). For employee/person emails, use a dedicated LinkedIn or person-email Actor.

### Can AI agents call this directly?
Yes — this is the primary design target. Expose it through an MCP server or an Apify tool integration; the agent passes a company name/domain and gets structured JSON back, with no browsing or HTML parsing on the agent side.

### Is it free to try?
You can run it on the Apify free tier, then scale up. Pricing is pay-per-result (one `result` per dossier); runs that yield zero companies are not billed. See the **Pricing** tab for the current rate.

## 🔗 Related actors by logiover

- [Clutch.co Scraper](https://apify.com/logiover/clutch-co-scraper) — B2B agencies, ratings & pricing to feed this enricher.
- [ClinicalTrials.gov Scraper](https://apify.com/logiover/clinicaltrials-gov-scraper) — structured clinical trials data from the official registry.

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)** — 180+ actors across AI/research, B2B, public data and more.

---

📄 **Documentation only** — this repository contains no source code. The Actor runs on the Apify platform. ▶️ **Run it:** https://apify.com/logiover/company-deep-research-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover. This Actor fetches only publicly available web pages and keyless public sources; it does not authenticate or bypass access controls. You are responsible for complying with each website's Terms of Service, `robots.txt`, GDPR and applicable local laws.
