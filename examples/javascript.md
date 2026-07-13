# Company Deep Research Scraper — JavaScript (apify-client) examples

Drive the hosted Actor from Node.js with the official [`apify-client`](https://docs.apify.com/api/client/js/). No Actor source code here — these snippets call the Actor on Apify.

## Install
```bash
npm install apify-client
```

## Run and read results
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
for (const c of items) console.log(c.companyName, '→', c.industry, c.employeesRange);
```

## Enrich a CRM column of company names
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const crmNames = ['Notion', 'Figma', 'Linear', 'Supabase', 'Retool'];

const run = await client.actor('logiover/company-deep-research-scraper').call({
  mode: 'name',
  companyNames: crmNames,
  sections: ['meta', 'techStack', 'socials', 'contacts'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

// Build a simple enrichment map keyed by input
const enrichment = Object.fromEntries(
  items.map((c) => [c.input, { domain: c.resolvedDomain, linkedin: c.linkedinUrl, stack: c.techStack }]),
);
console.log(enrichment);
```

## Filter for companies using a specific technology
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/company-deep-research-scraper').call({
  mode: 'domain',
  domains: ['stripe.com', 'linear.app', 'figma.com', 'notion.so'],
  sections: ['meta', 'techStack'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const usingNext = items.filter((c) => (c.techStack || []).includes('Next.js'));
console.log(usingNext.map((c) => c.resolvedDomain));
```

## Export to CSV
```javascript
import { writeFileSync } from 'node:fs';
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/company-deep-research-scraper').call({ mode: 'single', domain: 'openai.com', maxNews: 15 });

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('openai_dossier.csv', csv);
```
