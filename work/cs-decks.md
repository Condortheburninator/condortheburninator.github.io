---
title: CS value review decks
verb: PRESENT
used_by: [CSMs]
stack: [Snowflake SQL, TypeScript, Google Slides API, Slack]
when: 2025-12 → now
done: 2026-05-15
metric: ~$253k a year saved → 1 Slack command
---

# A merchant's value review deck, from one Slack command

CSMs had no SQL or AI access to the data at the time, so a monthly value review deck meant opening Omni dashboards, copying numbers and screenshotting charts into slides. About 30 minutes a deck. Now a CSM types /deck in Slack, picks an account, any date range and a comparison (year over year or the period before), and a finished Google Slides deck comes back in the thread with that merchant's numbers, trends and charts filled in.

## Results
- V1: ~$253k a year of CSM time on monthly decks, now one Slack command
- ~30 minutes of Omni dashboards, copied numbers and chart screenshots per deck → one /deck in Slack
- V0.5 yearly reviews: ~$15.8k of CSM time, in one batch
- V0 BFCM recaps: ~$4.9k of CSM time in BFCM week
- Decks failing when many ran at once: 30-50% → 0

## Unlocked
- Decks on demand from Slack: custom date ranges, compared year over year or to the period before (live)
- A new deck type is a checklist (live)
- Reliable in a rush (live)
- Room to grow: 60+ slides with AI-written analysis, built on by the SE team (live)

## How a deck gets built
1. Ask: /deck in Slack, with an account, date range and comparison
2. Query: one row per merchant, a column per slide element
3. Copy: a tagged Google Slides template
4. Fill: numbers, coloured trends and charts
5. Send: the link in the Slack thread

## Versions
V0 BFCM recaps, Apps Script (2025-12) → V0.5 yearly reviews (2026-01-06) → V1 /deck in Slack (2026-01-13) → V1 reliable under load (2026-05 → now)
