---
date: 2026-12-24
phase: sql
topic: Deadlocks: detection, prevention, and lock ordering
---

# Deadlocks: detection, prevention, and lock ordering

*SQL for analytics and engineering*

## Concept

A **deadlock** occurs when two or more transactions hold locks on resources and each waits for a lock held by another, creating a circular wait with no way to proceed. In SQL systems, this typically happens when Transaction A locks Table X then tries to lock Table Y, while Transaction B locks Table Y then tries to lock Table X. Deadlocks are distinct from mere blocking (where one transaction waits for another to release a lock); they represent mutual blocking with no natural resolution.

Deadlock detection varies by database: PostgreSQL and MySQL detect and abort one transaction automatically, while Oracle uses timeout mechanisms. **Lock ordering**—always acquiring locks in the same sequence across all transactions—is the primary prevention strategy. Without it, concurrent batch jobs, bulk updates, or high-volume financial transactions can grind to a halt with repeated rollbacks and retries, destroying throughput and complicating application logic.

In analytics and engineering contexts, deadlocks most often surface during ETL pipelines that update multiple related tables (e.g., updating job postings and their associated salary aggregates in the same session), multi-step transactions with intermediate reads, or high-concurrency UPDATE scenarios. Proper lock ordering, explicit transaction boundaries, and understanding your database's lock escalation behavior are essential to writing robust, production-grade SQL.

## Practice

**Problem:** You maintain two related tables: `job_postings_fact` and `salary_summary` (which aggregates salary data by job title). Your nightly ETL processes job postings and updates salary_summary. Two concurrent jobs run: one updates job_postings_fact then salary_summary; another does the reverse order. How do you prevent deadlock?

```sql
-- ✗ HIGH DEADLOCK RISK: different lock order across transactions
-- Transaction A: locks job_postings_fact THEN salary_summary
BEGIN TRANSACTION;
UPDATE job_postings_fact SET salary_year_avg = 95000 WHERE job_id = 1;
-- ... other logic ...
UPDATE salary_summary SET avg_salary = 95000 WHERE job_title_short = 'Data Engineer';
COMMIT;

-- Transaction B (runs concurrently): locks salary_summary THEN job_postings_fact
-- This creates circular wait → DEADLOCK

-- ✓ SOLUTION: enforce consistent lock ordering (always lock by table ID or name alphabetically)
-- Both transactions acquire locks in the same order: job_postings_fact → salary_summary

-- Transaction A
BEGIN TRANSACTION;
UPDATE job_postings_fact SET salary_year_avg = 95000 WHERE job_id = 1;
UPDATE salary_summary SET avg_salary = 95000 WHERE job_title_short = 'Data Engineer';
COMMIT;

-- Transaction B (also lock in same order, even though it logically updates salary_summary first)
BEGIN TRANSACTION;
-- Still acquire job_postings_fact lock first, even if we don't modify it yet
SELECT COUNT(*) FROM job_postings_fact WHERE job_id = 1 FOR UPDATE;
UPDATE salary_summary SET avg_salary = 95000 WHERE job_title_short = 'Data Engineer';
COMMIT;

-- Alternative: use explicit lock hints (MySQL/SQL Server) or savepoints (PostgreSQL)
-- PostgreSQL: wrap in exception handler to retry on deadlock
BEGIN;
UPDATE job_postings_fact SET salary_year_avg = 95000 WHERE job_id = 1;
UPDATE salary_summary SET avg_salary = 95000 WHERE job_title_short = 'Data Engineer';
COMMIT;
-- Application catches serialization_failure and retries with exponential backoff
```

## Notes

- **Lock ordering is deterministic:** sort table names alphabetically or by schema definition order; document the convention so all teams follow it. Consistency matters more than the specific order.
- **Deadlocks ≠ performance issues:** a deadlock is a correctness bug (one transaction must roll back); distinguish from slow queries or lock contention, which show up as wait times but eventually complete.
- **Watch for implicit locks:** SELECT…FOR UPDATE, INSERT into tables with foreign keys, and ON CASCADE deletes all acquire locks; ensure they respect your lock order.
- **Retry logic is not a substitute:** handling deadlocks in application code (catch exception, retry with backoff) works for occasional conflicts but masks systemic lock-ordering problems; fix the root cause in SQL.
- **Related skills:** understand your database's isolation level (READ UNCOMMITTED / READ COMMITTED / REPEATABLE READ / SERIALIZABLE), lock granularity (row vs. page vs. table), and query plan impact on lock duration.
