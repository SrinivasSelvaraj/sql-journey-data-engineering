---
date: 2026-12-30
phase: modelling
topic: Bitemporal modelling: dual timelines for auditing
---

# Bitemporal modelling: dual timelines for auditing

*Data modelling and warehousing*

## Concept

Bitemporal modelling tracks two independent timelines: *valid time* (when a fact was true in the business) and *transaction time* (when the fact was recorded in the system). Without this separation, you cannot distinguish between "the salary was actually $80k in March" and "we discovered in June that the salary had always been $80k." This matters for compliance, root-cause analysis, and rebuilding historical state.

Most warehouses collapse these timelines into a single `effective_date` or `dbt_valid_from`, losing auditability. When a data quality issue is found months later—a job title was incorrectly normalized, or a salary was duplicated—you have no clean way to know what queries saw, what was corrected, or what should be re-reported. Bitemporal design makes this explicit: valid-time queries answer "what was true?" and transaction-time queries answer "what did we know when?"

The pattern typically uses four columns: `valid_from`, `valid_to` (business time range), and `dbt_valid_from`, `dbt_valid_to` (system time range, often immutable after insert). This creates a grid where each cell is a versioned fact.

## Practice

**Problem:** A job posting's salary was recorded as $95k when posted, but an edit three weeks later corrected it to $105k. A BI team ran a report on day 10 (before the correction) and saw $95k. On day 25, they re-run the same query and see $105k. They cannot explain the discrepancy to stakeholders, and audit trails are missing.

```sql
-- Bitemporal job_postings_fact
CREATE TABLE job_postings_fact (
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,  -- valid_from (business time)
  job_location VARCHAR,
  valid_to DATE,  -- business time upper bound
  dbt_valid_from TIMESTAMP,  -- transaction time (insert/load time)
  dbt_valid_to TIMESTAMP,  -- transaction time (when superseded)
  PRIMARY KEY (job_id, dbt_valid_from)
);

-- Insert: job posted 2024-01-15, recorded 2024-01-15 10:00
INSERT INTO job_postings_fact VALUES
(1, 'Data Eng', 95000, TRUE, '2024-01-15', 'Remote', '2024-12-31', '2024-01-15 10:00:00', NULL);

-- Correction on 2024-02-05: close old record, insert new
UPDATE job_postings_fact 
SET dbt_valid_to = '2024-02-05 14:30:00' 
WHERE job_id = 1 AND dbt_valid_to IS NULL;

INSERT INTO job_postings_fact VALUES
(1, 'Data Engineer', 105000, TRUE, '2024-01-15', 'Remote', '2024-12-31', '2024-02-05 14:30:00', NULL);

-- Query: "What did we report on day 10?" (transaction time slice)
SELECT job_id, salary_year_avg FROM job_postings_fact 
WHERE dbt_valid_from <= '2024-01-20' AND (dbt_valid_to IS NULL OR dbt_valid_to > '2024-01-20')
AND job_posted_date <= '2024-01-20' AND valid_to >= '2024-01-20';
-- Returns: 95000 ✓

-- Query: "What is the current salary?" (latest state)
SELECT job_id, salary_year_avg FROM job_postings_fact 
WHERE dbt_valid_to IS NULL AND job_posted_date <= CURRENT_DATE AND valid_to >= CURRENT_DATE;
-- Returns: 105000 ✓
```

## Notes

- **Mistake:** Using a single `updated_at` column and overwriting old rows. You lose the transaction-time audit trail and cannot replay historical queries.
- **Mistake:** Confusing `valid_to` as "deletion marker." Use `valid_to = '9999-12-31'` or NULL for open-ended ranges; explicitly close ranges only when the business fact ends (job filled, posting expired).
- **Connection:** Type-2 SCD (Slowly Changing Dimension) uses valid-time only; bitemporal adds transaction-time layer. Both are schema design decisions, not ETL patterns alone.
- **Connection:** Data lineage and dbt meta fields (`dbt_valid_from`, dbt run ID) become query filters, not just metadata. Document this in your dbt `yml` schema definitions so consumers know the two timelines exist.
- **Revisit:** Test your bitemporal queries with intentional data corrections (introduce a fake bug, fix it, then prove you can report what stakeholders saw on day X). This clarifies the design and builds confidence in audit queries.
