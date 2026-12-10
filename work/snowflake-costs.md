---
title: Snowflake cost cut
verb: CUT
used_by: [Data team, everyone who queries the warehouse]
stack: [Snowflake, SQL, Omni]
when: 2025-09 → 2025-10
done: 2025-10-15
metric: ~$57k a year saved
---

# The same warehouse jobs, at a quarter of the cost

The heaviest load jobs moved onto Gen2 warehouses, then the 18 tables worth clustering, out of 416, were picked from three months of query history and clustered by shop. Joint work with a teammate.

## Results
- ~$57k a year saved, Gen2 plus clustering
- Daily cost of the heavy jobs down 74%
- Run time: ~18 min → ~4.5 min
- 18 tables clustered, out of 416
- Clustering alone: ~$13.7k a year, paid back within a week

## How we picked what to cluster
1. History: three months of queries on the main raw tables
2. Busy: 25+ queries a day (416 → 45)
3. Slow: average query over 30 s (45 → 35)
4. Big: over a billion bytes (35 → 14, plus 4 on Gen2 loads)
5. Watch: cost and run time per job, before and after

## Versions
Standard warehouses → Gen2 trial (2025-09) → Gen2 for the top jobs (2025-10-01) → 18 tables clustered (2025-10-08 → now)
