---
date: 2026-12-19
phase: streaming
topic: Replay semantics: re-reading historical events
---

# Replay semantics: re-reading historical events

*Streaming and distributed processing*

## Concept

Replay semantics refers to the ability to re-read historical events from a stream as if they were arriving for the first time, enabling reproducible computation and recovery from failures. In streaming systems, events are typically processed once and discarded; replay reverses this—you rewind the stream to an earlier point and reprocess everything forward. This matters because bugs in transformation logic, schema changes, or new business requirements often require recomputing state from scratch rather than patching forward.

Without replay semantics, you lose the ability to audit how a result was computed, recover from logic errors without manual correction, or test new features safely. For example, if a salary calculation contains a bug that inflates values for three months, you cannot simply fix the code and re-run; the incorrect results persist. Systems like Kafka (with log retention), event stores, and append-only warehouses (Snowflake iceberg tables, Delta Lake) support replay by preserving immutable event history.

Replay is distinct from point-in-time queries: replay reexecutes your transformation pipeline from scratch on old data, while point-in-time retrieval simply reads a snapshot. For streaming to be debuggable and correct, replay must be built in from design time—storing raw events, versioning transformation code, and tracking lineage.

## Practice

**Problem:** Your data team deployed a job posting ingestion pipeline that truncates `job_title_short` to 20 characters. After two weeks, you discover the bug. You need to replay the last 14 days of job postings with the correct, untruncated titles, so downstream reports reflect accurate job categories.

```sql
-- Assume raw_job_postings_events(event_id, event_timestamp, payload) is your append-only event log
-- and job_postings_fact is the derived view.

-- Step 1: Identify the replay window and the fixed transformation
WITH replay_window AS (
  SELECT
    (payload ->> 'job_id')::INT AS job_id,
    (payload ->> 'job_title_short')::TEXT AS job_title_short,  -- Now read full title
    (payload ->> 'salary_year_avg')::INT AS salary_year_avg,
    (payload ->> 'job_work_from_home')::BOOLEAN AS job_work_from_home,
    (payload ->> 'job_posted_date')::DATE AS job_posted_date,
    (payload ->> 'job_location')::TEXT AS job_location
  FROM raw_job_postings_events
  WHERE event_timestamp >= CURRENT_DATE - INTERVAL '14 days'
    AND event_timestamp < CURRENT_DATE
)
-- Step 2: Merge corrected records back into the fact table
DELETE FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '14 days';

INSERT INTO job_postings_fact
SELECT * FROM replay_window;
```

## Notes

- **Idempotency is mandatory:** replay must produce identical results on every run. If your transformation uses `NOW()` or random functions, replay breaks. Use deterministic inputs only (event timestamps, payload values).
- **Storage cost vs. flexibility trade-off:** retaining raw events forever is expensive; set retention policies aligned with your SLA for replaying bugs (e.g., 90 days). Balance regulatory requirements with storage budgets.
- **Versioning transforms, not just data:** store transformation code (SQL, Python) alongside event schemas in version control. Without code history, you cannot reliably replay using the same logic that generated original results.
- **Connects to:** event sourcing (store only immutable events, derive state), change data capture (CDC; replaying CDC logs on fresh databases), and idempotent sinks (databases that handle duplicate inserts gracefully via upserts).
- **Revisit:** test replay as part of your CI/CD—simulate a production bug, replay on a dev table, verify results match the corrected expectation. This catches replay design flaws early.
