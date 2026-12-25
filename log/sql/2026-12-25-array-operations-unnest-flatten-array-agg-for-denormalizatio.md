---
date: 2026-12-25
phase: sql
topic: Array operations: unnest, flatten, array_agg for denormalization
---

# Array operations: unnest, flatten, array_agg for denormalization

*SQL for analytics and engineering*

## Concept

Array operations enable conversion between normalized (rows) and denormalized (arrays/objects) representations—critical for both ETL pipelines and analytics queries. **Unnest** and **flatten** expand arrays back into rows (normalization), while **array_agg** collapses multiple rows into a single array column (denormalization). These operations are essential when you need to reshape data for downstream systems: denormalization reduces join complexity for analytics dashboards, while unnesting prepares nested JSON/arrays for fact table ingestion. Without these tools, you either write expensive self-joins, lose information during aggregation, or struggle to integrate semi-structured data into relational schemas. Performance hinges on when you denormalize: too early (at source) and you bloat storage and complicate updates; too late (at query time) and you hit memory limits and sequential scans on large groups.

## Practice

**Problem:** For each job title, create a summary showing (1) the count of postings, (2) the array of all salary ranges, and (3) a single comma-separated string of all locations. Then, in a second query, unnest the salary array back into individual rows so you can calculate the median salary per job title.

```sql
-- Denormalization: aggregate into arrays
WITH job_summary AS (
  SELECT
    job_title_short,
    COUNT(*) as posting_count,
    ARRAY_AGG(DISTINCT salary_year_avg ORDER BY salary_year_avg) FILTER (WHERE salary_year_avg IS NOT NULL) as salaries,
    STRING_AGG(DISTINCT job_location, ', ' ORDER BY job_location) as locations
  FROM job_postings_fact
  GROUP BY job_title_short
)
SELECT * FROM job_summary;

-- Normalization: unnest arrays back to rows
WITH job_summary AS (
  SELECT
    job_title_short,
    COUNT(*) as posting_count,
    ARRAY_AGG(salary_year_avg ORDER BY salary_year_avg) FILTER (WHERE salary_year_avg IS NOT NULL) as salaries
  FROM job_postings_fact
  GROUP BY job_title_short
)
SELECT
  job_title_short,
  posting_count,
  salary,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) OVER (PARTITION BY job_title_short) as median_salary
FROM job_summary
CROSS JOIN UNNEST(salaries) AS t(salary);
```

## Notes

- **FILTER (WHERE ...) in ARRAY_AGG**: Prevents NULL values from inflating arrays; always use this in production to avoid downstream errors when unnesting or indexing.
- **ORDER BY inside aggregation**: `ARRAY_AGG(...ORDER BY col)` sorts the array at build time—crucial for reproducibility and for operations like `PERCENTILE_CONT` that depend on sorted order.
- **Memory and query plans**: Unnesting a 10K-row array back to rows is cheap; aggregating 1M rows into an array can spill to disk. Check EXPLAIN ANALYZE for Seq Scan + GroupAggregate nodes; if memory-bound, consider materialization or window functions instead.
- **String_agg vs. array_agg**: Use `STRING_AGG` for denormalized output (dashboards, exports); use `ARRAY_AGG` when you plan to unnest or index later—arrays preserve type and structure.
- **Adjacent topics**: Window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`) often compete with array operations for the same use cases; unnesting is more readable but window functions avoid intermediate array storage.
