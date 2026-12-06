---
date: 2026-12-06
phase: modelling
topic: Profitability dimensions: cost allocation and GL coding
---

# Profitability dimensions: cost allocation and GL coding

*Data modelling and warehousing*

## Concept

Profitability dimensions track *how* costs are incurred and *where* they appear in financial reporting. Cost allocation maps operational expenses (salaries, infrastructure, vendor fees) to business dimensions (products, customers, regions, cost centers) using GL (General Ledger) codes as the bridge. Without this, finance can record a $500k data team expense but cannot answer whether it benefits the subscription product or the enterprise product more—or whether it should be capitalized as infrastructure vs. expensed immediately.

The schema must separate the *operational fact* (what happened, when, how much) from the *accounting classification* (which GL code, which profit center, which allocation rule applies). This matters acutely when multiple business units share resources: a cloud bill is real, but should it be split 60/40 between teams, or allocated by usage, or charged back monthly? The GL code is the single source of truth; queries built on it remain valid even when allocation rules change.

Without deliberate design, teams either hardcode allocation logic into ETL (brittle and opaque) or leave it to ad-hoc reporting (inconsistent across P&L statements). A dimension table linking transaction codes to GL codes, cost centers, and allocation methods prevents both.

## Practice

**Problem:** You need to calculate monthly profitability by job posting category (remote vs. on-site). Your `job_postings_fact` has salary costs, but you don't know which GL code bucket each salary belongs to or how to split shared recruiting overhead. Build a schema that lets anyone query "total cost of hire by remote status" without asking finance.

```sql
-- Create GL code dimension
CREATE TABLE gl_codes_dim (
  gl_code_id INT PRIMARY KEY,
  gl_code VARCHAR(20) UNIQUE,
  account_name VARCHAR(100),
  account_type VARCHAR(50), -- 'COGS', 'OpEx', 'CapEx'
  cost_center_code VARCHAR(20),
  profit_center VARCHAR(50)
);

-- Create allocation rule dimension
CREATE TABLE cost_allocation_dim (
  allocation_id INT PRIMARY KEY,
  gl_code_id INT REFERENCES gl_codes_dim,
  allocation_basis VARCHAR(50), -- 'headcount', 'revenue', 'usage', 'fixed'
  allocation_pct DECIMAL(5,2),
  job_work_from_home BOOLEAN, -- NULL means applies to all
  effective_date DATE,
  valid_to DATE
);

-- Bridge fact to GL
CREATE TABLE job_postings_fact_with_costs (
  job_id INT,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(100),
  gl_code_id INT REFERENCES gl_codes_dim,
  allocated_salary DECIMAL(10,2),
  FOREIGN KEY (gl_code_id) REFERENCES gl_codes_dim(gl_code_id)
);

-- Query: profitability by remote status
SELECT
  j.job_work_from_home,
  g.profit_center,
  SUM(j.allocated_salary) AS total_allocated_cost,
  COUNT(DISTINCT j.job_id) AS job_count
FROM job_postings_fact_with_costs j
JOIN gl_codes_dim g ON j.gl_code_id = g.gl_code_id
WHERE j.job_posted_date >= '2024-01-01'
GROUP BY j.job_work_from_home, g.profit_center
ORDER BY j.job_work_from_home, g.profit_center;
```

## Notes

- **Avoid:** Embedding GL codes or allocation percentages as hardcoded constants in ETL pipelines. Use dimension tables so changes to accounting policy don't require code redeploy.
- **Timing matters:** Allocations are often retroactive or change mid-month. Store `effective_date` and `valid_to` on allocation rules; use SCD Type 2 if audit trails are required.
- **Connects to:** revenue recognition (which GL code gets paired with which revenue line?), cost center budgeting, chargeback models, and variance analysis in finance reconciliation.
- **Common trap:** Confusing GL codes (accounting buckets) with cost centers (organizational units). A single GL code can span multiple cost centers; a single cost center may feed multiple GL codes. Use both dimensions.
- **Revisit:** How to handle shared costs (e.g., rent, platform fees) when allocation rules shift. Consider storing the *raw* cost and the *allocation rules separately*, not pre-allocated amounts, so historical queries remain reproducible.
