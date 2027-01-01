---
date: 2027-01-01
phase: modelling
topic: Golden records: master data consolidation strategy
---

# Golden records: master data consolidation strategy

*Data modelling and warehousing*

## Concept

A golden record is the single, authoritative version of an entity (customer, product, location, job) created by consolidating duplicate or conflicting data across source systems. Without it, analysts query inconsistent values—one system calls a role "Senior Software Engineer," another says "Sr. SWE"—and reports contradict each other. Golden records live in a master data management (MDM) layer or slowly-changing dimension (SCD), typically updated on a schedule, and become the join key for all facts. They matter most when source data arrives from multiple systems with different naming conventions, hierarchies, or update cadences.

The cost of skipping this is analytic chaos: joins fail silently, aggregations undercount, and stakeholders lose trust in metrics. For example, job postings ingested from LinkedIn, Indeed, and your company's ATS may describe identical roles differently. Without consolidation, you can't accurately report total postings by title level or calculate real market demand. Golden records force you to standardize upstream once, then trust downstream forever.

## Practice

**Problem:** You're building a dashboard of job postings by seniority level (Junior, Mid, Senior). Raw data arrives with inconsistent title formats: "jr software engineer," "Junior Software Engineer," "jr. swe," "entry level engineer." Aggregating by `job_title_short` produces ten fragmented buckets instead of three. How do you consolidate?

```sql
-- Create a master job title dimension with standardized seniority levels
CREATE TABLE dim_job_title_golden (
  job_title_id INT PRIMARY KEY,
  job_title_short_raw VARCHAR(255),      -- raw upstream value
  job_title_standardized VARCHAR(100),   -- canonical name
  seniority_level VARCHAR(20),           -- Junior, Mid, Senior
  domain VARCHAR(50),                    -- e.g., Backend, Data, DevOps
  valid_from DATE,
  valid_to DATE
);

-- Populate with consolidation rules
INSERT INTO dim_job_title_golden VALUES
(1, 'jr software engineer', 'Junior Software Engineer', 'Junior', 'Backend', '2024-01-01', '2099-12-31'),
(1, 'jr. swe', 'Junior Software Engineer', 'Junior', 'Backend', '2024-01-01', '2099-12-31'),
(2, 'Senior Software Engineer', 'Senior Software Engineer', 'Senior', 'Backend', '2024-01-01', '2099-12-31');

-- Join facts through the golden record
SELECT 
  dgt.seniority_level,
  COUNT(*) as posting_count,
  AVG(jpf.salary_year_avg) as avg_salary
FROM job_postings_fact jpf
LEFT JOIN dim_job_title_golden dgt 
  ON LOWER(TRIM(jpf.job_title_short)) = LOWER(TRIM(dgt.job_title_short_raw))
  AND CURRENT_DATE BETWEEN dgt.valid_from AND dgt.valid_to
GROUP BY dgt.seniority_level;
```

## Notes

- **Consolidation happens once, upstream:** Use rules engines, fuzzy matching, or manual curation to map raw values to golden IDs. Store mappings in the golden record, not in fact table logic.
- **Slowly-changing dimensions (SCD Type 2):** Golden records must track validity dates (`valid_from`, `valid_to`) so historical queries remain accurate when definitions change (e.g., a job level gets renamed).
- **Join risk:** If a fact row can't match a golden record (typo, new source format), your join produces NULLs. Add monitoring and quarantine unmatched values for review.
- **Ownership is critical:** Assign a data steward to own the golden record; without clear ownership, consolidation rules drift and duplicate work explodes.
- **Adjacent topics:** Data lineage (track which source produced each raw value), data quality rules (automate detection of new unmapped values), and entity resolution (probabilistic matching when exact merge keys don't exist).
