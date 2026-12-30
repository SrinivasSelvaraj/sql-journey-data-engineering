---
date: 2026-12-30
phase: modelling
topic: Additive, semi-additive, non-additive measures
---

# Additive, semi-additive, non-additive measures

*Data modelling and warehousing*

## Concept

Measure classification determines how aggregation functions behave across dimensions in your fact table. **Additive measures** (like revenue or headcount) sum correctly across all dimensions—rolling up by region, time, product all produces valid business metrics. **Semi-additive measures** (like account balance or inventory) sum across some dimensions but not others; summing balances across time periods is meaningless, but summing across accounts is correct. **Non-additive measures** (like price, ratio, or percentage) don't sum meaningfully at any dimension level—you must recalculate them from base figures.

This classification is crucial because it prevents silent analytical errors. A self-service BI tool or casual query can appear to work while producing garbage numbers. If someone aggregates price across product SKUs without knowing it's non-additive, they get a nonsense sum. Without explicit documentation of measure type in your schema design, users either ask you repeatedly or make wrong decisions based on bad numbers. It's a cheap investment in schema clarity that scales with team size.

## Practice

**Problem:** You're building a fact table for job market analytics. Users need to analyze salary trends, remote work adoption, and job volume. Which measures are additive, semi-additive, or non-additive? How do you guard against misuse?

```sql
-- Flag measure types in your schema documentation/metadata
-- job_postings_fact schema with measure classifications:

-- ADDITIVE: Safe to sum across all dimensions
SELECT 
  job_location,
  job_work_from_home,
  COUNT(*) AS job_count_additive,  -- counts aggregate correctly
  SUM(salary_year_avg * 1.0) AS total_salary_sum  -- DO NOT USE THIS DIRECTLY
FROM job_postings_fact
GROUP BY job_location, job_work_from_home;

-- SEMI-ADDITIVE: salary_year_avg is non-additive across jobs
-- but you can safely aggregate counts and then calculate average
SELECT 
  job_location,
  COUNT(*) AS job_count,
  AVG(salary_year_avg) AS avg_salary_semi_additive  -- Recalculate, don't sum
FROM job_postings_fact
GROUP BY job_location;

-- NON-ADDITIVE: job_work_from_home is a flag, don't sum it
-- Calculate the ratio from base counts instead
SELECT 
  job_location,
  COUNT(CASE WHEN job_work_from_home THEN 1 END)::FLOAT 
    / COUNT(*) AS remote_adoption_ratio
FROM job_postings_fact
GROUP BY job_location;
```

## Notes

- **Mistake:** Storing ratios or percentages directly in fact tables and summing them across dimensions. Always store numerator and denominator separately; recalculate ratios in the semantic layer or query.
- **Adjacent topic:** Conformed dimensions and slowly-changing dimensions affect measure semantics—a "current balance" SCD Type 1 can't be trended; you need a fact grain at the transaction level.
- **Self-service BI risk:** Users often don't know measure types exist. Add a `measure_type` column to your metadata tables and surface it in BI tool descriptions; some tools (Looker, Tableau) let you enforce aggregation rules at the field level.
- **Revisit:** When you encounter a measure that "feels wrong" in a rollup, trace back to its grain and definition—semi-additive measures often hide schema design issues (too coarse a fact grain).
- **Data quality check:** Unit tests should verify that rolling up a measure through different dimension paths produces consistent results for additive measures; unexpected variance signals a semi- or non-additive measure misclassified.
