---
date: 2026-12-11
phase: pipelines
topic: Pipeline composition: shared modules and dependencies
---

# Pipeline composition: shared modules and dependencies

*Pipelines and orchestration*

## Concept

Shared modules are reusable functions, classes, or SQL templates that encapsulate common logic (validation, transformation, error handling) across multiple pipeline tasks. Dependencies declare which modules a task requires and in what order they must load—both explicit (import statements, DAG edges) and implicit (shared state, database connections). Without clear composition, pipelines become brittle: logic duplicates across tasks, changes break multiple places silently, and task failures cascade unpredictably.

The core tension is between DRY (don't repeat yourself) and isolation. A shared validation module used by five ingest tasks must fail loudly if its logic breaks, and all five tasks must rerun predictably. This requires explicit dependency declarations (not hidden imports), deterministic module versioning, and clear contracts (function signatures, expected inputs/outputs). When composition is loose, a task may succeed despite upstream logic changing, or fail mysteriously because a shared module was swapped mid-pipeline.

Practical example: a data pipeline with three tasks (extract from API, deduplicate records, load to warehouse) each using a shared `validate_schema()` function. If that function's logic changes, all three tasks must be rerunnable from scratch without orphaned state. If the API task fails, the deduplication task must not start. Without explicit module composition and dependency ordering, these guarantees evaporate.

## Practice

**Problem:** You have a `job_postings_fact` table populated by three sequential tasks: (1) extract raw job data, (2) deduplicate by job_id and ingest date, (3) calculate salary statistics and flags. Each task uses a shared validation module to check for null salary_year_avg and invalid job_posted_date values. If validation fails in any task, the whole pipeline should halt. How do you compose this safely?

```sql
-- Shared module: validation logic (stored procedure or UDF)
CREATE OR REPLACE FUNCTION validate_job_posting(
  p_job_id INT,
  p_salary_year_avg NUMERIC,
  p_job_posted_date DATE
) RETURNS TABLE (is_valid BOOLEAN, error_message VARCHAR) AS $$
BEGIN
  IF p_job_id IS NULL THEN
    RETURN QUERY SELECT FALSE, 'job_id cannot be null'::VARCHAR;
  ELSIF p_salary_year_avg IS NULL OR p_salary_year_avg <= 0 THEN
    RETURN QUERY SELECT FALSE, 'salary_year_avg must be positive'::VARCHAR;
  ELSIF p_job_posted_date IS NULL OR p_job_posted_date > CURRENT_DATE THEN
    RETURN QUERY SELECT FALSE, 'job_posted_date invalid or in future'::VARCHAR;
  ELSE
    RETURN QUERY SELECT TRUE, ''::VARCHAR;
  END IF;
END;
$$ LANGUAGE plpgsql;

-- Task 1: Extract and validate
INSERT INTO job_postings_staging (job_id, job_title_short, salary_year_avg, job_posted_date, job_location)
SELECT raw.job_id, raw.job_title_short, raw.salary_year_avg, raw.job_posted_date, raw.job_location
FROM raw_job_data raw
CROSS JOIN LATERAL validate_job_posting(raw.job_id, raw.salary_year_avg, raw.job_posted_date) v
WHERE v.is_valid
ON CONFLICT (job_id) DO NOTHING;

-- If no rows pass validation, raise error to halt pipeline
IF NOT FOUND THEN
  RAISE EXCEPTION 'Task 1 failed: no valid job postings extracted';
END IF;

-- Task 2: Deduplicate (uses same validation on staged data)
INSERT INTO job_postings_dedup (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT DISTINCT ON (job_id, job_posted_date) 
  job_id, job_title_short, salary_year_avg, FALSE, job_posted_date, job_location
FROM job_postings_staging s
CROSS JOIN LATERAL validate_job_posting(s.job_id, s.salary_year_avg, s.job_posted_date) v
WHERE v.is_valid
ORDER BY job_id, job_posted_date DESC;

-- Task 3: Load to fact table with derived columns
INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT d.job_id, d.job_title_short, d.salary_year_avg, d.job_work_from_home, d.job_posted_date, d.job_location
FROM job_postings_dedup d
CROSS JOIN LATERAL validate_job_posting(d.job_id, d.salary_year_avg, d.job_posted_date) v
WHERE v.is_valid;
```

## Notes

- **Don't hide dependencies:** Use explicit imports, version-pin shared modules, and declare DAG
