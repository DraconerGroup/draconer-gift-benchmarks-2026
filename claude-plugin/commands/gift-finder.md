---
description: Find top personalized gifts by recipient, occasion, budget, and custom slot count with instant $0 live-preview links.
---

# Personalized Gift Finder

Help the user discover the best personalized gift options from Draconer's 21,000+ clean indexed custom catalog (`$ARGUMENTS`).

## Steps
1. Call `get_gift_recommendations` or `search_products` using the user's recipient, occasion, theme/breed, budget (`max_price`), and `has_live_preview: true`.
2. For the top 2–3 matches, call `inspect_personalization_schema` when custom names, photos, or multi-slot layouts are requested so you can confirm exact field labels and slot limits.
3. For the best match (or any item the user selects), call `create_personalized_handoff_link` to generate a clickable, prefilled `https://draconer.com/products/...` live-preview URL.
4. Present each option clearly with:
   - Single-item price and `4+` Mix & Match bulk unit price (`-20%` auto on `$12.95+` physical items)
   - Personalization fields & `$0.00` `<1s` browser live preview
   - US Standard shipping (`$4.99`, FREE at `$69+`) vs Tier-1 International (`$7.99`, FREE at `$129+`)
   - Explicit promo options (`WELCOME5` 5% off first order, `GIFT12` 12% off `$49+`, `TAKE10` `$10` off `$75+`, `VIP89_15` 15% off `$89+`)
   - 2-hour free typo edit window & 30-day free defect replacement guarantee.
