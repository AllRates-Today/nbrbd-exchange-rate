# National Board of Revenue (Bangladesh Customs) Exchange Rates API — nbrbd-exchange-rate

[![npm version](https://img.shields.io/npm/v/nbrbd-exchange-rate.svg)](https://www.npmjs.com/package/nbrbd-exchange-rate)
[![license](https://img.shields.io/npm/l/nbrbd-exchange-rate.svg)](https://github.com/AllRates-Today/nbrbd-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/nbrbd-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/BDT today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fnbrbd%3Fsource%3DUSD%26target%3DBDT&query=%24.rate&label=USD%2FBDT%20official%2C%20National%20Board%20of%20Revenue%20(Bangladesh%20Customs)&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/nbrbd/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fnbrbd%3Fsource%3DUSD%26target%3DBDT&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/tax-authority-rates-api/nbrbd/)

**Official National Board of Revenue (Bangladesh Customs) (Bangladesh) monthly exchange rates for Node.js and TypeScript. The published tax authority rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers National Board of Revenue (Bangladesh Customs) itself prints, every month.**

## 🚀 Why this client?

- 🏛️ **Official rates** — National Board of Revenue (Bangladesh Customs)'s own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2020** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number National Board of Revenue (Bangladesh Customs) itself published, fixed once printed and carrying the tax authority's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest National Board of Revenue (Bangladesh Customs) table](https://allratestoday.com/api/open/central-bank/nbrbd/table.svg)](https://allratestoday.com/tax-authority-rates-api/nbrbd/)

The image is rendered live from the keyless endpoint, so it follows the tax authority's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the tax authority publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-11-01 by National Board of Revenue (Bangladesh Customs) — 26 rates. Updated 2026-11-25.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | BDT | monthly | 33.8099 |
| AUD | BDT | monthly | 87.0605 |
| CAD | BDT | monthly | 87.6657 |
| CHF | BDT | monthly | 152.0247 |
| CNY | BDT | monthly | 18.5247 |
| DKK | BDT | monthly | 18.8036 |
| EUR | BDT | monthly | 141.2594 |
| GBP | BDT | monthly | 165.6111 |
| HKD | BDT | monthly | 15.8266 |
| IDR | BDT | monthly | 0.0071 |
| INR | BDT | monthly | 1.3001 |
| JPY | BDT | monthly | 0.7915 |
| KWD | BDT | monthly | 403.516 |
| LKR | BDT | monthly | 0.3775 |
| MMK | BDT | monthly | 0.0596 |
| MYR | BDT | monthly | 30.4222 |
| NOK | BDT | monthly | 13.0359 |
| NPR | BDT | monthly | 0.8113 |
| PKR | BDT | monthly | 0.4506 |
| QAR | BDT | monthly | 34.0924 |
| SAR | BDT | monthly | 33.1359 |
| SEK | BDT | monthly | 12.4427 |
| SGD | BDT | monthly | 97.1036 |
| THB | BDT | monthly | 3.7074 |
| USD | BDT | monthly | 123.5533 |
| VND | BDT | monthly | 0.0049 |

</details>

Source: [Official rates published by NBRBD, served by AllRatesToday](https://allratestoday.com/tax-authority-rates-api/nbrbd/). Rates are as printed by the tax authority; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install nbrbd-exchange-rate
```

```bash
yarn add nbrbd-exchange-rate
```

```bash
pnpm add nbrbd-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/nbrbd-exchange-rate`](https://www.npmjs.com/package/@allratestoday/nbrbd-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'nbrbd-exchange-rate';

const pair = await getRate('USD', 'BDT', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official National Board of Revenue (Bangladesh Customs) rate, on the tax authority's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the tax authority printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the tax authority does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'BDT', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'nbrbd',
  name: 'National Board of Revenue (Bangladesh Customs)',
  rate_date: '2026-11-01',   // National Board of Revenue (Bangladesh Customs)'s own publication date
  source: 'USD',
  target: 'BDT',
  rate: 123.5533,
  rate_type: 'monthly',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'nbrbd-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'nbrbd',
  name: 'National Board of Revenue (Bangladesh Customs)',
  rate_date: '2026-11-01',
  rates: [
    { "base": "USD", "quote": "BDT", "type": "monthly", "value": 123.5533 },
    // … the rest of the official table (27 currencies vs BDT)
  ],
  disclaimer: '…'
}
```

### Table for a date

Paid plans. The official table for any date since 2020 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'nbrbd-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'BDT' });
```

**Response:**

```javascript
{
  bank: 'nbrbd',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Paid plans. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'nbrbd-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'BDT', from: '2026-01-01', to: '2026-11-01' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'nbrbd',
  source: 'USD',
  target: 'BDT',
  from: '2026-01-01',
  to: '2026-11-01',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-01', rate: 123.5533, rate_type: 'monthly', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

National Board of Revenue (Bangladesh Customs) currently publishes rates covering **27 currencies** against the BDT (as of the latest table):

🇦🇪 `AED` · 🇦🇺 `AUD` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇩🇰 `DKK` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇭🇰 `HKD` · 🇮🇩 `IDR` · 🇮🇳 `INR` · 🇮🇷 `IRR` · 🇯🇵 `JPY` · 🇰🇼 `KWD` · 🇱🇰 `LKR` · 🇲🇲 `MMK` · 🇲🇾 `MYR` · 🇳🇴 `NOK` · 🇳🇵 `NPR` · 🇵🇰 `PKR` · 🇶🇦 `QAR` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇹🇭 `THB` · 🇺🇸 `USD` · 🇻🇳 `VND`

## 🏛️ Source

The exchange rate the National Board of Revenue fixes each month under section 25 of the Customs Act for assessing imports and exports, issued by Bangladesh Customs on its ASYCUDA World portal. One taka figure per currency applies to every customs assessment in that calendar month.

- Publisher's own page: [Monthly customs exchange rates](https://customs.gov.bd/index.jsf) · [customs.gov.bd](https://customs.gov.bd/)
- Publication: every month; the exact schedule, freshness status and any current delay are on the [National Board of Revenue (Bangladesh Customs) rates page](https://allratestoday.com/tax-authority-rates-api/nbrbd/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- National Board of Revenue (Bangladesh Customs) quotes **BDT per 1 unit of foreign currency** (e.g. `base: "USD", quote: "BDT"` means BDT per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the tax authority's series a row belongs to (`monthly` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official National Board of Revenue (Bangladesh Customs) rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/nbrbd/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('nbrbd')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate nbrbd ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need a [paid plan](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If National Board of Revenue (Bangladesh Customs) does not print a pair directly, the API resolves it from the tax authority's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The tax authority printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via BDT from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs a [paid plan](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by National Board of Revenue (Bangladesh Customs) |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'nbrbd-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('nbrbd-exchange-rate');

getRate('USD', 'BDT', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once a month — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The tax authority's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Paid | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Paid | Daily series since 2020 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/nbrbd.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/nbrbd/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [National Board of Revenue (Bangladesh Customs) rates page](https://allratestoday.com/tax-authority-rates-api/nbrbd/) — live table, publication cadence, FAQ
- [All tax authority sources](https://allratestoday.com/tax-authority-rates-api/) · [Full list of 135 central banks and 66 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/nbrbd-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/nbrbd-exchange-rate)

## 📜 License

MIT
