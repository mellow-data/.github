<p align="center">
  <img src="https://mellowdata.net/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Data</h1>

<p align="center">
  Structured REST APIs, Remote MCP servers, and batch document conversion for hard-to-parse public records, tech job boards, visual trademark filings, expiring domains, and Arabic official gazettes.
</p>

<p align="center">
  <a href="https://mellowdata.net">mellowdata.net</a> &middot;
  <a href="https://mellowdata.net/ats-jobs">Multi-ATS Tech Jobs</a> &middot;
  <a href="https://mellowdata.net/visual-trademark-watch">Visual IP Watch</a> &middot;
  <a href="https://mellowdata.net/expiring-domain-spam-api">Domain Spam API</a> &middot;
  <a href="https://mellowdata.net/arabic-official-gazette-api">Arabic Gazette API</a>
</p>

---

Mellow Data turns public regulatory PDFs, ATS hiring boards, official IP bulletins, Wayback archives, and official Arabic decrees into structured JSON APIs and Streamable HTTP MCP servers running on Cloudflare Edge.

Health endpoints (`/v1/health`), OpenAPI 3.1 specs (`/openapi.json`), and MCP discovery (`initialize`, `tools/list`) are public. Data queries and MCP `tools/call` require an API key (`X-API-Key` or `Authorization: Bearer`) from [mellowdata.net](https://mellowdata.net), RapidAPI, API.market, Zyla API Hub, or Apify Store.

## Live Edge REST APIs & Remote MCP Servers

### 1. [Multi-ATS Tech Jobs API & MCP](https://mellowdata.net/ats-jobs) (`jobs.mellowdata.net`)

Live engineering, AI, and SaaS job postings aggregated directly from public Greenhouse, Lever, Ashby, and SmartRecruiters company boards (`18,800+` active roles across `166` boards, `11,800+` with disclosed USD salaries, `3,600+` remote).

- Endpoint: `https://jobs.mellowdata.net/mcp` (OpenAPI: [jobs.mellowdata.net/openapi.json](https://jobs.mellowdata.net/openapi.json))
- Sample dataset & templates: [mellow-data/multi-ats-tech-jobs-dataset-sample](https://github.com/mellow-data/multi-ats-tech-jobs-dataset-sample)

### 2. [Mellow Data Public Records MCP](https://github.com/mellow-data/mellow-data-mcp) (`api.mellowdata.net`)

Six weekly-updated public and regulatory datasets (`82,400+` live indexed rows; check `GET https://api.mellowdata.net/v1/health` for exact live counts) over SQLite FTS5 on Cloudflare D1.

| Dataset | Live Route | MCP Tool | Coverage |
| --- | --- | --- | --- |
| US Highway Bid Tabs | `GET /v1/dot-bids` | `search_dot_bid_tabs` | Itemized US state DOT highway construction bids with pay-item unit prices and winning contractors. |
| Corporate Ecommerce Brands | `GET /v1/brands` | `search_brands` | Shopify and WooCommerce storefronts with detected apps and corporate entity metadata. |
| UK Companies House Filings | `GET /v1/uk-filings` | `search_uk_filings` | Private UK Companies House PDF financial statements parsed into GBP balance-sheet columns. |
| B2B Podcast Sponsors | `GET /v1/podcasts` | `search_podcast_sponsors` | B2B podcast sponsor mentions, promo codes, and domains (`4,200` show-notes + `554` Whisper-transcribed episodes). |
| US EPA Pesticide Labels | `GET /v1/epa-labels` | `search_epa_pesticide_labels` | US EPA PPLS registered pesticide rules with approved crop sites, signal words, and REI/PHI intervals. |
| US State DEQ Air Permits | `GET /v1/deq-permits` | `search_deq_air_permits` | US state DEQ Title V emission units with pollutant limits and data center backup generators. |

### 3. [Visual Trademark & Design-Patent Watch MCP](https://github.com/mellow-data/mellow-ip-watch-mcp) (`ip.mellowdata.net`)

Visual similarity search across `213,651` live UKIPO trademarks (including Madrid designations) and WIPO Hague international industrial designs, backed by `118,600+` indexed dual-encoder image views (`DINOv2-base` `768d` + `OpenCLIP ViT-B/32` `512d`) in Cloudflare Vectorize.

- Endpoint: `https://ip.mellowdata.net/mcp` (OpenAPI: [ip.mellowdata.net/openapi.json](https://ip.mellowdata.net/openapi.json))
- Product page: [mellowdata.net/visual-trademark-watch](https://mellowdata.net/visual-trademark-watch)

### 4. [Expiring Domain Visual Spam MCP](https://github.com/mellow-data/mellow-domain-spam-mcp) (`domains.mellowdata.net`)

Rolling daily Wayback Machine `/web/{ts}id_/` historical snapshot screening and `Qwen2.5-VL-7B` visual spam scoring for active GoDaddy and Dynadot expiring closeout domains to flag casino, pharma, PBN, and parked shells before bidding.

- Endpoint: `https://domains.mellowdata.net/mcp` (OpenAPI: [domains.mellowdata.net/openapi.json](https://domains.mellowdata.net/openapi.json))
- Product page: [mellowdata.net/expiring-domain-spam-api](https://mellowdata.net/expiring-domain-spam-api)

### 5. [Arabic Official Gazette MCP](https://github.com/mellow-data/mellow-arabic-gazette-mcp) (`gazette.mellowdata.net`)

Bilingual Arabic and English FTS5 search across `240+` enriched decrees from Qatar Al Meezan (`almeezan.qa`) and Egypt Manshurat (`manshurat.org`), with UTF-8 BOM CSV exports for Microsoft Excel and official primary portal deep links (raw government PDFs are never mirrored).

- Endpoint: `https://gazette.mellowdata.net/mcp` (OpenAPI: [gazette.mellowdata.net/openapi.json](https://gazette.mellowdata.net/openapi.json))
- Product page: [mellowdata.net/arabic-official-gazette-api](https://mellowdata.net/arabic-official-gazette-api)

## Batch B2B Document Engineering

Beyond our APIs, Mellow Data runs batch PDF-to-ERP-CSV conversion for wholesale and industrial price lists (unit-basis checks, SKU leading-zero preservation, arithmetic audit logs) and scanned Arabic legal PDF conversion into clean RTL Word (`.docx`) files. See [mellowdata.net](https://mellowdata.net) or email `hello@mellowdata.net` for a sample conversion.

## Links & Contact

- Website & Docs: [mellowdata.net](https://mellowdata.net)
- API Marketplaces: [API.market](https://api.market/store/mellow-data) | [RapidAPI](https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data) | [Zyla API Hub (#15818)](https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818) | [Apify Store](https://apify.com/mellowbot)
- Support & Custom Batches: `hello@mellowdata.net`
