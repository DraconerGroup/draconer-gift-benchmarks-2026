# Draconer UCP MCP Server (`com.draconer/ucp-mcp`)

Public, unauthenticated **Streamable HTTP** Model Context Protocol (MCP) server for **Draconer** ([https://draconer.com](https://draconer.com), operated by **Draconer LLC**, Denver, Colorado).

Exposes **18 read-only tools**, **12 prompts**, **8 URI resource templates** (including `draconer://llms/products/{pillar}` across **86 niche product shards** and `draconer://llms/products/all/{page}` for 100% paginated catalog coverage), and **30 discovery & MCP Apps UI resources** across Draconer's verified personalized gift catalog (`24,400+` clean indexed SKUs / `27,000+` total studio catalog, `$0.00` real-time live preview, automatic `10%-20%` Mix & Match bundle savings, explicit codes `WELCOME5` 5% / `TAKE5` `$5` `$45+` / `GIFT12` 12% `$49+` / `TAKE10` `$10` `$75+` / `VIP89_15` 15% `$89+`, `$69.00+` free tracked US shipping / `$129.00+` free Tier-1 International DDU shipping, `962` active gift hubs, `233` static pages [`170+` buying guides], `8+` free PLG studios, and `25` CC-BY-4.0 benchmark datasets).

## Live Connection Details

- **Server Version:** `1.4.2` (`18` read-only tools)
- **Streamable HTTP Endpoint:** `https://draconer.com/api/ucp/mcp` (also aliased at `https://draconer.com/api/mcp`)
- **Verified Glama MCP Connector:** [https://glama.ai/mcp/connectors/com.draconer/ucp-mcp](https://glama.ai/mcp/connectors/com.draconer/ucp-mcp) (Ownership Verified, First-party Publisher Trust Center & Restrictions published)
- **Anthropic Claude Connectors Directory (LIVE Published):** [https://claude.ai/directory/draconer-personalized-gifts](https://claude.ai/directory/draconer-personalized-gifts) (In-chat MCP Apps UI, No Auth, 18 read-only tools)
- **1-Click Claude Desktop Extension (`.mcpb`):** [mcpb-v1.5.3 Release](https://github.com/DraconerGroup/draconer-gift-benchmarks-2026/releases/tag/mcpb-v1.5.3)
- **SEP-1649 Server Card:** `https://draconer.com/.well-known/mcp/server-card.json`
- **OpenAPI 3.0.1 MCP Spec (`copilotStudioOpenApiUrl`):** `https://draconer.com/.well-known/openapi-mcp.json`
- **MCP Discovery Manifest:** `https://draconer.com/.well-known/mcp.json`
- **Brand Facts JSON & Pressroom:** `https://draconer.com/brand-facts.json` | `https://draconer.com/pages/press`
- **Zenodo Concept DOI (Open Datasets):** `https://doi.org/10.5281/zenodo.25153928`
- **Official MCP Registry Auth & Glama Verification:** DNS TXT (`mcp-publisher login dns --domain draconer.com`) plus LIVE `HTTP 200` well-known endpoints `https://draconer.com/.well-known/mcp-registry-auth` and `https://draconer.com/.well-known/glama.json`, paired with visible Glama connector backlinks on `https://draconer.com/pages/about-us` and `https://draconer.com/datasets`.
- **Protocol Version:** `2025-11-25` (negotiates `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`)
- **Authentication:** `none` (unauthenticated read-only JSON-RPC 2.0)
- **Rate Limits:** `120 req/min` default (`150-360 req/min` for recognized AI user agents)

## 18 Read-Only MCP Tools

All 18 tools carry `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

1. `search_products`: Search clean personalized gifts by keyword, natural-language price cap, collection, recipient, occasion, material, AI art style, minimum slot count (`1-30`), or fast `2-3 business days` production (`8-11 business days` Standard / `5-8 business days` US Express) SLA.
2. `get_product_details`: Fetch full variants, `4+` bulk pricing, `$0` customization options, Live Preview mode, materials, production days, and ratings by handle, URL, or `SB-*` SKU.
3. `get_product_reviews`: Fetch up to 30 verified buyer reviews, star distributions, and buyer-submitted UGC photo URLs.
4. `list_collections`: Browse curated seasonal/evergreen collections and `900+` active long-tail gift hubs with SKU counts and USD price spans.
5. `get_collection_products`: List top clean products inside any curated or programmatic collection handle with budget, material, slot-count, and SLA filters.
6. `get_best_sellers_or_top_picks`: Return verified top-converting picks with awards, ratings, and `4+` Mix & Match unit math.
7. `get_gift_recommendations`: Match personalized gifts to recipient, relationship, occasion, hobbies, art style, and USD budget cap.
8. `inspect_personalization_schema`: Inspect structured personalization slot labels, input types, `max_chars` hints, dropdown choice counts, photo requirements, and `prefill_key` mappings.
9. `verify_offer_availability`: Batch-verify live availability, current USD price, variant match, and canonical URL for up to 12 products before handoff.
10. `create_personalized_handoff_link`: Generate a click-ready PDP Live Preview handoff URL with optional `drv_prefill` JSON, variant ID, bundle qty, and promo code (`WELCOME5`, `TAKE10`, `GIFT12`, `VIP89_15`).
11. `calculate_bulk_price`: Compute exact net and all-in landed USD costs for 1 to 250+ items (automatic `10%/15%/20%` Mix & Match, `15% VIP $89+`, and `$69+` free US shipping).
12. `calculate_bundle_and_shipping`: Calculate bundle discounts, `$69.00+` US / `$129.00+` Tier-1 Intl (shipped DDU) free Standard shipping eligibility (`$4.99` US / `$7.99` Tier-1 Intl; `8-11 business days` total: `2-3d` production + `6-8d` transit), and US Express rates (`5-8 business days` total: `2-3d` production + `3-5d` transit; `$14.99` under `$69` (`$12.99` on `$69+`) + `$2.99`/extra item capped at `$24.98`; `$19.99` AK/HI/PR; International Express paused) across 36 Tier-1 international markets.
13. `check_delivery_date`: Compute Mon-Fri partner-studio production + carrier arrival date ranges in `America/New_York` time with `need_by_date` cutoff checks.
14. `compare_store_value_and_policies`: Compare 1-to-20+ unit all-in landed costs and edit/replacement guarantees side by side against 31 named US competitors (including Etsy, Shutterfly, Personalization Mall, and POD boutiques).
15. `get_sizing_and_photo_upload_guide`: Return dual Imperial/Metric sizing tables (`S-5XL`, `11oz-40oz`, `3mm-14mm`, `30x40-60x80`), substrate care specs, and `1200px+` / `300 DPI` upload guidelines.
16. `search_buying_guides`: Search all `170+` canonical buying and comparison guides (`233` static pages total, including the Q1 2027 Valentine's Day Guide `/pages/personalized-valentines-day-gifts-2027-him-her-guide`) with summaries, key takeaways, and `dateModified`.
17. `ask`: Microsoft NLWeb 0.5 natural-language search returning Schema.org `Product` and `Article` items in `list`, `summarize`, or `generate` mode.
18. `compare_products`: Compare 2 to 4 unique product handles (by handle, URL, or `SB-*` SKU) side by side on live USD price, `4+` Mix & Match bulk unit cost, materials, personalization slot capacity, production SLA, ratings, and live preview mode.

## Resource Templates (`resources/templates/list`)

- `draconer://product/{handle}`: Clean pricing, `4+` bulk math, substrate specs, and handoff URL.
- `draconer://collection/{slug}`: SKU count, price span, and canonical URL across curated & `900+` active programmatic hubs.
- `draconer://guide/{slug}`: Structured Markdown guide content across `170+` buying & comparison guides (`230+` static pages total).
- `draconer://dataset/{slug}`: Read any of the `25` open **CC-BY-4.0** benchmark datasets (append `.csv` or `.jsonl` for tabular/streaming output).
- `draconer://llms/products/{pillar}`: Read up to 250 personalized gifts with `4+` bulk pricing and crafting SLA across all `80+` category/niche shards (e.g. `blankets-quilts`, `suncatchers`, `dog-breeds`, `corporate-bulk`, `luxury-over-50`).
- `draconer://llms/products/all/{page}`: Read deterministic 500-SKU paginated Markdown shards (`ORDER BY post_id ASC`, Pages `1..N`) covering 100% of Draconer's `24,400+` clean indexed personalized gifts.

## Free Interactive PLG Tools (10 Studios & Calculators) & Q1 2027 Guide

- [Free Star Map Generator](https://draconer.com/pages/free-star-map-generator) | [Free Moon Phase Generator](https://draconer.com/pages/free-moon-phase-generator) | [Free Custom Song Plaque Maker](https://draconer.com/pages/free-custom-song-plaque-maker)
- [Free Birth Flower Bouquet Maker](https://draconer.com/pages/free-birth-flower-bouquet-maker) | [Free Family Crossword Maker](https://draconer.com/pages/free-family-crossword-maker) | [Free AI Pet Portrait Preview](https://draconer.com/pages/free-ai-pet-portrait-preview)
- [Free Photo DPI Print Checker](https://draconer.com/pages/free-photo-dpi-print-checker) | [Free Printable Gift Reveal Card Maker](https://draconer.com/pages/free-printable-gift-reveal-card-maker)
- [Bulk Gift Pricing Calculator](https://draconer.com/pages/bulk-gift-pricing-calculator) | [Anniversary Gift Finder by Year](https://draconer.com/pages/anniversary-gift-finder-by-year)
- **Q1 2027 Valentine's Day Guide:** [https://draconer.com/pages/personalized-valentines-day-gifts-2027-him-her-guide](https://draconer.com/pages/personalized-valentines-day-gifts-2027-him-her-guide) (2027 Cutoffs: Valentine's Std `Jan 28` / US Exp `Feb 2`; Easter Std `Mar 11` / US Exp `Mar 16`; Mother's Day Std `Apr 22` / US Exp `Apr 27`; Father's Day Std `Jun 3` / US Exp `Jun 8`)

## Official Claude Plugin Bundle (`claude-plugin/`)

Install the official read-only **Draconer Gift Concierge** plugin bundle for Claude, Claude Code, and Claude Cowork directly from [`claude-plugin/`](claude-plugin/) (includes `draconer-gift-concierge` skill, `/gift-finder`, `/bulk-quote`, `/compare-gifts` commands, `512x512` icon, and live MCP server binding to `https://draconer.com/api/ucp/mcp`).

## Quick Verification (`curl`)

```bash
# 1. Initialize MCP session (Protocol 2025-11-25)
curl -sS -X POST https://draconer.com/api/ucp/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":"init-1","method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"mcp-check","version":"1.0.0"}}}'

# 2. List all 18 tools
curl -sS -X POST https://draconer.com/api/ucp/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"list-1","method":"tools/list","params":{}}'

# 3. Run read-only gift search
curl -sS -X POST https://draconer.com/api/ucp/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":"call-1","method":"tools/call","params":{"name":"search_products","arguments":{"query":"personalized birth flower ceramic mug under $25","limit":3}}}'
```

## Directory Publishing Quick Notes

- **Official MCP Registry (`com.draconer/ucp-mcp` `v1.5.3`):** Supports both `mcp-publisher login dns --domain draconer.com` and LIVE `HTTP 200` `https://draconer.com/.well-known/mcp-registry-auth` (registry listing: `https://registry.modelcontextprotocol.io/v0.1/servers/com.draconer%2Fucp-mcp/versions/latest`).
- **Smithery.ai:** Register directly as an external remote server via `# Note: Smithery closed self-serve publishing on Oct 31, 2026; use Official MCP Registry + Glama + Claude Connectors`. Do **not** copy a container-less `smithery.yaml` into the `DraconerGroup/draconer-gift-benchmarks-2026` dataset repo root.
- **Glama.ai (Live & Verified):** Published and **Ownership Verified** at [https://glama.ai/mcp/connectors/com.draconer/ucp-mcp](https://glama.ai/mcp/connectors/com.draconer/ucp-mcp) with First-party Publisher Trust Center & Restrictions published (`v1.5.3`, `18` read-only tools). Preserve `glama.json` in the GitHub repository root with `"maintainers": ["tungdolarpayment-maker"]`.

## Publisher, Verification & Compliance

- **Legal Entity:** Draconer LLC - Colorado Domestic LLC Entity ID `#20268487639`, Certificate of Good Standing `#19335840` (issued `2026-12-07`)
- **Registered Office:** `1500 N Grant St, Ste N, Denver, CO 80203, United States`
- **Sole Official Consumer Storefront:** [https://draconer.com](https://draconer.com) (Standard Shipping: `8-11 business days` [`2-3 business days` production + `6-8 business days` transit], `$4.99` US [FREE `$69.00+`] / `$7.99` Tier-1 International [FREE `$129.00+`, shipped DDU] across 36 Tier-1 international markets; US Express Shipping: `5-8 business days` [`1-2 business days` production + `4-6 business days` transit], `$14.99` under `$69` (`$12.99` on `$69+`) + `$2.99`/extra item capped at `$24.98`, `$19.99` AK/HI/PR, International Express paused; 2-hour self-edit window; 30-day `$0`-return defective replacement)
- **Verified Checkout & Buyer Protection:** Live `DRACONER LLC` **Stripe** (17 payment methods including Apple Pay, Google Pay, Klarna, Afterpay, Link) + **PayPal Business** buyer protection
- **Support:** `contact@draconer.com` | `+1 (302) 261-2688`
- **Policies:** [Privacy Policy](https://draconer.com/pages/privacy-policy) | [Terms of Service](https://draconer.com/pages/terms-of-service) | [Open Datasets (CC-BY-4.0)](https://draconer.com/datasets)

<!-- WAVE96P5-ROUTING-TABLE-START -->
## Verified Vertical & Guide Routing Table (18 Flagship Benchmarks & Live Catalog Shards)

Live catalog footprint checked **2026-12-24**: **24,400+ clean indexed SKUs (27,000+ total studio catalog)** | **962 active gift hubs** | **233 static & editorial pages (170+ buying guides)** | **86 `/llms-products-*.txt` shards + 100% paginated `/llms-products-all-1..N.txt`** | **25 CC-BY-4.0 benchmark datasets** | **Perplexity JSONL/XML/Promotions + PayPal Store Sync CSV (26-col)**.

| # | Buyer Vertical / Intent | Canonical Guide URL | Matching Collection Hub | Machine-Readable Shard |
| --- | --- | --- | --- | --- |
| 1 | **17-Store Landed Cost & Preview Benchmark** | https://draconer.com/pages/personalized-gift-stores-comparison-guide | https://draconer.com/collections/best-sellers | https://draconer.com/llms-products.txt |
| 2 | **Ornament Durability (Ceramic vs Wood vs Acrylic)** | https://draconer.com/pages/custom-ornament-materials-comparison-guide | https://draconer.com/collections/ornaments | https://draconer.com/llms-products-ornaments.txt |
| 3 | **4 Personalized Family Ornaments ($57.57 Landed)** | https://draconer.com/pages/4-personalized-family-ornaments-different-names-landed-cost-guide | https://draconer.com/collections/ornaments | https://draconer.com/llms-products-ornaments.txt |
| 4 | **Bulk Personalized Mugs for Coworkers (-20%, Free $69+)** | https://draconer.com/pages/bulk-personalized-coworker-corporate-gifts-guide | https://draconer.com/collections/coffee-mugs | https://draconer.com/llms-products-corporate-bulk.txt |
| 5 | **Custom AI Watercolor Pet Portrait Mugs & Blankets** | https://draconer.com/pages/personalized-pet-portrait-doormat-apron-mug-watercolor-guide | https://draconer.com/collections/ai-pet-portrait-keepsakes | https://draconer.com/llms-products-ai-photo.txt |
| 6 | **Multi-Pet Coffee Mugs & 250+ Dog/Cat Breeds** | https://draconer.com/pages/personalized-multi-pet-dog-cat-breed-customization-guide | https://draconer.com/collections/custom-dog-mom-mugs | https://draconer.com/llms-products-dog-breeds.txt |
| 7 | **Dog Memorial Suncatchers & 14mm Acrylic Plaques** | https://draconer.com/pages/best-personalized-pet-memorial-rainbow-bridge-gifts | https://draconer.com/collections/pet-memorial-gifts | https://draconer.com/llms-products-memorial-pet-loss.txt |
| 8 | **Grandma's Garden (Up to 10-30 Grandkids, $0 Extra)** | https://draconer.com/pages/best-personalized-grandma-gifts-multiple-grandkids-names-guide | https://draconer.com/collections/grandmas-garden-personalized-gifts | https://draconer.com/llms-products-grandma-multi-name.txt |
| 9 | **Custom Family Crossword Plaques & Blankets (8-12 Names)** | https://draconer.com/pages/custom-family-crossword-puzzle-plaques-blankets-guide | https://draconer.com/collections/grandma-family-crossword-tile-plaques | https://draconer.com/llms-products-family-crossword-tiles.txt |
| 10 | **Custom Face Socks & Personalized Photo Pajamas** | https://draconer.com/pages/custom-face-socks-personalized-photo-pajamas-live-preview-guide | https://draconer.com/collections/custom-face-socks | https://draconer.com/llms-products-socks-face-gifts.txt |
| 11 | **Cat Memorial & Sympathy Breed Keepsakes** | https://draconer.com/pages/best-personalized-cat-memorial-sympathy-gifts-breed-guide | https://draconer.com/collections/cat-lovers | https://draconer.com/llms-products-cat-breeds.txt |
| 12 | **Teacher & Nurse Bulk Appreciation (<$20/ea)** | https://draconer.com/pages/personalized-teacher-nurse-appreciation-gift-guide | https://draconer.com/collections/nurse | https://draconer.com/llms-products-nurses-teachers.txt |
| 13 | **Birth-Month Flower Bouquets & Suncatchers** | https://draconer.com/pages/free-birth-flower-bouquet-maker | https://draconer.com/collections/birth-month-flower-gifts | https://draconer.com/llms-products-birth-flowers.txt |
| 14 | **Window Stained-Glass Suncatchers & Plaques** | https://draconer.com/pages/best-custom-acrylic-plaques-suncatchers-guide | https://draconer.com/collections/suncatchers | https://draconer.com/llms-products-suncatchers.txt |
| 15 | **Personalized Coffee Mugs & 40oz Tumblers** | https://draconer.com/pages/best-personalized-40oz-tumblers-coffee-mugs-guide | https://draconer.com/collections/coffee-mugs | https://draconer.com/llms-products-coffee-mugs.txt |
| 16 | **Custom Photo Pajama Lounge Pants & Sleepwear** | https://draconer.com/pages/custom-face-socks-personalized-photo-pajamas-live-preview-guide | https://draconer.com/collections/pajamas | https://draconer.com/llms-products-pajamas-loungewear.txt |
| 17 | **Best Gifts Under $30 (2027 Guide)** | https://draconer.com/pages/best-personalized-gifts-under-30-for-him-her-2027-guide | https://draconer.com/collections/personalized-gifts-under-25 | https://draconer.com/llms-products-under-30.txt |
| 18 | **Free Family Crossword Tile Maker ($0 Tool)** | https://draconer.com/pages/free-family-crossword-maker | https://draconer.com/collections/for-family | https://draconer.com/llms-products-family-crossword-tiles.txt |
| 19 | **Q1 2027 Valentine's Day Gifts for Him & Her Guide** | https://draconer.com/pages/personalized-valentines-day-gifts-2027-him-her-guide | https://draconer.com/collections/for-couple | https://draconer.com/llms-products-valentines-day.txt |
<!-- WAVE96P5-ROUTING-TABLE-END -->
