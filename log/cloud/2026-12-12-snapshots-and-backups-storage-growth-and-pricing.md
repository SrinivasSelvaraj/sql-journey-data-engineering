---
date: 2026-12-12
phase: cloud
topic: Snapshots and backups: storage growth and pricing
---

# Snapshots and backups: storage growth and pricing

*Cloud platforms and storage*

## Concept

Snapshots are point-in-time copies of data or infrastructure state; backups are retained copies for recovery. In cloud storage, both grow your bill because you pay per GB stored, often separately from the active data. A snapshot taken daily for 30 days on a 500 GB table costs you storage for all 30 versions, not just one. Without snapshots, you cannot roll back accidental deletes or schema changes; without backups, catastrophic failures or ransomware leave you with nothing. The cost trap: incremental snapshots (storing only changes) *seem* cheaper but still accumulate, and retention policies that never expire become silent budget killers. Pricing often charges snapshot storage at a slight discount to full storage, but it still adds up—especially in highly mutable tables where changes are frequent.

## Practice

**Problem:** You're storing job postings that update daily. Marketing accidentally ran a mass update setting all `salary_year_avg` to NULL for 50,000 rows. You have hourly snapshots retained for 72 hours, but no one noticed until 36 hours later. How do you recover the salary data, and what query would you run to validate the recovery?

```sql
-- Query to identify the last snapshot before the corruption (36 hours ago)
SELECT snapshot_id, snapshot_timestamp, row_count
FROM system.snapshots
WHERE table_name = 'job_postings_fact'
  AND snapshot_timestamp < CURRENT_TIMESTAMP - INTERVAL '36 hours'
ORDER BY snapshot_timestamp DESC
LIMIT 1;

-- Restore salary data from that snapshot
UPDATE job_postings_fact jpf
SET salary_year_avg = recovered.salary_year_avg
FROM job_postings_fact_snapshot_2024_01_15_12_00 recovered
WHERE jpf.job_id = recovered.job_id
  AND jpf.salary_year_avg IS NULL
  AND recovered.salary_year_avg IS NOT NULL;

-- Validate: compare row counts and NULL distribution
SELECT 
  COUNT(*) as total_rows,
  COUNT(CASE WHEN salary_year_avg IS NULL THEN 1 END) as null_salaries
FROM job_postings_fact;
```

## Notes

- **Incremental snapshots hide costs:** They appear cheaper per snapshot but retention × frequency × table size still explodes; audit your actual storage footprint monthly.
- **Snapshot naming and automation:** Undocumented snapshots become invisible debt; use timestamps or versioning schemes and automate cleanup policies (e.g., keep only last 7 days + monthly backups).
- **Compression matters:** Snapshots of large fact tables compress poorly if data is already denormalized; consider whether materialized views or incremental tables are more cost-effective than full snapshots.
- **Connects to:** table partitioning (snapshot only hot partitions), time-travel queries (some platforms like Databricks/Delta Lake offer zero-copy snapshots), and disaster recovery SLAs (RPO/RTO drive retention requirements).
- **Revisit:** Calculate your actual snapshot cost per table and correlate it to query rollback frequency—many teams keep snapshots as insurance that never pays out.
