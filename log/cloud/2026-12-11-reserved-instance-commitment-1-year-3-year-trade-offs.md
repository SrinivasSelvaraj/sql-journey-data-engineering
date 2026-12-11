---
date: 2026-12-11
phase: cloud
topic: Reserved instance commitment: 1-year, 3-year trade-offs
---

# Reserved instance commitment: 1-year, 3-year trade-offs

*Cloud platforms and storage*

## Concept

Reserved instances (RIs) lock in compute or storage capacity at a discounted rate in exchange for upfront commitment over 1 or 3 years. A 1-year RI typically offers 25–35% savings; a 3-year RI offers 50–70% savings. The trade-off is flexibility: you pay upfront for capacity you may not use, and early termination often incurs penalties. This matters in data engineering because large ETL jobs, data warehouses, and long-running analytics clusters represent predictable, sustained workloads—ideal RI candidates. Without RI planning, teams overpay on on-demand rates (3–5x the RI rate for the same resource) or under-provision and miss SLAs.

Reserved instances break when workload patterns shift unexpectedly. If you commit to 3 years of a compute instance size that becomes obsolete, or your query volume drops 60%, you're locked into paying for unused capacity. Similarly, if you reserve storage but your data retention policy changes, or cloud costs shift faster than anticipated, the upfront capital becomes a sunk cost. The key is matching RI commitment length to forecasted stability: volatile workloads favor 1-year; stable, long-term analytics favor 3-year.

## Practice

**Problem:** You manage a job postings data warehouse. Every night at 2 AM UTC, a full refresh job loads 500K new job postings, runs aggregations, and exports reports. This job runs for exactly 2 hours and has been stable for 18 months. You currently pay on-demand rates (~$1.00/hour per compute unit). You need to decide: commit to a 1-year or 3-year RI?

**Solution:** Query to validate workload stability before RI commitment:

```sql
SELECT 
  DATE_TRUNC('day', job_posted_date) AS job_post_day,
  COUNT(*) AS daily_job_count,
  COUNT(*) / 500 AS approx_hours_needed,
  ROUND(COUNT(*) * 1.0 / (
    SELECT COUNT(*) FROM job_postings_fact 
    WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  ), 3) AS daily_pct_of_recent_volume
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '1 year'
GROUP BY DATE_TRUNC('day', job_posted_date)
ORDER BY job_post_day DESC
LIMIT 30;
```

**Recommendation:** If the daily variance (daily_pct_of_recent_volume) stays within ±10% and no structural changes are planned, commit to **3-year RI**. The 18-month history shows predictability; 3-year locks in ~60% savings (~$0.40/hour), reducing annual compute cost by ~$5,250. If new products or geographic expansion might alter volume, choose **1-year** to retain flexibility.

## Notes

- **Blended rates hide true cost:** On-demand + RI pricing are averaged across your account; always separate them in cost allocation to see RI ROI clearly.
- **Capacity planning precedes commitment:** Reserve only after 2–3 months of observed, stable workload metrics; reactionary RIs often over-commit.
- **Partial utilization traps:** If you reserve 10 compute units but only use 7, you pay for 10 and waste 30%. Monitor actual usage; adjust instance size *before* renewal.
- **Connects to:** Instance rightsizing, auto-scaling policies (conflicts with RIs), and spot instances (complementary for bursty workloads on top of reserved baseline).
- **Revisit annually:** Re-forecast at RI renewal; query trends shift with schema changes, retention policies, and business priorities—lock in only what you're confident will run.
