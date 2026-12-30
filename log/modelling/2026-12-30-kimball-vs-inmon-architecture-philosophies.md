---
date: 2026-12-30
phase: modelling
topic: Kimball vs Inmon architecture philosophies
---

# Kimball vs Inmon architecture philosophies

*Data modelling and warehousing*

## Concept

Kimball and Inmon represent opposite strategies for organizing a data warehouse. **Inmon's approach** (top-down) builds a normalized Enterprise Data Warehouse (EDW) first, then derives dimensional marts for specific business domains. **Kimball's approach** (bottom-up) builds dimensional models directly around business processes, using denormalized fact and dimension tables. The choice shapes query complexity, maintenance burden, and analytical speed.

Kimball works best when you need self-service analytics now and your business domains are well-understood. It trades storage space for query simplicity—analysts write straightforward aggregations without joining across a dozen normalized tables. Inmon works better when you have unstable requirements, multiple competing definitions of "customer," or regulatory demands for a single source of truth. Without choosing one, you risk building hybrid schemas that confuse teams: some tables are normalized, others denormalized, with no clear contract on which table owns each metric.

The practical difference: in Kimball, a sales analyst queries one fact table and three dimensions. In Inmon, they query across five normalized tables, then drill into a mart. Kimball scales to dozens of analysts; Inmon scales to dozens of overlapping business definitions.

## Practice

**Problem:** Your `job_postings_fact` table stores job title as a short string (`job_title_short`). Two teams query this: one calls "Data Analyst" positions one thing, another team insists it includes related titles. Without a dimension table, the fact table becomes the source of truth for definitions—and it owns too much.

**Solution:** Separate concerns into Kimball's fact + dimension structure:

```sql
-- Dimension: owns definition of job titles
CREATE TABLE dim_job_title (
  job_title_id INT PRIMARY KEY,
  job_title_short VARCHAR,
  job_title_full VARCHAR,
  job_category VARCHAR,  -- "Analytics", "Engineering", etc.
  seniority_level VARCHAR,
  created_date DATE
);

-- Fact: owns the event (posting), references dimension
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_id INT REFERENCES dim_job_title,
  salary_year_avg DECIMAL,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR
);

-- Query: now one definition of "Data Analyst"
SELECT 
  d.job_category,
  COUNT(*) as postings,
  AVG(f.salary_year_avg) as avg_salary
FROM job_postings_fact f
JOIN dim_job_title d ON f.job_title_id = d.job_title_id
WHERE d.job_category = 'Analytics'
GROUP BY d.job_category;
```

## Notes

- **Common mistake:** Storing descriptive attributes in fact tables (like `job_title_short`) breaks Kimball discipline—the fact table should hold only foreign keys, measures, and dates. Move text to dimensions.
- **Hybrid confusion:** Many teams run "Kimball-lite"—a few conformed dimensions but normalized staging tables underneath. This works if staging is hidden; chaos if analysts query staging directly.
- **Conformed dimensions:** The Kimball concept that makes multi-mart queries sane—a `dim_date` or `dim_customer` shared across all fact tables so "2024-01-15" means the same thing everywhere.
- **Revisit:** How you handle slowly changing dimensions (Type 1, 2, 3) depends on your philosophy; Inmon teams often handle this in the EDW, Kimball teams in the mart layer.
- **Adjacent:** Data vault architecture sits between them—it's normalized like Inmon for auditability but supports fast mart building like Kimball.
