---
date: 2026-12-29
phase: modelling
topic: Degenerate dimensions: direct fact attributes
---

# Degenerate dimensions: direct fact attributes

*Data modelling and warehousing*

## Concept

A degenerate dimension is a fact table column that looks dimensional (categorical or descriptive) but has no corresponding dimension table. Instead, it lives directly in the fact table. These are attributes that don't warrant their own table because they're either low-cardinality, change infrequently, or are too tightly bound to the transaction itself to separate.

Degenerate dimensions matter because they eliminate false normalization. Not every descriptive attribute needs its own dimension table—doing so creates unnecessary joins, complicates queries, and forces analysts to know your schema structure just to answer simple questions. `job_title_short` and `job_work_from_home` are degenerate dimensions: they're stable, low-cardinality, and directly answerable without a lookup.

Without degenerate dimensions, teams either over-normalize (creating dozens of micro-dimensions that obscure intent), under-document (leaving analysts guessing whether `job_title_short` exists or if they need to join to a title dimension), or query inefficiently (joining tables that shouldn't exist). Clear degenerate dimension design means self-documenting schemas.

## Practice

**Problem:** You need to find the average salary by job title and work-from-home status, but you're unsure whether `job_title_short` and `job_work_from_home` are on the fact table or if you need to join dimensions. Additionally, you want to know how many job postings occurred on each posting date.

```sql
SELECT
  job_title_short,
  job_work_from_home,
  job_posted_date,
  COUNT(*) AS posting_count,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY job_title_short, job_work_from_home, job_posted_date
ORDER BY posting_count DESC;
```

Notice: no joins needed. The query is readable without schema knowledge because degenerate dimensions sit directly on the fact table with clear names. `job_location` could become a dimension if cardinality grows; `job_posted_date` stays degenerate because it's part of the event itself.

## Notes

- **Cardinality test:** If a column has >100 unique values and grows unbounded, it's probably not a degenerate dimension—it should be a dimension table with a surrogate key.
- **Change frequency matters:** Degenerate dimensions should be stable or change rarely. If `job_title_short` gets reclassified retroactively, you lose historical accuracy; a Title dimension with surrogate keys lets you track changes.
- **Avoid mixing concerns:** `job_location` looks degenerate but often should be a dimension (enabling geography hierarchies, standardization). Start degenerate; promote to dimension when analysts need roll-ups or cleansing.
- **Document explicitly:** Name degenerate dimensions clearly (`job_work_from_home` not just `wfh`). Schema comments or a data dictionary prevent analysts from wondering if these are denormalized by mistake.
- **Bridges with conformed dimensions:** Degenerate dimensions and conformed dimensions often coexist. A fact table might have degenerate `job_posted_date` *and* a foreign key to a Date dimension for standardized fiscal calendars.
