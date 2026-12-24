---
date: 2026-12-24
phase: sql
topic: Transaction isolation levels: READ UNCOMMITTED to SERIALIZABLE
---

# Transaction isolation levels: READ UNCOMMITTED to SERIALIZABLE

*SQL for analytics and engineering*

## Concept

Transaction isolation levels define how concurrent transactions interact with each other and determine what inconsistencies are tolerated. SQL defines four levels—READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, and SERIALIZABLE—that prevent three classic problems: dirty reads (reading uncommitted data), non-repeatable reads (data changing mid-transaction), and phantom reads (new rows appearing mid-transaction). Each level trades isolation for concurrency and performance: higher isolation means fewer anomalies but slower throughput due to increased locking.

In analytics and ETL, isolation levels matter most when you're running long-running aggregations, fact table loads, or analytics queries that must not see partially committed data. Without proper isolation, you might compute metrics on inconsistent snapshots—for example, summing salaries while rows are being inserted, leading to counts that don't match reality. In transactional systems (OLTP), READ COMMITTED is often the default; in analytics (OLAP), you typically want REPEATABLE READ or SERIALIZABLE to ensure your dataset doesn't shift mid-query.

Most modern databases (PostgreSQL, MySQL, SQL Server) default to READ COMMITTED for performance, but data warehouses and analytical databases often use snapshot isolation or stricter modes. Understanding which level your database uses and explicitly setting it when needed prevents subtle bugs where your query produces different results on different runs or your ETL job double-counts rows.

## Practice

**Problem:** You're running a nightly analytics job that (1) counts total job postings, (2) sums average salaries, and (3) calculates median salary. Meanwhile, a data ingestion process is inserting new job postings into `job_postings_fact`. Without the right isolation level, your counts might not match your sum aggregates (some rows counted but not summed). Write a transaction that guarantees consistency.

```sql
-- PostgreSQL example (similar pattern for MySQL, SQL Server)
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- All queries within this transaction see the same snapshot
SELECT 
  COUNT(*) AS total_postings,
  COUNT(salary_year_avg) AS postings_with_salary,
  SUM(salary_year_avg) AS total_salary_sum,
  AVG(salary_year_avg) AS avg_salary,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) AS median_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '1 day';

-- If needed, insert results into an analytics table
INSERT INTO daily_job_metrics (metric_date, total_postings, avg_salary, median_salary)
SELECT 
  CURRENT_DATE,
  COUNT(*),
  AVG(salary_year_avg),
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg)
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '1 day';

COMMIT;
```

## Notes

- **Isolation level creep:** Don't default to SERIALIZABLE everywhere—it causes lock contention and timeouts. Use the weakest level your use case allows; for most analytics, REPEATABLE READ is sufficient.
- **Database defaults vary:** PostgreSQL defaults to READ COMMITTED; some data warehouses (Snowflake, Redshift) use snapshot isolation by design. Always verify your engine's default and document it in your ETL configs.
- **Dirty reads are rare in practice:** READ UNCOMMITTED is almost never safe for analytics; most production systems prevent this anomaly by default even at READ COMMITTED.
- **Phantom reads in analytics:** Watch for REPEATABLE READ not preventing phantoms (new rows inserted after your transaction starts). If your query uses a WHERE clause filtering on a date range, new rows matching that range can still appear mid-transaction; use SERIALIZABLE only if you must prevent this.
- **Connection pooling and transaction scope:** Long-running analytics transactions can hold locks and block OLTP writes. Use explicit transactions only for the critical consistency window; fetch data, then process outside the transaction when possible.
