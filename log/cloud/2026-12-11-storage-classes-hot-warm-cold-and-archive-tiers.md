---
date: 2026-12-11
phase: cloud
topic: Storage classes: hot, warm, cold and archive tiers
---

# Storage classes: hot, warm, cold and archive tiers

*Cloud platforms and storage*

## Concept

Storage tiers categorize data by access frequency and cost. **Hot** storage provides millisecond latency at premium cost—use for active workloads. **Warm** storage introduces slight retrieval delays (seconds) with moderate pricing—ideal for data accessed weekly or monthly. **Cold** storage has significant retrieval latency (minutes) and minimal storage cost—suited for compliance backups accessed rarely. **Archive** storage is retrieval-intensive and slowest, designed for data needed only once or twice yearly.

This matters because cloud bills spike when you store everything hot. A year of job posting logs in hot storage might cost $500/month; moving to archive costs $5/month but takes 4 hours to retrieve. Without tiering strategy, teams waste thousands on data they never access, or face surprise latency when queries hit archived data unexpectedly.

Breaks without it: cost explodes as data volume grows; queries mysteriously slow down when they hit cold/archive tiers without warming; compliance requirements (7-year retention) become unaffordably expensive; teams lose leverage to decide "how fresh does this need to be?"

## Practice

**Problem:** You store 5 years of job_postings_fact. Recent postings (last 90 days) drive 85% of queries. Older data is accessed for rare trend analysis. Design a storage strategy that reduces costs without breaking analysis.

```sql
-- Move recent data to hot tier (last 90 days)
ALTER TABLE job_postings_fact
PARTITION BY job_posted_date
SET STORAGE_CLASS = 'HOT' 
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY;

-- Move warm data (90 days to 1 year) to warm tier
ALTER TABLE job_postings_fact
SET STORAGE_CLASS = 'WARM'
WHERE job_posted_date BETWEEN CURRENT_DATE - INTERVAL 1 YEAR 
  AND CURRENT_DATE - INTERVAL 90 DAY;

-- Archive older data
ALTER TABLE job_postings_fact
SET STORAGE_CLASS = 'ARCHIVE'
WHERE job_posted_date < CURRENT_DATE - INTERVAL 1 YEAR;

-- Query recent data—executes fast and cheap
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY job_title_short;
```

## Notes

- **Mistake:** Applying uniform tier to all data. Tiering is worthless if you don't partition by access patterns; partition by time (most common) or access frequency.
- **Mistake:** Forgetting retrieval costs. Archive is cheap to store but expensive to restore; a one-time full-year scan can cost $1000s in egress fees.
- **Connection:** Ties directly to query optimization—a slow query often means you're scanning cold/archive data. Check storage tier before rewriting SQL.
- **Revisit:** Data lifecycle policies (automated transitions after 30/90/365 days) and partition pruning ensure tiers work without manual intervention.
- **Gotcha:** Different clouds name tiers differently (GCP: Standard/Nearline/Coldline/Archive; AWS: Standard/Standard-IA/Glacier/Deep Archive). Always verify your platform's definitions.
