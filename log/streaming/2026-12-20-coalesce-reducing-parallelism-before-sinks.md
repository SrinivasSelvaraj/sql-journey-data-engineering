---
date: 2026-12-20
phase: streaming
topic: Coalesce: reducing parallelism before sinks
---

# Coalesce: reducing parallelism before sinks

*Streaming and distributed processing*

## Concept

Coalesce reduces the number of partitions in a distributed dataset before writing to a sink (file, database, or message queue). Without it, a 200-partition RDD or DataFrame will spawn 200 separate output files, overwhelming storage systems and making downstream consumption brittle. In streaming contexts, excessive partitions amplify the cost per micro-batch write operation and create coordination overhead.

Coalesce is *reshuffling* — it's expensive. Only use it immediately before a sink when the write bottleneck is real (many tiny files, slow connection to warehouse). Don't coalesce during transformation chains; it kills parallelism where it matters. The rule: coalesce as late as possible, never in the middle of your DAG.

Without coalesce, you'll see symptom clusters: metadata explosion in object storage, slow catalog queries, failed writes due to file descriptor limits, or tiny Parquet files that query engines choke on during planning. Streaming jobs that coalesce to 1 partition become a single-threaded bottleneck and lose fault tolerance.

## Practice

**Problem:** A streaming job ingests job postings from Kafka, aggregates salary by location and job title, and writes hourly snapshots to S3. Without intervention, 128 Kafka partitions produce 128 Parquet files per hour, fragmenting the data lake. After 24 hours, you have 3,072 files in one location partition—queries slow, compaction fails.

```sql
-- Pseudo-code for Spark Structured Streaming
df_aggregated = (
  spark.readStream
    .format("kafka")
    .option("subscribe", "job_postings")
    .load()
    .select(from_json(col("value"), schema).alias("data"))
    .select("data.*")
    .groupBy(
      window(col("job_posted_date"), "1 hour"),
      col("job_location"),
      col("job_title_short")
    )
    .agg(
      avg(col("salary_year_avg")).alias("avg_salary"),
      count("*").alias("posting_count")
    )
)

-- Coalesce to 4 writers (not 1—preserve some parallelism for fault tolerance)
df_aggregated \
  .coalesce(4) \
  .writeStream \
  .format("parquet") \
  .option("path", "s3://lake/job_postings_agg/") \
  .option("checkpointLocation", "s3://lake/checkpoints/job_agg") \
  .partitionBy("window") \
  .start()
```

## Notes

- **Coalesce vs. Repartition:** coalesce avoids full shuffle by merging adjacent partitions; repartition causes full shuffle. Use coalesce when reducing partitions, repartition only when you need a specific key-based layout.
- **Avoid coalesce(1) in streaming:** single partition = single executor writes all data = no parallelism, no recovery if that executor fails. Aim for 2–8 depending on sink throughput.
- **Adjacent: bucketing and partitioning:** bucket your table schema at creation time if you know the write pattern; don't rely on coalesce as a persistent tuning knob.
- **Monitor file sizes:** coalesce to a partition count where avg file size is 128–256 MB (Parquet); too small and query engines waste time opening files, too large and memory pressure on readers spikes.
- **Revisit after profiling:** coalesce is a symptom fix. If your sink is still slow after coalescing to 4, investigate write throughput, network bandwidth, or sink credentials—the problem is upstream.
