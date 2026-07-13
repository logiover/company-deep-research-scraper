# Company Deep Research Scraper — Apify CLI examples

Client-side usage of the hosted Actor with the [Apify CLI](https://docs.apify.com/cli). No Actor source code — these commands call the Actor running on Apify.

## Install & log in
```bash
npm install -g apify-cli
apify login   # paste your Apify API token when prompted
```

## Run with empty input (sample dossier)
```bash
apify call logiover/company-deep-research-scraper
```

## Enrich a batch of domains
`domains.json`:
```json
{
  "mode": "domain",
  "domains": ["stripe.com", "linear.app", "figma.com", "notion.so", "vercel.com"],
  "sections": ["meta", "techStack", "socials", "contacts", "seo"],
  "concurrency": 5
}
```
```bash
apify call logiover/company-deep-research-scraper --input-file=domains.json
```

## Resolve messy company names → dossier
`names.json`:
```json
{
  "mode": "name",
  "companyNames": ["Notion", "Figma", "Linear", "Vercel", "Supabase"],
  "sections": ["meta", "techStack", "socials", "contacts", "news", "competitors"]
}
```
```bash
apify call logiover/company-deep-research-scraper --input-file=names.json
```

## Deep single dossier
`single.json`:
```json
{ "mode": "single", "domain": "openai.com", "maxNews": 15, "maxCompetitors": 10 }
```
```bash
apify call logiover/company-deep-research-scraper --input-file=single.json
```

## Export the dataset
```bash
# Replace DATASET_ID with the id printed by the run
apify datasets get-items DATASET_ID --format=csv  > companies.csv
apify datasets get-items DATASET_ID --format=json > companies.json
```

## Tips
- Trim `sections` to only what you need — fewer sections = faster and cheaper per company.
- Lower `concurrency` for fragile targets; raise it (up to 20) for speed on robust sites.
- For thousands of companies, split into batches of up to 500 domains per run.
