---
date: 2026-12-22
phase: reliability
topic: SLO vs SLI vs SLA: target vs indicator vs agreement
---

# SLO vs SLI vs SLA: target vs indicator vs agreement

*Quality, reliability and the professional layer*

## Concept

**SLI** (Service Level Indicator) is the measurement—the actual observable metric. For a data pipeline, this might be "99.2% of daily jobs completed within 2 hours" or "data freshness: max 4 hours old." It's what you can instrument and monitor today.

**SLO** (Service Level Objective) is your internal promise—the target you commit to operationally. Example: "maintain 99% SLI." It's aspirational but achievable, and it guides decisions about alerting thresholds and incident response. When SLO is breached, it's a problem worth investigating.

**SLA** (Service Level Agreement) is the legal/commercial contract. It binds you to consequences—refunds, credits, or penalty clauses. SLAs are typically *looser* than SLOs (e.g., "99% uptime" vs. "99.5% SLO") because you need headroom. Without clarity on these three layers, you either over-commit and burn out, or under-commit and lose trust.

## Practice

**Problem:** You own the `job_postings_fact` table. Stakeholders need daily refreshes by 8am UTC, but you've had two outages this quarter. You need to define reliability boundaries and track whether you're meeting them.

```sql
-- SLI: Measure actual performance
SELECT
  DATE(job_posted_date) as refresh_date,
  COUNT(*) as total_rows_loaded,
  MAX(CAST(job_posted_date AS TIMESTAMP)) as latest_data_timestamp,
  CASE 
    WHEN MAX(CAST(job_posted_date AS TIMESTAMP)) <= CURRENT_TIMESTAMP - INTERVAL 4 HOUR 
    THEN 1 ELSE 0 
  END as freshness_met,
  EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(job_posted_date))) / 3600 as hours_since_latest
FROM job_postings_fact
GROUP BY DATE(job_posted_date)
ORDER BY refresh_date DESC;

-- SLO tracking: flag when SLI dips below target
SELECT
  DATE(job_posted_date) as refresh_date,
  freshness_met,
  CASE 
    WHEN freshness_met = 0 THEN 'ALERT: SLO breach—data older than 4h'
    WHEN hours_since_latest > 2 THEN 'WARNING: Approaching SLO threshold'
    ELSE 'OK'
  END as slo_status
FROM (
  SELECT
    DATE(job_posted_date),
    freshness_met,
    EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(job_posted_date))) / 3600 as hours_since_latest
  FROM job_postings_fact
  GROUP BY DATE(job_posted_date)
)
WHERE DATE(job_posted_date) >= CURRENT_DATE - INTERVAL 30 DAY;
```

*SLA example:* "job_postings_fact will be refreshed by 8am UTC on 99% of weekdays; failures trigger 1-hour incident response or service credit."

## Notes

- **Common mistake:** conflating SLO with SLA. Teams set SLOs as tight as SLAs, leaving zero margin for planned maintenance or observability investment. SLO should be 1–2 percentage points higher than what you strictly guarantee.

- **Error budget thinking:** If your SLA is 99%, you have 7.2 hours of downtime budget per month. Use it deliberately—planned maintenance, deployments, testing. Once exhausted, all alerts escalate.

- **Leads to:** incident response procedures, on-call rotations, blameless post-mortems. Can't have accountability without clear boundaries first.

- **Adjacent:** alerting strategy (what fires when SLO is breached?), observability architecture (logging, metrics, tracing to find root causes), and runbooks (how do you recover predictably?).

- **Revisit quarterly:** SLOs that never breach are too loose; ones breached monthly are too tight. Use actual data to recalibrate.
