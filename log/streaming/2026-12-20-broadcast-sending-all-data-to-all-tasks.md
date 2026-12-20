---
date: 2026-12-20
phase: streaming
topic: Broadcast: sending all data to all tasks
---

# Broadcast: sending all data to all tasks

*Streaming and distributed processing*

## Concept

Broadcasting is the technique of replicating a small dataset across all parallel tasks in a distributed computation, so every task has a local copy available without network shuffles. In streaming and batch contexts, this prevents expensive data movement and allows every partition to perform lookups, joins, or enrichments independently. Without broadcast, a task needing data from another partition must pull it over the network—a bottleneck that gets worse as parallelism increases, especially in streaming where latency compounds.

The pattern matters most when joining a large fact table against a small, slowly-changing dimension (like a lookup table of job categories, or salary ranges by region). If you don't broadcast the small table, Spark or Flink will shuffle both sides, wasting I/O and introducing ordering chaos in a stream. With broadcast, the small table is serialized once, sent to every executor, and kept in memory—making the join a local, deterministic operation on each task.

## Practice

**Problem:** You stream job postings in real time and want to enrich each record with a flag indicating whether the salary is "high" (top 25th percentile). You have a precomputed `salary_percentiles` table with one row per job title, holding the p75 salary. Without broadcast, each task re-fetches this tiny table on every stream micro-batch, flooding your metadata store.

```sql
-- Pseudo-code for Spark Streaming with broadcast
val salaryPercentiles = spark.read.table("salary_percentiles")
val broadcastPercentiles = spark.broadcast(salaryPercentiles.collect().toMap)

streamingDF
  .withColumn(
    "is_high_salary",
    col("salary_year_avg") >= 
      broadcastPercentiles.value.get(col("job_title_short"))
  )
  .writeStream
  .table("job_postings_enriched")
  .start()
```

## Notes

- **Size trap:** broadcast only small tables (< 1–2 GB in memory per executor). If you broadcast a 100 GB table, you'll OOM every executor; use a regular join or lookup service instead.
- **Staleness risk:** broadcasted data is static at job start. For slowly-changing dimensions, refresh the broadcast at interval boundaries or use external state stores (Redis, DynamoDB) for truly live lookups.
- **Ordering illusion:** broadcast doesn't solve out-of-order arrival; a stream may process records 10 minutes apart even with perfect joins. Combine broadcast with windowing or deduplication logic.
- **Connects to:** shuffle operations, partitioning strategies, state management in Flink/Spark Streaming, and external dimension serving (lookup tables via API calls).
- **Revisit:** test actual serialization size of your broadcasted object; Java collections and Scala case classes can be deceptively large when cached across 100+ executors.
