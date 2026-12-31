---
date: 2026-12-31
phase: modelling
topic: Null handling in dimensions: unknown vs not applicable
---

# Null handling in dimensions: unknown vs not applicable

*Data modelling and warehousing*

## Concept

Null handling in dimensions distinguishes between **unknown** (data exists but we don't have it yet) and **not applicable** (the attribute has no meaning for this record). Without this distinction, queries become ambiguous: does a NULL salary mean we haven't collected it, or does the role genuinely have no salary? This ambiguity cascades into ETL logic, aggregations, and business logic—teams end up asking clarifying questions instead of trusting their schema.

The practical impact: a job posting with `job_work_from_home = NULL` could mean the employer didn't specify (unknown), or it could mean the job is on-site-only (not applicable). These require different handling in reporting. Unknown values often belong in a separate "Unknown" dimension record or a flag column; not applicable values should use a dedicated category like 'On-Site Only' or a boolean FALSE if the domain permits.

Without clarity, analysts write defensive queries with complex COALESCE logic, duplicate business rules across reports, and produce contradictory metrics when different teams interpret nulls differently.

## Practice

**Problem:** You're building a dashboard of job postings. Some rows have `job_work_from_home = NULL`. Your stakeholders see inconsistent remote-work counts depending on who built the query, and finance can't reconcile salary totals across reports.

**Solution:**

```sql
-- Create a cleaned dimension table that eliminates ambiguity
CREATE TABLE job_postings_cleaned AS
SELECT
  job_id,
  job_title_short,
  COALESCE(salary_year_avg, -1) AS salary_year_avg,  -- -1 = unknown
  CASE
    WHEN job_work_from_home IS NULL THEN 'Unknown'
    WHEN job_work_from_home = TRUE THEN 'Remote'
    ELSE 'On-Site'
  END AS work_location_type,
  job_posted_date,
  COALESCE(job_location, 'Not Specified') AS job_location,
  CASE WHEN salary_year_avg IS NULL THEN 'Unknown' ELSE 'Known' END AS salary_status
FROM job_postings_fact
WHERE job_posted_date IS NOT NULL;  -- Reject records where date is unknown

-- Now aggregations are unambiguous
SELECT
  work_location_type,
  COUNT(*) AS posting_count,
  AVG(CASE WHEN salary_status = 'Known' THEN salary_year_avg END) AS avg_known_salary
FROM job_postings_cleaned
GROUP BY work_location_type;
```

## Notes

- **Sentinel values vs. nulls**: Using `-1` or `0` for unknown numeric fields (like salary) makes aggregations explicit, but requires documentation. Alternatively, use a nullable column *plus* a status column to separate "we don't know" from "it doesn't apply."

- **Dimension tables enforce consistency**: Create a dedicated dimension (e.g., `dim_work_location` with rows for 'Remote', 'On-Site', 'Unknown', 'Hybrid') and foreign-key to it. This prevents spelling variations and makes the valid domain visible to all users.

- **Connects to**: cardinality decisions (should 'Unknown' be a separate row or handled in ETL?), audit columns (track when unknowns were resolved), and slowly changing dimensions (a posting's status might shift from Unknown to Known over time).

- **Common mistake**: Using `ISNULL()` or `COALESCE()` reactively in queries instead of standardizing at the source layer. This spreads logic across dozens of reports and guarantees inconsistency.

- **Revisit during**: schema reviews with analytics teams—ask "what does NULL mean here?" If the team pauses, your dimension design needs refinement.
