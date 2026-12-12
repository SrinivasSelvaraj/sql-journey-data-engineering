---
date: 2026-12-12
phase: cloud
topic: Logging storage: log retention and query costs
---

# Logging storage: log retention and query costs

*Cloud platforms and storage*

## Concept

Log retention policies define how long logs are stored before deletion or archival, directly impacting both storage costs and query performance. In cloud platforms like BigQuery, CloudWatch, or Datadog, raw logs are typically expensive to store (especially at hot/immediate-access tier), while older logs are cheaper when moved to cold storage. Without intentional retention rules, logs accumulate indefinitely—turning a small operational expense into a runaway bill within months.

Query costs scale with data scanned, not data returned. Querying 10 GB of logs to find 100 KB of relevant events still charges you for the full 10 GB. This means poorly scoped queries against years of unfiltered logs become prohibitively expensive. Retention strategy forces you to decide upfront: *What logs do I actually need to keep hot?* What can move to archive? What can be deleted?

The cost-performance tradeoff emerges: shorter retention (7–30 days) keeps queries fast and cheap but limits historical debugging. Longer retention (1–2 years) enables deeper analysis but requires aggressive partitioning, compression, and tiering to stay cost-effective.

## Practice

**Problem:** You have a `job_postings_fact` table growing daily. Analysts frequently query the last 90 days for trend analysis, but compliance requires 2-year retention. Unfiltered queries across all years are scanning billions of rows and costing $200/month in query charges alone.

```sql
-- BAD: Scans entire table (all years)
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
GROUP BY job_title_short;

-- GOOD: Partition on job_posted_date, query recent data
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
GROUP BY job_title_short;

-- BEST: Use partitioned table + cluster for cost + speed
-- Table partitioned by DATE(job_posted_date), clustered by job_title_short
-- Query planner automatically prunes partitions before 90 days
SELECT job_title_short, AVG(salary_year_avg)
FROM `project.dataset.job_postings_fact`
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
GROUP BY job_title_short;
-- Only scans ~90 days of data, ~20× cheaper
```

## Notes

- **Partition by time, always.** Unpartitioned tables force full table scans. Partition-pruning on date/timestamp is the single biggest lever for cost control.
- **Cold storage vs. hot storage tiers:** Keep last 90 days hot (immediate query access); move older logs to Glacier/Archive (cheap but slow for queries). Some platforms charge per query on cold tier, others charge per GB retrieved.
- **Sampling and aggregation trade-off:** Instead of storing raw logs forever, aggregate summaries (e.g., hourly error counts by service) and retain raw logs for only 7–14 days. Retrieves 95% of analytical value at 10% of the cost.
- **Compression and schema design:** Normalize repeated strings (e.g., job titles) and use appropriate data types (DATE vs. TIMESTAMP). Can reduce storage by 50–70% without losing fidelity.
- **Adjacent: cost monitoring, TTL policies, log sampling strategies.** Revisit retention strategy quarterly as query patterns and data volume change.
