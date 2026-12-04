---
title: Slack channel mapping
verb: MAP
used_by: [Onboarding, CS, Plus]
stack: [Python, dbt, Snowflake, Slack API]
when: 2026-05 → 2026-11
done: 2026-11
metric: 4,800 channels mapped
---

# Which Slack channel is which customer?

## Problem
29% of external onboarding channels
were tied to an account.

## Built
1. Match: 4,800 channels → 400+ accounts
2. Update Salesforce: internal + external
   channel IDs on every Account
3. Automate: /create-ext-channel creates
   the channel and writes its ID back
4. Standardise: 81 channels renamed
5. Join: nightly bot sync

## Unlocked
- Slack as account data (live)
- Internal AI agent finds an account's
  channels without guessing (live)
- Post-call notes (unblocked)
- Health signals (next)
