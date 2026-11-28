---
date: 2026-11-28
phase: sql
topic: MERGE statement: upsert semantics across database systems
---

# MERGE statement: upsert semantics across database systems

*SQL for analytics and engineering*

## Concept

A MERGE statement atomically performs conditional INSERT, UPDATE, or DELETE operations in a single statement, matching rows between a source and target table. This is upsert semantics: if a key exists, UPDATE; if it doesn't, INSERT. Without MERGE, you need separate transactions or complex CTEs—risking race conditions, duplicate key violations, or inconsistent state between operations.

MERGE matters in ETL pipelines where you're loading fact tables or slowly-changing dimensions: you want idempotent loads that handle both new records and updates to existing ones in one pass. It's also critical in data warehousing contexts where late-arriving facts or dimension changes arrive after initial load. Different databases implement MERGE differently (SQL Server has MERGE, PostgreSQL uses ON CONFLICT, Snowflake uses MERGE, BigQuery doesn't have native MERGE but uses DML patterns).

Without MERGE, you either write multiple statements (introducing windows for race conditions) or use anti-joins + UNION ALL patterns that are harder to reason about and tune. The alternative is expensive: full table scans to find non-matches, then separate INSERT and UPDATE statements, each doing their own I/O.

## Practice

**Problem:** You receive a daily batch of job postings. Some are new, some update existing postings (same job_id, new salary or location). Load this batch idempotently into `job_postings_fact` using a staging table `job_postings_staging`. Use job_id as the key. For updates, refresh all columns. For new rows, insert the full record.

```sql
MERGE INTO job_postings_fact t
USING job_postings_staging s
ON t.job_id = s.job_id
WHEN MATCHED THEN
  UPDATE SET
    t.job_title_short = s.job_title_short,
    t.salary_year_avg = s.salary_year_avg,
    t.job_work_from_home = s.job_work_from_home,
    t.job_posted_date = s.job_posted_date,
    t.job_location = s.job_location
WHEN NOT MATCHED THEN
  INSERT (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
  VALUES (s.job_id, s.job_title_short, s.salary_year_avg, s.job_work_from_home, s.job_posted_date, s.job_location);
```

## Notes

- **Database dialect matters:** PostgreSQL uses `ON CONFLICT DO UPDATE` (upsert-only), not MERGE. Snowflake and SQL Server have full MERGE. BigQuery requires `INSERT ... ON CONFLICT` or manual EXCEPT/anti-join patterns. Always check your target database.
- **Join condition is critical:** The ON clause defines your key. If you get it wrong (e.g., matching on job_title instead of job_id), you'll create false matches and corrupt data. Test with small batches first.
- **NULL handling in updates:** MERGE updates *all* columns you specify, including NULLs. If your source has NULLs that should be treated as "no change," use CASE or COALESCE in the UPDATE clause, or add an AND condition to skip the update row entirely.
- **Performance consideration:** MERGE still performs a join under the hood. With large staging tables, partition the join by date or other columns if possible, or add WHERE filters to reduce the join cardinality.
- **Related topics:** idempotency in data pipelines, slowly changing dimensions (SCD Type 2 uses MERGE with temporal logic), transaction isolation levels (MERGE should run at READ_COMMITTED or higher to prevent phantom inserts), and query plan analysis (check for hash joins vs. nested loop on the join predicate).
