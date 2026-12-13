---
date: 2026-12-13
phase: cloud
topic: Reserved capacity: committing to baseline consumption
---

# Reserved capacity: committing to baseline consumption

*Cloud platforms and storage*

## Concept

Reserved capacity is a commitment to pay for a baseline amount of compute or storage resources over a fixed term (typically 1–3 years), in exchange for significant discounts—often 25–70% off on-demand rates. Cloud platforms (BigQuery, Snowflake, Redshift, etc.) bill queries against this reserved pool first; any usage beyond it spills over to on-demand pricing. Without reservation planning, you pay premium rates for predictable workloads, and sudden traffic spikes can trigger unexpectedly high bills. The key insight: **reservations anchor your cost baseline**—they make pricing predictable and queryable performance consistent, while also forcing you to understand your actual consumption patterns rather than guessing.

Reserved capacity matters most when you have stable, recurring query workloads—batch ETL pipelines, daily reports, production dashboards. It's less useful for ad-hoc exploration or highly variable usage. The break-point occurs when you either (1) over-commit and pay for unused slots, or (2) under-commit and pay on-demand rates when you spike, defeating the purpose. Understanding your 90th percentile query load (not peak) is the starting point for right-sizing.

## Practice

**Problem:** Your analytics team runs daily reports on `job_postings_fact` every morning (7–9 AM UTC). Query costs are high and unpredictable. You want to estimate if reserved capacity would help, and what slot size you should commit to.

```sql
-- Step 1: Measure baseline consumption (run on on-demand, log slot-seconds)
SELECT
  TIMESTAMP_TRUNC(job_posted_date, HOUR) AS hour_posted,
  COUNT(*) AS posting_count,
  COUNT(DISTINCT job_location) AS unique_locations
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE() - INTERVAL 30 DAY
GROUP BY hour_posted
ORDER BY hour_posted DESC;

-- Step 2: Estimate query cost per run, then daily/monthly cost
-- (In BigQuery, check query execution details: "Slot time consumed")
-- If morning reports consume 15 slot-seconds total, 20 times per day = 300 slot-seconds/day
-- Reserve for a typical peak: (peak_slot_seconds_per_hour / 3600) * 1.2 (20% buffer)

-- Step 3: Commit to annual reservation
-- BigQuery example: 100 annual slots ≈ $48,000/year vs. $120,000+ on-demand for same load
-- Redshift example: 2 RA3 nodes ≈ $38,000/year provides ~180 DPU (data processing units)

-- Monitor reservation utilization monthly:
SELECT
  'Reserved Capacity' AS capacity_type,
  100 AS committed_slots,
  ROUND(AVG(slot_hours) / 730, 2) AS avg_daily_slot_hours,
  ROUND(MAX(slot_hours), 2) AS peak_hour_slots,
  ROUND(100.0 * AVG(slot_hours) / (100 * 24), 1) AS utilization_pct
FROM (
  SELECT
    TIMESTAMP_TRUNC(job_posted_date, HOUR) AS hour,
    5 AS slot_hours  -- Placeholder; use actual query metrics
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE() - INTERVAL 30 DAY
)
GROUP BY capacity_type;
```

## Notes

- **Over-committing vs. under-committing:** Reserve for your P90 load, not your peak. If you reserve for peak and usage drops 20%, you waste money; if you reserve for average and spike, you lose the discount benefit.
- **Blended rates hide true cost:** Always convert on-demand queries to slot-time (seconds or hours) before comparing to reserved pricing. A query that "costs $5" may consume 10 slot-seconds—cheaper on 1000 annual slots, expensive on-demand.
- **Flex slots and auto-scaling:** Some platforms (BigQuery) offer flex slots (1-minute commitment) as middle ground; useful for variable workloads that don't justify annual commitment.
- **Chargeback and isolation:** Reservations are shared by default; if multiple teams/projects draw from one pool, noisy neighbors can starve quieter jobs. Consider secondary reservations per team for cost accountability.
- **Connected to query optimization:** Reserved capacity *enables* performance SLAs because slots are always available, but it does not *replace* query tuning. Optimize queries first; reserve capacity second.
