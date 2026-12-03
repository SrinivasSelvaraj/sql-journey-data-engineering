---
date: 2026-12-03
phase: modelling
topic: Degenerate dimensions: dimension attributes on fact tables
---

# Degenerate dimensions: dimension attributes on fact tables

*Data modelling and warehousing*

## Concept

A degenerate dimension is a dimension attribute stored directly on a fact table instead of in a separate dimension table. It typically represents a code, label, or category that has no other meaningful attributes worth normalizing separately. Examples include order numbers, invoice IDs, job titles, or boolean flags like "work from home."

Degenerate dimensions matter because they avoid unnecessary joins when the attribute is always needed alongside the metric and has no related descriptive fields. Without them, you'd create a one-column dimension table purely for normalization's sake, forcing every query to join through it. The trade-off is clarity: if a column lives on the fact table, consumers must know whether it's a true dimension reference or a denormalized attribute.

What breaks without degenerate dimensions is query usability. Forcing `job_postings_fact` to reference a separate `job_title_dimension` table with only a `job_title_id` and `job_title_short` adds friction—joinable queries become harder to write, and the semantic meaning of the relationship gets lost. Teams end up asking "is this column a fact, a dimension key, or just a label?" and you spend time explaining design decisions instead of letting the schema speak for itself.

## Practice

**Problem:** Your analytics team wants to report average salary by job title and work-from-home status, but they're writing overly complex queries and don't know if `job_title_short` should be joined to another table.

```sql
-- Without clarity (confusing): is job_title_short a dimension or a denormalized label?
SELECT 
  job_title_short,
  job_work_from_home,
  ROUND(AVG(salary_year_avg), 0) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY job_title_short, job_work_from_home
ORDER BY avg_salary DESC;

-- With clarity: document degenerate dimensions in your schema
-- job_postings_fact columns:
-- - job_id (PK, degenerate dimension: order/posting number)
-- - job_title_short (DEGENERATE DIMENSION: no related attributes, stored here for convenience)
-- - job_work_from_home (DEGENERATE DIMENSION: boolean flag, no dimension table needed)
-- - salary_year_avg (FACT: measurable metric)
-- - job_location (DEGENERATE DIMENSION: location label; if you need to roll up by region/country, extract to dimension)
-- - job_posted_date (DATE: temporal reference, possibly link to date_dimension if heavy time-based analysis)
```

## Notes

- **Mistake: over-normalizing degenerate dimensions.** Creating a `job_title_dimension` table with only an ID and name defeats the purpose of dimensional modeling and obscures the schema's intent. Reserve dimensions for attributes with multiple related fields (like `location_dimension` with region, country, timezone).

- **Mistake: confusing degenerate dimensions with facts.** A degenerate dimension is a *descriptor* (even if denormalized), not a *metric*. `job_title_short` is degenerate; `salary_year_avg` is not. The distinction matters for cardinality and join logic.

- **Adjacent topic: slowly changing dimensions (SCD).** If `job_title_short` evolves over time (renamed, restructured), you may need to extract it to a dimension table with SCD Type 2 handling. Document when degenerate dimensions should graduate to full dimensions as requirements grow.

- **Adjacent topic: conformed dimensions.** If `job_location` appears on multiple fact tables, consider extracting it to a shared `location_dimension`. Degenerate dimensions work best for attributes unique to one fact table.

- **Revisit: schema documentation.** Explicitly label degenerate dimensions in your data dictionary or schema comments so downstream users never wonder whether they should join or filter. A one-line comment prevents confusion and self-service questions.
