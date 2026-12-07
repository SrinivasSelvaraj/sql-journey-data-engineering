---
date: 2026-12-07
phase: pipelines
topic: DAG design patterns: fan-out, fan-in, map-reduce
---

# DAG design patterns: fan-out, fan-in, map-reduce

*Pipelines and orchestration*

## Concept

Fan-out/fan-in and map-reduce patterns solve the core problem of parallelizing work and then safely aggregating results in DAGs. **Fan-out** splits a single upstream task into many parallel downstream tasks (one per partition, file, or entity); **fan-in** collects those parallel results back into a single consolidated output. Map-reduce is the same concept applied to distributed computation: map tasks run independently on data shards, then reduce tasks merge their outputs. Without these patterns, you either serialize work (losing parallelism) or write brittle joins that assume all upstream tasks completed (risking silent partial failures).

The pattern matters most when your DAG must process millions of records, generate reports per region/cohort/date, or fan out to multiple APIs/ML models. It fails silently when: an intermediate fan-out task drops records without logging, a fan-in aggregation doesn't validate that all parallel branches succeeded, or the reduce logic is non-idempotent and re-runs corrupt the final state.

## Practice

**Problem:** You have a `job_postings_fact` table with 2M rows spanning 5 years and 50 countries. Build a DAG that:
1. Fan-out: generate a separate salary summary report per country per year (250 artifacts)
2. Fan-in: merge all summaries into a global annual benchmark
3. Fail loudly if any country-year shard is missing

```sql
-- Fan-out: Generate per-country-year summaries
CREATE TABLE job_salary_summary_sharded AS
SELECT 
  job_location,
  EXTRACT(YEAR FROM job_posted_date) AS year,
  COUNT(*) AS job_count,
  AVG(salary_year_avg) AS avg_salary,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) AS median_salary,
  CURRENT_TIMESTAMP() AS computed_at
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
GROUP BY job_location, EXTRACT(YEAR FROM job_posted_date);

-- Checkpoint: Verify all 250 shards exist
SELECT job_location, year, COUNT(*) as shard_count
FROM job_salary_summary_sharded
GROUP BY job_location, year
HAVING COUNT(*) != 1
-- This should return 0 rows; if not, fail the DAG

-- Fan-in: Merge shards into global benchmark with validation
CREATE TABLE job_salary_benchmark AS
SELECT 
  year,
  COUNT(DISTINCT job_location) AS countries_included,
  AVG(avg_salary) AS global_avg_salary,
  MIN(median_salary) AS min_country_median,
  MAX(median_salary) AS max_country_median,
  SUM(job_count) AS total_postings,
  CURRENT_TIMESTAMP() AS computed_at
FROM job_salary_summary_sharded
GROUP BY year;

-- Validation: Assert row count matches expected years
ASSERT (SELECT COUNT(*) FROM job_salary_benchmark) >= 5
  AS 'Global benchmark missing years — fan-in incomplete';
```

## Notes

- **Idempotence trap:** Use `CREATE TABLE AS` or `INSERT OVERWRITE` with partition/date keys so re-runs don't duplicate aggregates; never `INSERT INTO` without truncate-first logic.
- **Hidden data loss:** Fan-out tasks that skip bad records without logging (`WHERE salary_year_avg IS NOT NULL`) can silently lose entire shards; always log row counts and checksums pre/post-transform.
- **Fan-in validation:** A missing shard is worse than a failed DAG—add explicit cardinality checks (e.g., assert 250 shards exist) before the reduce step so errors surface immediately, not downstream.
- **Connects to:** branching/retries (Airflow sensor tasks), idempotent design (task retries must not double-count), and observability (metric logging per shard for debugging skew or hangs).
- **Revisit:** Test fan-out degeneracy (what if only 10 shards succeed?) and fan-in scalability (tree-reduce vs. flat reduce for 10K+ shards to avoid shuffle bottlenecks).
