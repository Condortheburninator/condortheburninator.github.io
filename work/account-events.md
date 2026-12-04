---
title: Win alerts
verb: ALERT
used_by: [CS, Plus, Solutions Engineering]
stack: [dbt, Snowflake, n8n, Slack, Omni]
when: 2026-08 → 2026-11
done: 2026-10-01
metric: 2,617 events across 892 shops
---

# Every account's wins and warnings, in one table

Wins and risk signals for every account land in one versioned table. Win alerts in Slack were the first thing built on it.

## Results
- 2,617 events across 892 shops in the first two months
- 8 event types, each one small dbt model
- 15 rule versions tracked
- 61 of 61 wins matched the old alert before it was retired

## Unlocked
- One timeline per account for Slack, Omni and Claude (live)
- New events are one dbt model, no new pipeline (live)
- Reused by our internal AI agent for Solutions Engineering alerts (live)
- Interim alert retired (retired)

## How it works
1. Produce: one dbt model per event type
2. Log: insert-only, re-runs add nothing
3. Version: a hash of each rule's SQL
4. Notify: dbt webhook to n8n, each event claimed once
5. Post: one wins channel, CSM and strategist cc'd
