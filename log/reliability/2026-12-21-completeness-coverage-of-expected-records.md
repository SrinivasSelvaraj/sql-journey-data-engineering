---
date: 2026-12-21
phase: reliability
topic: Completeness: coverage of expected records
---

# Completeness: coverage of expected records

*Quality, reliability and the professional layer*

## Concept

Completeness measures whether your data pipeline captures all expected records from source to destination. It answers: "Did we lose records somewhere?" This isn't about NULL values in columns—it's about entire rows missing. A job_postings table should have the same record count across extract, transform, and load stages (adjusted for intentional filtering). Without completeness checks, you silently lose data: a marketing analyst builds a campaign on 50K job postings when 75K were posted that day. The pipeline succeeded, no errors fired, but decisions were made on incomplete truth.

Completeness becomes critical at scale and in regulated contexts. Early-stage pipelines often skip it because small data volumes make issues obvious fast. But once you own the pipeline in production, you're accountable for downstream trust. A data engineer might not catch a 2% daily loss for weeks—compound that across quarters and you've systematically undercounted hiring trends. It's the difference between "my pipeline ran" and "my pipeline ran *correctly*."

Measure completeness by comparing source record counts, transform intermediate counts, and destination counts. Use row-level lineage, hash-based record matching, or aggregation comparisons. The goal is detecting both systematic loss (bad filters, bad joins) and anomalous loss (source API changes, truncated uploads). This becomes your early warning system.

## Practice

**Problem:** You load daily job postings from an API into `job_postings_fact`. Your transform deduplicates by job_id and applies a filter (only US-based, posted within 7 days). Last night, the API returned 1,200 records but your fact table only has 892. You need to verify: (1) how many records you *expected* after valid filtering, and (2) where the gap is.

```sql
-- Step 1: Log source count (run this after API ingestion, before transform)
CREATE TABLE job_postings_staging_audit AS
SELECT 
  CURRENT_DATE as audit_date,
  'api_ingest' as stage,
  COUNT(*) as record_count,
  COUNT(DISTINCT job_id) as unique_job_ids
FROM job_postings_staging;

-- Step 2: Check how many survive filtering logic
SELECT 
  'expected_after_filtering' as check_type,
  COUNT(*) as count,
  COUNT(DISTINCT job_id) as unique_count
FROM job_postings_staging
WHERE job_location LIKE '%United States%'
  AND job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY;

-- Step 3: Compare to what actually loaded
SELECT 
  'fact_table_actual' as check_type,
  COUNT(*) as count,
  COUNT(DISTINCT job_id) as unique_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY;

-- Step 4: Root cause—find records that should exist but don't
SELECT 
  job_id,
  job_title_short,
  job_location,
  job_posted_date,
  'missing_from_fact' as issue
FROM job_postings_staging s
WHERE job_location LIKE '%United States%'
  AND job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY
  AND job_id NOT IN (SELECT job_id FROM job_postings_fact WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY)
LIMIT 20;
```

## Notes

- **Don't conflate completeness with correctness.** A pipeline can have 100% of records but wrong salaries in every row. Completeness is binary checkpoint; correctness needs separate validation rules.
- **Deduplication is a hidden completeness risk.** If your dedup logic is wrong (bad key, bad timestamp), you'll silently drop "duplicates" that weren't duplicates. Always validate your dedup assumptions with sample queries.
- **Anomaly detection matters more than absolute thresholds.** A 5% daily variance might be normal; a 20% drop is a signal. Build alerting on percentage change, not fixed counts, so you catch shifts in pattern.
- **Connect this to idempotency and replayability.** If you can't replay a load and get the same record count, you can't debug completeness issues. Version your source extracts and transformations.
- **Revisit after schema changes.** Adding NOT NULL constraints, changing join logic, or shifting filter dates all affect record flow. Completeness checks should be re-validated after any transform refactor.
