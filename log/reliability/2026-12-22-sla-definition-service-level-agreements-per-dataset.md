---
date: 2026-12-22
phase: reliability
topic: SLA definition: service level agreements per dataset
---

# SLA definition: service level agreements per dataset

*Quality, reliability and the professional layer*

## Concept

An SLA (Service Level Agreement) for a dataset is a contractual commitment stating *what* will be delivered, *when*, and *how reliably*. For data engineering, this means defining freshness (how current the data is), availability (uptime %), completeness (what % of records are populated), and accuracy (correctness thresholds). Without SLAs, stakeholders treat your pipeline like a black box—they don't know if 2-hour staleness is acceptable or catastrophic, whether 99% completeness is a success or failure.

SLAs transform you from "someone who makes pipelines work sometimes" into "someone accountable for a service." They force you to design for reliability, not just functionality. A BI analyst building a dashboard needs to know if `job_postings_fact` refreshes at 06:00 UTC or 06:00 UTC ±2 hours. A model trainer needs to know the minimum completeness of `salary_year_avg` before proceeding.

Without SLAs, you discover problems reactively (a stakeholder's report fails), and you have no baseline to defend against scope creep. With them, you monitor proactively, communicate trade-offs transparently, and own your commitments.

## Practice

**Problem:** You own `job_postings_fact`, consumed by three teams. The salary team urgently needs `salary_year_avg` populated for all US postings by 08:00 UTC daily, but your ETL occasionally arrives late or skips records when the upstream API times out.

**Solution:**

```sql
-- Define and monitor your SLA
CREATE TABLE dataset_sla (
    dataset_name STRING,
    metric STRING,
    threshold NUMERIC,
    check_timestamp TIMESTAMP,
    actual_value NUMERIC,
    meets_sla BOOLEAN
);

INSERT INTO dataset_sla
SELECT
    'job_postings_fact' AS dataset_name,
    'freshness_minutes' AS metric,
    120 AS threshold,  -- Data must be ≤2 hours old by 08:00 UTC
    CURRENT_TIMESTAMP AS check_timestamp,
    EXTRACT(MINUTE FROM (CURRENT_TIMESTAMP - MAX(job_posted_date))) AS actual_value,
    EXTRACT(MINUTE FROM (CURRENT_TIMESTAMP - MAX(job_posted_date))) <= 120 AS meets_sla
FROM job_postings_fact
WHERE job_location LIKE '%United States%'
  AND DATE(job_posted_date) = CURRENT_DATE();

-- Check completeness
INSERT INTO dataset_sla
SELECT
    'job_postings_fact' AS dataset_name,
    'salary_completeness_pct' AS metric,
    95 AS threshold,  -- 95% of US postings must have salary
    CURRENT_TIMESTAMP AS check_timestamp,
    ROUND(100 * COUNT(CASE WHEN salary_year_avg IS NOT NULL THEN 1 END) / COUNT(*), 2) AS actual_value,
    (100 * COUNT(CASE WHEN salary_year_avg IS NOT NULL THEN 1 END) / COUNT(*)) >= 95 AS meets_sla
FROM job_postings_fact
WHERE job_location LIKE '%United States%'
  AND DATE(job_posted_date) = CURRENT_DATE();
```

## Notes

- **Mistake:** Setting SLAs too strict (99.99% uptime for a non-critical dataset) or too loose (no one takes them seriously). Start with what you can reliably deliver, communicate it, then improve incrementally.
- **Adjacent topic:** Observability and monitoring—SLAs are meaningless without automated checks. Connect this to alerting frameworks (PagerDuty, Datadog) so breaches wake you up, not your stakeholders.
- **Adjacent topic:** Data contracts—SLAs are the operational side; contracts codify schema, lineage, and expectations. SLA + contract = trust.
- **Common mistake:** Defining SLAs in a vacuum. Involve consumers (analysts, ML engineers) so you understand their real pain tolerance, not guessed-at requirements.
- **Revisit:** SLAs are living documents. After 2–3 months of monitoring, revisit thresholds. If you're hitting 100% compliance, tighten. If you're constantly breaching, either renegotiate or redesign your pipeline.
