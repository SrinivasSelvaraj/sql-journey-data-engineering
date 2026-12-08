---
date: 2026-12-08
phase: pipelines
topic: Timeout handling: graceful degradation vs hard failure
---

# Timeout handling: graceful degradation vs hard failure

*Pipelines and orchestration*

## Concept

Timeout handling determines what happens when a data pipeline step exceeds its expected execution time. **Graceful degradation** allows the pipeline to continue with partial or cached results, maintaining availability at the cost of data freshness or completeness. **Hard failure** stops the pipeline immediately, forcing a retry or manual intervention—slower to recover but prevents corrupt or stale data from propagating downstream.

The choice matters most at integration boundaries: calling third-party APIs, waiting on database locks, or joining against slow external sources. Without explicit timeout handling, pipelines hang indefinitely (consuming resources) or fail unpredictably when networks are flaky. Hard failures are safer for fact tables and financial data; graceful degradation works for enrichment layers (recommendations, analytics) where "good enough" beats nothing.

The practical tension: a job posting API times out 5% of the time. Hard failure means 5% of daily loads fail completely. Graceful degradation means those days you load 95% of postings with yesterday's salary data for missing ones. Which breaks your downstream reports less depends on your SLA.

## Practice

**Problem:** A pipeline hydrates `job_postings_fact` by calling an external salary API for each job. The API times out for ~2% of requests and has no batch endpoint. Hard failure blocks the entire load; graceful degradation should load what succeeds and backfill missing salaries with the most recent historical value.

```sql
-- Load new postings; outer-join to historical salary cache for timeouts
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
  new.job_id,
  new.job_title_short,
  COALESCE(api_call.salary_year_avg, hist.salary_year_avg) AS salary_year_avg,
  new.job_work_from_home,
  new.job_posted_date,
  new.job_location
FROM staged_job_postings new
LEFT JOIN api_salary_responses api_call 
  ON new.job_id = api_call.job_id 
  AND api_call.fetch_timestamp > CURRENT_TIMESTAMP - INTERVAL '1 hour'
LEFT JOIN (
  SELECT job_title_short, salary_year_avg
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
  QUALIFY ROW_NUMBER() OVER (PARTITION BY job_title_short ORDER BY job_posted_date DESC) = 1
) hist
  ON new.job_title_short = hist.job_title_short
WHERE new.job_id NOT IN (SELECT job_id FROM job_postings_fact);

-- Log degraded rows for retry in next cycle
INSERT INTO pipeline_audit_log (job_id, degradation_reason, attempt_count)
SELECT new.job_id, 'salary_api_timeout', 1
FROM staged_job_postings new
LEFT JOIN api_salary_responses api_call ON new.job_id = api_call.job_id
WHERE api_call.job_id IS NULL;
```

## Notes

- **Don't conflate timeout with failure logic.** Set explicit timeouts (e.g., 30s per API call, 2h per step) separately from retry/degrade policies; a step can timeout multiple times before you decide to degrade.
- **Hard failure is the safe default.** Only add graceful degradation when you've measured the cost of failure vs. staleness trade-off and documented the acceptable data lag for downstream consumers.
- **Audit every degradation.** Log *why* degradation happened (timeout vs. null vs. stale fallback), how many rows, and when. This surfaces systemic issues (API slow-downs) that become failures if unaddressed.
- **Connects to:** circuit breakers (stop retrying a failing API after N timeouts), observability (alert when fallback usage spikes), and data contracts (which fields can be stale, which cannot).
- **Revisit after incidents.** If a pipeline ran for 2 days on stale data without anyone noticing, your graceful degradation was *too* graceful; if timeouts cause cascading failures, your hard-fail threshold was too strict.
