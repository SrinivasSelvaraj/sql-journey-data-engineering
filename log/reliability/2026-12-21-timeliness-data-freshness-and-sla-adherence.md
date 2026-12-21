---
date: 2026-12-21
phase: reliability
topic: Timeliness: data freshness and SLA adherence
---

# Timeliness: data freshness and SLA adherence

*Quality, reliability and the professional layer*

## Concept

Data freshness is the lag between when an event occurs in a source system and when it's queryable in your warehouse. SLA adherence means meeting the contractual promise you've made—whether implicit (users expect reports by 9am) or explicit (the analytics contract says "within 4 hours"). Without this, stakeholders lose confidence: a sales dashboard updated daily becomes useless for real-time decisions; a nightly ETL that breaks silently means stale metrics driving wrong choices for 24+ hours.

Timeliness failures often cascade. A 2-hour delay in refreshing job_postings_fact means recruiting teams miss competitive moves. A silent SLA miss—where data completes at 11am instead of the promised 10am—erodes trust faster than a transparent failure because nobody knows they're making decisions on old information. The professional layer means you instrument for SLA, alert before breach, and have a postmortem practice.

This isn't about speed for speed's sake. It's about matching the data cadence to business rhythm. A weekly HR report doesn't need hourly refresh; a live bidding system cannot tolerate 10-minute staleness. Your job is to understand the requirement, declare it, monitor it, and own the alert when it fails.

## Practice

**Problem:** Job postings are published to a careers API throughout the day. Your job_postings_fact table is used by both a nightly recruitment summary report (acceptable if refreshed by 6am UTC) and an internal dashboard for sourcing teams (needs data within 2 hours of job posting). Currently, your ETL runs once daily at 11pm and takes 90 minutes. You're missing the 2-hour SLA for the dashboard 30% of the time. How do you detect, alert, and structure the solution?

```sql
-- 1. Add SLA tracking to your fact table
ALTER TABLE job_postings_fact ADD COLUMN (
  _loaded_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  _source_max_date TIMESTAMP,  -- latest job_posted_date in this batch
  _sla_window_minutes INT
);

-- 2. Create an SLA audit table
CREATE TABLE job_postings_sla_log AS
SELECT
  CURRENT_TIMESTAMP as check_time,
  MAX(job_posted_date) as latest_job_posted_date,
  MAX(_loaded_at) as fact_table_loaded_at,
  TIMESTAMP_DIFF(MINUTE, MAX(job_posted_date), MAX(_loaded_at)) as freshness_minutes,
  CASE
    WHEN TIMESTAMP_DIFF(MINUTE, MAX(job_posted_date), MAX(_loaded_at)) <= 120 THEN 'PASS'
    ELSE 'BREACH'
  END as sla_status,
  'dashboard' as consumer
FROM job_postings_fact
GROUP BY consumer;

-- 3. Implement hourly incremental load instead of daily batch
INSERT INTO job_postings_fact
SELECT
  job_id, job_title_short, salary_year_avg, job_work_from_home,
  job_posted_date, job_location,
  CURRENT_TIMESTAMP as _loaded_at,
  job_posted_date as _source_max_date,
  120 as _sla_window_minutes
FROM careers_api_staging
WHERE job_posted_date > (
  SELECT COALESCE(MAX(job_posted_date), '2024-01-01')
  FROM job_postings_fact
);

-- 4. Alert query: run every 30 minutes
SELECT * FROM job_postings_sla_log
WHERE check_time = (SELECT MAX(check_time) FROM job_postings_sla_log)
  AND sla_status = 'BREACH'
  AND consumer = 'dashboard';
```

## Notes

- **Silent failures are worse than loud ones.** Set up proactive SLA checks that run *after* your ETL completes, not just monitoring runtime. If the query runs but returns stale data, you need to know immediately.
- **Distinguish between source lag and processing lag.** If a job posting takes 3 hours to appear in the API, that's source SLA, not yours. Document this boundary so blame lands correctly.
- **Incremental loading is often the answer, but not always the solution.** Moving from daily to hourly refresh feels like the fix, but it increases operational surface area (more runs = more failure modes). Start with instrumentation; solve with the minimum cadence that meets SLA.
- **SLA ownership ties to on-call.** If you own this table, you're the one paged when it breaches. This is the professional layer—accountability makes you instrument better.
- **Connects to: data contracts, observability/monitoring, and incident response.** Timeliness is part of a broader maturity story. See also: defining RTO/RPO, alerting strategy, and runbook automation.
