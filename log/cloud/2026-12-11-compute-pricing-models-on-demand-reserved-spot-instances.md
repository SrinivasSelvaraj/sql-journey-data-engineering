---
date: 2026-12-11
phase: cloud
topic: Compute pricing models: on-demand, reserved, spot instances
---

# Compute pricing models: on-demand, reserved, spot instances

*Cloud platforms and storage*

## Concept

Cloud compute pricing models directly determine whether your data pipeline is cost-efficient or wasteful. **On-demand** instances charge per hour with no commitment—ideal for unpredictable, short-lived workloads but expensive at scale. **Reserved instances** lock you into 1–3 year contracts at 40–70% discounts, suiting stable baseline loads. **Spot instances** offer 70–90% discounts by using spare capacity, but can terminate with 2 minutes' notice, making them viable only for fault-tolerant batch jobs.

The model you choose affects both total cost and query latency. A production ETL running daily on on-demand instances might cost $500/month; reserved instances cut it to $150/month if usage is predictable. Conversely, using reserved instances for ad-hoc analytics that runs once monthly wastes money on idle capacity. Spot instances can halve batch processing costs but cause job failures if not paired with retry logic and fallback on-demand capacity.

Without understanding these models, engineers either over-provision (buying reserved capacity they don't use) or under-provision (using only on-demand, paying 3–5x more). Query slowness often stems from cost-cutting: undersized spot clusters that timeout, or reserved instances so thin they can't handle concurrent queries.

## Practice

**Problem:** You run a daily ETL that loads the job_postings_fact table from an external API. The job takes 2 hours, runs at 2 AM UTC every day, and processes ~500K rows. Your current on-demand m5.xlarge instance costs $0.192/hour ($138/month). Your team wants to cut costs. Should you use reserved instances, spot instances, or both?

```sql
-- Calculate monthly costs and recommend strategy
WITH cost_scenarios AS (
  SELECT
    'on-demand' as instance_type,
    0.192 as hourly_rate,
    2 as daily_hours,
    30 as days_per_month,
    0.192 * 2 * 30 as monthly_cost,
    'High reliability, no commitment' as tradeoff
  UNION ALL
  SELECT
    'reserved-1yr',
    0.052,  -- ~73% discount
    2,
    30,
    0.052 * 2 * 30,
    'Lower cost, locked 1 year'
  UNION ALL
  SELECT
    'spot',
    0.058,  -- ~70% discount but revocable
    2,
    30,
    0.058 * 2 * 30,
    'Cheapest but needs retry logic'
  UNION ALL
  SELECT
    'hybrid-reserved+spot',
    0.052,  -- reserve baseline, spot for overflow
    2,
    30,
    (0.052 * 2 * 30) + (0.058 * 2 * 2),  -- assume 2 spot interruptions/month
    'Balanced cost + reliability'
)
SELECT
  instance_type,
  ROUND(monthly_cost, 2) as monthly_cost_usd,
  ROUND(monthly_cost / (2 * 30), 3) as effective_hourly_rate,
  tradeoff
FROM cost_scenarios
ORDER BY monthly_cost ASC;
```

**Recommendation:** Use a 1-year reserved m5.xlarge ($0.052/hour = $3.12/day) since the job is deterministic and runs daily. If budget allows, add spot instances for parallel backfill jobs (loading historical job_posted_date ranges), but pair with exponential backoff retry and fallback on-demand.

## Notes

- **Reserved instance lock-in risk:** Unused reserved capacity (e.g., you bought for 3 years but workload shrinks) is sunk cost. Right-size conservatively; buy reserved for 1 year first.
- **Spot interruption tolerance:** Only use spot for idempotent, restartable jobs. If your ETL updates `job_postings_fact` with duplicate-prevention logic (upserts keyed on `job_id`), spot works. If it's append-only without idempotency, spot causes data corruption.
- **Hidden costs beyond compute:** Reserved instances don't include data transfer out (egress), storage snapshots, or licensing. A "cheap" spot instance cluster can still incur $200/month in EBS snapshots.
- **Blended pricing and commitment scope:** Some clouds (AWS, GCP) sell blended reserved discounts across instance families or regions. Narrower scopes (specific zone, single instance type) lock you in tighter but offer deeper discounts.
- **Adjacent: resource tagging and chargeback.** Label instances with `cost_center`, `environment` (prod/dev), and `model_type` (on-demand/reserved/spot) so finance can track spend per team and enforce governance.
