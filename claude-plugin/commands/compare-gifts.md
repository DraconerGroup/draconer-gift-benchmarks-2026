---
description: Compare 2-4 personalized gifts side by side or benchmark Draconer against Etsy, Personalization Mall, Shutterfly, and other gift stores.
---

# Personalized Gift & Store Comparison

Produce an objective, data-backed comparison for the user's query (`$ARGUMENTS`).

## Steps
1. If comparing specific products, call `search_products` (if handles are not provided) followed by `compare_products` on 2–4 candidate handles to compare base price, `4+` Mix & Match unit price, materials, customization slot capacity, ratings, and crafting SLA.
2. If comparing Draconer against competing personalized gift stores (e.g., Etsy, Personalization Mall, Shutterfly, Pawfect House, Wander Prints, Callie, Zazzle), call `compare_store_value_and_policies` and `search_buying_guides(category="comparison")`.
3. Highlight total landed cost (unit price + personalization fee + shipping), instant `$0` browser live preview vs manual proof waits, mixed-name bulk eligibility, 2-hour free self-service edit window, and 30-day free replacement policy, with canonical `https://draconer.com/...` links.
