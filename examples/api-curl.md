# Company Deep Research Scraper — API & curl examples

Call the hosted Actor over the [Apify API](https://docs.apify.com/api/v2). Replace `YOUR_APIFY_TOKEN` with your token. These examples only call the Actor — no source code is included.

## Run synchronously and get dataset items in one call
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~company-deep-research-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "domain", "domains": ["stripe.com", "linear.app", "figma.com"] }'
```

### Return CSV
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~company-deep-research-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "name", "companyNames": ["Notion", "Figma", "Linear"] }' \
  -o companies.csv
```

## Start an async run (large batch)
```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~company-deep-research-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "mode": "domain",
        "domains": ["stripe.com", "adyen.com", "square.com", "paypal.com"],
        "sections": ["meta", "techStack", "socials", "contacts", "seo"],
        "concurrency": 5
      }'
```
The response includes the run `id` and `defaultDatasetId`.

## Poll run status
```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

## Fetch dataset items
```bash
# JSON
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&clean=true&format=json"
# Excel
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=xlsx" -o companies.xlsx
```

## Input examples

Deep single dossier:
```json
{ "mode": "single", "domain": "openai.com", "maxNews": 15, "maxCompetitors": 10 }
```

Batch, contacts + socials only (fastest for outreach lists):
```json
{ "mode": "domain", "domains": ["stripe.com", "notion.so"], "sections": ["meta", "socials", "contacts"] }
```

## Notes
- `format` supports `json`, `csv`, `xlsx`, `xml`, `jsonl` and `html`.
- Add `&clean=true` to omit empty/internal fields.
- Empty input (`{}`) is valid and returns a sample dossier.
