---
date: 2026-11-27
phase: sql
topic: Predicate pushdown and partition pruning in distributed queries
---

# Predicate pushdown and partition pruning in distributed queries

*SQL for analytics and engineering*

## Concept

**Predicate pushdown** means moving filter conditions (WHERE clauses) as far down the query plan as possible—ideally to the table scan or join phase—so that irrelevant rows are eliminated before expensive operations like aggregations or joins. Without pushdown, the engine reads and processes millions of rows only to discard most of them later.

**Partition pruning** is predicate pushdown applied specifically to partitioned tables. When a table is partitioned by date, region, or another column, the engine can skip entire partitions based on filter conditions. For example, filtering for `job_posted_date >= '2024-01-01'` on a table partitioned by month automatically skips 2023 partitions without scanning them. This reduces I/O and query time dramatically.

Both are critical in analytics because unoptimized queries hit storage layer limits, slow scans, and waste compute. Query planners don't always push down automatically—especially across joins, subqueries, or when filters are applied after GROUP BY. Writing SQL that *enables* pushdown (filtering early, using partition-aware column references, avoiding function wrapping of partition keys) is a core skill for interview-level performance reasoning.

## Practice

**Problem:** You have a `job_postings_fact` table partitioned by `job_posted_date` (monthly). Write a query to find the average salary by job title for data engineer roles posted in the last 90 days, working from home. The naive approach applies filters late; write the optimized version that pushes predicates down.

```sql
-- Naive (filters after aggregation, doesn't prune partitions early):
SELECT 
  job_title_short,
  AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
GROUP BY job_title_short
HAVING job_work_from_home = TRUE 
  AND job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY;

-- Optimized (filters early, partition-pruning-friendly):
SELECT 
  job_title_short,
  AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
  AND job_work_from_home = TRUE
  AND job_title_short = 'Data Engineer'
GROUP BY job_title_short;
```

The optimized version filters on the partition key (`job_posted_date`) before aggregation, allowing the engine to skip 9+ months of partitions. It also moves the title filter to WHERE (not HAVING), enabling index/partition-aware optimization.

## Notes

- **Don't wrap partition keys in functions:** `WHERE YEAR(job_posted_date) = 2024` blocks partition pruning; use `WHERE job_posted_date >= '2024-01-01' AND job_posted_date < '2025-01-01'` instead.
- **Filter early in the WHERE clause, not in HAVING or subquery SELECT lists:** HAVING and outer-query filters are applied after GROUP BY or joins, too late to prune.
- **Partition pruning only works on partition columns:** Know your table's partitioning scheme. If not partitioned by a column you're filtering, you won't see pruning benefits, only predicate pushdown.
- **Pushdown interacts with joins:** In `JOIN` conditions, only filters on the driving table's partition key usually push down; other join predicates may execute later. Rewrite to filter the smaller table in WHERE before the join.
- **Monitor with EXPLAIN/query plans:** Always run `EXPLAIN` to confirm predicates are applied at scan time (marked as "Filter" at the TableScan node) and not higher in the tree.
