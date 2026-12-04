---
date: 2026-12-04
phase: modelling
topic: Bridge tables: many-to-many dimension relationships
---

# Bridge tables: many-to-many dimension relationships

*Data modelling and warehousing*

## Concept

A bridge table (also called a junction or associative table) maps many-to-many relationships between two dimensions by storing only foreign keys. Without it, you either denormalize data (creating redundant rows and storage waste) or force users to guess how to join dimensions correctly.

Bridge tables matter when a single fact can legitimately relate to multiple dimension members, and vice versa. A job posting might require multiple skills; a skill might appear in multiple job postings. A bridge table job_skills(job_id, skill_id) lets you normalize this relationship cleanly without polluting your fact table or forcing Cartesian joins.

Without a bridge table, you either store arrays/JSON (poor for SQL analytics), repeat entire job rows per skill (storage bloat and update anomalies), or avoid the relationship altogether (incomplete analysis). A bridge table is the standard, queryable way to represent many-to-many cleanly.

## Practice

**Problem:** Your job_postings_fact table needs to track multiple required skills and multiple job categories per posting, but each job can have 2–8 skills and belong to 1–3 categories. How do you model this so a user can filter "jobs requiring Python AND data visualization" without confusion?

```sql
-- Bridge tables (dimension junctions)
CREATE TABLE job_skills_bridge (
    job_id INT,
    skill_id INT,
    PRIMARY KEY (job_id, skill_id),
    FOREIGN KEY (job_id) REFERENCES job_postings_fact(job_id),
    FOREIGN KEY (skill_id) REFERENCES skills_dim(skill_id)
);

CREATE TABLE job_category_bridge (
    job_id INT,
    category_id INT,
    PRIMARY KEY (job_id, category_id),
    FOREIGN KEY (job_id) REFERENCES job_postings_fact(job_id),
    FOREIGN KEY (category_id) REFERENCES category_dim(category_id)
);

-- Query: jobs in "Data Analytics" category requiring both Python and SQL
SELECT DISTINCT jpf.job_id, jpf.job_title_short, jpf.salary_year_avg
FROM job_postings_fact jpf
INNER JOIN job_skills_bridge jsb ON jpf.job_id = jsb.job_id
INNER JOIN skills_dim sd ON jsb.skill_id = sd.skill_id
INNER JOIN job_category_bridge jcb ON jpf.job_id = jcb.job_id
INNER JOIN category_dim cd ON jcb.category_id = cd.category_id
WHERE sd.skill_name IN ('Python', 'SQL')
  AND cd.category_name = 'Data Analytics'
GROUP BY jpf.job_id, jpf.job_title_short, jpf.salary_year_avg
HAVING COUNT(DISTINCT sd.skill_id) = 2;
```

## Notes

- **Composite keys:** Bridge tables almost always use a composite primary key (both foreign keys) to prevent duplicate relationships and enforce referential integrity.
- **Query complexity:** Bridge tables add JOINs. Document the schema clearly so users understand the many-to-many pattern; consider materialized views or denormalized reporting tables for high-traffic queries.
- **Cardinality tracking:** If you need to know *how strong* each relationship is (e.g., skill importance rank), add an attribute column to the bridge table (job_skills_bridge.importance_rank).
- **Slowly changing dimensions:** When a dimension (skill, category) changes, the bridge table often remains unchanged—the relationship itself is usually timeless. Version your dimensions separately if needed.
- **Related topics:** Conforms closely to Kimball star schema; connects to fact table grain decisions and slowly changing dimension strategy (SCD Type 2).
