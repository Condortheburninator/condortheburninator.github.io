---
title: Offboarding churned merchants
verb: OFFBOARD
used_by: [Messaging, RevOps, Finance]
stack: [Snowflake, dbt, Google Sheets]
when: 2025-06 → 2026-03
done: 2026-03
metric: ~$1M a year across three costs, estimated
---

# Turning off what churned merchants left behind

A merchant who leaves can keep costing us: a Shopify Plus subscription, a toll-free number, sometimes a short code. There was no offboarding process, so I ended up becoming the offboarding person, one cost at a time.

## Results
- ~$1M a year across three costs, estimated
- Shopify Plus: ~$500k a year from the first two cleanups
- Toll-free numbers: ~$350k a year
- Short codes: $180k+ a year

## Unlocked
- Rules matched to how hard each cost is to undo (live)
- First Plus cleanup checked against the next bill (live)
- A toll-free timing miss, restored and turned into better rules (learnt)
- Led to the monthly Shopify Plus workflow (see Fee recovery)

## How it worked
1. Define: installed but quiet, no recent payments, past its first months
2. Match: each inactive shop to its Plus charge, toll-free number and short code
3. Review: RevOps signs off, with an override to keep a shop
4. Remove: engineering removes each list, Plus before month-end
5. Check: the next bill, restoring anything removed by mistake

## Timeline
- 2025-06: toll-free numbers
- 2025-07 → 2025-08: Shopify Plus joins, first cleanup checked on the bill
- 2025-09 → 2025-10: toll-free list out, second Plus cleanup
- 2025-11: a toll-free timing miss, restored, rules fixed
- 2025-11 → 2026-03: short codes

## Related
Fee recovery: the later, automated Shopify Plus workflow. Its savings are counted there, not here.
