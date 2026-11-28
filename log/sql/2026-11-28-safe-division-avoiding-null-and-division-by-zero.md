---
date: 2026-11-28
phase: sql
topic: Safe division: avoiding NULL and division by zero
---

# Safe division: avoiding NULL and division by zero

*SQL for analytics and engineering*

## Concept

Division by zero returns an error in SQL (or NULL in some systems), halting queries or producing incorrect results silently. When computing metrics like average salary per job type, conversion rates, or cost-per-hire, a denominator of zero is common: zero applicants, zero postings, or zero revenue. Without guards, a single edge case crashes analytics or hides in aggregates.

Safe division requires two checks: (1) ensure the divisor is not zero or NULL before dividing, and (2) decide what to return when it is—typically NULL (safe, propagates intent) or a default like 0 or a string. Use `CASE WHEN` or `NULLIF()` to implement this. The choice affects downstream logic: NULL-safe joins behave differently than 0, and aggregates skip NULLs by design.

This matters in production because edge cases are **guaranteed** to occur: a job category with no postings, a company with zero revenue in a quarter, or a division with one employee. Defensive coding avoids runtime errors, maintains data integrity, and makes query intent explicit to reviewers.

## Practice

**Problem:** Calculate the average salary per job title. Some job titles have no salary data recorded. Return NULL for titles with no valid salary records to distinguish "unknown" from "zero average."

```sql
SELECT
  job_title_short,
  COUNT(*) AS total_postings,
  COUNT(salary_year_avg) AS postings_with_salary,
  CASE 
    WHEN COUNT(salary_year_avg) = 0 THEN NULL
    ELSE SUM(salary_year_avg) / COUNT(salary_year_avg)
  END AS avg_salary
FROM job_postings_fact
GROUP BY job_title_short
ORDER BY avg_salary DESC NULLS LAST;
```

**Alternative using NULLIF (more concise):**
```sql
SELECT
  job_title_short,
  COUNT(*) AS total_postings,
  SUM(salary_year_avg) / NULLIF(COUNT(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
GROUP BY job_title_short
ORDER BY avg_salary DESC NULLS LAST;
```

## Notes

- **NULLIF(denominator, 0)** is the elegant shortcut: returns NULL if denominator equals 0, otherwise the value itself. Reduces boilerplate but can feel magical—document intent in comments if used in complex logic.
- **NULL propagation:** dividing by NULL always yields NULL; this is correct and aligns with SQL's three-valued logic. Ensure downstream JOINs and WHERE clauses handle NULL gracefully (use `IS NULL`, not `= NULL`).
- **Aggregation context matters:** `COUNT()` skips NULLs, so `COUNT(salary_year_avg)` excludes rows where salary is missing. Use `COUNT(*)` and `COUNT(column)` together to diagnose data quality.
- **Zero vs. NULL semantics:** returning 0 for "no data" conflates "absent measurement" with "actually zero"—avoid unless domain-specific (e.g., revenue genuinely can be $0). NULL is safer and more honest.
- **Performance:** safe division adds negligible overhead; the real cost is in aggregation cardinality. Indexing GROUP BY columns and filtering early (WHERE before GROUP BY) outweighs division safety checks.
