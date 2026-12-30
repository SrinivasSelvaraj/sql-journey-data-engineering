---
date: 2026-12-30
phase: modelling
topic: Cardinality estimation: table joins and grain explosion
---

# Cardinality estimation: table joins and grain explosion

*Data modelling and warehousing*

## Concept

Cardinality estimation is predicting how many rows result from a join before you execute it. In a star schema, this means understanding the many-to-one and many-to-many relationships between facts and dimensions. Without it, you accidentally create "grain explosion"—a join that multiplies rows unexpectedly because a dimension matches multiple fact rows, or because you've joined at the wrong granularity.

For example, joining `job_postings_fact` to a `companies` dimension on company name alone (instead of a unique company ID) will duplicate rows if one company posted multiple jobs. Joining a `skills` dimension without a bridge table will explode a single posting into 50 rows if 50 skills match it. The result feels correct until someone queries total salary and gets wildly inflated sums.

Cardinality estimation forces you to ask: "Does each job posting join to exactly one company, or many?" and "Am I joining at the atomic grain of my fact table?" Getting this wrong means broken downstream metrics, duplicate work in transformation logic, and colleagues losing trust in your queries.

## Practice

**Problem:** You want to report average salary by job location, but `job_postings_fact` has 10,000 rows. The `locations` dimension has 500 unique cities. When you left join `job_postings_fact` to `locations` on city name, your result now shows 15,000 rows and average salary doubled. What went wrong, and how do you fix it?

```sql
-- ❌ Wrong: grain explosion (each job matched multiple location records)
SELECT 
  l.city,
  AVG(j.salary_year_avg) AS avg_salary
FROM job_postings_fact j
LEFT JOIN locations l ON j.job_location = l.city_name
GROUP BY l.city;

-- ✅ Right: establish grain and use a surrogate key
SELECT 
  j.job_location,
  AVG(j.salary_year_avg) AS avg_salary
FROM job_postings_fact j
GROUP BY j.job_location;

-- ✅ Or if you must join locations, use a surrogate key (1:1 mapping)
SELECT 
  l.city,
  AVG(j.salary_year_avg) AS avg_salary
FROM job_postings_fact j
LEFT JOIN locations l ON j.location_id = l.location_id
GROUP BY l.city;
```

## Notes

- **Cardinality mismatch is silent**: queries run, results look plausible, but metrics are wrong. Always validate row counts before and after joins (use `COUNT(*)` and `COUNT(DISTINCT fact_key)`).
- **Many-to-many relationships need bridge tables**: if skills and jobs have many-to-many, create `job_skills_bridge` with grain at `(job_id, skill_id)` to avoid explosion without losing detail.
- **Document grain in comments**: every fact table should state its atomic grain ("one row per job posting"). Every join should state its cardinality assumption ("many postings to one location via surrogate key").
- **Test with COUNT(DISTINCT)**: before grouping, verify `COUNT(DISTINCT job_id)` before and after the join; it should stay constant if cardinality is correct.
- **Related concepts**: conformed dimensions, Kimball methodology, fact table granularity, slowly changing dimensions (Type 2 adds cardinality complexity).
