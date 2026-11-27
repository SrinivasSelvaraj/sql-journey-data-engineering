---
date: 2026-11-27
phase: sql
topic: Join algorithms: nested loop, hash join, sort-merge mechanics
---

# Join algorithms: nested loop, hash join, sort-merge mechanics

*SQL for analytics and engineering*

## Concept

A join algorithm determines *how* the database physically combines two tables based on a matching condition. The three main strategies—nested loop, hash join, and sort-merge—each have different CPU, memory, and I/O trade-offs. **Nested loop** iterates through every row of the outer table and scans the inner table for matches; it's slow on large datasets but requires minimal memory and works with any join condition. **Hash join** builds an in-memory hash table from the smaller table, then probes it with rows from the larger table; it's fast for equijoins but fails if the hash table doesn't fit in memory. **Sort-merge join** sorts both tables by the join key and walks through them in parallel; it's efficient when data is already sorted or when memory is constrained, and it minimizes random I/O.

Understanding which algorithm the optimizer chooses is critical because a poor choice can turn a millisecond query into a timeout. Query planners use table size, available memory, index availability, and join selectivity to pick the strategy. Without awareness of join mechanics, you might write a query that *should* run fast but instead triggers a Cartesian product, full table scans, or memory spillover to disk.

## Practice

**Problem:** You need to find all job postings from candidates' preferred locations. Write a query that joins `job_postings_fact` to a hypothetical `candidate_preferences(candidate_id, preferred_location)` table. Optimize for the case where there are 1M job postings but only 10K distinct preferred locations.

```sql
SELECT 
    jp.job_id,
    jp.job_title_short,
    jp.salary_year_avg,
    cp.candidate_id
FROM job_postings_fact jp
INNER JOIN candidate_preferences cp
    ON jp.job_location = cp.preferred_location
WHERE jp.job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
ORDER BY jp.salary_year_avg DESC;
```

**Why this works:** The optimizer should choose a hash join by hashing the smaller table (`candidate_preferences` with 10K rows) and probing it with the larger `job_postings_fact` table. The `WHERE` clause filters early to reduce the probe set size. If the query plan shows a nested loop, add an index on `candidate_preferences(preferred_location)` or explicitly hint the join strategy if your database supports it (e.g., `/*+ USE_HASH(jp cp) */` in Oracle).

## Notes

- **Common mistake:** Assuming the optimizer always picks the right algorithm. Always inspect the query plan (`EXPLAIN` or `ANALYZE`) before declaring a query slow—nested loops on 1M × 1M row joins are killers.
- **Memory pressure:** Hash joins fail gracefully in some databases but spill to disk in others; monitor for sorts/spills in execution stats. Sort-merge can be safer under memory constraints.
- **Index interaction:** A clustered index on the join column can influence the optimizer toward nested loop or sort-merge. Hash joins largely ignore indexes since they build their own structure.
- **Equijoin requirement:** Only hash and sort-merge work with true equijoins (`=`). Range joins (`<`, `>`) or complex conditions force nested loop, which is often painfully slow.
- **Related concepts:** Revisit selectivity estimation, cardinality (how many rows pass the join), and the distinction between logical join order (how you write it) and physical join order (how the optimizer executes it).
