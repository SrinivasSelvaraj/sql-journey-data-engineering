---
date: 2026-12-30
phase: modelling
topic: Data vault: hubs, links, satellites for agile warehousing
---

# Data vault: hubs, links, satellites for agile warehousing

*Data modelling and warehousing*

## Concept

Data Vault is a database design methodology that organizes raw data into three stable, reusable components: **hubs** (business keys), **links** (relationships), and **satellites** (descriptive attributes). Unlike star schemas that denormalize for query speed, Data Vault normalizes for *agility*—new data sources and attributes can be added without redesigning existing tables. This matters because requirements always change: a job posting gains a new salary field, a location attribute gets deprecated, a new data source arrives. Without this structure, you redesign tables frequently, break downstream queries, and your warehouse becomes a bottleneck you personally have to manage.

The core principle is **separation of concerns**: hubs hold immutable business identifiers, links capture relationships that may change interpretation, and satellites hold slowly-changing descriptive data. This design survives schema evolution because satellites are added, never modified. Teams query it successfully because hub and link keys are stable anchors—everyone knows what `job_posting_hub_key` means and trusts it won't disappear next month.

## Practice

**Problem:** The `job_postings_fact` table mixes business keys, relationships, and attributes. When a new data source arrives with job_posting descriptions and seniority levels, you must alter the table or build another one. Meanwhile, existing queries that read this table may break or become ambiguous. How do you structure this to absorb new attributes without schema redesign?

```sql
-- HUB: Immutable business keys
CREATE TABLE job_posting_hub (
    job_posting_hub_key INT PRIMARY KEY,
    job_id VARCHAR(100) UNIQUE NOT NULL,
    load_date DATE NOT NULL,
    record_source VARCHAR(50) NOT NULL
);

-- LINK: Relationships (job posted in a location)
CREATE TABLE job_posting_location_link (
    job_posting_location_link_key INT PRIMARY KEY,
    job_posting_hub_key INT NOT NULL,
    location_hub_key INT NOT NULL,  -- references location_hub
    link_start_date DATE NOT NULL,
    record_source VARCHAR(50) NOT NULL,
    FOREIGN KEY (job_posting_hub_key) REFERENCES job_posting_hub
);

-- SATELLITE: Descriptive attributes (can grow without altering hub/link)
CREATE TABLE job_posting_details_sat (
    job_posting_sat_key INT PRIMARY KEY,
    job_posting_hub_key INT NOT NULL,
    job_title_short VARCHAR(255),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    effective_from DATE NOT NULL,
    effective_to DATE NOT NULL,
    is_current BOOLEAN,
    load_date DATE NOT NULL,
    record_source VARCHAR(50) NOT NULL,
    FOREIGN KEY (job_posting_hub_key) REFERENCES job_posting_hub
);

-- When new attributes arrive (description, seniority_level):
-- Add a NEW satellite, don't alter existing tables
CREATE TABLE job_posting_extended_sat (
    job_posting_sat_key INT PRIMARY KEY,
    job_posting_hub_key INT NOT NULL,
    job_description TEXT,
    seniority_level VARCHAR(50),
    effective_from DATE NOT NULL,
    effective_to DATE NOT NULL,
    is_current BOOLEAN,
    load_date DATE NOT NULL,
    record_source VARCHAR(50) NOT NULL,
    FOREIGN KEY (job_posting_hub_key) REFERENCES job_posting_hub
);
```

## Notes

- **Hub keys are surrogate, business keys are natural**: Store `job_id` as the natural key in the hub; use `job_posting_hub_key` as a foreign key in links and satellites. This decouples internal ID schemes from your warehouse structure.
- **Satellites track valid-time and load-time**: `effective_from` and `effective_to` capture when an attribute was true in the business; `load_date` and `record_source` track lineage. This supports both slowly-changing dimensions and audit trails.
- **Links capture relationships as they evolve**: If a job posting can move locations or be associated with new teams, the link table grows rows; hubs and satellites remain stable. Avoid over-linking—only link when the relationship itself carries meaning or changes.
- **Bridges to other schemas**: Data Vault plays well with dimensional models downstream (hubs → dimensions, satellites → fact attributes) and event-streaming architectures (satellites naturally support time-series updates without bulk rewrites).
- **Revisit: scalability trade-off**: Data Vault adds query complexity (more joins) and storage (many small tables). For truly massive warehouses or query-heavy teams, hybrid approaches layer a star schema *on top* of your Data Vault layer for end-user consumption.
