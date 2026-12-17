---
description: Calculate exact Mix & Match bulk totals (2=-10%, 3=-15%, 4+=-20% even with different names) plus US/Intl shipping and arrival dates.
---

# Mix & Match Bulk Gift Quote

Calculate an exact all-in landed cost and delivery timeline for the user's group, family, bridal party, or corporate gift order based on the user's request.

## Steps
1. If a specific product handle is not given, call `search_products` to match a suitable SKU and verify its live USD unit price.
2. Call `calculate_bundle_and_shipping` (or `calculate_bulk_price`) with the exact quantity, destination country (`US` or Tier-1 international), and shipping speed (`standard` or `express`).
3. Call `check_delivery_date` with `country_code` and `need_by_date` (if an event deadline is mentioned) to verify crafting + carrier arrival dates.
4. Call `create_personalized_handoff_link` with `bundle_qty` set to the requested quantity so the buyer lands directly on the bundle tray.
5. Clearly distinguish automatic Mix & Match volume savings (2 = 10% OFF, 3 = 15% OFF, 4+ = 20% OFF, different names and designs allowed on USD 12.95+ physical items) from explicit single-order coupon codes (`WELCOME5`, `GIFT12`, `TAKE10`, `VIP89_15`), and show exact US (USD 69+) vs Tier-1 International (USD 129+) free-shipping thresholds.
