---
date: 2026-12-04
phase: modelling
topic: Mini-dimensions: handling rapidly changing attributes
---

# Mini-dimensions: handling rapidly changing attributes

*Data modelling and warehousing*

## Concept

A mini-dimension is a small, frequently-updated dimension table that captures rapidly changing attributes separately from the main dimension. Rather than storing volatile attributes (like job title variants, salary ranges, or remote-work policies) directly in a slowly-changing dimension (SCD Type 2), you extract them into their own table with their own surrogate keys. This keeps your fact table grain consistent and query performance high, because you're not constantly creating new dimension rows that bloat storage or force complex SCD logic.

The problem arises when attributes change frequently—sometimes daily or hourly. Without a mini-dimension, you either (1) update the main dimension in place (losing history), (2) create a new SCD Type 2 row for every small change (inflating the dimension and fact table), or (3) store the attribute directly in the fact table (denormalizing and repeating values). Mini-dimensions solve this by isolating the volatile bits, letting them change without touching stable attributes like company name or company ID.

## Practice

**Problem:** `job_postings_fact` stores `job_title_short`, `salary_year_avg`, and `job_work_from_home` directly. Over time, the same job position gets listed with slightly different titles, salary ranges shift, and remote policy changes. Every variation creates a new row in the fact table, and you can't easily answer "how many times did we adjust salary for job_id=42?" without unpacking denormalized repetition.

**Solution:** Create a mini-dimension and refactor the fact table:

```sql
-- Mini-dimension for job attributes that change frequently
CREATE TABLE job_attributes_mini_dim (
    job_attributes_key INT PRIMARY KEY,
    job_id INT NOT NULL,
    job_title_short VARCHAR(100),
    salary_year_avg INT,
    job_work_from_home BOOLEAN,
    attribute_effective_date DATE,
    attribute_end_date DATE,
    is_current BOOLEAN
);

-- Refactored fact table: replace volatile columns with a foreign key
CREATE TABLE job_postings_fact (
    job_posting_id INT PRIMARY KEY,
    job_id INT NOT NULL,
    job_attributes_key INT NOT NULL,  -- FK to mini-dimension
    job_posted_date DATE,
    job_location VARCHAR(100),
    FOREIGN KEY (job_attributes_key) REFERENCES job_attributes_mini_dim(job_attributes_key)
);

-- Now you can track changes cleanly:
INSERT INTO job_attributes_mini_dim 
VALUES (1001, 42, 'Senior Engineer', 150000, TRUE, '2024-01-15', NULL, TRUE);

INSERT INTO job_attributes_mini_dim 
VALUES (1002, 42, 'Senior Engineer', 160000, TRUE, '2024-02-01', '2024-03-15', FALSE);

INSERT INTO job_attributes_mini_dim 
VALUES (1003, 42, 'Senior Engineer', 160000, FALSE, '2024-03-16', NULL, TRUE);
```

## Notes

- **Don't over-engineer:** Use mini-dimensions only for attributes that actually change frequently (daily/weekly). Stable attributes belong in the main dimension.
- **Grain matters:** The mini-dimension's grain (job_id + date) must align with how you define "a change." If multiple attributes change together, group them in one mini-dimension; if they're independent, consider separate ones.
- **Connects to SCD:** Mini-dimensions are often called "junk dimensions" when grouping unrelated flags, or "bridge dimensions" when handling many-to-many relationships. All are variations on isolating complexity from the main fact table.
- **Query impact:** Remember to JOIN fact → mini-dimension → main dimension. This adds one join per mini-dimension, so keep them truly minimal and indexed on effective_date ranges.
- **Revisit when:** You're debugging slow queries on a "main" dimension, or when your fact table row count explodes but your business logic didn't change—sign that attributes are changing, not entities.
