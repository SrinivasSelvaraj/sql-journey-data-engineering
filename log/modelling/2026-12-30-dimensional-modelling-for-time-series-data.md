---
date: 2026-12-30
phase: modelling
topic: Dimensional modelling for time-series data
---

# Dimensional modelling for time-series data

*Data modelling and warehousing*

## Concept

Dimensional modelling for time-series data separates facts (measurable events with timestamps) from slowly-changing dimensions (attributes that evolve over time). A fact table records *what happened and when*—a job posting created, a metric recorded—while dimension tables capture *who/what it was at that moment*. Without this separation, you end up storing redundant attributes in every fact row, making it impossible to answer questions like "how many postings had remote work *at the time they were posted*?" if that policy changed later, or forcing analysts to guess whether a column value represents the state *then* or *now*.

Time-series data is especially vulnerable to this problem because facts accumulate constantly, so denormalizing attributes causes rapid storage bloat and corrupts historical analysis. For example, if you store `job_title_short` directly in a fact table and that title is used in 50,000 postings, you've replicated the string 50,000 times. More critically, if you later update a job title to fix a typo, you've lost the original string—you can't tell which postings *actually* had the misspelled title.

The pattern: create a facts table with a timestamp and foreign keys to dimensions, then separate dimensions (location, title, employer) that change slowly or not at all. This lets you query historical state accurately and keeps the fact table lean.

## Practice

**Problem:** You need to report: *"For each month, how many remote-eligible postings were created, broken down by job title?"* The current schema denormalizes everything into one table. When you query for June 2024, you get a mix of current and historical job titles (some were renamed in August), making the report unreliable.

**Solution:**

```sql
-- Create dimension tables
CREATE TABLE dim_job_title (
  job_title_id INT PRIMARY KEY,
  job_title_short VARCHAR(50),
  valid_from DATE,
  valid_to DATE
);

CREATE TABLE dim_location (
  location_id INT PRIMARY KEY,
  location VARCHAR(100),
  valid_from DATE,
  valid_to DATE
);

-- Refactor fact table with foreign keys and timestamp
CREATE TABLE fact_job_postings (
  job_id INT PRIMARY KEY,
  job_title_id INT REFERENCES dim_job_title(job_title_id),
  location_id INT REFERENCES dim_location(location_id),
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE
);

-- Query: remote postings by month and title
SELECT 
  DATE_TRUNC('month', fp.job_posted_date) AS month,
  djt.job_title_short,
  COUNT(*) AS posting_count
FROM fact_job_postings fp
JOIN dim_job_title djt 
  ON fp.job_title_id = djt.job_title_id
  AND fp.job_posted_date BETWEEN djt.valid_from AND djt.valid_to
WHERE fp.job_work_from_home = TRUE
GROUP BY DATE_TRUNC('month', fp.job_posted_date), djt.job_title_short
ORDER BY month DESC;
```

## Notes

- **Type 2 Slowly Changing Dimensions (SCD):** Use `valid_from` / `valid_to` dates to preserve history. When a job title changes, insert a new dimension row with overlapping validity windows; facts reference the correct historical version via a surrogate key.

- **Surrogate keys matter:** Use synthetic IDs (job_title_id) instead of natural keys (job_title_short) so you can change the title without orphaning old facts or creating ambiguity.

- **Fact grain must be atomic:** Every row in `fact_job_postings` represents one posting at one moment. Never aggregate or mix multiple events in one row—that breaks time-series analysis.

- **Adjacent pattern—Conformed Dimensions:** If multiple fact tables (job postings, salary surveys, applicant tracking) share a dimension (location, title), build one shared dimension so all teams use consistent definitions.

- **Revisit: temporal queries and slowly-changing dimensions.** This pattern is foundational; you'll return to it when handling late-arriving facts, effective dating in reporting, and bitemporal models (transaction time vs. valid time).
