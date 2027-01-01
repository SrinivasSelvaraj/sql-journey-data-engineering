---
date: 2027-01-01
phase: modelling
topic: Atomic vs derived fact tables in portfolio
---

# Atomic vs derived fact tables in portfolio

*Data modelling and warehousing*

## Concept

**Atomic fact tables** store the lowest-grain business events: one row per measurable occurrence with no pre-aggregation. **Derived fact tables** aggregate or transform atomic facts for specific query patterns—rolling sums, daily totals, or denormalized snapshots. The distinction matters because atomic tables preserve lineage and enable flexible re-aggregation, while derived tables optimize common queries but create maintenance overhead and risk inconsistency.

Without this separation, teams either build monolithic tables that answer only yesterday's questions (inflexible) or query raw events repeatedly with identical GROUP BYs (slow). You end up as a bottleneck: people ask "why does my salary calculation differ from the dashboard?" because they don't know which table is the source of truth.

The atomic table is your contract with consumers: "this is what happened, when it happened." Derived tables are optimization layers you own and version. Blur them and you lose auditability and end up debugging the same aggregation logic in five places.

## Practice

**Problem:** The job_postings_fact is actually a denormalized snapshot—it conflates atomic events (job posted) with attributes that change over time (job_title_short, salary_year_avg). If a posting gets relisted with a new salary, do you update the row or insert a new one? Either way, historical queries become ambiguous.

**Solution:** Separate into atomic and derived:

```sql
-- ATOMIC: one row per posting event, immutable
CREATE TABLE job_postings_atomic (
  job_posting_id INT PRIMARY KEY,
  job_id INT,
  posted_date DATE NOT NULL,
  work_from_home BOOLEAN,
  location_id INT,
  created_at TIMESTAMP NOT NULL
);

-- DERIVED: latest attributes + aggregate context, refreshable
CREATE TABLE job_postings_latest AS
SELECT
  jpa.job_posting_id,
  jpa.job_id,
  jd.job_title_short,
  jd.salary_year_avg,
  jpa.work_from_home,
  jpa.posted_date,
  COUNT(*) OVER (PARTITION BY jd.job_id) AS total_postings_for_job,
  jpa.created_at
FROM job_postings_atomic jpa
LEFT JOIN job_dim jd ON jpa.job_id = jd.job_id
WHERE jd.is_current = TRUE;
```

Query historical salary: use `job_postings_atomic + job_dim history`. Query "top remote jobs today": use `job_postings_latest` with a WHERE clause.

## Notes

- **Timestamp inclusivity:** atomic tables must have `created_at` and `updated_at` (or `valid_from/valid_to` if slowly-changing). Derived tables should document their refresh frequency explicitly in comments.
- **Grain mismatch trap:** if you can't state the grain of one row in one sentence ("one job posting per event"), it's hybrid. Atomic tables should have one clear grain.
- **Connects to SCD Type 2:** use Type 2 (history) for dimensions referenced by atomics; derived tables query `is_current = TRUE` for speed.
- **Common mistake:** treating "atomic" as "big and slow"—atomics are often *smaller* because they're unnormalized. The speed wins come from selective indexing + derived tables for specific teams.
- **Revisit:** lineage tools (dbt, Great Expectations). If you can't trace a derived row back to atomic rows, you've lost the contract; document the lineage in table metadata.
