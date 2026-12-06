---
date: 2026-12-06
phase: modelling
topic: Referential integrity: cascade delete vs soft deletes
---

# Referential integrity: cascade delete vs soft deletes

*Data modelling and warehousing*

## Concept

Referential integrity ensures that relationships between tables remain logically consistent. When you delete a record, you must decide: cascade the deletion through dependent records, or preserve historical context by marking the record as deleted without removing it. Cascade delete is destructive—it automatically removes all child records when a parent is deleted, which is fast but irreversible and difficult to audit. Soft delete (logical delete) adds a flag column like `is_deleted` or `deleted_at` and filters it in queries, preserving the full audit trail and allowing recovery.

The choice depends on your use case. In transactional systems where referential integrity must be absolute, cascade delete prevents orphaned records. In analytics and warehousing, soft deletes are almost always better: they let you rebuild historical dashboards, explain why metrics changed, and recover from accidental deletions. Without a strategy, you risk either data loss (cascade without audit) or query bloat (forgetting to filter soft-deleted rows everywhere).

The critical mistake is inconsistency: some tables cascade while others don't, or some queries forget to check the deletion flag. This creates silent data quality issues where analysts produce conflicting reports without realizing they're querying different subsets of the same logical dataset.

## Practice

**Problem:** You have `job_postings_fact` with a foreign key to `companies` dimension. A company record is deleted. Your cascade delete silently removes all job postings for that company—analysts lose historical salary data and can't explain why hiring volume dropped. Meanwhile, another analyst's cached report still shows those jobs, creating a discrepancy.

**Solution:** Use soft delete with a `deleted_at` timestamp column:

```sql
-- Add soft delete tracking to dimensions and facts
ALTER TABLE companies ADD COLUMN deleted_at TIMESTAMP NULL;
ALTER TABLE job_postings_fact ADD COLUMN deleted_at TIMESTAMP NULL;

-- Remove cascade delete constraint; add check constraint instead
ALTER TABLE job_postings_fact
  DROP CONSTRAINT fk_company_id;

ALTER TABLE job_postings_fact
  ADD CONSTRAINT fk_company_id 
  FOREIGN KEY (company_id) REFERENCES companies(company_id);

-- Mark as deleted (never hard delete)
UPDATE companies SET deleted_at = CURRENT_TIMESTAMP WHERE company_id = 42;

-- Standard filtering in all queries
SELECT job_id, job_title_short, salary_year_avg, job_posted_date
FROM job_postings_fact
WHERE deleted_at IS NULL
  AND company_id NOT IN (SELECT company_id FROM companies WHERE deleted_at IS NOT NULL);

-- Recovery is always possible
SELECT * FROM companies WHERE deleted_at IS NOT NULL ORDER BY deleted_at DESC LIMIT 10;
```

## Notes

- **Cascade delete in production data warehouses is almost always wrong.** You lose the ability to explain historical metrics and audit why numbers changed. Reserve it for reference data or temporary staging tables.

- **Soft delete discipline requires governance:** add `deleted_at` to every table, establish a naming convention, and document it in your data dictionary. Otherwise new analysts will miss the filter and produce incorrect results.

- **Views are your friend.** Create a view that always filters `WHERE deleted_at IS NULL` so analysts query the view by default and don't accidentally include deleted rows in joins.

- **Connects to:** slowly changing dimensions (SCD Type 2 uses versioning instead of deletion), audit tables (which capture before/after state), and data lineage tools (which must track deletions to explain metric changes).

- **Revisit:** the trade-off between storage (soft deletes create more rows over time) and recoverability. Some teams archive old soft-deleted records to cold storage, keeping the warehouse lean while preserving audit trails.
