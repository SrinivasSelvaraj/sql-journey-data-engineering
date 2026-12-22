---
date: 2026-12-22
phase: reliability
topic: Incident classification: severity and impact assessment
---

# Incident classification: severity and impact assessment

*Quality, reliability and the professional layer*

## Concept

Incident classification is the discipline of systematically assessing data pipeline failures by severity (how bad the technical failure is) and impact (how many users or business processes are affected). Severity measures the depth of the problem—a schema validation error is lower severity than data corruption; impact measures breadth—a failed ETL affecting 50 dashboards is higher impact than one affecting a single report. Without this framework, teams waste cycles triaging fires by noise level instead of actual consequences, and you become reactive rather than trusted. The person who owns a pipeline knows which failures require 2 AM alerts and which can wait until morning; the person who just builds them treats all failures as equally urgent.

Impact assessment requires you to maintain a dependency map: which downstream consumers rely on this table, with what SLA, and what's their blast radius? A failed currency conversion in a fact table might be low severity (simple fix) but critical impact (affects all international revenue reporting). Severity assessment is about pattern recognition—is this a known intermittent network issue, a code bug, or data quality drift? The professional layer means you've instrumented your pipelines with enough observability that you can classify incidents in minutes, not hours.

## Practice

**Problem:** Your `job_postings_fact` table is populated nightly by an ETL job. One morning you discover that job records posted between midnight and 6 AM were not loaded. The table has 2.3M rows. Downstream: three executive dashboards refresh at 8 AM using this table, 12 BI analysts query it ad hoc, one fraud detection model uses `salary_year_avg` as a feature and retrains daily at 7 AM. Write a query to assess the impact of this incident and classify it.

```sql
-- Classify the incident
WITH incident_scope AS (
  SELECT 
    COUNT(*) as missing_rows,
    COUNT(DISTINCT job_location) as affected_locations,
    MIN(job_posted_date) as earliest_missing,
    MAX(job_posted_date) as latest_missing
  FROM job_postings_fact
  WHERE job_posted_date = CURRENT_DATE 
    AND EXTRACT(HOUR FROM job_posted_date) < 6
),
downstream_impact AS (
  SELECT 
    'Executive Dashboards' as consumer,
    3 as count,
    'CRITICAL' as sla_tier,
    TRUE as already_refreshed
  UNION ALL
  SELECT 'BI Ad Hoc Queries', 12, 'HIGH', FALSE
  UNION ALL
  SELECT 'ML Model Retraining', 1, 'CRITICAL', TRUE
)
SELECT 
  'SEVERITY: Medium | Impact: CRITICAL' as classification,
  i.missing_rows as scope,
  i.affected_locations as breadth,
  d.consumer as affected_component,
  d.sla_tier as urgency,
  CASE 
    WHEN d.sla_tier = 'CRITICAL' AND d.already_refreshed THEN 'IMMEDIATE: Model may train on stale data'
    WHEN d.sla_tier = 'CRITICAL' THEN 'URGENT: Block dashboard refresh, rerun ETL'
    ELSE 'MODERATE: Warn users, schedule backfill'
  END as action
FROM incident_scope i
CROSS JOIN downstream_impact d
ORDER BY d.sla_tier DESC;
```

## Notes

- **Severity ≠ Impact confusion:** A syntax error in your dbt model is high severity (completely blocks the pipeline) but might be low impact (catches overnight, fixes by morning, no production queries yet). Don't conflate the two.
- **Dependency mapping is prerequisite:** You must maintain a live registry of what consumes your data layer—dashboards, ML models, downstream pipelines, reports. Without this, impact assessment is guesswork.
- **Automate classification where possible:** Incidents with known patterns (network timeout, row count mismatch by >X%, NULL inflation in key column) should trigger auto-classification and alert routing before humans see them.
- **Connects to:** Observability and instrumentation (you need metrics to classify), SLA definition (impact is meaningless without knowing acceptable downtime), on-call escalation paths (severity/impact determines who gets paged).
- **Revisit:** Test your classification framework quarterly against actual incidents—if you're constantly misclassifying, your dependency map is stale or your severity scale doesn't match your system's actual fragility.
