---
date: 2026-12-23
phase: sql
topic: Window functions: PARTITION BY, frame specification, ranking
---

# Window functions: PARTITION BY, frame specification, ranking

*SQL for analytics and engineering*

## Concept

Window functions compute values across a set of rows *without collapsing the result set*—each row retains its identity while gaining aggregate, ranking, or positional context. The `PARTITION BY` clause divides the input into logical groups (like `GROUP BY`), and the frame specification (`ROWS BETWEEN ... AND ...` or `RANGE BETWEEN ...`) defines which rows contribute to each calculation. This is essential for analytics: ranking job postings within each location, computing running salary totals, or finding the nth highest salary without subqueries.

The power lies in flexibility: `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` handle ties differently; `SUM() OVER (... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` creates cumulative sums; `LAG()` and `LEAD()` access adjacent rows. Without window functions, you'd resort to self-joins or correlated subqueries—both explosive in cost on large datasets.

Performance depends critically on the `ORDER BY` within the `OVER()` clause and partition cardinality. Partitioning by high-cardinality columns (e.g., job_id) defeats the optimization; small, meaningful partitions (e.g., job_work_from_home) are ideal. Frame specification can be implicit (defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` if `ORDER BY` is present), which often surprises analysts.

## Practice

**Problem:** Rank job postings by salary within each work-from-home category. For remote jobs, also compute the cumulative count of postings in that category, ordered by posting date. Return job_id, job_title_short, salary, is_remote, rank, and cumulative_count.

```sql
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  RANK() OVER (
    PARTITION BY job_work_from_home
    ORDER BY salary_year_avg DESC
  ) AS salary_rank,
  CASE
    WHEN job_work_from_home = true
    THEN COUNT(*) OVER (
      PARTITION BY job_work_from_home
      ORDER BY job_posted_date ASC
      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    )
    ELSE NULL
  END AS remote_cumulative_count
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
ORDER BY job_work_from_home DESC, salary_year_avg DESC;
```

## Notes

- **Frame ambiguity:** `ORDER BY` without explicit `ROWS`/`RANGE` defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`—not `UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`. Always specify if you want the full partition.
- **RANK vs. DENSE_RANK vs. ROW_NUMBER:** `RANK()` leaves gaps after ties (1, 1, 3), `DENSE_RANK()` doesn't (1, 1, 2), `ROW_NUMBER()` assigns unique numbers even to ties (1, 2, 3). Choose based on your business logic.
- **Partition cardinality trap:** Partitioning by every row (or near-unique columns) makes the window function a costly no-op; ensure partitions group meaningfully.
- **NULLs in ORDER BY:** NULLs sort first (ascending) or last (descending) depending on dialect; use `NULLS FIRST/LAST` explicitly in production queries.
- **Adjacent topics:** Revisit `FILTER` clause (e.g., `SUM() FILTER (WHERE condition) OVER (...)`), multi-level partitioning, and query plan analysis (window sorts are expensive—look for sequential scans).
