---
date: 2026-11-28
phase: sql
topic: Bit-level operations: bitwise AND, OR, XOR for flags
---

# Bit-level operations: bitwise AND, OR, XOR for flags

*SQL for analytics and engineering*

## Concept

Bitwise operations (AND, OR, XOR) treat integers as sequences of binary digits and operate on them bit-by-bit. In SQL, these are most useful for **flag columns**—where each bit represents a Boolean feature—and for **permission systems**, **feature toggles**, or **status codes** that pack multiple states into a single integer. For example, a single TINYINT can store 8 independent flags (remote work, visa sponsorship, relocation offered, etc.) instead of eight separate BOOLEAN columns, reducing storage and join overhead.

The practical value emerges in two scenarios: (1) **compact storage** when you inherit a schema using bit flags, and (2) **efficient querying** where bitwise operations are faster than joins or multiple column filters on large datasets. Without understanding bitwise AND/OR/XOR, you cannot reliably extract or filter flag data, misinterpret packed status codes, and may write quadratic-complexity queries when a single bitwise check would suffice.

In SQL, `col & flag != 0` checks if a flag is set (AND), `col | flag` combines flags (OR), and `col ^ flag` toggles them (XOR). Most analytics databases support these; they compile to CPU instructions and avoid branching, making them significantly faster than conditional logic on millions of rows.

## Practice

**Problem:** You have a job posting with a `job_flags` column (TINYINT) where bit 0 = remote eligible, bit 1 = visa sponsored, bit 2 = relocation offered. Find all remote-eligible, visa-sponsored jobs posted in the last 30 days with average salary > $100k.

```sql
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_posted_date
FROM job_postings_fact
WHERE 
  job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
  AND salary_year_avg > 100000
  AND (job_flags & 1) != 0        -- bit 0 set: remote eligible
  AND (job_flags & 2) != 0        -- bit 1 set: visa sponsored
ORDER BY salary_year_avg DESC;
```

If `job_flags` is already a BOOLEAN column, use it directly. If flags are spread across multiple columns, convert them: `(job_work_from_home::INT << 0) | (job_visa_sponsored::INT << 1) | (job_relocation::INT << 2)` to create the flag integer for testing.

## Notes

- **Common mistake:** writing `job_flags & 1 = 1` instead of `!= 0`; bitwise AND returns the masked value, not 1 or 0.
- **Storage win:** 8 flags in one TINYINT (1 byte) vs. 8 BOOLEAN columns (often 1 byte each after alignment) saves schema clarity and index selectivity.
- **Connects to:** permission systems (Unix file modes: `755` as octal bits), feature flags in A/B testing, event tracking (which events fired), and dimension modeling (denormalized fact tables with status codes).
- **Performance note:** bitwise ops have negligible CPU cost but help query planners push filters earlier; always apply flag checks *before* JOINs when possible.
- **Revisit:** understand your database's bit-ordering convention and whether it supports bitwise functions (PostgreSQL: `&`, `|`, `#`; MySQL: `&`, `|`, `^`; Snowflake/BigQuery: `BITWISE_AND()`, `BITWISE_OR()`).
