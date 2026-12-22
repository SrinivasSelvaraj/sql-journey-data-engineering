---
date: 2026-12-22
phase: reliability
topic: Freshness monitoring: last update timestamp tracking
---

# Freshness monitoring: last update timestamp tracking

*Quality, reliability and the professional layer*

## Concept

Freshness monitoring tracks when data was last updated and alerts when that timestamp falls outside expected bounds. It answers: *Is this dataset current enough to trust?* Without it, analysts and downstream systems silently consume stale data—a job postings table might reflect vacancies from three weeks ago while claiming to be "live," leading to hiring decisions based on phantom opportunities.

The last update timestamp serves as an early warning system. When a source system fails, a scheduler breaks, or a dependency upstream stalls, freshness metrics catch it hours before business logic fails. It's the difference between discovering data rot through escalated bug reports and preventing it proactively.

Implementing this requires: (1) capturing `max(loaded_at)` or `max(job_posted_date)` at ingestion, (2) comparing it to now, and (3) defining SLAs (e.g., "must refresh every 24 hours"). Without this layer, pipelines run successfully on the technical layer while delivering business-layer failures.

## Practice

**Problem:** You own `job_postings_fact`. Postings should load daily; analysts need assurance data reflects jobs posted within the last 2 days. Build a check that flags when the most recent posting is older than your SLA.

```sql
-- Add freshness monitoring query
SELECT
  MAX(job_posted_date) AS last_update,
  CURRENT_DATE - MAX(job_posted_date) AS days_stale,
  CASE
    WHEN CURRENT_DATE - MAX(job_posted_date) > 2 THEN 'STALE'
    WHEN CURRENT_DATE - MAX(job_posted_date) = 2 THEN 'WARNING'
    ELSE 'FRESH'
  END AS freshness_status,
  COUNT(*) AS record_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - 7;

-- Store result in monitoring table (run hourly)
INSERT INTO data_freshness_log (table_name, last_update, days_stale, status, check_time)
SELECT 'job_postings_fact', MAX(job_posted_date), CURRENT_DATE - MAX(job_posted_date), 
       CASE WHEN CURRENT_DATE - MAX(job_posted_date) > 2 THEN 'STALE' ELSE 'FRESH' END,
       CURRENT_TIMESTAMP
FROM job_postings_fact;
```

## Notes

- **Mistake:** Confusing row-level timestamps with table freshness. A table with millions of old records but one new record appears fresh by `MAX()` alone; validate *volume* of recent data too.
- **Mistake:** Hardcoding SLAs without stakeholder input. A 24-hour SLA for a job board is different from a 1-hour SLA for real-time bidding; align expectations first.
- **Connection:** Freshness ties to data lineage and observability. You need to know *where* the delay occurred—extract, transform, load, or somewhere upstream.
- **Revisit:** Alert routing and severity escalation. A STALE status is worthless without automation that pages on-call engineers or pauses dependent jobs.
- **Adjacent:** Completeness checks (did all expected records arrive?) and accuracy checks (are posted dates reasonable?) work alongside freshness; together they form the reliability contract.
