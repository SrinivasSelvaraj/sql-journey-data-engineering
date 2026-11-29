---
date: 2026-11-29
phase: sql
topic: SQL dialect differences: ANSI vs Postgres vs T-SQL vs MySQL
---

# SQL dialect differences: ANSI vs Postgres vs T-SQL vs MySQL

*SQL for analytics and engineering*

## Concept

SQL dialects differ in syntax, functions, and query execution semantics. ANSI SQL defines a standard, but Postgres, T-SQL (SQL Server), and MySQL each extend or deviate from it in ways that break portability. Common divergences include string functions (`SUBSTR` vs `SUBSTRING`), date handling (`EXTRACT` vs `DATEPART`), window function syntax, `NULL` comparison logic, and `CAST` behavior. Understanding these differences is critical when writing production queries or switching between databases—a query that runs on Postgres may fail silently or perform catastrophically on MySQL.

The practical impact appears in three areas: **function availability** (Postgres has `JSONB` and `ARRAY` types; MySQL lacks them), **NULL semantics** (T-SQL treats `'' = NULL` differently), and **performance** (MySQL's query planner is weaker, so hand-tuning joins becomes necessary). In interviews and analytics roles, you'll often be asked to write SQL that works across environments or to explain why a Postgres query won't run on T-SQL. Without deliberate knowledge of dialect differences, you'll write code that appears correct but fails in production.

## Practice

**Problem:** You need a query that works on both Postgres and MySQL. Find job postings from the last 90 days with salary above $100k, extract the year from `job_posted_date`, and use a window function to rank salaries within each job title. Write it without dialect-specific functions.

```sql
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  CAST(job_posted_date AS DATE) AS posted_date,
  EXTRACT(YEAR FROM job_posted_date) AS posted_year,
  RANK() OVER (PARTITION BY job_title_short ORDER BY salary_year_avg DESC) AS salary_rank
FROM job_postings_fact
WHERE salary_year_avg > 100000
  AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
ORDER BY job_title_short, salary_rank;
```

**Why this works cross-dialect:** `EXTRACT()` and `INTERVAL` are ANSI-standard (supported in Postgres, T-SQL, MySQL 5.7+). `RANK() OVER()` window functions are standard across all three. Avoid `DATEPART()` (T-SQL only), `DATE_SUB()` (MySQL-specific), or `DATE_TRUNC()` (Postgres-specific).

## Notes

- **String functions trap:** `SUBSTRING(col, 1, 10)` works in T-SQL and MySQL; Postgres prefers `SUBSTR(col, 1, 10)`. Both are supported in Postgres 13+, but older versions break on `SUBSTRING`. Always check your target version.

- **NULL in JOINs:** `ON col = NULL` behaves the same everywhere (returns no rows), but implicit type coercion on nullable columns differs. T-SQL is aggressive; Postgres is strict. Use explicit `IS NULL` checks in `WHERE` clauses to avoid surprises.

- **Window functions and aggregates:** Postgres, T-SQL, and MySQL 8.0+ all support `ROW_NUMBER()`, `RANK()`, and `LAG()`. MySQL 5.7 and earlier do not—a critical limitation in older environments. Test version compatibility early.

- **Date arithmetic:** Postgres uses `date + interval`, T-SQL uses `DATEADD()`, MySQL uses `DATE_ADD()`. The ANSI `INTERVAL` keyword is closest to portable. When in doubt, use `CURRENT_DATE` or `CAST(NOW() AS DATE)` rather than backend-specific functions like `GETDATE()` or `NOW()`.

- **Query plans and hints:** Postgres uses `EXPLAIN ANALYZE`; T-SQL uses `SET STATISTICS IO ON`. They show different metrics (Postgres: planner estimates vs. actual; T-SQL: logical reads). Learn both when optimizing across platforms; a query fast on Postgres may need index hints on T-SQL.
