---
title: Buoy
part_of: SONAR
verb: OBSERVE
used_by: [BDRs, Compliance]
stack: [TypeScript, Postgres, Fastify, Railway]
when: 2026-05 → now
done: 2026-05-23
metric: 20,169 brand texts kept
---

# Every brand's texts in one shared inbox

Reps used to sign up for merchants' SMS on their own phones, so the texts left when the rep did. Buoy, the Observe service in the SONAR suite, moves sign-ups to shared company phones and keeps every text in one searchable inbox.

## Results
- 20,169 brand texts in one searchable inbox
- 1,504 brands texting the shared phones
- 1,746 sign-ups finished by 33 reps, each outcome recorded
- Where texts live: 30 reps' phones → one inbox

## Unlocked
- One rep per brand: claim before signing up (live)
- A record of every sign-up and how it ended (live)
- Search every thread by brand, account, number or text (live)
- Picture texts, contact cards and link previews as the phone saw them (live)

## How a sign-up runs
1. Claim: pick the brand from Salesforce in the queue
2. Sign up: the shared phone number and a test email
3. Capture: the phone forwards each text, kept once and tied to the brand
4. Reply: answer Y on the shared phone and log it in Buoy
5. Record: mark the outcome; the thread stays with the brand

## Versions
Personal phones (2026-05) → queue live (2026-05-23) → one inbox (2026-06) → feedback and roster (2026-08 → now)
