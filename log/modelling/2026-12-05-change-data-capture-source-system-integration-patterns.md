---
date: 2026-12-05
phase: modelling
topic: Change Data Capture: source system integration patterns
---

# Change Data Capture: source system integration patterns

*Data modelling and warehousing*

## Concept

Change Data Capture (CDC) source system integration patterns define how you detect and ingest modifications (inserts, updates, deletes) from operational systems into your warehouse. Without intentional patterns, you either miss updates entirely, duplicate data, or waste compute re-scanning entire tables every load cycle. CDC patterns matter most when source systems update records post-load—a job posting salary gets corrected, a location changes, a posting is withdrawn—and you need that change reflected downstream without manual intervention or full table refreshes.

The core pattern decision is *how you identify what changed*: query logs (expensive), timestamp columns (unreliable across timezones and clocks), database transaction logs (vendor-locked but most reliable), or application-level markers. Without a deliberate pattern, teams resort to full outer joins comparing yesterday's snapshot to today's, which scales poorly and obscures whether a NULL is a deletion or a missing value.

## Practice

**Problem:** Job postings are updated frequently—salary corrections, location changes, withdrawn postings marked inactive. You need a `job_postings_fact` table that always reflects the current state, but you also need to know *when* each change occurred. A nightly full table scan is too expensive; your source has 2M postings and only ~50K change daily.

```sql
-- Assume source system provides: job_id, job_title_short, salary_year_avg, 
-- job_work_from_home, job_location, job_posted_date, and a _change_timestamp

-- CDC staging table (temporary, nightly merge target)
CREATE TABLE job_postings_cdc_staging AS
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location,
  _change_timestamp,
  ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY _change_timestamp DESC) AS change_order
FROM source_system.job_postings_log
WHERE _change_timestamp > (SELECT MAX(_change_timestamp) FROM job_postings_fact);

-- Merge into fact table (SCD Type 1: overwrite)
MERGE INTO job_postings_fact t
USING (SELECT * FROM job_postings_cdc_staging WHERE change_order = 1) s
ON t.job_id = s.job_id
WHEN MATCHED THEN UPDATE SET
  t.job_title_short = s.job_title_short,
  t.salary_year_avg = s.salary_year_avg,
  t.job_work_from_home = s.job_work_from_home,
  t.job_location = s.job_location
WHEN NOT MATCHED THEN INSERT 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
VALUES 
  (s.job_id, s.job_title_short, s.salary_year_avg, s.job_work_from_home, s.job_posted_date, s.job_location);
```

## Notes

- **Timestamp reliability:** Source `_change_timestamp` must be server-generated (not application-time) and stored in UTC. Clock skew between servers breaks change ordering and causes missed updates.
- **SCD Type 1 vs. Type 2:** This example overwrites (Type 1). If you need audit trails, switch to Type 2 (add `dbt_valid_from`, `dbt_valid_to`, `is_current`) so analysts can query historical versions.
- **Idempotency is non-negotiable:** CDC jobs often retry; your merge must be safe to run twice on the same batch. Using `_change_timestamp` as a window guard prevents duplicate inserts.
- **Adjacent patterns:** Log-based CDC (Debezium, AWS DMS) handles this automatically but locks you into infrastructure; timestamp-based CDC is simpler but fragile if sources don't maintain reliable timestamps.
- **Revisit:** How do you handle deletes? If source marks rows inactive (soft delete), add a `is_active` column and filter accordingly. Hard deletes require different logic (flag in staging, then anti-join).
