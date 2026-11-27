---
date: 2026-11-27
phase: sql
topic: Window function pushdown and streaming state management
---

# Window function pushdown and streaming state management

*SQL for analytics and engineering*

## Concept

Window function pushdown refers to the query optimizer's ability to push window function computations down the execution plan—closer to the data source—rather than computing them after all filtering and joins. When a window function is computed early (over a filtered partition), it reduces the rows flowing through subsequent operations. Without pushdown, the optimizer may compute the window over the full dataset first, then filter, wasting computation on rows that never reach the final result.

Streaming state management in this context means maintaining incremental window state (like running sums, row numbers, or rank positions) as new data arrives, rather than recomputing from scratch. In batch SQL, the entire partition must be materialized before ranking or aggregating. In streaming, state is kept in memory indexed by partition key; new events trigger state updates and are immediately output. The tradeoff: streaming requires bounded state (session windows, watermarks) and careful handling of late arrivals.

Both matter most when window functions operate on large partitions or unbounded streams. A naive `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY timestamp)` over millions of users creates memory pressure and CPU waste if the optimizer doesn't prune irrelevant partitions first, or if a streaming engine doesn't garbage-collect old state. Poor handling here manifests as OOM errors, query timeouts, or accumulating lag in streaming pipelines.

## Practice

**Problem:** Rank job postings by salary within each job title, but only return the top 3 highest-paying roles per title posted in the last 90 days. Write an efficient query that minimizes the rows over which ranking is computed.

```sql
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date,
  salary_rank
FROM (
  SELECT 
    job_id,
    job_title_short,
    salary_year_avg,
    job_posted_date,
    ROW_NUMBER() OVER (
      PARTITION BY job_title_short 
      ORDER BY salary_year_avg DESC
    ) AS salary_rank
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
    AND salary_year_avg IS NOT NULL
) ranked
WHERE salary_rank <= 3
ORDER BY job_title_short, salary_rank;
```

The key: filter by `job_posted_date` and non-null salary *before* the window function, allowing the optimizer to partition and rank only on a smaller, relevant dataset. The outer `WHERE salary_rank <= 3` then trims to top 3 per title.

## Notes

- **Common mistake:** writing `WHERE salary_rank <= 3` *before* the window function—it won't work because window aliases aren't available in the same SELECT's WHERE clause; always use a subquery or CTE.
- **State garbage collection:** in streaming, partition state must be explicitly expired (via session windows, idle timeouts, or watermarks) or memory grows unbounded; Kafka Streams and Flink both require tuning state retention.
- **Late-arriving data:** streaming window functions must decide: reject events outside the window, or recompute and emit late updates. This is a business logic choice, not a SQL one.
- **Cardinality estimation:** optimizer pushdown depends on accurate stats; if `job_title_short` cardinality is unknown, the optimizer may choose a sort-based window instead of a hash-based one, changing performance by orders of magnitude.
- **Adjacent:** connects to query plan analysis (EXPLAIN), materialized views for window precomputation, and time-series indexing (e.g., B-tree on `job_posted_date`).
