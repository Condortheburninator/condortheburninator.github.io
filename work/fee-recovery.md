---
title: Fee recovery
verb: RECOVER
version: 2
used_by: [RevOps, Billing, Finance]
stack: [n8n, Snowflake, Gmail, Google Sheets, Slack]
when: 2026-07 → now
done: 2026-09-11
metric: ~$336k a year in unused subscriptions
---

# Cancelling the subscriptions nobody was using

Postscript pays a monthly subscription per Shopify Plus merchant with the app installed, churned or not. There was no offboarding process, so I built one.

## Results
- ~$336k a year in unused subscriptions, across five monthly runs
- ~$188k a year from the first cleanup
- 382 storefront installs cancelled
- Monthly pass: manual → hands-off (n8n)

## Unlocked
- An offboarding process for churned merchants (live)
- Runs itself: n8n requests the file, waits, nudges and posts the review (live)
- Savings confirmed against the next month's bill (live)
- Human review on every shop, reversible (live)

## How it runs
1. Ask: on the 10th, email the billing team for the itemised charges
2. Wait: check the thread every morning, nudge after three quiet days
3. Read: unzip, parse CSV or XLSX, archive the original
4. Classify: churn, contracts, activity and billing status in Snowflake
5. Share: review sheet for RevOps, Slack summary for Billing

## Versions
Offboarding groundwork (2025-06 → 2026-03) → one command (v1, 2026-07) → n8n (v2, 2026-09)

Built on the inactive-shop rules from Offboarding churned merchants.
