---
title: Outbound Bub
verb: SEND
used_by: [BDRs, Sales Dev leadership]
stack: [TypeScript, Postgres, Gmail API, Railway, Slack]
when: 2026-11 → now
done: 2026-11-27
metric: 50 untouched accounts reached
---

# Cold email from each rep's own inbox, on a rhythm

About 8,900 mid-market Shopify merchants had no BDR, no open opportunity and no one contacting them. Outbound Bub emails them from each BDR's own Gmail mailbox, one contact per account, and stops on a reply, bounce or unsubscribe.

## Results
- 153 emails in the first 7 send days (since 2026-11-27)
- 50 accounts no one was working, one contact each
- 10 BDRs sending from their own Gmail
- First commit to 10 mailboxes sending: 9 days

## Unlocked
- Sends on its own inside working hours (live)
- Stops a contact on reply, bounce or unsubscribe; pauses a mailbox on bounces (live)
- Allow-listed mailboxes, a stop switch anyone can use, Slack on every change (live)
- Bot opens left out; deliverability by inbox provider (live)

## How it runs
1. Load: one contact per Salesforce account, assigned to a BDR mailbox
2. Plan: an email every 2 to 4 working days, random minute, no repeat template in a round
3. Send: as the BDR through Gmail, own thread, unsubscribe link, allow list only
4. Track: replies, bounces, auto-replies, opens, clicks, unsubscribes
5. Alert: home page and Slack, once when it starts and once when it's fixed

## Versions
Pool sized (2026-10) → first send (2026-11-18) → live on 10 mailboxes (2026-11-27)
