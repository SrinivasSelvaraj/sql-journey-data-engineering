---
date: 2027-01-01
phase: modelling
topic: Reference data: static lookup table management
---

# Reference data: static lookup table management

*Data modelling and warehousing*

## Concept

Reference data (or lookup tables) are small, static or slowly-changing tables that store the canonical values for dimensions in your fact tables. Instead of repeating "Remote," "Hybrid," "On-site" in every row of `job_postings_fact`, you store them once in a `work_location_type` table and reference them by ID. This design eliminates ambiguity: everyone queries the same source of truth for what "code" means, reducing bugs from typos and inconsistent spellings across teams.

Without reference tables, your schemas become fragile. The `job_title_short` column in fact tables invites duplicates ("Sr. Engineer" vs "Senior Engineer"), making aggregations unreliable. Reference tables enforce consistency at the database layer, not just in documentation. They also shrink storage (1 byte ID vs 20 bytes text), speed joins, and make it safe to rename a category once instead of hunting through ETL pipelines.

The key is identifying which fields are *codes* or *categories* that repeat across many rows and rarely change. Work location type, job levels, industries, and departments are classics. Timestamp or continuous values (salary, date) usually don't need reference tables unless they represent constrained enums.

## Practice

**Problem:** Your `job_postings_fact` table stores `job_work_from_home` as a BOOLEAN, but the business later needs to distinguish "Remote," "Hybrid," and "On-site." Rewriting all pipelines is painful, and different teams have already hard-coded TRUE/FALSE logic in their queries. Design a scalable solution.

```sql
-- Create reference table
CREATE TABLE work_location_type (
    work_location_id TINYINT PRIMARY KEY,
    work_location_name VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(200)
);

INSERT INTO work_location_type VALUES
    (1, 'On-site', 'Work at company office'),
    (2, 'Remote', 'Work from any location'),
    (3, 'Hybrid', 'Mix of office and remote');

-- Redesign fact table
CREATE TABLE job_postings_fact (
    job_id INT PRIMARY KEY,
    job_title_short VARCHAR(100) NOT NULL,
    salary_year_avg INT,
    work_location_id TINYINT NOT NULL,
    job_posted_date DATE,
    job_location VARCHAR(100),
    FOREIGN KEY (work_location_id) REFERENCES work_location_type(work_location_id)
);

-- Query with semantic clarity
SELECT 
    jp.job_title_short,
    wlt.work_location_name,
    COUNT(*) as posting_count
FROM job_postings_fact jp
JOIN work_location_type wlt ON jp.work_location_id = wlt.work_location_id
GROUP BY jp.job_title_short, wlt.work_location_name;
```

## Notes

- **Slowly Changing Dimensions (SCD):** Reference data often needs historical tracking. If "Data Analyst" gets renamed to "Analytics Engineer," you may need SCD Type 2 (versioning with effective dates) to keep old reports accurate.
- **Surrogate vs. Natural Keys:** Use small, auto-incrementing surrogate keys (TINYINT, SMALLINT) in fact tables, not the text itself. Saves space, speeds joins, and lets you rename the category without updating millions of rows.
- **Documentation attachment:** Reference tables are your schema's *Rosetta Stone*. Add comments (`COMMENT ON COLUMN`) or link to a data dictionary so teammates know what each ID means without reverse-engineering queries.
- **Conformed Dimensions:** If multiple fact tables need the same reference data, use one shared table, not copies. Keeps definitions consistent across the warehouse and simplifies maintenance.
- **Revisit:** Star schema design, fact vs. dimension table modeling, and the difference between reference data and slowly-changing dimensions when handling domain changes.
