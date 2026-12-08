---
date: 2026-12-08
phase: pipelines
topic: Canary deployments: gradual rollout to production
---

# Canary deployments: gradual rollout to production

*Pipelines and orchestration*

## Concept

Canary deployments release pipeline changes to a small subset of production traffic or data first, monitoring for failures before full rollout. Instead of deploying a schema migration, new transformation logic, or orchestration rule to all jobs at once, you route 5–10% of incoming data through the new logic while the rest uses the old version. This buys time to catch silent data quality regressions, schema mismatches, or performance cliffs that unit tests miss.

It matters most in data pipelines because data bugs compound—a bad join in a job_postings_fact load doesn't fail loudly like a web service crash; it silently inflates salary_year_avg or duplicates rows for weeks. A canary phase forces you to compare output metrics (row counts, null rates, distribution changes) between old and new logic before trusting the new logic with 100% of your fact tables.

Without canary deployments, you deploy directly to production, discover the new salary calculation logic used USD instead of EUR mid-quarter, and spend days backfilling. With them, you catch the currency mismatch after 10,000 rows instead of 10 million.

## Practice

**Problem:** You're deploying a new transformation that standardizes job titles (e.g., "Sr Engineer" → "Senior Engineer") and want to test it on 10% of job_postings_fact inserts before rolling out to 100%.

```sql
-- Canary: Insert new logic into a shadow table, compare metrics
INSERT INTO job_postings_fact_canary 
SELECT 
  job_id,
  CASE 
    WHEN job_title_short LIKE '%Sr%' THEN REPLACE(job_title_short, 'Sr', 'Senior')
    WHEN job_title_short LIKE '%Jr%' THEN REPLACE(job_title_short, 'Jr', 'Junior')
    ELSE job_title_short 
  END AS job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM job_postings_raw 
WHERE job_id % 10 = 0;  -- Route ~10% via hash modulo

-- Compare: Verify row count, null rates, title distribution match
SELECT 
  'canary' AS version,
  COUNT(*) AS row_count,
  COUNT(DISTINCT job_title_short) AS unique_titles,
  ROUND(100.0 * SUM(CASE WHEN salary_year_avg IS NULL THEN 1 ELSE 0 END) / COUNT(*), 2) AS null_pct
FROM job_postings_fact_canary
UNION ALL
SELECT 
  'production' AS version,
  COUNT(*) AS row_count,
  COUNT(DISTINCT job_title_short) AS unique_titles,
  ROUND(100.0 * SUM(CASE WHEN salary_year_avg IS NULL THEN 1 ELSE 0 END) / COUNT(*), 2) AS null_pct
FROM job_postings_fact 
WHERE job_posted_date >= CURRENT_DATE - 1;
```

## Notes

- **Silent wins matter more than crashes.** A canary catches a logic bug that returns correct row counts but wrong salary calculations; production tests often miss this. Always compare aggregate metrics, not just schema validation.
- **Use deterministic routing.** Hash `job_id % 10` to ensure the same records always go to canary; random sampling creates apples-to-oranges comparisons and makes debugging harder.
- **Connects to: feature flags in data.** Canary deployments are the data equivalent of feature flags in application code—both decouple deployment from activation and reduce blast radius.
- **Monitor latency and cost.** A new transformation might be logically correct but 5× slower. Run canary long enough to catch performance cliffs, not just correctness.
- **Plan your rollback.** If canary metrics diverge, you need a manual gate or automated rollback rule. Document what thresholds (e.g., > 2% null rate change) trigger a halt before full deployment.
