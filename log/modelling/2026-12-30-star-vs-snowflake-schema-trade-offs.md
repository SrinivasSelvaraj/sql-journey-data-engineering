---
date: 2026-12-30
phase: modelling
topic: Star vs snowflake schema trade-offs
---

# Star vs snowflake schema trade-offs

*Data modelling and warehousing*

## Concept

A **star schema** has one central fact table connected directly to dimension tables (denormalized attributes). A **snowflake schema** normalizes dimensions further into hierarchies. Star schemas are faster for queries and simpler for analysts—no joins across multiple dimension levels needed. Snowflake schemas save storage and prevent update anomalies when dimensional data changes (e.g., job titles or location hierarchies), but require more joins and slower ad-hoc queries.

The choice matters when you must balance query speed against maintenance burden. Without this decision, you either bloat your fact table with redundant text columns (job titles repeated millions of times) or force every analyst to write complex multi-join queries to find basic information. It breaks when analysts can't navigate the schema without documentation, or when storage costs and stale dimension data become visible problems.

**Practical rule**: Use star for OLAP workloads and self-service BI where query simplicity and speed matter most. Use snowflake when you have high-cardinality dimension updates, tight storage constraints, or strong data governance needs around dimension ownership.

## Practice

**Problem**: Your `job_postings_fact` table has `job_title_short` as text. Over six months, the same role gets labeled "Data Engineer," "Data Engg," and "Data Engineering" inconsistently. Analysts write conflicting reports. You need a single source of truth.

**Solution** (snowflake pattern): Create a dimension table and reference it.

```sql
-- Create normalized dimension
CREATE TABLE dim_job_title (
  job_title_id INT PRIMARY KEY,
  job_title_short VARCHAR(50),
  job_title_full VARCHAR(200),
  job_category VARCHAR(50),
  created_date DATE
);

-- Refactor fact table to use FK
ALTER TABLE job_postings_fact
  DROP COLUMN job_title_short,
  ADD COLUMN job_title_id INT REFERENCES dim_job_title(job_title_id);

-- Now a query is unambiguous
SELECT jt.job_category, COUNT(*) as postings
FROM job_postings_fact f
JOIN dim_job_title jt ON f.job_title_id = jt.job_title_id
GROUP BY jt.job_category;
```

## Notes

- **Denormalization trap**: Star schemas tempt you to store redundant columns (job_location text *and* location_id). Pick one; duplication causes sync bugs.
- **Slowly changing dimensions**: Snowflake shines when job titles or location hierarchies evolve. Use Type 2 (versioning) or Type 1 (overwrite) strategies deliberately.
- **Query performance vs. governance**: Measure actual query times before optimizing for joins. Sometimes the snowflake JOIN is negligible; sometimes it's your bottleneck—test with real query patterns.
- **Adjacent concept**: Understand **conformed dimensions** (shared dimensions across multiple facts). A star schema with poorly defined dimensions becomes a snowflake anyway through confusion.
- **Revisit when**: Analyst requests for "clean reporting tables" spike, or storage costs grow faster than query volume. That's often a signal to snowflake harder or denormalize strategically at the semantic layer instead.
