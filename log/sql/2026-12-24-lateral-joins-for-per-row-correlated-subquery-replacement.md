---
date: 2026-12-24
phase: sql
topic: Lateral joins for per-row correlated subquery replacement
---

# Lateral joins for per-row correlated subquery replacement

*SQL for analytics and engineering*

## Concept

A **lateral join** (available in PostgreSQL, Snowflake, BigQuery, and other modern databases) allows the right-hand side of a JOIN to reference columns from the left-hand side row-by-row, executing a correlated subquery *for each row* without materializing it first. This replaces the classic pattern of `SELECT * FROM table1 WHERE id IN (SELECT ... FROM table2 WHERE table2.ref = table1.id)` with an explicit, optimizer-friendly syntax.

Lateral joins matter when you need to fetch *per-row context*—like the top-N results per group, the most recent record per entity, or a row-dependent calculation—without inflating your result set or triggering inefficient subquery re-evaluation. Without them, you either write expensive correlated subqueries that execute N times, or you pre-aggregate data and join back, losing row fidelity. The lateral join makes the intent transparent to the query optimizer and often enables better execution plans (index usage, parallelization).

The gotcha: if you write `SELECT * FROM jobs j1 WHERE salary_year_avg = (SELECT MAX(salary_year_avg) FROM jobs j2 WHERE j2.job_title_short = j1.job_title_short)`, that correlated subquery fires once per job_postings_fact row. A lateral join executes the same logic but signals to the planner: "this is per-row, optimize accordingly."

## Practice

**Problem:** For each job title, return the job posting with the highest salary, including job_id, title, salary, and posting date. Avoid duplicates if multiple postings share the max salary.

```sql
SELECT 
  jl.job_title_short,
  jl.job_id,
  jl.salary_year_avg,
  jl.job_posted_date
FROM 
  (SELECT DISTINCT job_title_short FROM job_postings_fact) titles
LATERAL JOIN 
  (SELECT job_id, job_title_short, salary_year_avg, job_posted_date
   FROM job_postings_fact
   WHERE job_title_short = titles.job_title_short
   ORDER BY salary_year_avg DESC, job_posted_date DESC
   LIMIT 1) jl
  ON TRUE;
```

Alternatively, using window functions (which often outperform lateral joins in practice):

```sql
WITH ranked_jobs AS (
  SELECT 
    job_id, job_title_short, salary_year_avg, job_posted_date,
    ROW_NUMBER() OVER (PARTITION BY job_title_short ORDER BY salary_year_avg DESC, job_posted_date DESC) as rn
  FROM job_postings_fact
)
SELECT job_id, job_title_short, salary_year_avg, job_posted_date
FROM ranked_jobs
WHERE rn = 1;
```

## Notes

- **Window functions vs. lateral:** Window functions (ROW_NUMBER, RANK) often execute faster than lateral joins for top-N-per-group problems; use lateral joins when you need logic that can't be expressed as a window frame (e.g., multi-table correlation, complex filtering per row).

- **ON TRUE is mandatory:** Lateral joins require an explicit join condition; `ON TRUE` signals "just correlate by reference, no additional predicate."

- **Planner transparency:** Lateral joins make row-by-row intent explicit; query planners can then choose to nest-loop or batch the correlated subquery more intelligently than with implicit correlated subqueries in WHERE clauses.

- **Adjacent patterns:** Related to correlated subqueries, EXISTS/NOT EXISTS clauses, APPLY (SQL Server), and CTEs with UNION ALL for union-all-per-group aggregations. Revisit execution plans (EXPLAIN ANALYZE) to confirm whether lateral or window functions dominate.

- **Common mistake:** Forgetting that the lateral subquery's result set should be small (1–N rows per input row); if it returns many rows, you're exploding your result set cardinality—use LIMIT or stricter filtering.
