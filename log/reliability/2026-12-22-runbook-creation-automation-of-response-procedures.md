---
date: 2026-12-22
phase: reliability
topic: Runbook creation: automation of response procedures
---

# Runbook creation: automation of response procedures

*Quality, reliability and the professional layer*

## Concept

A runbook is a documented set of step-by-step procedures for responding to specific failure modes in a data pipeline. It transforms reactive firefighting into systematic response: when job posting ingestion fails, the runbook tells you exactly what to check, what queries to run, what logs to examine, and when to escalate. Without runbooks, each outage becomes an improvised investigation—different every time, slower, and dependent on whoever happens to be on call having the right mental model that day.

Runbooks matter most when pipelines touch business-critical decisions. If your job posting ETL breaks, recruiting teams make decisions on stale data or miss opportunities. The runbook codifies institutional knowledge: "check if the API endpoint returned HTTP 429, then verify rate-limit reset time in response headers; if it did, pause retries for N minutes rather than failing the job." This prevents repeated mistakes and reduces MTTR (mean time to resolution) from "someone debugging for an hour" to "execute steps 1–4, decision made in 10 minutes."

Without runbooks, ownership is theatrical. You can say you own a pipeline, but if you can't resolve its failure modes without luck or heroics, you don't actually own it—you're waiting to be rescued. Ownership means your team can recover from known failures faster than the business notices something is wrong.

## Practice

**Problem:** Your `job_postings_fact` table should contain 10,000–15,000 new rows daily. This morning the data team notices ingestion ran but only 200 rows loaded. Build a runbook's diagnostic queries.

```sql
-- RUNBOOK: job_postings_fact ingestion volume anomaly
-- Trigger: Row count < 1,000 on day after expected 10k–15k load

-- Step 1: Confirm the anomaly exists
SELECT 
  DATE(job_posted_date) as load_date,
  COUNT(*) as row_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY DATE(job_posted_date)
ORDER BY load_date DESC;

-- Step 2: Check if records exist in staging before transformation
SELECT 
  COUNT(*) as staging_count,
  COUNT(DISTINCT job_id) as unique_job_ids
FROM job_postings_staging
WHERE inserted_at >= CURRENT_TIMESTAMP - INTERVAL '24 hours';

-- Step 3: Identify where records are being filtered out
SELECT 
  'missing_title' as failure_reason,
  COUNT(*) as count
FROM job_postings_staging
WHERE inserted_at >= CURRENT_TIMESTAMP - INTERVAL '24 hours'
  AND job_title_short IS NULL
UNION ALL
SELECT 
  'missing_location',
  COUNT(*)
FROM job_postings_staging
WHERE inserted_at >= CURRENT_TIMESTAMP - INTERVAL '24 hours'
  AND job_location IS NULL
UNION ALL
SELECT 
  'salary_validation_failed',
  COUNT(*)
FROM job_postings_staging
WHERE inserted_at >= CURRENT_TIMESTAMP - INTERVAL '24 hours'
  AND (salary_year_avg < 20000 OR salary_year_avg > 500000);

-- Step 4: Check for API response errors in the ingestion log
-- (pseudo-code—adapt to your logging system)
SELECT error_code, error_message, COUNT(*) 
FROM pipeline_logs 
WHERE job_name = 'ingest_job_postings' 
  AND log_time >= CURRENT_TIMESTAMP - INTERVAL '24 hours'
  AND level = 'ERROR'
GROUP BY error_code, error_message;

-- Resolution decision tree:
-- If staging_count >> fact row_count → validation rules too strict (review Step 3)
-- If staging_count ≈ 0 → API failure or permission issue (review Step 4, check API credentials)
-- If staging_count recent but old in fact table → check transformation SLA and retry queue
```

## Notes

- **Common mistake:** Writing runbooks only after a crisis, when memory is fresh but panic-driven. Write them during calm code review—you can reason clearly and avoid false assumptions. Test them: actually execute the diagnostic queries quarterly, even when nothing is broken.

- **Escalation paths matter:** Runbooks should include "if none of the above, escalate to: [person], [Slack channel], [PagerDuty team]" with explicit context to pass along. Vague handoffs waste more time than unclear diagnostics.

- **Connects to:** incident postmortems (runbook gaps become postmortem action items), alerting thresholds (runbooks only help if you're alerted *before* business impact), and observability architecture (you need the right logs and metrics *in advance* to run diagnostics).

- **Mistake #2:** Runbooks that assume deep context ("check the thing") instead of explicit commands. Every step should be copy-paste ready or a hyperlink to a saved query. If the on-call engineer is woken at 3 a.m., they should not have to remember query syntax.

- **Revisit quarterly:** Runbooks age
