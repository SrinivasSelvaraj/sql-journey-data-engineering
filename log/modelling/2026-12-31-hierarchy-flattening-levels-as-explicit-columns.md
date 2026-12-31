---
date: 2026-12-31
phase: modelling
topic: Hierarchy flattening: levels as explicit columns
---

# Hierarchy flattening: levels as explicit columns

*Data modelling and warehousing*

## Concept

Hierarchy flattening converts nested or parent-child relationships into explicit columns at a single table level, eliminating the need to join multiple dimension tables to answer basic questions. Instead of storing a job category ID that requires a lookup to `job_categories_dim`, you store `job_category_name` directly in the fact table. This trades some normalization for query simplicity and self-documenting schemas.

It matters most when analysts need to slice data without domain knowledge of your data model. A new team member should understand what `job_work_from_home` means immediately; they shouldn't have to ask where the work arrangement lives or join three tables to filter by it. It also reduces query complexity and join overhead for the most common access patterns.

Without flattening, you force consumers to discover relationships, write joins, and risk confusion when they misread a foreign key. You also create a barrier: analysts without SQL expertise can't self-serve, and every question becomes a dependency on you.

## Practice

**Problem:** You need to find the average salary for jobs posted in the last 30 days, broken down by whether they offer remote work.

```sql
SELECT 
  job_work_from_home,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY job_work_from_home
ORDER BY job_work_from_home;
```

The flattened columns (`job_work_from_home`, `job_posted_date`, `salary_year_avg`) let you answer this directly without joins. If work arrangement lived in a separate dimension, you'd join and filter through intermediate keys.

## Notes

- **Over-flattening is a trap:** storing every possible attribute (manager name, company revenue, country GDP) creates duplication, bloats tables, and breaks when attributes change. Flatten only what analysts query together frequently.
- **Slowly changing dimensions matter here:** if job titles or locations change, decide whether you store the value *at posting time* (snapshot, immutable) or current state (mutable, easier to update but loses history).
- **Connects to denormalization and star schema design:** fact tables in dimensional models intentionally flatten hierarchies; balance normalization against query usability.
- **Naming discipline is critical:** prefix flattened columns with their dimension (`job_`, `company_`) so the schema is self-documenting and reduces naming collisions.
- **Revisit when:** adding >5 new attributes, noticing the same joins repeated across queries, or onboarding new analysts who struggle to find what they need.
