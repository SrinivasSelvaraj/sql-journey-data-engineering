---
date: 2026-12-15
phase: cloud
topic: Right-sizing: matching instance type to actual usage
---

# Right-sizing: matching instance type to actual usage

*Cloud platforms and storage*

## Concept

Right-sizing is the practice of selecting compute and storage resources that match your actual workload—not your peak theoretical load or what your vendor's sales team recommends. In cloud platforms, you pay for what you provision, not what you use, so an undersized instance causes timeouts and failed jobs, while an oversized one bleeds budget unnecessarily. The key is measuring real query execution time, memory consumption, and I/O patterns, then iterating: start conservative, monitor CloudWatch/Stackdriver metrics, and scale only when bottlenecks appear.

Without right-sizing, two things break simultaneously: your wallet (paying for 32 CPU cores when you need 4) and your trust in cost forecasting. A slow query might appear to need a bigger instance when the real problem is a missing index or a full table scan. Conflating performance with size leads to spiral spending—you buy larger instances, queries still perform poorly because the root cause wasn't addressed, so you buy even larger ones.

## Practice

**Problem:** You notice that a nightly job aggregating salary statistics across 2M job postings takes 45 minutes on a 16-core instance and costs $2.40 per run. You suspect it's oversized.

```sql
-- Current slow approach: full table scan, no aggregation pushdown
SELECT 
  job_work_from_home,
  COUNT(*) as job_count,
  AVG(salary_year_avg) as avg_salary,
  MAX(job_posted_date) as most_recent
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
GROUP BY job_work_from_home;

-- Right-sized solution: add index, partition by date, reduce columns early
CREATE INDEX idx_job_postings_date_wfh 
ON job_postings_fact(job_posted_date, job_work_from_home);

-- Query now runs in 8 minutes on 4-core instance ($0.53/run)
SELECT 
  job_work_from_home,
  COUNT(*) as job_count,
  AVG(salary_year_avg) as avg_salary,
  MAX(job_posted_date) as most_recent
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
GROUP BY job_work_from_home;
```

## Notes

- **Measure before scaling:** Always check query plans, CPU utilization, and memory spill to disk. If CPU is 10% but query is slow, the problem is I/O or locking, not cores.
- **Instance type matters as much as size:** A compute-optimized instance (c5.large) beats a general-purpose one (t3.large) for aggregation; memory-optimized (r5) wins for caching hot data.
- **Partition and index first:** Reducing data scanned by 90% via partitioning saves more than doubling instance size; it also makes your query reproducibly fast across all future runs.
- **Watch for query plan shifts:** As data grows, query optimizers may change their strategy. Re-baseline query performance quarterly and re-right-size accordingly.
- **Connect to cost allocation:** Right-sizing feeds directly into chargeback models; tag your instances by team/project so you can correlate performance gains with cost savings.
