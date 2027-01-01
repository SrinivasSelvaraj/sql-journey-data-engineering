---
date: 2027-01-01
phase: modelling
topic: Transaction vs balance facts: accumulation differences
---

# Transaction vs balance facts: accumulation differences

*Data modelling and warehousing*

## Concept

Transaction facts record discrete events—each row is a moment in time with a specific action. Balance facts record state—each row represents an accumulated value at a point in time. The critical difference: a transaction fact is *immutable* once inserted; a balance fact often *overwrites* or requires careful effective-dating to avoid lies.

Without this distinction, you'll build queries that double-count. If you treat a balance (account_balance on 2024-01-31) as a transaction and sum it with yesterday's balance, you've added the same money twice. Conversely, if you treat transactions as balances and only keep the latest row, you lose the audit trail of *how* the state changed.

The schema design consequence is immediate: transaction facts are append-only with a timestamp; balance facts need either a surrogate key + effective dates (Type 2 SCD) or a single "current" flag. Without this clarity in documentation, downstream analysts will guess wrong, and your reports will silently corrupt.

## Practice

**Problem:** The `job_postings_fact` table is designed as a transaction fact (one row per posting event). A stakeholder wants to query "how many open positions are there today?" But they're tempted to write:

```sql
-- WRONG: treats transactions as balances
SELECT COUNT(*) 
FROM job_postings_fact 
WHERE job_posted_date = CURRENT_DATE;
```

This counts *new postings*, not *open positions*. A role posted on 2024-01-15 is still open on 2024-02-01, but won't appear in that query.

**Solution:** Create a separate balance fact table, refreshed daily:

```sql
CREATE TABLE job_openings_balance AS
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_location,
  CURRENT_DATE AS balance_date,
  ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY balance_date DESC) AS is_current
FROM job_postings_fact
WHERE job_posted_date <= CURRENT_DATE
  AND (job_closed_date IS NULL OR job_closed_date > CURRENT_DATE);

-- Now the correct query:
SELECT COUNT(DISTINCT job_id) 
FROM job_openings_balance 
WHERE balance_date = CURRENT_DATE 
  AND is_current = 1;
```

## Notes

- **Common mistake:** Mixing transaction and balance logic in one table, then adding a `current_flag` or `latest_date` column. This creates ambiguity—is the flag part of the grain or a query convenience?
- **Effective dating vs. overwrite:** For slowly changing dimensions, Type 2 (add effective dates) preserves history; for fast-moving balances (stock prices, account balances), a single "as-of" snapshot per day is often cleaner and cheaper to store.
- **Grain is everything:** State the grain in your table documentation: "one row per job posting event" or "one row per job per calendar day". Ambiguity here cascades to every downstream query.
- **Adjacent topic—kimball SCD:** Understand Slowly Changing Dimensions (SCD) Types 1–3; this problem is a real-world application of when to use Type 2 vs. a separate fact table.
- **Revisit:** After writing 5–10 queries against your schema, ask: "Did I sum/count something twice?" If yes, you probably conflated transaction and balance grain.
