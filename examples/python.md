# Company Deep Research Scraper — Python (apify-client) examples

Drive the hosted Actor from Python with the official [`apify-client`](https://docs.apify.com/api/client/python/). No Actor source code here — these snippets call the Actor on Apify.

## Install
```bash
pip install apify-client
```

## Run and iterate results
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/company-deep-research-scraper").call(run_input={
    "mode": "domain",
    "domains": ["stripe.com", "notion.so", "vercel.com"],
    "sections": ["meta", "techStack", "socials", "contacts", "seo"],
    "concurrency": 5,
})

for c in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(c["companyName"], "->", c.get("industry"), c.get("employeesRange"))
```

## Enrich a list of company names into pandas
```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/company-deep-research-scraper").call(run_input={
    "mode": "name",
    "companyNames": ["Notion", "Figma", "Linear", "Supabase", "Retool"],
    "sections": ["meta", "techStack", "socials", "contacts"],
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)
print(df[["input", "resolvedDomain", "industry", "employeesRange", "linkedinUrl"]])
```

## Ground an LLM prompt with a dossier (RAG)
```python
import json
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/company-deep-research-scraper").call(run_input={
    "mode": "single",
    "domain": "openai.com",
    "maxNews": 15,
})

dossier = client.dataset(run["defaultDatasetId"]).list_items().items[0]

# Feed the structured facts to your own LLM (any provider)
prompt = (
    "Using only these structured facts, write a 3-sentence account brief:\n"
    + json.dumps(dossier, ensure_ascii=False)
)
print(prompt[:500], "...")
```

## Export to CSV
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/company-deep-research-scraper").call(run_input={
    "mode": "domain",
    "domains": ["stripe.com", "adyen.com", "square.com"],
})

with open("companies.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
```
