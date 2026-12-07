---
date: 2026-12-07
phase: pipelines
topic: Task grouping: logical organization and monitoring
---

# Task grouping: logical organization and monitoring

*Pipelines and orchestration*

## Concept

Task grouping organizes related pipeline operations into logical units that share configuration, failure modes, and monitoring context. Rather than treating each data transformation as an isolated task, grouping establishes parent-child relationships and shared resource constraints—so a schema validation step, three parallel extracts, and a reconciliation check become one coherent "data intake" group rather than seven independent, hard-to-debug tasks.

This matters because ungrouped pipelines hide systemic failures. If you run 50 individual tasks and 12 fail, you can't tell whether it's a network outage affecting a data source, a schema change breaking transforms, or random flakiness. Grouped tasks let you tag failures by cause ("all web scraper tasks failed: DNS timeout") and handle them systematically. Without grouping, you either over-alert (page someone for every task failure) or under-monitor (miss correlated cascading failures).

It breaks when you have no retry strategy aligned with groups, no way to quarantine a failed group without orphaning downstream work, and no labels to distinguish "this job failed because of upstream data quality" from "this job failed because the warehouse was down." You end up rerunning entire pipelines or manually skipping steps, losing confidence in both your data and your orchestrator.

## Practice

**Problem:** You're ingesting job postings into `job_postings_fact`. Three data sources (web scraper, API, batch upload) each produce raw CSVs. Before merging them into the fact table, you must validate schema, deduplicate within each source, check for nulls in critical columns (job_id, job_title_short, job_posted_date), and reconcile total counts. Currently all nine tasks run independently; when one fails, you can't tell if it's safe to skip or if downstream tasks will produce garbage.

**Solution:** Group tasks by logical stage and add sentinel checks:

```sql
-- Stage 1: Ingest & Validate (group: intake_web_scraper, intake_api, intake_batch)
-- Each source group runs in parallel; failures are tagged by source
CREATE TABLE job_postings_raw_web AS
SELECT * FROM external_source 
WHERE job_id IS NOT NULL AND job_posted_date IS NOT NULL;

-- Stage 2: Deduplication (group: dedupe, runs only if all intake groups succeeded)
CREATE TABLE job_postings_deduped AS
SELECT DISTINCT ON (job_id, job_posted_date) *
FROM (
  SELECT * FROM job_postings_raw_web
  UNION ALL
  SELECT * FROM job_postings_raw_api
  UNION ALL
  SELECT * FROM job_postings_raw_batch
)
ORDER BY job_id, job_posted_date, job_location;

-- Stage 3: Reconciliation & Load (group: reconcile, sentinel task)
WITH source_counts AS (
  SELECT 'web' AS source, COUNT(*) AS cnt FROM job_postings_raw_web
  UNION ALL
  SELECT 'api', COUNT(*) FROM job_postings_raw_api
  UNION ALL
  SELECT 'batch', COUNT(*) FROM job_postings_raw_batch
),
deduped_count AS (SELECT COUNT(*) AS cnt FROM job_postings_deduped)
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
FROM job_postings_deduped
WHERE (SELECT cnt FROM deduped_count) > 0
  AND (SELECT SUM(cnt) FROM source_counts) >= (SELECT cnt FROM deduped_count) * 0.95;
-- Fails loudly if dedup rate looks wrong; explains itself via counts
```

## Notes

- **Task idempotency within groups**: each task should produce the same output on rerun. Use `CREATE TABLE … AS` with `IF NOT EXISTS` or truncate-then-insert, never append-only within a group—otherwise retries compound duplicates.
- **Distinguish transient vs. structural failures**: group-level tagging makes it obvious whether to retry (transient: "API timeout") or escalate (structural: "schema mismatch"). Ungrouped tasks force manual diagnosis.
- **Sentinel / reconciliation tasks**: the final task in a group should validate the group's work (row counts, nulls, freshness) and fail visibly if expectations break. This is how pipelines "explain themselves."
- **Adjacent: idempotency, circuit breakers, and data contracts**—grouping is the scaffolding that makes these patterns practical. A data contract (expected schema, row count bounds) is useless if you can't enforce it at a group boundary.
- **Revisit when scaling**: as pipelines grow, resist the urge to flatten tasks. Keep groups small (3–7 tasks each) so a single failure doesn't block unrelated work, and so logs and alerts stay readable.
