---
title: Champion tracking
verb: WATCH
used_by: [CSMs, AEs, Plus Strategists]
stack: [Python, dbt, Snowflake, n8n, Slack]
when: 2026-02 → now
done: 2026-09-30
metric: ~800 people watched weekly
---

# Knowing when a customer's champion moves on

Every Monday it checks the public profiles of about 800 customer champions and contract signers. When someone's company changes, the account's CSM and AE get a Slack alert with a link to the account.

## Results
- ~800 champions and contract signers checked every Monday
- 128 company changes flagged since the first check
- 256 top accounts got a contract signer in Salesforce
- The CSM and AE are tagged in each alert

## Unlocked
- A heads-up with time to act (live)
- Each alert links straight to the Salesforce account (live)
- Contract signers watched too (live)
- A champion who moves is a warm lead at their new company (next)

## How a move becomes an alert
1. Watch: champions and contract signers at installed, CSM-managed shops
2. Check: public profile data every Monday, kept as a weekly history
3. Compare: this week against last, with a fuzzy match on the company name
4. Alert: Slack, with the CSM and AE tagged
5. Update: the owner names a new champion in Salesforce

## Versions
First weekly check (2026-02) → relaunched with contract signers (2026-08) → fewer false alarms (2026-09) → every Monday (2026-10 → now)
