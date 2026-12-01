<p align="center">
  <img src="https://raw.githubusercontent.com/mellow-data/mellow-data-mcp/main/assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Data</h1>

<p align="center">
  Clean APIs and Remote MCP servers for hard-to-parse public records, visual IP filings, expiring domains, and bilingual legal gazettes.
</p>

<p align="center">
  <a href="https://mellow-data-portal.pages.dev">Live Portal</a> &middot;
  <a href="https://github.com/mellow-data/mellow-data-mcp">Public Datasets MCP</a> &middot;
  <a href="https://github.com/mellow-data/mellow-ip-watch-mcp">Visual IP Watch MCP</a> &middot;
  <a href="https://github.com/mellow-data/mellow-domain-spam-mcp">Domain Visual Spam MCP</a> &middot;
  <a href="https://github.com/mellow-data/mellow-arabic-gazette-mcp">Arabic Gazette MCP</a>
</p>

---

We turn messy public PDFs, official IP bulletins, Wayback archives, and spoken podcast audio into clean, searchable APIs. All four servers support Streamable HTTP MCP and direct HTTPS JSON, with keyless 5-row previews out of the box.

## Live Edge Remote MCP Servers

### 1. [Mellow Data MCP](https://github.com/mellow-data/mellow-data-mcp) (6 Public Datasets, 97,343 Rows)

Indexed with SQLite FTS5 on Cloudflare D1 and refreshed weekly. Six read-only MCP tools at `https://mellow-edge-api.seris-omarchakib.workers.dev/mcp`.

| Dataset | Rows | REST Route | MCP Tool | What Is Inside |
| --- | ---: | --- | --- | --- |
| Corporate Brands | 31,951 | `GET /v1/brands` | `search_brands` | Shopify and WooCommerce stores with installed apps and incorporated entity details. |
| Podcast Sponsors | 4,754 | `GET /v1/podcasts` | `search_podcast_sponsors` | B2B podcast episodes with spoken ad reads and promo codes pulled from episode audio. |
| UK Company Filings | 4,991 | `GET /v1/uk-filings` | `search_uk_filings` | UK Companies House PDF financial statements with parsed balance-sheet numbers in GBP. |
| US Highway Bid Tabs | 33,603 | `GET /v1/dot-bids` | `search_dot_bid_tabs` | US state DOT highway construction bids with pay-item unit prices and winning contractors. |
| US Air Permits | 5,975 | `GET /v1/deq-permits` | `search_deq_air_permits` | US state DEQ Title V emission units and data center backup generators. |
| US Pesticide Labels | 16,069 | `GET /v1/epa-labels` | `search_epa_pesticide_labels` | US EPA pesticide label rules with approved crop sites and re-entry intervals. |

### 2. [Mellow Visual IP Watch MCP](https://github.com/mellow-data/mellow-ip-watch-mcp) (Visual Trademark & Design-Patent Watch)

Visual similarity search across `4,154` live UKIPO trademarks (including Madrid designations) and WIPO Hague international industrial designs, powered by `1,727` dual `DINOv2-base` (`768d`) and `OpenCLIP ViT-B/32` (`512d`) image vectors in Cloudflare Vectorize. Six MCP tools at `https://mellow-ip-watch.seris-omarchakib.workers.dev/mcp`.

- **Free preview tools:** `search_ip_marks`, `find_similar_marks`, `visual_clearance_search`
- **Weekly watch portfolio tools (API key):** `list_watch_portfolio`, `create_watch_item`, `list_collision_alerts`
- **OpenAPI 3.1:** [mellow-ip-watch OpenAPI](https://mellow-ip-watch.seris-omarchakib.workers.dev/openapi.json)

### 3. [Mellow Expiring Domain Visual Spam MCP](https://github.com/mellow-data/mellow-domain-spam-mcp) (Wayback Snapshot & Hijack Screening)

Wayback Machine historical snapshot and visual spam screening across `105+` live GoDaddy closeout domains and `284` historical `/web/{ts}id_/` snapshots to flag casino, pharma, PBN, and foreign repurposes before you buy. Four read-only MCP tools at `https://mellow-domain-spam.seris-omarchakib.workers.dev/mcp`.

- **Tools:** `search_expiring_domains`, `inspect_domain_history`, `get_clean_domain_picks`, `get_dataset_health`
- **OpenAPI 3.1:** [mellow-domain-spam OpenAPI](https://mellow-domain-spam.seris-omarchakib.workers.dev/openapi.json)

### 4. [Mellow Arabic Official Gazette MCP](https://github.com/mellow-data/mellow-arabic-gazette-mcp) (Bilingual MENA Decrees & UTF-8 CSV)

Bilingual Arabic and English FTS5 search across `240+` live decrees from Qatar Al Meezan (`almeezan.qa`) and Egypt Manshurat (`manshurat.org`), with Excel-safe UTF-8 BOM CSV exports and official primary portal deep links (raw government PDFs are never mirrored). Six MCP tools at `https://mellow-arabic-gazette.seris-omarchakib.workers.dev/mcp`.

- **Free preview tools:** `search_arabic_decrees`, `get_decree_detail`, `export_decrees_csv`, `get_gazette_health`
- **Saved alert tools (API key):** `list_alert_rules`, `create_alert_rule`
- **OpenAPI 3.1:** [mellow-arabic-gazette OpenAPI](https://mellow-arabic-gazette.seris-omarchakib.workers.dev/openapi.json)

## Quick Links

- **Live Inspector & Docs:** [mellow-data-portal.pages.dev](https://mellow-data-portal.pages.dev)
- **Public Datasets MCP:** [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- **Visual IP Watch MCP:** [mellow-data/mellow-ip-watch-mcp](https://github.com/mellow-data/mellow-ip-watch-mcp)
- **Expiring Domain Visual Spam MCP:** [mellow-data/mellow-domain-spam-mcp](https://github.com/mellow-data/mellow-domain-spam-mcp)
- **Arabic Official Gazette MCP:** [mellow-data/mellow-arabic-gazette-mcp](https://github.com/mellow-data/mellow-arabic-gazette-mcp)
- **API Keys:** [RapidAPI](https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data) | [Zyla API Hub (#15818)](https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818) | [API.market (mellow-data-api)](https://api.market/store/mellow-data)
- **Contact:** `support@mellowdata.dev`
