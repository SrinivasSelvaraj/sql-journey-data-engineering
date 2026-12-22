---
date: 2026-12-22
phase: reliability
topic: Correlation analysis: identifying unexpected relationships
---

# Correlation analysis: identifying unexpected relationships

*Quality, reliability and the professional layer*

## Concept

Correlation analysis in data pipelines reveals unexpected statistical relationships between variables that can expose data quality issues, hidden biases, or logic errors before they propagate downstream. When you notice that two fields that *shouldn't* be related are strongly correlated—or conversely, that fields that *should* be related aren't—you've found either a real business signal worth investigating or a red flag in your data collection or transformation logic.

This matters most at the professional layer because it separates reactive debugging from proactive ownership. A pipeline builder fixes what breaks loudly; a pipeline owner catches the silent failures. A salary field that correlates perfectly with job posting date suggests either systematic data collection issues, real wage inflation, or a contaminated join. Without correlation checks, these systematic errors slip into dashboards and models as truth.

The cost of skipping this is deferred—your metrics appear clean until a business decision compounds the error. Unexpected correlations act as a early-warning system for schema drift, upstream transformation bugs, and distributional assumptions you've unknowingly baked into aggregations.

## Practice

**Problem:** You notice that `salary_year_avg` and `job_work_from_home` show an unusually strong positive correlation in your fact table. Salaries for remote roles are consistently 30% higher than on-site roles across all job titles. Before this reaches your analytics layer, you need to validate whether this is real market signal or indicates that remote roles are being tagged inconsistently, or that salary data is sourced differently for remote postings.

```sql
-- Correlation check: salary vs. remote work status
WITH salary_by_work_mode AS (
  SELECT 
    job_work_from_home,
    COUNT(*) as job_count,
    ROUND(AVG(salary_year_avg), 2) as avg_salary,
    ROUND(STDDEV_POP(salary_year_avg), 2) as stddev_salary,
    ROUND(MIN(salary_year_avg), 2) as min_salary,
    ROUND(MAX(salary_year_avg), 2) as max_salary
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
    AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  GROUP BY job_work_from_home
),
correlation_calc AS (
  SELECT 
    CORR(CAST(job_work_from_home AS INT), salary_year_avg)::NUMERIC(5,3) as correlation_coefficient
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
    AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
)
SELECT * FROM salary_by_work_mode
CROSS JOIN correlation_calc;
```

**Follow-up:** If correlation > 0.5, drill into `job_title_short` to see if remote roles cluster in higher-paying categories, or query the data source metadata to check if salary capture logic differs by work mode.

## Notes

- **Correlation ≠ Causation, but it signals risk:** High correlation doesn't tell you *why*; it tells you to investigate. Use it as a tripwire, not an answer.
- **Domain expertise is load-bearing:** You must know what relationships are *expected*. Without a data dictionary or business context, you'll either ignore real signals or waste time on red herrings.
- **Watch for distribution shifts over time:** Run rolling correlation windows (monthly, weekly) to catch when previously stable relationships destabilize—often the first sign of upstream schema changes or collection bugs.
- **Connect this to anomaly detection:** Correlation analysis is part of a larger observability practice alongside distributional checks, cardinality tracking, and freshness monitoring. They reinforce each other.
- **Document your thresholds:** Define what correlation magnitude triggers review (0.3? 0.7?) and codify it in your validation DAG so it scales and survives team transitions.
