---
date: 2026-12-05
phase: modelling
topic: BCNF: Boyce-Codd normal form and anomalies
---

# BCNF: Boyce-Codd normal form and anomalies

*Data modelling and warehousing*

## Concept

Boyce-Codd Normal Form (BCNF) is the strictest normal form in relational database design. A relation is in BCNF if every determinant (a column or set of columns that determines another) is a candidate key. In other words, the only way one column should determine another is if that determining column is a primary key or unique identifier. Without BCNF, you risk update anomalies, insertion anomalies, and deletion anomalies—situations where changing, adding, or removing one row forces you to change, add, or remove others, or leaves you with inconsistent data.

BCNF matters most when designing fact tables and dimensions that teams will query independently. If a non-key column determines another non-key column, you've buried a hidden relationship that isn't captured by the schema itself. Someone querying the table will see the data but won't understand *why* certain values always co-occur, leading to confusion and incorrect joins downstream.

The most common BCNF violation happens with composite keys where only part of the key determines a non-key column, or when two non-key columns have a hidden dependency. For example, in a table with (employee_id, project_id, manager_id), if manager_id is determined solely by project_id (not by both), you violate BCNF. A data warehouse schema that violates BCNF often requires expensive workarounds: redundant lookups, reconciliation logic, or repeated questions to the data engineer.

## Practice

**Problem:** The `job_postings_fact` table violates BCNF because `job_title_short` determines `salary_year_avg` (a junior engineer always earns in a certain range), but `job_title_short` is not a candidate key. This creates an update anomaly: if you correct the salary for one junior engineer role, you must update all junior engineer rows, or else the data becomes inconsistent.

```sql
-- BEFORE (BCNF violation)
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(50),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(100)
);

-- AFTER (BCNF compliant)
CREATE TABLE job_titles_dim (
  job_title_id INT PRIMARY KEY,
  job_title_short VARCHAR(50) UNIQUE,
  salary_year_avg DECIMAL(10,2)
);

CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_id INT NOT NULL,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(100),
  FOREIGN KEY (job_title_id) REFERENCES job_titles_dim(job_title_id)
);
```

## Notes

- **Hidden dependencies are the culprit:** BCNF violations hide when two non-key columns have a logical relationship. Audit your schema by asking: "Does X determine Y without being a primary key?" If yes, extract X and Y into their own dimension.
- **Third Normal Form (3NF) is not enough:** 3NF allows some determinants to be non-keys if they're part of a candidate key. BCNF is stricter and prevents most real-world anomalies; always aim for BCNF in warehouse design.
- **Fact tables often violate BCNF intentionally:** Some teams denormalize for query speed (storing redundant attributes on a fact table). Document this trade-off explicitly; it's a performance choice, not a design mistake.
- **Dimension tables should always be BCNF:** Keep dimensions clean and single-purpose. A `job_titles_dim` should only contain attributes that depend on the job title, nothing else.
- **Re-examine composite natural keys:** If your primary key is (table_a_id, table_b_id), confirm that *both* together are needed to uniquely identify a row. Often only one is; if so, add a surrogate key and move the other to a foreign key.
