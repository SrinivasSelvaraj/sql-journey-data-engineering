---
date: 2026-12-31
phase: modelling
topic: Dimension key assignment: type 2 effective dating
---

# Dimension key assignment: type 2 effective dating

*Data modelling and warehousing*

## Concept

Type 2 effective dating tracks *when* a dimension attribute changed by storing multiple rows for the same business entity, each with valid-from and valid-to dates. Instead of overwriting a customer's address or a product's price tier, you create a new row with a new surrogate key and mark the time window the record was active. This lets you query historical state ("what was the customer's address when they placed this order?") without ambiguity.

This matters most when facts link to dimensions that evolve: employees change departments, products move between categories, customers relocate. Without type 2 dating, you lose the ability to trace why a metric changed—was it a real business event or a correction in the dimension table? Analyses become unreliable because you cannot join a fact to the correct version of its dimension.

What breaks without it: audit trails vanish, retroactive corrections corrupt historical reporting, and you cannot answer temporal questions like "how many orders came from each state each quarter?" with confidence. The alternative—storing only the current state—forces you to either lose history entirely or duplicate fact records, both of which degrade query clarity and maintainability.

## Practice

**Problem:** Your `job_postings_fact` table must track salary bands over time. A job posting remains open for weeks; during that period, the salary range is adjusted twice. You need to report on average salary at the time each application was submitted, not the salary when you last saw the posting.

```sql
-- Type 2 dimension: job_salary_dim
CREATE TABLE job_salary_dim (
  job_salary_key BIGINT PRIMARY KEY,  -- surrogate key
  job_id BIGINT,                       -- business key
  salary_year_avg NUMERIC,
  salary_band VARCHAR,                 -- e.g., 'entry', 'mid', 'senior'
  effective_from DATE,
  effective_to DATE,
  is_current BOOLEAN,
  dw_insert_timestamp TIMESTAMP
);

-- Type 1 (slowly changing) dimension: job_location_dim
CREATE TABLE job_location_dim (
  job_location_key BIGINT PRIMARY KEY,
  job_id BIGINT,
  job_location VARCHAR,
  dw_last_update_timestamp TIMESTAMP
);

-- Fact table with foreign keys to both dimension versions
CREATE TABLE job_postings_fact (
  job_posting_key BIGINT PRIMARY KEY,
  job_id BIGINT,
  job_salary_key BIGINT REFERENCES job_salary_dim(job_salary_key),
  job_location_key BIGINT REFERENCES job_location_dim(job_location_key),
  job_title_short VARCHAR,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  application_submitted_date DATE,
  FOREIGN KEY (job_salary_key) REFERENCES job_salary_dim(job_salary_key)
);

-- Query: average salary at time of application
SELECT
  DATE_TRUNC('week', a.application_submitted_date) AS week,
  AVG(s.salary_year_avg) AS avg_salary_at_application
FROM job_postings_fact a
INNER JOIN job_salary_dim s
  ON a.job_salary_key = s.job_salary_key
WHERE a.application_submitted_date BETWEEN s.effective_from AND s.effective_to
GROUP BY DATE_TRUNC('week', a.application_submitted_date);
```

## Notes

- **Surrogate vs. business key confusion:** Always use a surrogate key (auto-increment or hash) in the type 2 dimension PK; the business key (`job_id`) appears as a foreign key but is not unique. Facts join on surrogate key, not business key.
- **Effective dating boundary gotchas:** Decide: is the range `[effective_from, effective_to)` or `[effective_from, effective_to]`? Closed vs. open intervals affect edge cases when changes happen on the same day. Document and enforce consistently.
- **Related concepts:** Type 1 (overwrite, no history), Type 3 (store current and previous only), slowly changing dimensions, SCD (Slowly Changing Dimension) patterns, temporal tables (database-native alternative).
- **Performance tradeoff:** Type 2 dims grow large; facts bloat when you store every version's key. Use `is_current` flags to optimize "current state" queries and partition fact tables by date to prune old dimension versions during joins.
- **Common mistake—forgetting the join condition:** Teams join fact to type 2 dim on business key alone, pulling the wrong version. Always include the temporal predicate (`BETWEEN effective_from AND effective_to`) or use the surrogate key stored in the fact.
