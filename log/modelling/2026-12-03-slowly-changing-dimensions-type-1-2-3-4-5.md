---
date: 2026-12-03
phase: modelling
topic: Slowly changing dimensions: Type 1, 2, 3, 4, 5
---

# Slowly changing dimensions: Type 1, 2, 3, 4, 5

*Data modelling and warehousing*

## Concept

Slowly changing dimensions (SCDs) are strategies for handling attribute changes in dimension tables over time. When a customer moves, a job title evolves, or a product is recategorized, you must decide: overwrite the old value, keep history, or do both. Without a deliberate approach, queries become ambiguous—did revenue drop because fewer items sold, or because you changed how you classify them?

Type 1 (overwrite) is simplest but destroys history. Type 2 (add rows with surrogate keys and date ranges) preserves full audit trails at the cost of complexity. Type 3 (add columns) tracks one previous value. Types 4–5 are hybrids: Type 4 adds a mini-dimension for volatile attributes; Type 5 combines Type 1 and 2 logic per column. Choose based on whether stakeholders need to analyze "what was true when" or just "what is true now."

Picking the wrong type cascades: Type 1 on a job title means you cannot trace which candidates applied for the original role. Type 2 without proper surrogate keys creates referential chaos in fact tables. Type 3 wastes columns if changes happen frequently. The design choice is permanent; schema rework mid-project is expensive.

## Practice

**Problem:** Job postings change over time—salary_year_avg gets corrected, job_work_from_home status flips as policy shifts. Your team needs to know which candidates applied when the role was remote vs. on-site, and whether salary transparency improved. Using only the schema above, historical context is lost on the first update.

```sql
-- Type 2 solution: add surrogate key, effective dates, and current flag
CREATE TABLE job_postings_dim (
    job_posting_sk INT PRIMARY KEY,
    job_id INT,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_location VARCHAR(100),
    effective_date DATE,
    end_date DATE,
    is_current BOOLEAN
);

-- When a posting's work_from_home changes:
UPDATE job_postings_dim
SET end_date = CURRENT_DATE - INTERVAL '1 day', is_current = FALSE
WHERE job_id = 12345 AND is_current = TRUE;

INSERT INTO job_postings_dim
VALUES (
    99999, 12345, 'Senior Engineer', 150000, FALSE, 'New York, NY',
    CURRENT_DATE, DATE '2099-12-31', TRUE
);

-- Query: how many applications came in when this job was remote?
SELECT COUNT(*)
FROM applications a
JOIN job_postings_dim j ON a.job_posting_sk = j.job_posting_sk
WHERE j.job_id = 12345
  AND j.job_work_from_home = TRUE
  AND a.application_date BETWEEN j.effective_date AND j.end_date;
```

## Notes

- **Type 1 is a trap for audit-heavy domains**: Finance, healthcare, and HR teams nearly always regret it. If you think you might need history later, choose Type 2 from day one.
- **Surrogate keys are mandatory for Type 2**: Never join facts to natural keys when SCDs are in play; the fact table's foreign key must point to a specific row version, or you'll get duplicate/phantom rows on joins.
- **Type 4 (mini-dimension) shines for high-volatility attributes**: If job_work_from_home flips monthly but job_title_short changes yearly, split them. Keeps the main dimension smaller and prevents explosion of Type 2 rows.
- **Date ranges need explicit end-date logic**: Always use `end_date = '2099-12-31'` or NULL for current records, and filter queries with `BETWEEN effective_date AND end_date`. Ambiguous ranges breed bugs.
- **Revisit: conformed dimensions and fact grain**: SCDs only work if fact tables have a consistent grain and foreign keys to dimension surrogates. Misaligned grain and SCD type is a common source of undercount/overcount errors.
