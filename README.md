# SEC EDGAR Filings & Financials Monitor + MCP

[![Mr-Wolf-Dev/sec-edgar-mcp-server MCP server](https://glama.ai/mcp/servers/Mr-Wolf-Dev/sec-edgar-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/Mr-Wolf-Dev/sec-edgar-mcp-server)

Extract, filter, and normalize **official SEC EDGAR filings (`10-K`, `10-Q`, `8-K`, `Form 4`, `S-1`)**, **company profiles**, and **structured XBRL financial metrics** (`revenue`, `netIncome`, `assets`, `liabilities`, `cashAndEquivalents`, `epsDiluted`) directly from **SEC EDGAR** — **with zero API key required**, available both as an **HTTP-only Apify Actor** and as a **Standby MCP Server** for AI agents.

Designed for **Pay-Per-Event (PPE)** cost efficiency with **zero headless browsers** (runs smoothly on **256 MB RAM**).

---

## Why Use This SEC EDGAR Scraper & MCP Server?

- **Official `data.sec.gov` JSON APIs:** Fast HTTP-only extraction with compliant SEC headers and automatic retries (`429`/`5xx`).
- **Ticker & CIK Resolution:** Pass stock tickers (`["AAPL", "NVDA", "MSFT"]`) or 10-digit CIKs seamlessly.
- **Structured XBRL Financials (`get_company_financials`):** Pulls latest `10-K`/`10-Q` US-GAAP revenue, net income, assets, liabilities, cash, and diluted EPS via MCP.
- **Dual Mode (Batch + Standby MCP):** Connect **n8n**, **Make**, **Claude Desktop**, or **Cursor** directly.

---

## Input Examples (Copy-Paste)

### 1. Latest Annual & Quarterly Filings (`10-K`, `10-Q`, `8-K`)
```json
{
  "tickersOrCiks": ["AAPL", "NVDA", "MSFT"],
  "forms": ["10-K", "10-Q", "8-K"],
  "maxItems": 25
}
```

### 2. Insider Trading (`Form 4`) Monitoring
```json
{
  "tickersOrCiks": ["TSLA", "META"],
  "forms": ["4"],
  "filedAfter": "2026-11-01",
  "maxItems": 50
}
```

---

## Input Parameters

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| `tickersOrCiks` | `string[]` | US stock tickers (`AAPL`, `NVDA`) or SEC CIK numbers (up to 10 digits, zero padding optional). | `["AAPL"]` |
| `forms` | `string[]` | SEC form types to keep, exact match ignoring case (`10-K`, `10-Q`, `8-K`, `4`, `S-1`). Empty = all forms. | `["10-K", "10-Q", "8-K"]` |
| `filedAfter` | `string` | Keep filings filed on or after this date (`YYYY-MM-DD`). | — |
| `filedBefore` | `string` | Keep filings filed on or before this date (`YYYY-MM-DD`). | — |
| `maxItems` | `integer` | Maximum filings returned in total across all companies (`1`–`1000`), newest first. | `50` |

---

## Output Example

One dataset item per filing (real record from a run):

```json
{
  "filingId": "0000789019:0001193125-26-436133",
  "cik": "0000789019",
  "companyName": "MICROSOFT CORP",
  "ticker": "MSFT",
  "sic": "7372",
  "sicDescription": "Services-Prepackaged Software",
  "accessionNumber": "0001193125-26-436133",
  "form": "10-Q",
  "filingDate": "2026-10-28",
  "reportDate": "2026-09-30",
  "primaryDocument": "msft-20260930.htm",
  "description": "10-Q",
  "documentUrl": "https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm",
  "secIndexUrl": "https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/0001193125-26-436133-index.htm"
}
```

| Field | Description |
| --- | --- |
| `filingId` | Canonical filing ID (`cik:accessionNumber`), unique per filing. |
| `cik` | 10-digit zero-padded SEC CIK. |
| `companyName` | Company name as registered with the SEC. |
| `ticker` | Primary stock ticker, or `null`. |
| `sic` / `sicDescription` | SIC industry code and description, or `null`. |
| `accessionNumber` | SEC accession number. |
| `form` | SEC form type (`10-K`, `10-Q`, `8-K`, `4`, ...). |
| `filingDate` | Filing date (`YYYY-MM-DD`). |
| `reportDate` | Period of report (`YYYY-MM-DD`), or `null`. |
| `primaryDocument` | File name of the primary document, or `null`. |
| `description` | SEC description of the primary document, or `null`. |
| `documentUrl` | Direct URL of the primary document (the filing index page when there is no primary document). |
| `secIndexUrl` | URL of the EDGAR filing index page. |

The MCP tool `get_company_financials` returns, instead of filings, the latest value of `revenue`, `netIncome`, `assets`, `liabilities`, `cashAndEquivalents` and `epsDiluted`, each as `{ value, unit, endDate, form }` (or `null` when the company does not report that US-GAAP tag).

---

## Standby MCP Server for AI Agents

Connect **Cursor**, **Claude Desktop**, or any Streamable HTTP MCP client to:

```text
https://mr-wolf-1--sec-edgar-mcp-server.apify.actor/mcp
```

### Exposed MCP Tools
- `search_sec_filings(tickersOrCiks, forms, filedAfter, filedBefore, maxItems)`
- `get_company_profile(tickerOrCik)`
- `get_company_financials(tickerOrCik)`

See [`docs/integrations/mcp-clients.md`](./docs/integrations/mcp-clients.md) for client configuration snippets.

---

## Automation Integrations (n8n & Make)

- **n8n workflow template:** [`docs/integrations/n8n-workflow.json`](./docs/integrations/n8n-workflow.json)
- **Make.com scenario blueprint:** [`docs/integrations/make-scenario.json`](./docs/integrations/make-scenario.json)

---

## Pay-Per-Event (PPE) Pricing

You pay only for these events (prices in USD per event; Store discounts apply automatically by Apify plan):

| Event | When it is charged | FREE | Bronze | Silver | Gold / Platinum / Diamond |
| --- | --- | --- | --- | --- | --- |
| `filing-extracted` (primary) | once per normalized filing pushed to the dataset (batch mode) | $0.002 | $0.0018 | $0.0016 | $0.0014 |
| `mcp-query` | once per MCP tool call (`search_sec_filings`, `get_company_profile` or `get_company_financials`) in Standby mode | $0.005 | $0.0045 | $0.004 | $0.0035 |
| `apify-actor-start` | once per run, one event per GB of memory (minimum one) | $0.00005 | $0.00005 | $0.00005 | $0.00005 |

Example: a batch run returning 50 filings on the FREE tier costs about 50 × $0.002 + $0.00005 ≈ **$0.10**.

---

## Limitations

- Filings come from the `recent` block of SEC's `submissions/CIK##########.json` file. Older filings that SEC moves to separate history files are not fetched, so very old filings of prolific filers may be missing.
- `maxItems` is a total across all companies (newest first), not a per-company limit: one company with many recent filings can fill the whole result. The MCP tool returns at most 200 filings per call (default 25).
- `forms` is an exact match: amendments such as `10-K/A` must be listed separately, and Form 4 is `4`.
- Each item is filing metadata plus direct document URLs; the text of the filing is not downloaded or parsed.
- XBRL financials are available only through the `get_company_financials` MCP tool, cover six US-GAAP metrics from `10-K`/`10-Q` facts, and return `null` for companies that do not report those tags (for example IFRS filers).
- In batch mode, tickers or CIKs that cannot be resolved are skipped without an error (the MCP tool lists them in `notFound`).
- `filedAfter` / `filedBefore` must be `YYYY-MM-DD`; any other format fails the run with a validation error.
- Companies are fetched one after another, with up to 3 attempts on `429`/`5xx` responses from SEC.

---

## Frequently Asked Questions (FAQ)

**Do I need an SEC API key?**
No. It queries official `sec.gov` and `data.sec.gov` public JSON endpoints directly with a compliant `User-Agent` header.

**Does it support XBRL financial metrics?**
Yes. Call the `get_company_financials` MCP tool with any US ticker or CIK to retrieve the latest `10-K`/`10-Q` US-GAAP revenue, net income, assets, liabilities, cash, and diluted EPS.

**Can I get all filings of a company since its IPO?**
Not always. The Actor reads the recent filings block that SEC publishes for each company; older filings kept in SEC's separate history files are not included (see Limitations).

**How do I monitor new filings every day?**
Schedule the Actor (for example daily) with the tickers and forms you care about and keep only `filingId` values you have not seen before. `filedAfter` is a fixed date, so update it periodically or filter on `filingDate` downstream.

**Does it require proxies or a headless browser?**
No. It runs HTTP-only on `256 MB` RAM.

---

## Local Development

```bash
npm run typecheck && npm run lint && npm test && npm run build
apify run --purge
```

---

## Related Actors by mrWolf

- **[Email Provider Detector (Google Workspace vs Microsoft 365) + MCP](https://apify.com/mr.wolf/domain-intel-mcp-server)** — Tech stack detection, DNS/MX/SPF/DMARC email readiness, and company contacts.
- **[ATS Jobs API: Greenhouse, Lever, Ashby, Workable ($4/1K jobs) (Greenhouse, Lever, Ashby, SmartRecruiters + MCP)](https://apify.com/mr.wolf/ats-jobs-mcp-server)** — Live tech jobs, salaries, and B2B hiring signals.
- **[EU TED Tenders Scraper & Alerts + MCP](https://apify.com/mr.wolf/eu-tenders-mcp-server)** — Active European public procurement notices.
- **[SAM.gov US Federal Contract Opportunities + MCP](https://apify.com/mr.wolf/us-sam-tenders-mcp-server)** — Keyless US federal contract opportunities and contracting officer contacts.

---

## Quick REST API Call

```bash
curl -X POST "https://api.apify.com/v2/acts/mr.wolf~sec-edgar-mcp-server/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d {}
```

## Related HTTP-Only MCP Actors by Mr. Wolf

All Actors run HTTP-only (< 512 MB RAM, zero headless browsers) with Pay-Per-Event pricing and Streamable HTTP Standby MCP endpoints:

| Actor | Use Case | Apify Store | Source |
| --- | --- | --- | --- |
| **Shopify Store Intel, Apps & Catalog** | Themes, 28+ apps & pixels, BNPL payments, /products.json | [Apify Store](https://apify.com/mr.wolf/shopify-store-intel-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/shopify-store-intel-mcp-server) |
| **EU VAT Validator (VIES) & GLEIF LEI Lookup** | GLEIF LEI parent trees, EU VIES VAT, French SIRENE | [Apify Store](https://apify.com/mr.wolf/global-kyb-entity-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/global-kyb-entity-mcp-server) |
| **FDA Recalls, 510(k) & Clinical Trials** | openFDA recalls, 510(k) clearances, ClinicalTrials.gov v2 | [Apify Store](https://apify.com/mr.wolf/pharma-regulatory-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/pharma-regulatory-mcp-server) |
| **Tech & Startup Jobs (4 ATS APIs)** | Greenhouse, Lever, Ashby, SmartRecruiters + hiring signals | [Apify Store](https://apify.com/mr.wolf/ats-jobs-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/ats-jobs-mcp-server) |
| **B2B Domain Intel & Email Verifier** | DNS/MX/SPF/DMARC deliverability, tech stack & contacts | [Apify Store](https://apify.com/mr.wolf/domain-intel-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/domain-intel-mcp-server) |
| **EU Public Tenders & Grants (TED Europa)** | European procurement notices by CPV, country & budget | [Apify Store](https://apify.com/mr.wolf/eu-tenders-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/eu-tenders-mcp-server) |
| **SAM.gov US Federal Contracts** | Keyless US federal RFPs, NAICS & contracting officers | [Apify Store](https://apify.com/mr.wolf/us-sam-tenders-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/us-sam-tenders-mcp-server) |
