---
date: 2026-12-14
phase: cloud
topic: RI sharing: maximizing reservation utilization
---

# RI sharing: maximizing reservation utilization

*Cloud platforms and storage*

## Concept

Reserved Instances (RIs) are prepaid commitments for compute or database resources that offer 30–70% discounts versus on-demand pricing, but only if your actual workload matches the reservation's specifications (instance type, region, OS, database engine). Without RI sharing (also called blended rates), teams siloed in separate AWS accounts or cost centers cannot pool their usage, forcing each to either over-purchase RIs for peak demand or run at higher on-demand rates during off-peak hours. RI sharing requires consolidation under a single payer account and careful monitoring: if your workload shifts (fewer jobs, different instance sizes, regional expansion), reserved capacity sits unused while new demand runs at full price.

Understanding RI utilization directly impacts query cost attribution. A slow query that runs frequently burns through shared RIs faster than expected; without visibility into which jobs consume what percentage of reserved capacity, finance teams misbill internal customers and engineers cannot prioritize optimization correctly. The breakdown occurs when teams treat RI cost as sunk and ignore marginal expense—queries become inefficient because "it's already paid for."

## Practice

**Problem:** Your organization reserved 5 on-demand t3.large database instances across three AWS accounts, but job posting analytics queries run sporadically. Some accounts spike on certain days (e.g., Mondays post more jobs), while others run steadily. You need to identify which job_postings_fact queries consume the most compute and when, so you can rightsize the reservation and share it effectively.

```sql
SELECT 
  DATE_TRUNC('day', job_posted_date) AS post_date,
  job_work_from_home,
  COUNT(*) AS posting_count,
  AVG(salary_year_avg) AS avg_salary,
  COUNT(*) * 0.00015 AS estimated_cu_hours  -- rough estimate: 1 posting query ≈ 0.00015 compute units
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY DATE_TRUNC('day', job_posted_date), job_work_from_home
ORDER BY post_date DESC, posting_count DESC;

-- Then correlate peaks with RI utilization from CloudWatch/Cost Explorer
-- and consolidate workloads to a payer account to enable blended commitment across all three accounts.
```

## Notes

- **Blended vs. Unblended rates:** Blended rates spread RI cost across all matching usage; unblended rates show true on-demand charge per resource. Always review unblended to catch unused reservations.
- **Underutilization trap:** Reserving for peak (e.g., Monday 1,000 postings/hour) leaves capacity idle on quiet days. Use Savings Plans or spot instances for variable workloads instead.
- **Regional and AZ mismatch:** RIs are specific to region and AZ (unless you disable zonal discounts). Confirm job_posted_date and job_location queries don't span unexpected regions, inflating compute cost.
- **Connected topics:** RI chargeback models, CloudWatch metrics for database CPU/memory, query optimization (EXPLAIN ANALYZE), and Compute Optimizer recommendations.
- **Revisit:** When you scale jobs or add new regions, recalculate RI mix (1-year vs. 3-year, partial vs. all upfront); stale commitments are invisible cost leaks.
