---
date: 2026-12-30
phase: modelling
topic: Anchor modelling for schema evolution
---

# Anchor modelling for schema evolution

*Data modelling and warehousing*

## Concept

Anchor modelling is a schema design approach that separates attributes (properties), historized attributes (properties that change over time), and ties (relationships) into distinct tables. Each anchor table represents a core entity; satellite tables hanging off it store attribute changes with valid-from and valid-to timestamps. This decouples schema evolution from query rewriting: when a new attribute arrives, you add a new satellite without touching existing tables or invalidating queries.

Without anchor modelling, schema evolution forces you to either add columns (breaking immutability and complicating time-travel queries) or create new tables and maintain dual logic in downstream code. Teams end up asking "which table has the current salary?" or "when did this column get added?" Anchor modelling answers these questions structurally: satellites are versioned by design, and new attributes land in new satellites alongside old ones.

It matters most in fast-moving domains—hiring, pricing, product catalogs—where attributes emerge unpredictably and audit trails are non-negotiable. The tradeoff is query complexity: filtering by a satellite attribute requires a join, and you must handle multiple valid rows per anchor gracefully.

## Practice

**Problem:** `job_postings_fact` has `job_title_short`, `salary_year_avg`, and `job_work_from_home`. Six months in, the business adds `job_benefits` (repeating array) and later `job_seniority_level`. The existing table is immutable, and queries already reference it. How do you add these without breaking downstream code or losing the ability to ask "what did a job listing look like on 2024-03-15?"

**Solution:**

```sql
-- Anchor table: core job posting identity
CREATE TABLE job_postings_anchor (
  job_id INT PRIMARY KEY,
  job_posted_date DATE NOT NULL
);

-- Satellite: title and work-from-home (original attributes)
CREATE TABLE job_postings_sat_core (
  job_id INT,
  dw_valid_from TIMESTAMP,
  dw_valid_to TIMESTAMP,
  job_title_short VARCHAR,
  job_work_from_home BOOLEAN,
  PRIMARY KEY (job_id, dw_valid_from)
);

-- Satellite: salary (historized separately)
CREATE TABLE job_postings_sat_salary (
  job_id INT,
  dw_valid_from TIMESTAMP,
  dw_valid_to TIMESTAMP,
  salary_year_avg INT,
  PRIMARY KEY (job_id, dw_valid_from)
);

-- Satellite: new attribute (benefits) added 6 months later
CREATE TABLE job_postings_sat_benefits (
  job_id INT,
  dw_valid_from TIMESTAMP,
  dw_valid_to TIMESTAMP,
  job_benefits ARRAY<VARCHAR>,
  PRIMARY KEY (job_id, dw_valid_from)
);

-- Query: current state (unchanged from original intent)
SELECT
  a.job_id,
  c.job_title_short,
  s.salary_year_avg,
  c.job_work_from_home,
  b.job_benefits
FROM job_postings_anchor a
LEFT JOIN job_postings_sat_core c
  ON a.job_id = c.job_id
  AND c.dw_valid_to IS NULL
LEFT JOIN job_postings_sat_salary s
  ON a.job_id = s.job_id
  AND s.dw_valid_to IS NULL
LEFT JOIN job_postings_sat_benefits b
  ON a.job_id = b.job_id
  AND b.dw_valid_to IS NULL;

-- Query: historical state (always available, no code change needed)
SELECT
  a.job_id,
  c.job_title_short,
  s.salary_year_avg
FROM job_postings_anchor a
LEFT JOIN job_postings_sat_core c
  ON a.job_id = c.job_id
  AND '2024-03-15'::TIMESTAMP BETWEEN c.dw_valid_from AND COALESCE(c.dw_valid_to, '9999-12-31'::TIMESTAMP)
LEFT JOIN job_postings_sat_salary s
  ON a.job_id = s.job_id
  AND '2024-03-15'::TIMESTAMP BETWEEN s.dw_valid_from AND COALESCE(s.dw_valid_to, '9999-12-31'::TIMESTAMP);
```

## Notes

- **Mistake: over-normalizing too early.** Don't create a satellite for every attribute. Group stable, frequently queried attributes together (e.g., `job_title_short` and `job_work_from_home` in one satellite) to avoid join explosion and materialization cost.

- **Mistake: forgetting the `dw_valid_to` logic.** A NULL `dw_valid_to` means "current," but queries must coalesce it to a far-future date in range predicates, or they miss the current row. This should be a view
