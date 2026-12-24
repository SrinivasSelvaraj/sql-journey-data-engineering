---
date: 2026-12-24
phase: sql
topic: Foreign key constraints: referential integrity and query optimization
---

# Foreign key constraints: referential integrity and query optimization

*SQL for analytics and engineering*

## Concept

Foreign key constraints enforce referential integrity by ensuring that values in one table's column(s) must exist in another table's primary key. Without them, you risk orphaned records—child rows whose parent no longer exists—which silently corrupts analytical results. A job application referencing a deleted job_id becomes invisible to joins, inflating or deflating aggregates unpredictably.

Foreign keys also signal to query optimizers which joins are semantically safe. Modern databases like PostgreSQL can use constraint metadata to eliminate redundant joins, push filters earlier, or simplify subqueries. An optimizer that knows `application.job_id` *must* reference `job_postings_fact.job_id` can reorder or simplify logic without fear of producing wrong results.

Practically, missing or unenforced constraints hide data quality issues until analysis time. They should be declared at schema design, checked regularly, and treated as first-class documentation of your data model's shape.

## Practice

**Problem:** You need to count the total number of job applications per job posting, but only for jobs posted after 2023-01-01. The schema includes a `job_applications_fact(application_id, job_id, applicant_id, application_date)` table. Write a query that uses the foreign key relationship to ensure no orphaned applications are included, and explain what could go wrong without the constraint.

```sql
SELECT 
    j.job_id,
    j.job_title_short,
    j.job_posted_date,
    COUNT(a.application_id) AS application_count
FROM job_postings_fact j
INNER JOIN job_applications_fact a ON j.job_id = a.job_id
WHERE j.job_posted_date > '2023-01-01'
GROUP BY j.job_id, j.job_title_short, j.job_posted_date
ORDER BY application_count DESC;
```

**Why this works:** The INNER JOIN guarantees only applications with valid job_ids are included. Without a foreign key constraint on `job_applications_fact.job_id`, the database cannot prevent inserts of applications with non-existent job_ids; they'd silently disappear from your INNER JOIN, underreporting application volume. A LEFT JOIN would then expose the problem, showing NULL job titles for orphaned records.

## Notes

- **Constraint enforcement vs. documentation:** Even if not enforced by the database (common in data warehouses), *declare* foreign keys in DDL comments or metadata tools; they guide join logic and alert colleagues to dependencies.
- **NULL handling in foreign keys:** NULLs are allowed in foreign key columns by default and do *not* participate in referential checks. This is correct for nullable relationships (e.g., optional manager_id) but easy to misinterpret.
- **Performance and cardinality:** Foreign keys help the optimizer choose between nested loops, hash joins, and merge joins by confirming cardinality assumptions (e.g., one-to-many). Incorrect or missing constraints lead to bad execution plans and timeouts.
- **Cascading deletes and soft deletes:** Understand CASCADE vs. RESTRICT vs. SET NULL. Many analytics schemas avoid true cascades and use soft deletes (is_deleted flag) instead, requiring explicit WHERE filters.
- **Testing referential integrity:** Periodically run anti-join queries (`LEFT JOIN ... WHERE parent.pk IS NULL`) to surface orphaned records. Automate this as a data quality check in your pipeline.
