---
name: snapprice-pricing
description: |
  Estimated market value for a secondhand item, from text or a photo, plus a live check and price comparison for an eBay listing. SnapPrice on Livecheck. Pay per call with x402 (USDC on Base). No account or API key. Estimates come from current eBay listings, with pricing data from SnapPrice. If no estimate can be made the call is not charged.

  USE FOR:
  - Pricing an item before listing, buying or reselling it
  - Pricing a short list of items (up to 10) in one call
  - Checking that an eBay listing is still for sale and comparing its asking price with an estimate
  - Working out take-home after selling fees on eBay, Mercari, Poshmark, Depop, Facebook Marketplace and Etsy

  NOT FOR:
  - Exact or guaranteed prices. These are estimates from current listings.
  - Sold-price history. Estimates are based on current eBay listings.
  - Listings on sites other than eBay (POST /v1/deal supports eBay links).

  TRIGGERS:
  - "what is this worth", "what could I sell this for", "price this item"
  - "is this a good deal", "is this eBay listing still available"
  - "what would I take home after fees"
metadata:
  version: "0.1.0"
---

# SnapPrice on Livecheck: estimated market value

Base URL: `https://livecheck.fly.dev`. Pricing data from SnapPrice. Payment is x402 (USDC on Base) through Livecheck.

## Calls

- `POST /v1/price` ($0.02): `{"item": "Nike Air Max 90 size 10", "condition": "Good"}`
- `POST /v1/price/photo` ($0.08): `{"image_base64": "...", "hint": "optional"}`, photo up to about 6 MB
- `POST /v1/price/batch` ($0.15): `{"items": [{"item": "...", "condition": "Good"}]}`, up to 10 items
- `POST /v1/deal` ($0.05): `{"url": "<eBay listing URL>", "item": "<optional, exact model, max 160 chars>"}`
- `GET /v1/fees?price=230` (free): take-home table

Use `npx agentcash@0.17.1 fetch` for the paid routes:

```bash
npx agentcash@0.17.1 fetch https://livecheck.fly.dev/v1/price -m POST -b '{"item": "Nike Air Max 90 size 10", "condition": "Good"}'
```

Setup (CLI install, wallet, funding) is the same as for the `livecheck` skill: see its [getting-started rules](../livecheck/rules/getting-started.md).

## What you get back

An estimated market value: `price.low`, `price.typical`, `price.high`, `sample_size`, `basis` (`active_listings`), `confidence` (`low` or `medium`), and `take_home_at_typical` for six marketplaces, with `fee_table_version` and `as_of`. `/v1/deal` adds `live`, `checked_at`, `discount_pct`, `verdict` and a resale section: a verdict (great_deal, good_deal, fair_price, overpriced, or unclear with a reason and next step when the market estimate is too uncertain). Add "item" with the exact model to price a listing precisely.

## Charging

A call is charged only when it returns an answer. These return an error and are not charged: `no_data` (404), photo not identified (422), photo too large (413), and upstream problems (502, 504; wait for `Retry-After` and try again). For `/v1/deal`: a closed or sold out listing is a real answer and is charged; every error on `/v1/deal` is not charged, including 422 `status_unknown` (listing status cannot be determined), `listing_unavailable` and `not_identified`.

Not charged means the payment is never settled, so there is nothing to refund. The one exception is the same as for every Livecheck route: if settlement itself runs past 5 seconds you get 503 `payment_status_unknown`; wait 60 seconds and retry with the same payment, not a new one. After payment_status_unknown, retry at most 2 times (each after Retry-After), reusing the same payment credential; then stop and report the payment_status_unknown error to the user instead of retrying again.

## Notes for agents

- Say "estimated market value", not "sold price". Show `as_of` and `sample_size` when you report a number.
- Use `condition` when you know it; the estimate depends on it.
- `/v1/deal` words: live, closed or sold out, status unknown.
- If verdict is unclear, read next_step and call again with item set to the exact model and what's included.
