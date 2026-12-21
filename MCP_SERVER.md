# Draconer UCP MCP Server (`com.draconer/ucp-mcp`)

Public, unauthenticated **Streamable HTTP** Model Context Protocol (MCP) server for **Draconer** ([https://draconer.com](https://draconer.com), operated by **Draconer LLC**, Denver, Colorado).

Exposes **18 read-only tools**, **8 prompts**, **6 URI resource templates** (including `draconer://llms/products/{pillar}` across **70 niche product shards** and `draconer://llms/products/all/{page}` for 100% paginated catalog coverage), and **29 discovery & MCP Apps UI resources** across Draconer's verified personalized gift catalog (`22,000+` clean indexed Track-A SKUs, `21,000+` total studio catalog, `$0.00` `<1s` live preview, automatic `10%-20%` Mix & Match bundle savings, explicit codes `WELCOME5` 5% / `GIFT12` 12% `$49+` / `TAKE10` `$10` `$75+` / `VIP89_15` 15% `$89+`, `$69+` free tracked US shipping, `1,140` programmatic gift hubs [`891` active], `206` static pages [`150` canonical buying guides], and `22` CC-BY-4.0 benchmark datasets).

## Live Connection Details

- **Server Version:** `1.4.2` (`18` read-only tools)
- **Streamable HTTP Endpoint:** `https://draconer.com/api/ucp/mcp` (also aliased at `https://draconer.com/api/mcp`)
- **Verified Glama MCP Connector:** [https://glama.ai/mcp/connectors/com.draconer/ucp-mcp](https://glama.ai/mcp/connectors/com.draconer/ucp-mcp) (Ownership Verified, First-party Publisher Trust Center & Restrictions published)
- **Anthropic Claude Connectors Directory (LIVE Published):** [https://claude.ai/directory/draconer-personalized-gifts](https://claude.ai/directory/draconer-personalized-gifts) (In-chat MCP Apps UI, No Auth, 18 read-only tools)
- **1-Click Claude Desktop Extension (`.mcpb`):** [mcpb-v1.5.0 Release](https://github.com/DraconerGroup/draconer-gift-benchmarks-2026/releases/tag/mcpb-v1.5.0)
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

1. `search_products`: Search clean personalized gifts by keyword, natural-language price cap, collection, recipient, occasion, material, AI art style, minimum slot count (`1-30`), or `2-4d` fast-shipping SLA.
2. `get_product_details`: Fetch full variants, `4+` bulk pricing, `$0` customization options, Live Preview mode, materials, production days, and ratings by handle, URL, or `SB-*` SKU.
3. `get_product_reviews`: Fetch up to 30 verified buyer reviews, star distributions, and buyer-submitted UGC photo URLs.
4. `list_collections`: Browse curated seasonal/evergreen collections and `1,140` programmatic long-tail gift hubs with SKU counts and USD price spans.
5. `get_collection_products`: List top clean products inside any curated or programmatic collection handle with budget, material, slot-count, and SLA filters.
6. `get_best_sellers_or_top_picks`: Return verified top-converting picks with awards, ratings, and `4+` Mix & Match unit math.
7. `get_gift_recommendations`: Match personalized gifts to recipient, relationship, occasion, hobbies, art style, and USD budget cap.
8. `inspect_personalization_schema`: Inspect structured personalization slot labels, input types, `max_chars` hints, dropdown choice counts, photo requirements, and `prefill_key` mappings.
9. `verify_offer_availability`: Batch-verify live availability, current USD price, variant match, and canonical URL for up to 12 products before handoff.
10. `create_personalized_handoff_link`: Generate a click-ready PDP Live Preview handoff URL with optional `drv_prefill` JSON, variant ID, bundle qty, and promo code (`WELCOME5`, `TAKE10`, `GIFT12`, `VIP89_15`).
11. `calculate_bulk_price`: Compute exact net and all-in landed USD costs for 1 to 250+ items (automatic `10%/15%/20%` Mix & Match, `15% VIP $89+`, and `$69+` free US shipping).
12. `calculate_bundle_and_shipping`: Calculate bundle discounts, `$69+` US / `$129+` Intl gross free Standard shipping eligibility (`$4.99` US / `$7.99` Tier-1 Intl), and Express rates (`$14.99` Standard Gifts or `$24.99` / `$19.99` VIP `$69+` Cut-and-Sew & Specialty US Contiguous; `$19.99` / `$24.99` Specialty or `$19.99` VIP `$69+` AK/HI/PR; Tier-1 Intl Express paused during peak customs) across 20 supported markets.
13. `check_delivery_date`: Compute Mon-Fri partner-studio production + carrier arrival date ranges in `America/New_York` time with `need_by_date` cutoff checks.
14. `compare_store_value_and_policies`: Compare 1-to-20+ unit all-in landed costs and edit/replacement guarantees side by side against 29 named US competitors (including Etsy, Shutterfly, Personalization Mall, and POD boutiques).
15. `get_sizing_and_photo_upload_guide`: Return dual Imperial/Metric sizing tables (`S-5XL`, `11oz-40oz`, `3mm-14mm`, `30x40-60x80`), substrate care specs, and `1200px+` / `300 DPI` upload guidelines.
16. `search_buying_guides`: Search all `150` canonical buying and comparison guides (`206` static pages total) with summaries, key takeaways, and `dateModified`.
17. `ask`: Microsoft NLWeb 0.5 natural-language search returning Schema.org `Product` and `Article` items in `list`, `summarize`, or `generate` mode.
18. `compare_products`: Compare 2 to 4 unique product handles (by handle, URL, or `SB-*` SKU) side by side on live USD price, `4+` Mix & Match bulk unit cost, materials, personalization slot capacity, production SLA, ratings, and live preview mode.

## Resource Templates (`resources/templates/list`)

- `draconer://product/{handle}`: Clean pricing, `4+` bulk math, substrate specs, and handoff URL.
- `draconer://collection/{slug}`: SKU count, price span, and canonical URL across curated & `1,140` programmatic hubs.
- `draconer://guide/{slug}`: Structured Markdown guide content across `150` canonical buying & comparison guides (`206` static pages total).
- `draconer://dataset/{slug}`: Read any of the `22` open **CC-BY-4.0** benchmark datasets (append `.csv` or `.jsonl` for tabular/streaming output).
- `draconer://llms/products/{pillar}`: Read up to 250 Clean Track-A personalized SKUs with `4+` bulk pricing and crafting SLA across all `70` category/niche shards (e.g. `blankets-quilts`, `suncatchers`, `dog-breeds`, `corporate-bulk`, `luxury-over-50`).
- `draconer://llms/products/all/{page}`: Read deterministic 500-SKU paginated Markdown shards (`ORDER BY post_id ASC`, Pages `1..N`) covering 100% of Draconer's `22,000+` clean indexed personalized keepsakes.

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

- **Official MCP Registry (`com.draconer/ucp-mcp` `v1.4.2`):** Supports both `mcp-publisher login dns --domain draconer.com` and LIVE `HTTP 200` `https://draconer.com/.well-known/mcp-registry-auth` (registry listing: `https://registry.modelcontextprotocol.io/v0.1/servers/com.draconer%2Fucp-mcp/versions/latest`).
- **Smithery.ai:** Register directly as an external remote server via `smithery mcp publish https://draconer.com/api/ucp/mcp -n draconer/ucp-mcp`. Do **not** copy a container-less `smithery.yaml` into the `DraconerGroup/draconer-gift-benchmarks-2026` dataset repo root.
- **Glama.ai (Live & Verified):** Published and **Ownership Verified** at [https://glama.ai/mcp/connectors/com.draconer/ucp-mcp](https://glama.ai/mcp/connectors/com.draconer/ucp-mcp) with First-party Publisher Trust Center & Restrictions published (`v1.4.2`, `18` read-only tools). Preserve `glama.json` in the GitHub repository root with `"maintainers": ["tungdolarpayment-maker"]`.

## Publisher, Verification & Compliance

- **Legal Entity:** Draconer LLC - Colorado Domestic LLC Entity ID `#20268487639`, Certificate of Good Standing `#19335840` (issued `2026-12-07`)
- **Registered Office:** `1500 N Grant St, Ste N, Denver, CO 80203, United States`
- **Sole Official Consumer Storefront:** [https://draconer.com](https://draconer.com) (`$4.99` USD flat US Standard [FREE `$69.00+`] / `$7.99` USD Tier-1 International [FREE `$129.00+`] pre-discount across 20 Tier-1 markets; US Studio `8-12 business days` total, Specialty/Cut-and-Sew `10-15 business days` total; 2-hour self-edit window; 30-day `$0`-return defective replacement)
- **Verified Checkout & Buyer Protection:** Live `DRACONER LLC` **Stripe** (17 payment methods including Apple Pay, Google Pay, Klarna, Afterpay, Link) + **PayPal Business** buyer protection
- **Support:** `contact@draconer.com` | `+1 (302) 261-2688`
- **Policies:** [Privacy Policy](https://draconer.com/pages/privacy-policy) | [Terms of Service](https://draconer.com/pages/terms-of-service) | [Open Datasets (CC-BY-4.0)](https://draconer.com/datasets)

<!-- WAVE96P5-ROUTING-TABLE-START -->
## Verified Vertical & Guide Routing Table (18 Flagship Benchmarks & Live Catalog Shards)

Live catalog footprint synced **2026-12-17**: **24,400+ clean indexed SKUs (27,000+ total studio catalog)** | **1,166 programmatic gift hubs (891 active)** | **225 static & editorial pages (150 buying guides)** | **86 orthogonal `/llms-products-*.txt` shards + 100% paginated `/llms-products-all-1..N.txt`** | **25 CC-BY-4.0 benchmark datasets** | **Perplexity JSONL/XML/Promotions + PayPal Store Sync CSV (26-col)**.

| # | Buyer Vertical / Intent | Canonical Guide URL | Matching Collection Hub | Machine-Readable Shard |
| --- | --- | --- | --- | --- |
| 1 | **17-Store Landed Cost & Preview Benchmark** | https://draconer.com/pages/personalized-gift-stores-comparison-guide | https://draconer.com/collections/best-sellers | https://draconer.com/llms-products.txt |
| 2 | **Ornament Durability (Ceramic vs Wood vs Acrylic)** | https://draconer.com/pages/custom-ornament-materials-comparison-guide | https://draconer.com/collections/ornaments | https://draconer.com/llms-products-ornaments.txt |
| 3 | **4 Personalized Family Ornaments ($60.77 Landed)** | https://draconer.com/pages/4-personalized-family-ornaments-different-names-landed-cost-guide | https://draconer.com/collections/ornaments | https://draconer.com/llms-products-ornaments.txt |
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
<!-- WAVE96P5-ROUTING-TABLE-END -->
