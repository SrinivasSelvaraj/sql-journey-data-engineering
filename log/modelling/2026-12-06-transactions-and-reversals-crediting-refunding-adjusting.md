---
date: 2026-12-06
phase: modelling
topic: Transactions and reversals: crediting, refunding, adjusting
---

# Transactions and reversals: crediting, refunding, adjusting

*Data modelling and warehousing*

## Concept

A transaction system without explicit reversal tracking treats credits, refunds, and adjustments as separate operations, forcing analysts to reconstruct intent from raw accounting rows. The cleaner approach is to model reversals as first-class entities: each reversal transaction explicitly references its originating transaction, includes a reversal reason, and uses signed amounts or status flags to prevent double-counting.

This matters because financial reporting, reconciliation, and audit trails collapse without it. If a user refunds $500 and you only see two rows (+$500, -$500), you've lost the causal link—was it a refund, a correction, or fraud? When stakes are high (revenue recognition, chargeback analysis, tax compliance), the difference between "I don't know why the money moved" and "I can trace the original order and the reversal reason" is everything.

Without explicit reversal modeling, your fact table becomes fragile. Analysts either double-count (summing both original and reversal), miss reversals entirely (filtering to "completed" only), or build brittle filters that break when new reversal types appear. A well-designed reversal schema makes the relationship between transactions transparent and auditable.

## Practice

**Problem:** You inherit a job_postings_fact table that tracks job postings, but the business now needs to record when job postings are closed early or reposted (which triggers refunds to employers). You must extend the schema so that analysts can calculate net active postings and refund totals without ambiguity.

```sql
-- Extended schema with reversals modeled explicitly
CREATE TABLE job_postings_fact (
  job_posting_id BIGINT PRIMARY KEY,
  job_id BIGINT,
  job_title_short VARCHAR,
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR,
  posting_amount DECIMAL(10,2),  -- revenue recognized for this posting
  posting_status VARCHAR,  -- 'active', 'closed', 'refunded'
  original_job_posting_id BIGINT,  -- NULL if this is not a reversal
  reversal_reason VARCHAR,  -- 'early_closure', 'repost', 'duplicate', NULL if not a reversal
  reversal_date DATE,  -- NULL if not a reversal
  is_reversal BOOLEAN,  -- convenience flag
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  FOREIGN KEY (original_job_posting_id) REFERENCES job_postings_fact(job_posting_id)
);

-- Query: net active postings and refunds by month
SELECT
  DATE_TRUNC('month', job_posted_date) AS month,
  SUM(CASE WHEN NOT is_reversal THEN posting_amount ELSE 0 END) AS gross_postings,
  SUM(CASE WHEN is_reversal THEN posting_amount ELSE 0 END) AS refunds,
  SUM(posting_amount) AS net_revenue,
  COUNT(CASE WHEN NOT is_reversal THEN 1 END) AS active_postings_count,
  COUNT(CASE WHEN is_reversal THEN 1 END) AS reversal_count,
  COUNT(DISTINCT CASE WHEN is_reversal THEN original_job_posting_id END) AS unique_postings_reversed
FROM job_postings_fact
GROUP BY DATE_TRUNC('month', job_posted_date)
ORDER BY month DESC;
```

## Notes

- **Signed amounts vs. status flags:** Use `is_reversal` + `posting_amount` (signed) for simplicity, or use `posting_status` to enforce state machines. Both work; pick one and document it. Mixing them invites bugs.

- **Traceability is non-negotiable:** Always store the original transaction ID and reversal reason. Downstream users (finance, legal, support) will ask "why was this refunded?" and you must have the answer without asking engineers.

- **Idempotency and deduplication:** Reversals can themselves be reversed. Plan for a chain: original → reversal → reversal of reversal. Use recursive queries or a transaction_chain_id to track lineage cleanly.

- **Adjacent concern—soft deletes:** Don't delete posting records; use status flags. Reversals and status history are your audit trail. Same principle applies to customer master data, orders, any fact.

- **Watch for: mixing reversal and amendment logic.** A refund is a reversal (new record + FK). An amendment is an UPDATE (same record). These are different workflows; bleaching them together confuses your team and breaks replayability.
