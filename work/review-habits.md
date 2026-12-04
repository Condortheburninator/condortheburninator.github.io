---
title: Weekly review and review loop
verb: REVIEW
used_by: [Every PR I ship]
stack: [Claude Code, Codex, GitHub, Slack]
when: 2026-08 → now
done: 2026-11-26
metric: 227 PRs through the review loop
---

# Learning from the best, then holding my own PRs to it

I'm not a software engineer by training. Every week I read what engineers across the business ship and discuss, pick one or two practices, and only count one as adopted once something enforces it. The biggest so far is a review loop for every branch I ship.

## Results
- 227 PRs through the review loop in its first four weeks
- 464 Important findings caught before merge
- 32 articles and talk transcripts read, each down to one takeaway or dropped
- 7 of 19 logged practices adopted, each with a gate, from 13 weekly reviews

## Unlocked
- Fixes that stay fixed: each Important finding gets a test or rule (live)
- A second opinion from a model that didn't write the code (live)
- Knows when to stop: a zoom-out after round 3 says ship, split or rethink (live)
- Gates, not good intentions (live)

## How it works
1. Read: merged PRs across engineering repos, Slack threads, my own AI usage and writing, saved articles and talk transcripts
2. Adopt: one or two practices a week, done only when a gate exists
3. Review: repo checks, then Claude and Codex, and an agent tries to disprove each finding
4. Guard: fix each Important finding and name the test or rule that catches it next time
5. Feed back: each PR logs a row, and the weekly review reads the log

## Deep dives
- How the weekly review works: read five sources, distil, adopt at most two a week, done only once a standing check enforces it
- The review loop: learn the repo, checks, ledger, judge the danger, two reviewers, check each finding, fix and guard, up to 3 rounds, zoom out when stuck, a person merges
