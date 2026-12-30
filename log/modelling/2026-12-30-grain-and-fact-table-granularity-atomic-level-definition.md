---
date: 2026-12-30
phase: modelling
topic: Grain and fact table granularity: atomic level definition
---

# Grain and fact table granularity: atomic level definition

*Data modelling and warehousing*

## Concept

**Grain** is the lowest level of detail at which a fact table records an event or measurement. It answers: "What does one row represent?" At atomic grain, one row = one occurrence of the business event—no pre-aggregation, no rolling up dimensions. For the job_postings_fact table, atomic grain means one row per job posting, not one row per job title or per month.

Granularity matters because it determines what questions you can answer without re-querying source systems. If your fact table is already aggregated (e.g., one row per job title per month), you've lost the ability to slice by location, posting date, or work-from-home status independently. Teams then ask you "Can you give me the raw data?" and your schema becomes useless.

Without explicit grain definition, different team members interpret the same column differently. Does salary_year_avg represent the posting's listed salary, the average across all postings of that title that month, or something else? Ambiguity breaks reproducibility and forces people to come back to you for clarification every time they query.

## Practice

**Problem:** A recruiter queries your job_postings_fact and groups by job_title_short, summing salary_year_avg. The result shows "Data Analyst: $4.2M total salary." They ask if this means data analyst roles pay $4.2M collectively—but actually they've summed 50 different posting salaries. The grain is unclear.

**Solution:** Establish and document atomic grain explicitly. At atomic grain, one row = one job posting. If you need salary aggregates, compute them in a separate aggregate table or view, never in the fact table.

```sql
-- Atomic fact table: one row per job posting
CREATE TABLE job_postings_fact (
    job_posting_id INT PRIMARY KEY,
    job_id INT,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),  -- THIS posting's stated salary, not an average
    job_work_from_home BOOLEAN,
    job_posted_date DATE
);

-- Aggregate for analysis: clearly separate from atomic fact
CREATE VIEW job_postings_salary_summary AS
SELECT 
    job_title_short,
    COUNT(*) as posting_count,
    AVG(salary_year_avg) as avg_salary,
    MIN(salary_year_avg) as min_salary
FROM job_postings_fact
GROUP BY job_title_short;

-- Now a recruiter's query is unambiguous
SELECT job_title_short, avg_salary FROM job_postings_salary_summary;
```

## Notes

- **Mistake: mixing grains in one table.** Don't store both "salary for this posting" and "average salary for this month" in the same column—pick one grain and stick to it.
- **Adjacent topic: slowly changing dimensions (SCD).** Grain pairs with dimensional stability; if job titles change, you need a type-2 SCD to preserve history at atomic grain without losing meaning.
- **Naming clarity.** Rename `salary_year_avg` to `salary_year_posted` or `listed_salary_usd` if atomic grain means "salary as listed in this posting." The word "avg" implies aggregation and breaks your contract.
- **Degenerate dimensions.** Short text like job_title_short can live in the fact table (degenerate dimension) if it's truly atomic and never changes. If job_title_short is managed by a human and can be corrected retroactively, move it to a job_title_dim table.
- **Revisit:** Test grain definition by writing three queries: one grouped by a single dimension, one filtered by date range, one grouped by two dimensions. If results seem wrong or force you to add caveats, your grain is not atomic.
