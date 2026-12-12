---
date: 2026-12-12
phase: cloud
topic: Data transfer costs: egress charges and regional boundaries
---

# Data transfer costs: egress charges and regional boundaries

*Cloud platforms and storage*

## Concept

Egress charges are fees cloud providers impose when data moves *out* of their system—whether to your local machine, another cloud provider, or a different region. This is distinct from ingress (usually free) and storage/compute costs. Most major clouds (AWS, GCP, Azure) charge per GB transferred, with rates varying significantly by destination region; transferring data within the same region is free or heavily discounted, while cross-region or internet egress can cost $0.02–$0.10+ per GB.

This matters acutely when you query large tables without filtering, aggregate across regions carelessly, or export results naively. A query that pulls 500 GB from a data warehouse to your laptop can cost $5–50 just in egress, turning an "efficient" query into an expensive one. The slowness you observe—timeouts, throttling—often stems from either bandwidth limits or the cloud platform batching egress in stages to manage costs.

Without awareness of egress boundaries, you build pipelines that work in development but fail or become prohibitively expensive in production, or you misdiagnose slow queries as compute problems when they're really data-movement problems.

## Practice

**Problem:** You need to generate a report of average salary by job title for all jobs posted in the last 90 days, across all regions. Your `job_postings_fact` table is 2 TB and lives in `us-east-1`. You're querying from `eu-west-1`. How do you minimize egress charges?

```sql
-- ❌ Bad: pulls massive result set across regions
SELECT job_title_short, AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - 90
GROUP BY job_title_short;

-- ✅ Good: aggregate in source region, export minimal result
CREATE TEMP TABLE salary_summary AS
SELECT job_title_short, AVG(salary_year_avg) AS avg_salary, COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - 90
  AND salary_year_avg IS NOT NULL
GROUP BY job_title_short;

-- Then export only the ~50 rows instead of billions
SELECT * FROM salary_summary ORDER BY avg_salary DESC;
```

## Notes

- **Aggregation proximity:** Always `GROUP BY` and filter in the region where data lives; move only the final result set across regions.
- **Partition-pruning is your friend:** Ensure your table is partitioned by region or date; a `WHERE job_location IN (...)` filter can eliminate 90% of the table before any transfer.
- **Same-region compute is usually free or cheap:** Spinning up temporary compute (Spark cluster, BigQuery slot) in the source region, then exporting results, is often cheaper than egress of raw data.
- **Cross-platform transfers add up:** Replicating data from AWS S3 to GCP Cloud Storage incurs egress from one and ingress to another; consider a data lake strategy first.
- **Monitor and tag:** Use cloud cost allocation tags on queries; many slow queries are actually expensive queries hiding behind egress bills.
