---
date: 2026-11-29
phase: sql
topic: Sampling: TABLESAMPLE BERNOULLI vs SYSTEM semantics
---

# Sampling: TABLESAMPLE BERNOULLI vs SYSTEM semantics

*SQL for analytics and engineering*

## Concept

`TABLESAMPLE` is a SQL clause that reduces query cost by scanning only a fraction of rows, useful for exploratory analysis on large tables. Two semantics exist: **BERNOULLI** samples each row independently with probability p (slower, more uniform), while **SYSTEM** samples at the physical block/page level (faster, may introduce correlation bias). BERNOULLI guarantees every row has equal chance of selection; SYSTEM is implementation-dependent and may cluster sampled rows if the underlying data is sorted by a correlated column.

The choice matters when you need statistical validity (BERNOULLI for unbiased estimates) versus speed (SYSTEM for quick exploratory queries). Without understanding the difference, you may accidentally introduce selection bias—for example, sampling only recent job postings if the table is clustered by date—or waste time waiting for a full scan when a block-level sample would suffice. SYSTEM sampling is also not portable across databases; PostgreSQL and SQLite don't support it the same way SQL Server and some others do.

## Practice

**Problem:** You need to estimate average salary across 50M job postings. A BERNOULLI sample of 1% should give a reliable estimate without scanning the full table. Write a query that returns salary statistics (count, mean, stddev) on the sample.

```sql
SELECT
  COUNT(*) as sample_count,
  ROUND(AVG(salary_year_avg), 2) as avg_salary,
  ROUND(STDDEV_POP(salary_year_avg), 2) as stddev_salary
FROM job_postings_fact
TABLESAMPLE BERNOULLI (1)
WHERE salary_year_avg IS NOT NULL;
```

## Notes

- **SYSTEM vs. BERNOULLI trade-off:** SYSTEM is 2–10× faster but introduces bias if data is physically ordered by a correlated column (e.g., salary trends over time, location clustering). Use BERNOULLI when statistical rigor matters; SYSTEM for rough exploratory checks.
- **Sampling percentage syntax varies:** Some databases (Postgres, Redshift) use `TABLESAMPLE BERNOULLI (p)` with p ∈ [0, 100]; others require decimal fractions. Always test syntax against your target engine.
- **Seed for reproducibility:** Use `TABLESAMPLE BERNOULLI (1) REPEATABLE (42)` to get consistent results across runs—critical for debugging and presenting findings.
- **Combines poorly with aggregates on small tables:** Sampling a 1M-row table at 1% may yield only ~10k rows, making GROUP BY results unstable. Consider minimum sample size in your WHERE clause.
- **Adjacent topics:** query plan analysis (sampling often requires a full sequential scan anyway), confidence intervals for point estimates, and stratified sampling (manual RAND() + WHERE clauses) when you need balanced representation across categories.
