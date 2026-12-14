---
date: 2026-12-14
phase: cloud
topic: Commitment discount stacking: combining purchase options
---

# Commitment discount stacking: combining purchase options

*Cloud platforms and storage*

## Concept

Commitment discount stacking means combining multiple purchase options (Reserved Instances, Savings Plans, spot pricing, volume discounts) to minimize cloud costs without overcommitting. On platforms like AWS, Azure, or GCP, a single workload can often benefit from layered discounts: buy core capacity with 3-year RIs, cover variable load with 1-year SPs, and burst with spot instances. This matters because naïve purchasing—buying all RIs or all on-demand—leaves significant money on the table and creates rigid capacity that may not match actual demand patterns.

The strategy breaks when you don't understand utilization patterns before purchasing. If you commit 100 RIs for a job that only runs 60% of the time, you've wasted 40 units' worth of commitment. It also breaks when discounts conflict: some platforms apply discounts in a strict order (RIs first, then SPs, then on-demand), so stacking the wrong types can disable lower-tier savings. Finally, it fails without visibility into query costs—slow queries on committed capacity feel "free" but consume reserved resources that could serve paying workloads.

## Practice

**Problem:** You run a daily job that queries `job_postings_fact` to aggregate salary data. The job runs 22 days/month (weekdays only), processes ~500GB, and has unpredictable peaks on announcement days. You need to design a purchasing strategy that minimizes cost across compute, storage, and query services.

```sql
-- Analyze job posting volume and query footprint to inform commitment strategy
SELECT
  DATE_TRUNC(job_posted_date, MONTH) AS month,
  COUNT(DISTINCT job_id) AS job_count,
  COUNT(*) FILTER (WHERE job_work_from_home = true) AS remote_count,
  COUNT(DISTINCT job_location) AS location_diversity,
  CURRENT_DATE() - MAX(job_posted_date) AS days_since_last_post
FROM job_postings_fact
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
GROUP BY month
ORDER BY month DESC;

-- Recommendation: 
-- 1. Reserve 70% baseline (22 weekdays * average daily queries) with 1-year Savings Plan
-- 2. Cover 20% variable load with on-demand or spot
-- 3. Use storage class analysis to tier cold data to cheaper archives (Glacier, cold blob)
```

## Notes

- **Commitment amnesia:** Most teams buy discounts reactively after bill shock, not by modeling utilization first. Profile your query patterns for 2–4 weeks before purchasing anything.
- **Discount ordering matters:** Understand your platform's hierarchy. AWS applies RIs before SPs; GCP blends them. Wrong stacking order can halve your savings.
- **Storage and compute are separate:** A query on committed compute but uncommitted storage (or vice versa) leaves one half optimized. Audit both; they rarely align naturally.
- **Waste is invisible:** Unused reserved capacity doesn't trigger alerts. Set up reservation utilization dashboards (CloudHealth, Densify, or native console) and review monthly.
- **Adjacent to:** Workload forecasting, cloud cost governance, query optimization (slow queries eat through commitments faster), and capacity planning for multi-tenant systems.
