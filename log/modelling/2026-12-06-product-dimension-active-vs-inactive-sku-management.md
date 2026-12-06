---
date: 2026-12-06
phase: modelling
topic: Product dimension: active vs inactive SKU management
---

# Product dimension: active vs inactive SKU management

*Data modelling and warehousing*

## Concept

A product dimension tracks SKU (stock keeping unit) lifecycle states—active products available for sale versus inactive ones removed from catalog, discontinued, or archived. Without explicit active/inactive flagging, queries become ambiguous: does a missing sale mean the product wasn't popular, or was it simply delisted? This matters because operational reporting, inventory systems, and financial forecasting all depend on knowing *when* a product stopped being sellable.

The active indicator typically combines multiple signals: end-of-life date, discontinuation flag, warehouse status, or business rules (e.g., "products with zero sales in 90 days are marked inactive"). Without this, analytics teams either duplicate logic across queries or misinterpret historical data. A product dimension should be a single source of truth; ambiguity forces people to ask you what `is_active` actually means.

Proper design includes: a boolean or status code column, an effective date range (when did it become active/inactive), and documentation of the business rule. This decouples product lifecycle management from fact table queries—you don't need to filter by date ranges in every analysis.

## Practice

**Problem:** You need to report on job postings by location, but some job postings are withdrawn or expired after posting. You want analysts to see only *active* postings in a standard report without having to know the internal withdrawal rules.

```sql
-- Poor: Ambiguous, forces logic into every query
SELECT job_location, COUNT(*) as posting_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY job_location;

-- Better: Extend to a dimension with explicit active state
-- Assume: job_postings_dim(job_id, job_title_short, job_location, is_active, effective_date, end_date)
SELECT d.job_location, COUNT(f.job_id) as active_posting_count
FROM job_postings_fact f
INNER JOIN job_postings_dim d ON f.job_id = d.job_id
WHERE d.is_active = TRUE
  AND f.job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY d.job_location;
```

## Notes

- **Don't use NULL for inactive:** Use an explicit boolean or status code (ACTIVE/INACTIVE/ARCHIVED). NULL is ambiguous—does it mean unknown, deleted, or not yet set?
- **SCD Type 2 matters:** If a product can toggle active/inactive multiple times, use slowly changing dimensions (versioning with effective_from/effective_to dates) so historical queries remain reproducible.
- **Fact table foreign keys don't cascade:** If you delete inactive products from the dimension, fact records become orphaned. Keep dimension rows even after deactivation; just mark `is_active = FALSE`.
- **Adjacent: data lineage & metadata:** The business rule defining "active" must live in a metadata layer or documentation, not scattered in queries. Connect your dimension to a business glossary.
- **Revisit: grain and fanout:** Ensure your dimension's grain matches your fact table. If one fact row can reference multiple product versions (e.g., multi-location inventory), confirm your join logic handles that correctly.
