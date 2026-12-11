---
date: 2026-12-11
phase: cloud
topic: Savings plans: flexibility vs commitment discounts
---

# Savings plans: flexibility vs commitment discounts

*Cloud platforms and storage*

## Concept

Cloud providers offer two pricing models: **on-demand** (pay per use, highest flexibility, highest cost) and **commitment plans** (1–3 year contracts, 20–70% discount, lowest flexibility). Savings plans lock you into compute or storage usage at a fixed rate; if you exceed the commitment, overages revert to on-demand pricing. Without understanding your workload pattern—peak usage, baseline, seasonality—you either overpay for unused commitments or pay premium rates during spikes.

For data engineering, this matters most at the query layer. Running thousands of jobs on on-demand clusters costs 3–5× more than reserved capacity, but if your pipeline runs only 2 hours daily, a full 1-year commitment wastes money. The break-even point depends on utilization: if you use <30% of committed capacity consistently, on-demand is cheaper; above 70%, commitments win.

Mistakes happen when teams commit to capacity without analyzing job logs, then discover their actual workload is half what they reserved—or they scale unpredictably and hit on-demand overages that spike costs. Query performance doesn't degrade, but the bill does.

## Practice

**Problem:** You're asked to recommend whether a company should buy a 1-year compute commitment or stay on-demand. You have 12 months of job posting data and need to estimate if a stable, recurring analytics job makes financial sense under a commitment plan.

```sql
SELECT
  DATE_TRUNC('month', job_posted_date) AS month,
  COUNT(*) AS job_count,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(CASE WHEN job_work_from_home THEN 1 END) AS remote_jobs,
  ROUND(
    100.0 * COUNT(CASE WHEN job_work_from_home THEN 1 END) / COUNT(*),
    1
  ) AS pct_remote
FROM job_postings_fact
GROUP BY DATE_TRUNC('month', job_posted_date)
ORDER BY month;
```

If monthly job_count varies ±10%, commitment is safe. If it swings ±50% or shows seasonality, hybrid approach (base commitment + on-demand spillover) is better.

## Notes

- **Commitment trap:** Buying 1-year plans without 3–6 months of baseline metrics. Always gather historical utilization first.
- **Idle compute is hidden cost:** A reserved instance sitting at 10% CPU is as expensive as one at 90%. Connections to auto-scaling, job scheduling, and resource pooling.
- **Overage pricing shock:** Commitments cover a certain tier; exceeding it reverts to on-demand rates instantly. Monitor actual vs. committed usage weekly.
- **Regional variance matters:** Commitment prices differ by region (us-east cheaper than eu-west). Multi-region workloads may not benefit equally.
- **Adjacent topics:** Reserved instances (compute), storage tiers (cold/archive), spot instances (temporary workloads), and RI marketplaces (buy/sell secondhand commitments).
