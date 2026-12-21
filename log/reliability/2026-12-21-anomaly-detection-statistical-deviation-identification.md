---
date: 2026-12-21
phase: reliability
topic: Anomaly detection: statistical deviation identification
---

# Anomaly detection: statistical deviation identification

*Quality, reliability and the professional layer*

## Concept

Anomaly detection via statistical deviation identifies records that fall outside expected distributions—values that are rare enough to signal data quality issues, pipeline failures, or genuine business events. Rather than enforcing hard rules ("salary must be between X and Y"), deviation-based methods learn what "normal" looks like from historical data, then flag outliers as 2–3 standard deviations from the mean, or beyond the interquartile range. This matters because a job posting with salary_year_avg of $15M or posted_date three years in the future won't trigger a schema constraint, yet will corrupt downstream models and dashboards. Without anomaly detection, you catch these only when analysts complain or when model performance mysteriously degrades—by then, bad data has propagated through dependent systems.

The professional difference: a pipeline builder validates against hard schemas; an owner monitors statistical properties and alerts when distributions shift. This requires understanding that anomalies aren't always errors—sometimes they're real events (a senior executive role with high salary)—so your job is to surface them for investigation, not silently reject them. That judgment call, and the monitoring infrastructure to support it, separates hobbyist from production data work.

## Practice

**Problem**: The job_postings_fact table receives feeds from multiple job boards. Recently, salary_year_avg values have started including outliers: some postings show $0, others show $999,999,999. You need to identify rows where salary_year_avg deviates significantly from recent historical norms, excluding clearly erroneous values, so the data quality team can investigate the source.

```sql
WITH salary_stats AS (
  SELECT
    PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY salary_year_avg) AS q1,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY salary_year_avg) AS q3,
    AVG(salary_year_avg) AS mean_salary,
    STDDEV_POP(salary_year_avg) AS stddev_salary
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
    AND salary_year_avg > 0
    AND salary_year_avg < 1000000
),
outlier_flags AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_posted_date,
    s.mean_salary,
    s.stddev_salary,
    CASE
      WHEN salary_year_avg < (s.q1 - 1.5 * (s.q3 - s.q1)) THEN 'below_iqr'
      WHEN salary_year_avg > (s.q3 + 1.5 * (s.q3 - s.q1)) THEN 'above_iqr'
      WHEN ABS(salary_year_avg - s.mean_salary) > 3 * s.stddev_salary THEN '3sigma_deviation'
      ELSE 'normal'
    END AS anomaly_type
  FROM job_postings_fact, salary_stats s
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '1 day'
)
SELECT *
FROM outlier_flags
WHERE anomaly_type != 'normal'
ORDER BY job_posted_date DESC, salary_year_avg DESC;
```

## Notes

- **Avoid static thresholds**: "Flag salary > $500k" breaks when market shifts. Use rolling windows (last 90 days) so your detection adapts as distributions change.
- **Distinguish data errors from business reality**: a $2M salary for a C-level role may be real; $2M for an entry-level position is likely a decimal error. Flag for review, don't auto-delete.
- **Track anomaly rates over time**: if you suddenly flag 10% of incoming records as outliers (vs. 0.5% normally), that's a signal the source feed broke, not that your threshold is wrong.
- **Connect to data contracts and SLOs**: anomaly detection feeds into service-level agreements—"99% of salary values fall within detected bounds"—which escalate failures to incident response.
- **Revisit: distribution shifts, multivariate outliers** (e.g., junior role + $500k salary together is odd, but each alone is normal), and **automated remediation policies** (do you quarantine, alert, or transform?).
