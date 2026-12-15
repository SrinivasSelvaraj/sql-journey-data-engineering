---
date: 2026-12-15
phase: cloud
topic: Burst billing: temporary workload overages
---

# Burst billing: temporary workload overages

*Cloud platforms and storage*

## Concept

Burst billing occurs when a cloud platform charges premium rates—or throttles performance—when query workloads exceed provisioned capacity for a short time. On platforms like BigQuery (on-demand pricing) or Snowflake (with autoscaling), you pay per TB scanned or compute-second used; a single unoptimized query scanning billions of rows can spike your bill instantly. Unlike reserved capacity (where you pay upfront for predictable throughput), burst billing is reactive: you only pay for what you overshoot, but that overshoot can be expensive and unpredictable.

This matters most when you inherit or write queries against large fact tables without proper filtering, partitioning, or aggregation. A join across unindexed columns or a full table scan on a 10TB+ dataset can trigger burst costs before the query completes—and the platform may not warn you until the bill arrives. Understanding burst billing forces you to think about *what data the query actually needs* rather than what it's *allowed* to access.

Without awareness of burst billing, teams either over-provision (paying for idle capacity) or under-provision (eating surprise charges). The gap between "the query runs" and "the query runs *efficiently*" is where burst billing lives.

## Practice

**Problem:** You're asked to find the average salary for remote work-from-home jobs posted in the last 90 days. A naive full-table scan on job_postings_fact will scan every row ever ingested. Write a query that minimizes burst exposure.

```sql
SELECT 
  job_work_from_home,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
  AND salary_year_avg IS NOT NULL
  AND job_work_from_home = TRUE
GROUP BY job_work_from_home;
```

**Why this works:** The WHERE clause filters by `job_posted_date` (assume this is a partitioned column) before scanning salaries, drastically reducing bytes read. The IS NOT NULL check prevents scanning sparse salary columns. The result: same answer, 90% less burst exposure.

## Notes

- **Partition pruning is your first line of defense.** On BigQuery or Snowflake, partition or cluster by date, region, or categorical columns; queries that filter on the partition key scan only relevant data chunks, not the whole table.

- **Null checks matter.** Scanning a column full of NULLs still costs money on most cloud platforms. Filter them early in the WHERE clause, not in a subquery.

- **Burst is often a symptom of missing indexes or denormalization.** If you're repeatedly joining fact tables the same way, consider a materialized view or staging table. This is an adjacent cost-optimization topic worth revisiting.

- **Preview row counts before aggregating.** Add a `LIMIT 1000` or `COUNT(*)` query first to sanity-check whether you're about to scan 1M or 1B rows; it costs little and prevents accidental full-table explosions.

- **Document slow queries in your log.** When a query hits burst, note the query plan (EXPLAIN output), the bytes scanned, and the fix applied. This builds institutional memory and helps you recognize patterns in your team's workload.
