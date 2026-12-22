---
date: 2026-12-22
phase: reliability
topic: Alert fatigue: tuning sensitivity to reduce noise
---

# Alert fatigue: tuning sensitivity to reduce noise

*Quality, reliability and the professional layer*

## Concept

Alert fatigue occurs when monitoring systems trigger so many false positives or low-severity warnings that engineers stop responding to them meaningfully. In data pipelines, this manifests as alerts on every minor schema drift, transient API failures, or expected seasonal dips in job postings—noise that obscures genuine failures. The cost is high: a trusted data owner must distinguish signal from noise, responding only to conditions that actually threaten SLA compliance, data integrity, or business decisions.

Tuning sensitivity means establishing thresholds and conditions specific to your pipeline's actual risk profile, not generic rules. A job_postings pipeline might tolerate a 10% daily volume drop (normal weekend pattern) but should scream at 60% (possible source failure). Similarly, a single null value in salary_year_avg is expected; 40% nulls warrant investigation.

Without this discipline, on-call engineers ignore alerts, incident response slows, and silent failures go undetected. The professional layer separates those who react to every beep from those who built pipelines their organization genuinely trusts.

## Practice

**Problem:** Your job_postings_fact table receives daily loads. Currently you alert whenever *any* row contains a null salary_year_avg. You receive 3–5 alerts daily, most during contract jobs or non-US postings (expected nulls). Your team has stopped reading them.

**Solution:** Replace binary null-detection with proportional thresholds and contextual conditions.

```sql
-- Alert only when null salary ratio exceeds business tolerance
WITH daily_quality AS (
  SELECT
    CAST(job_posted_date AS DATE) as load_date,
    COUNT(*) as total_rows,
    SUM(CASE WHEN salary_year_avg IS NULL THEN 1 ELSE 0 END) as null_count,
    ROUND(100.0 * SUM(CASE WHEN salary_year_avg IS NULL THEN 1 ELSE 0 END) / COUNT(*), 2) as null_pct
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - 1
  GROUP BY CAST(job_posted_date AS DATE)
)
SELECT
  load_date,
  total_rows,
  null_count,
  null_pct,
  CASE
    WHEN null_pct > 35 THEN 'CRITICAL: unusual null rate'
    WHEN total_rows < 100 AND null_pct > 50 THEN 'WARN: small load with high nulls'
    WHEN total_rows = 0 THEN 'CRITICAL: no rows loaded'
    ELSE 'OK'
  END as alert_status
FROM daily_quality
WHERE null_pct > 35
   OR total_rows = 0
   OR (total_rows < 100 AND null_pct > 50)
ORDER BY load_date DESC;
```

This alerts only on genuine anomalies, not expected patterns. Tune the thresholds (35%, 50%, 100 rows) based on your historical distribution and business tolerance.

## Notes

- **Mistake:** Setting one threshold for all metrics. Volume, nullness, and freshness need separate calibration. A 5% null rate may be normal but a 5-hour delay is catastrophic.
- **Mistake:** Alerting on the absolute value instead of the deviation. Alert on "salary_year_avg is 40% null" not "salary_year_avg has nulls"—the latter is always true.
- **Adjacent topic:** Seasonality and baseline modeling. Build 90-day rolling statistics to understand what "normal" looks like before you can define "alert."
- **Adjacent topic:** Alert routing and severity. Not all alerts need to wake you up. Use `WARN` for investigation-later and `CRITICAL` for stop-the-line events.
- **Revisit:** As your pipeline matures, your thresholds will drift. Quarterly calibration against incident logs keeps alerts relevant and prevents alert fatigue creep.
