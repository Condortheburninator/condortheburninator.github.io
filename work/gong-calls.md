---
title: Gong calls in Omni
verb: ASK
used_by: [CS, Sales, Onboarding, Leadership]
stack: [dbt, Snowflake, Omni, MCP]
when: 2026-04 → now
done: 2026-09-17
metric: 32k+ calls, ready for plain-English questions
---

# Every sales and CS call, ready for plain-English questions

Every Gong call as one row, joined to its Salesforce account, deal and shop, and published as a topic in Omni. People ask questions in plain English from Omni's chat or from Claude. In September it moved off a paid connector onto Gong's own Snowflake share, which saves about $3,600 a year and brought in more data.

## Results
- 32k+ calls modelled, one row each
- 32 fields Omni's AI can use, each with its own instructions
- Trackers: 70 → 1,502 after the move to Gong's share
- Transcript lines with no speaker: 10,688 → 216

## Unlocked
- Coverage gaps in one question (live)
- Call activity by rep or segment from chat (live)
- Call recaps next to the account and deal (live)
- Off the paid connector, onto Gong's share: ~$3,600 a year saved, more data (live)

## How a call becomes an answer
1. Record: Gong records the call and summarises it
2. Share: Gong's data share lands it in Snowflake
3. Model: dbt builds one row per call with its account and deal
4. Publish: an Omni topic with rules for the AI
5. Ask: plain English from Omni's chat or Claude

## Versions
First topic (2026-04-09) → ready for AI (2026-04-22) → Gong's own share (2026-09-02) → connector paused (2026-09-17 → now)
