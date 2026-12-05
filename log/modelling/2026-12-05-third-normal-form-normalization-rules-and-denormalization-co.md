---
date: 2026-12-05
phase: modelling
topic: Third normal form: normalization rules and denormalization costs
---

# Third normal form: normalization rules and denormalization costs

*Data modelling and warehousing*

## Concept

Third normal form (3NF) eliminates transitive dependencies: non-key columns must depend on the primary key *and nothing else*. If column A depends on column B, and B depends on the primary key, you have a transitive dependency and a violation. This matters because redundant data creates update anomalies—change a value in one place and miss it elsewhere, leaving your warehouse inconsistent. Without 3NF, your team will see contradictory facts in the same table and lose trust in the data. The cost is storage bloat, slow writes during fact inserts, and maintenance bugs that surface months later during a recount.

Denormalization—deliberately storing redundant data—trades storage and write speed for query simplicity. In data warehouses, this is often worth it: you normalize source systems (OLTP) to 3NF or higher, then strategically denormalize into star schemas for analytics. The key is *intentionality*: document why denormalization exists, measure the query speedup, and own the cost of keeping denormalized columns in sync.

## Practice

**Problem:** Your `job_postings_fact` table stores `job_location` as free text. Over time, you notice the same location appears as "New York, NY", "New York", "NYC", and "new york". Queries group by location inconsistently. When HR corrects a location, you must update multiple rows. This is a 3NF violation: `job_location` does not depend solely on `job_id`; it depends on a geographic entity that should exist independently.

**Solution:** Extract location into a dimension and reference it by key.

```sql
CREATE TABLE dim_location (
  location_id INT PRIMARY KEY,
  city VARCHAR(100) NOT NULL,
  state_code VARCHAR(2) NOT NULL,
  country VARCHAR(100) NOT NULL,
  UNIQUE(city, state_code, country)
);

CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  location_id INT NOT NULL,
  FOREIGN KEY(location_id) REFERENCES dim_location(location_id)
);

-- Now a corrected location updates once and propagates to all queries
UPDATE dim_location SET city = 'New York' WHERE location_id = 42;
```

## Notes

- **Mistake: Normalizing too early in design.** Start with a denormalized model that makes sense to your users, then normalize only the parts causing maintenance pain. Over-normalization fragments logical concepts across too many joins.
- **Star schema is denormalized by design.** Facts reference dimension keys, dimensions store attributes redundantly. This is acceptable because dimensions change rarely and fact inserts stay fast.
- **Revisit: BCNF (Boyce–Codd NF).** A stricter form than 3NF that handles edge cases with composite keys; most 3NF schemas are already BCNF, but know the distinction.
- **Watch the cost of denormalization.** Every time you store `job_title` alongside `job_title_short`, you own two write paths. If they diverge, debugging is painful. Document the reason in a schema comment.
- **Dimension stability matters.** Denormalize dimensions (location, job_title) in your fact table if they rarely change. Never denormalize fast-moving measures or facts that could be corrected retroactively.
