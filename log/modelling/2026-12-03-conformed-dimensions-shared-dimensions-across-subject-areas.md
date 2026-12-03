---
date: 2026-12-03
phase: modelling
topic: Conformed dimensions: shared dimensions across subject areas
---

# Conformed dimensions: shared dimensions across subject areas

*Data modelling and warehousing*

## Concept

A conformed dimension is a dimension table that is shared and reused across multiple fact tables in a data warehouse. It ensures that the same business entity (like `date`, `location`, or `employee`) is described consistently everywhere it appears, using identical keys and attributes. Without conformed dimensions, you end up with duplicate, conflicting definitions—one fact table might join to a `location` table with city-level granularity while another uses a different `location` table with country-level granularity, making cross-subject analysis impossible and forcing users to ask you which one to trust.

The payoff is high: once you establish a conformed `date_dim` or `location_dim`, any new fact table can reuse it immediately. Users see the same meaning for "region" or "fiscal quarter" everywhere, and simple joins across HR, sales, and finance domains become reliable. This scales as your warehouse grows; without conformance, you'll end up maintaining five overlapping employee dimensions instead of one.

## Practice

**Problem:** You have `job_postings_fact` with a `job_location` text field (e.g., "New York, NY"). A second fact table `applications_fact` also stores location as free text. Users can't reliably aggregate or filter by region, and they cannot join facts across tables by location without custom string parsing logic.

**Solution:** Create a conformed `location_dim` once, populate it from both sources, and use surrogate keys in both facts.

```sql
-- Create the conformed dimension
CREATE TABLE location_dim (
  location_key INT PRIMARY KEY,
  location_id STRING UNIQUE,  -- natural key: "new-york-ny"
  city STRING,
  state STRING,
  country STRING,
  region STRING,
  created_date DATE
);

INSERT INTO location_dim VALUES
  (1, 'new-york-ny', 'New York', 'NY', 'USA', 'Northeast', '2024-01-01'),
  (2, 'san-francisco-ca', 'San Francisco', 'CA', 'USA', 'West', '2024-01-01');

-- Refactor job_postings_fact to use the surrogate key
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short STRING,
  salary_year_avg DECIMAL,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  location_key INT,  -- foreign key to location_dim
  FOREIGN KEY (location_key) REFERENCES location_dim(location_key)
);

-- Now both facts use the same location_dim
SELECT 
  ld.region,
  COUNT(DISTINCT jp.job_id) AS job_count,
  COUNT(DISTINCT a.application_id) AS applications
FROM job_postings_fact jp
JOIN applications_fact a ON jp.job_id = a.job_id
JOIN location_dim ld ON jp.location_key = ld.location_key
GROUP BY ld.region;
```

## Notes

- **Natural vs. surrogate keys:** Conformed dimensions use a natural key (e.g., `location_id = 'new-york-ny'`) for stability and a surrogate key (e.g., `location_key = 1`) for compact foreign keys; both matter for different reasons.
- **SCD strategies:** When locations rename or attributes change, you must decide: slowly changing dimension Type 1 (overwrite), Type 2 (track history with effective dates), or Type 3 (keep one prior version). Without a clear strategy, your historical analyses will become unreliable.
- **Bridges to data governance:** Conformed dimensions formalize business definitions and are the entry point for a metadata catalog; document the lineage and transformations that populate them.
- **Common mistake:** Creating a conformed dimension and then teams still building local dimensions because "our use case is special"—prevent this with naming conventions, documentation, and enforcement at the ingestion layer.
- **Related concepts:** Fact conformance (fact tables sharing the same dimensions), kimball star schema (the classic architecture for conformed dimensions), and dimensional modelling best practices.
