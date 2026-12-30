---
date: 2026-12-30
phase: modelling
topic: Soft deletes: marking inactive records vs purging
---

# Soft deletes: marking inactive records vs purging

*Data modelling and warehousing*

## Concept

A soft delete marks a record as inactive using a flag column (commonly `is_deleted` or `is_active`) rather than physically removing it from the database. The original row remains queryable, auditable, and recoverable. Hard deletes permanently remove data, making recovery impossible and breaking historical analysis.

Soft deletes matter when you need audit trails, referential integrity across time, or the ability to reverse mistakes. Without them, you lose context: Why did a job posting disappear? Was it filled, cancelled, or deleted by mistake? A stakeholder querying last month's postings gets inconsistent counts. In warehouses, hard deletes also force backfills and complicate incremental loads.

The standard pattern is adding `is_active BOOLEAN DEFAULT TRUE` or `deleted_at TIMESTAMP DEFAULT NULL`. Every query that should exclude inactive records must filter explicitly. When this discipline breaks—queries that forget the filter—you get silent data quality issues: reporting includes ghost records, reconciliation fails, and no one knows why.

## Practice

**Problem:** Your `job_postings_fact` table contains 50,000 rows. Five job postings were removed by mistake yesterday, but you only realized it today. Additionally, your analytics team needs to track how many *active* postings existed on any given date, but their standard reports keep including cancelled postings in historical snapshots.

**Solution:**

```sql
-- Add soft delete column
ALTER TABLE job_postings_fact ADD COLUMN is_active BOOLEAN DEFAULT TRUE;
ALTER TABLE job_postings_fact ADD COLUMN deleted_at TIMESTAMP DEFAULT NULL;

-- Recover mistakenly deleted postings
UPDATE job_postings_fact
SET is_active = TRUE, deleted_at = NULL
WHERE job_id IN (12345, 12346, 12347, 12348, 12349);

-- Safe query: active postings only
SELECT job_id, job_title_short, job_location, job_posted_date
FROM job_postings_fact
WHERE is_active = TRUE;

-- Historical snapshot: active postings as of a specific date
SELECT COUNT(*) as active_postings_count
FROM job_postings_fact
WHERE job_posted_date <= '2024-01-15'
  AND (deleted_at IS NULL OR deleted_at > '2024-01-15')
  AND is_active = TRUE;
```

## Notes

- **Cardinality trap:** Soft-deleted rows inflate table size and slow scans. Partition or archive aggressively after a retention period (e.g., 7 years).
- **Query discipline:** Every analytics query needs `WHERE is_active = TRUE`. Create views (`job_postings_active_vw`) to enforce this pattern and prevent accidental analysis of deleted data.
- **Timestamp vs boolean:** Use `deleted_at TIMESTAMP` instead of `is_deleted BOOLEAN` when you need *when* deletion occurred; this enables time-travel queries and audit logs.
- **Referential integrity:** Foreign keys don't understand soft deletes. If `applications_fact.job_id` references `job_postings_fact.job_id`, a soft-deleted posting won't cascade-fail—catch this in application logic or views.
- **Adjacent topics:** Connects to SCD Type 2 (slowly changing dimensions), audit tables, and event sourcing; revisit if your warehouse tracks *who* deleted something or needs compliance retention policies.
