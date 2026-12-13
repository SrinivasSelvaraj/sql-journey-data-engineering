---
date: 2026-12-13
phase: cloud
topic: Terraform cost estimation: pre-deployment budgeting
---

# Terraform cost estimation: pre-deployment budgeting

*Cloud platforms and storage*

## Concept

Terraform cost estimation involves predicting cloud infrastructure expenses *before* deployment using tools like Terraform Cloud's cost estimation feature or third-party integrations (Infracost, Cloudability). This pre-deployment visibility prevents bill shock from oversized compute instances, unoptimized storage tiers, or forgotten resources running 24/7. Without cost estimation, teams often discover expensive mistakes post-deployment—like provisioning a GPU cluster for a small batch job or leaving data transfer costs unaccounted for. Cost estimation integrates into your IaC workflow as a gate: estimate → review → approve → deploy, making financial accountability part of infrastructure code review.

The practice is especially critical for data engineering because storage, compute, and egress costs compound quickly. A single misconfigured RDS instance or unpartitioned S3 dataset accessed repeatedly can cost thousands monthly. Cost estimation forces teams to right-size resources upfront—choosing between on-demand vs. reserved instances, optimizing data warehouse clustering, or tiering storage appropriately—rather than firefighting surprises on the billing dashboard.

## Practice

**Problem:** You've written Terraform to deploy a Redshift cluster for a job postings analytics pipeline. Your `job_postings_fact` table will grow to ~500GB over six months. You're uncertain whether a `dc2.large` cluster with 3 nodes is cost-effective, or if you should use `ra3.xlplus` nodes with managed storage. Without cost estimation, you might overpay or underprovision.

```sql
-- Use Infracost to estimate both cluster configs:
-- Config A: dc2.large (3 nodes) = compute-intensive, fixed storage
-- Config B: ra3.xlplus (3 nodes) = managed storage, pay-per-GB

-- Then query job_postings_fact to validate sizing needs:
SELECT 
  COUNT(*) as total_records,
  ROUND(SUM(CAST(salary_year_avg AS DECIMAL)) / COUNT(*), 2) as avg_salary,
  COUNT(DISTINCT job_location) as unique_locations,
  MIN(job_posted_date) as earliest_post,
  MAX(job_posted_date) as latest_post
FROM job_postings_fact
WHERE job_work_from_home = TRUE;

-- Estimate monthly cost difference:
-- dc2.large: ~$2.26/node/hour × 3 nodes × 730 hours = ~$4,957/month
-- ra3.xlplus: ~$3.26/node/hour × 3 nodes × 730 hours + storage = ~$7,150+/month
-- Decision: dc2.large if query latency acceptable; ra3.xlplus if concurrency needed
```

## Notes

- **Common mistake:** Estimating dev/test infrastructure but deploying prod without recalculation; staging environments often differ significantly in scale and resource needs.
- **Storage blindspot:** Forgetting to account for multi-region replication, versioning, or backup costs; Infracost can miss S3 egress fees when datasets cross regions.
- **Reserved vs. on-demand:** Cost estimation tools default to on-demand pricing; manually calculate savings if committing to 1–3-year reservations, especially for predictable data warehouses.
- **Adjacent topic:** Cost monitoring and showback—estimation prevents bad decisions, but observability (CloudWatch, Datadog) catches runtime drift (unused resources, inefficient queries).
- **Revisit:** Link cost estimation to query profiling; a slow analytical query might suggest undersizing compute (higher cost to fix) vs. improving indexing (lower cost).
