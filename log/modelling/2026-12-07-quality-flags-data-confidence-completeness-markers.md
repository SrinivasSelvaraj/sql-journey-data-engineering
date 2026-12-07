---
date: 2026-12-07
phase: modelling
topic: Quality flags: data confidence, completeness markers
---

# Quality flags: data confidence, completeness markers

*Data modelling and warehousing*

## Concept

Quality flags are metadata columns that document *how trustworthy* each data point is, without hiding or removing the data itself. They answer questions like: "Was this salary scraped or self-reported?" or "Did we infer the work location from text, or was it explicit?" A confidence score (0–100) or a categorical flag (HIGH, INFERRED, MISSING_PARTIAL) lets downstream users make their own decision about filtering or weighting.

Completeness markers go further: they track *what's absent* in a row. If 30% of salaries are null, a single NULL column is useless to analysts—they need to know whether that job posting simply didn't mention salary, or whether your scraper failed. Without these flags, teams either ask you repeatedly what columns mean, or they silently filter to only "good" rows, losing data and introducing bias.

This matters most when upstream data is messy (web scrapes, user-generated content, third-party APIs) or when business rules change. A flag-based schema scales: new users self-serve, you document once in the warehouse, and decision logic lives in analytics code, not in gatekeeping.

## Practice

**Problem:** Analysts want to compare salary trends, but they don't know which salaries came from job postings with explicit salary ranges vs. which were imputed from industry benchmarks. Some job locations are missing. You need them to trust the data without constantly asking you.

```sql
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10, 2),
  salary_confidence VARCHAR(20),  -- 'DIRECT_RANGE', 'IMPUTED_BENCHMARK', 'MISSING'
  job_work_from_home BOOLEAN,
  wfh_confidence VARCHAR(20),  -- 'EXPLICIT', 'INFERRED_FROM_TITLE', 'UNKNOWN'
  job_posted_date DATE,
  job_location VARCHAR(100),
  location_completeness_flag VARCHAR(20),  -- 'FULL_CITY_STATE', 'COUNTRY_ONLY', 'MISSING'
  row_quality_score INT,  -- 0–100; e.g., 85 means 2 of 5 key fields are low-confidence
  dbt_loaded_at TIMESTAMP
);

-- Example query: analysts filter themselves
SELECT 
  job_title_short,
  AVG(salary_year_avg) as avg_salary,
  COUNT(*) as sample_size
FROM job_postings_fact
WHERE salary_confidence = 'DIRECT_RANGE'  -- only explicit ranges
  AND row_quality_score >= 80
GROUP BY job_title_short
ORDER BY sample_size DESC;
```

## Notes

- **Mistake:** Adding a single generic `data_quality` flag (e.g., 0 or 1) instead of field-level flags. You lose the ability to use partial rows; a job posting with great title but missing salary becomes unusable.
- **Mistake:** Putting confidence *logic* in the flag instead of the flag itself. Store the *reason* (INFERRED, MISSING, DIRECT) not a yes/no; let analysts apply business rules.
- **Connection:** Quality flags are cousins of slowly changing dimensions and version control in dbt; they let you evolve schema semantics without breaking downstream queries.
- **Revisit:** Consider whether flags should live in a separate `job_postings_quality` table (slower to join, cleaner separation) or in the fact table itself (simpler, more discoverable).
- **Adjacent:** Data lineage (which source provided this row?) and observability (what % of rows have LOW confidence this week?) make flags actionable—flag alone is just documentation.
