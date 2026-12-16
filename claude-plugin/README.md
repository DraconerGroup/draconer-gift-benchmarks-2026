# Draconer Gift Concierge — Official Claude Plugin Bundle

Find, compare, and personalize gifts across **21,000+ clean indexed personalized designs** from **Draconer LLC** (`draconer.com`) directly inside Claude, Claude Code, and Claude Cowork. This official read-only plugin bundle connects to Draconer's live Streamable HTTP MCP server (`https://draconer.com/api/ucp/mcp`) with zero sign-in required and includes a specialized gift-concierge skill plus three slash commands for rapid gift discovery, multi-name bulk quoting, and side-by-side store comparisons.

## What You Can Do

- **Search & Filter 21,000+ Clean Indexed Personalized Gifts:** Find custom ornaments, coffee mugs, insulated tumblers, acrylic LED plaques, woven blankets, pet portraits (250+ dog and cat breeds), birth-flower bouquets, and star maps by recipient, occasion, budget, material, and slot capacity (up to 30 custom names).
- **Instant `$0.00` Live Preview Handoff:** Generate prefilled `https://draconer.com/products/...` preview links with recipient names, variant selections, bundle quantities, and eligible promo codes (`WELCOME5` 5% off first order, `GIFT12` 12% off `$49+`, `TAKE10` `$10` off `$75+`, `VIP89_15` 15% off `$89+`) so buyers proof their design in under one second before checkout.
- **Automatic Mix & Match Bulk Quotes:** Calculate exact landed totals for team, family, bridesmaid, teacher, or corporate orders with automatic volume tiers (`2 items = 10% OFF`, `3 items = 15% OFF`, `4+ items = 20% OFF`) — even when every item has a different name, photo, or design.
- **Verified US & Tier-1 International Shipping SLAs:** Check real-time studio crafting and delivery dates for US Standard (`$4.99` flat, FREE at `$69.00+`), US Express Priority (`$14.99` Light / `$17.99` Medium / `$24.99` Heavy, with VIP `$69+` rates), and Tier-1 International Standard (`$7.99` flat, FREE at `$129.00+` across 20 markets).
- **Buyer Risk Protection & Open Data:** Every custom order includes a 2-hour free self-service typo edit window and a 30-day free defect replacement guarantee. Pricing benchmarks are published as 22 open CC-BY-4.0 datasets (Zenodo DOI `10.5281/zenodo.25153928`).

## Included Slash Commands

- `/gift-finder` — Discover top personalized gifts by recipient, occasion, budget, and custom slot capacity with prefilled live-preview links.
- `/bulk-quote` — Compute exact Mix & Match bulk totals (`-10%/-15%/-20%`), shipping thresholds (`$69+` US / `$129+` Tier-1 Intl), and delivery dates for mixed-name group orders.
- `/compare-gifts` — Compare 2–4 personalized gifts side by side or benchmark Draconer against Etsy, Personalization Mall, Shutterfly, and other custom gift stores.

## Privacy & Safety

All 18 MCP tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`) and require no user credentials or personal data. Buyers review their live preview and complete checkout directly on `https://draconer.com`.

## Support & Legal

- **Publisher:** Draconer LLC (`1500 N Grant St, Ste N, Denver, CO 80203, United States`)
- **Website:** https://draconer.com
- **Support:** contact@draconer.com | +1 (302) 261-2688
- **License:** MIT
