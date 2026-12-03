---
date: 2026-12-03
phase: modelling
topic: Fact table grain: choosing transaction vs event granularity
---

# Fact table grain: choosing transaction vs event granularity

*Data modelling and warehousing*

## Concept

Fact table grain defines the atomic level at which you record business events. **Transaction granularity** captures one row per completed business unit (e.g., one row per order, one row per job application), while **event granularity** captures one row per state change or touchpoint (e.g., one row each time a job posting is viewed, one row each time a candidate applies). Choosing wrong creates either data loss or unqueryable bloat.

The choice matters most when a single business entity undergoes multiple state transitions or gets observed multiple times. Without clarity, queries become ambiguous: does `COUNT(*)` on job_postings_fact mean "how many jobs were posted" or "how many times were jobs viewed"? Analysts will either misinterpret results or ask you repeatedly what a metric means.

Breaks without it: joins become incorrect (you double-count or lose detail), aggregate queries produce wrong totals, and slowly-changing dimensions become impossible to reason about. Your schema must make the grain obvious so the next person querying it doesn't need to ask.

## Practice

**Problem:** You have `job_postings_fact` with one row per job posting. A recruiter posts one job on 2024-01-15, extends the salary range on 2024-01-20, and re-posts it on 2024-02-01. Your team wants to know "total job postings in January" and "average salary by posting date." If you keep one row per job_id, you lose the salary history and posting dates. If you create one row per event, your counts become meaningless.

**Solution:** Establish event granularity with a surrogate key, timestamp each state change, and use a snapshot or Type 2 SCD for salary history:

```sql
CREATE TABLE job_postings_fact (
  job_posting_event_id INT PRIMARY KEY,  -- surrogate, one per event
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg DECIMAL,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR,
  event_type VARCHAR,  -- 'posted', 'salary_updated', 'reposted'
  event_timestamp TIMESTAMP,
  valid_from_date DATE,
  valid_to_date DATE
);

-- Query: postings initiated in January
SELECT COUNT(DISTINCT job_id) 
FROM job_postings_fact 
WHERE event_type = 'posted' 
  AND EXTRACT(MONTH FROM job_posted_date) = 1;

-- Query: average salary as of Jan 31
SELECT AVG(salary_year_avg)
FROM job_postings_fact
WHERE valid_from_date <= '2024-01-31'
  AND (valid_to_date > '2024-01-31' OR valid_to_date IS NULL);
```

## Notes

- **Mistake: mixing grains in one table.** Don't add a `view_count` column to transaction-grained facts; it distorts aggregates. Keep events separate or use a dedicated event table.
- **Slowly Changing Dimensions (SCD) vs. Fact grain.** Even if job_postings_fact is transaction-grained, job attributes (title, location) change over time. Store those in a jd_dim with Type 2 tracking; fact grain stays clean.
- **Timestamps > dates.** Use `event_timestamp` and `valid_from`/`valid_to` to allow precise joins and time-travel queries. `job_posted_date` alone can't capture "this salary was current on X date."
- **Document it in your schema layer.** Add comments: `-- Grain: One row per job state change, identified by event_type and event_timestamp.` This prevents rework.
- **Connect to: conformed dimensions, fact table additive measures, and slowly-changing dimension patterns.** Grain is foundational; get it wrong and dimension joins and aggregations cascade into confusion.
