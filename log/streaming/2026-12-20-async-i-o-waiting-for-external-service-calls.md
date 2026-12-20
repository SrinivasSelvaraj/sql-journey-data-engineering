---
date: 2026-12-20
phase: streaming
topic: Async I/O: waiting for external service calls
---

# Async I/O: waiting for external service calls

*Streaming and distributed processing*

## Concept

Async I/O allows your streaming pipeline to issue multiple external service calls (API enrichment, database lookups, ML inference) without blocking the entire stream. Instead of waiting for one response before processing the next event, you fire requests and collect responses as they arrive, multiplexing I/O across many in-flight requests. This is critical in streaming because events arrive continuously—if each enrichment call blocks for 500ms, you'll quickly fall behind and exhaust memory buffering unanswered events.

Without async I/O, a single slow external service becomes your bottleneck. Imagine enriching job postings with salary verification from an external API: if that API takes 1 second per request and events arrive every 100ms, you must either drop events (data loss) or buffer them indefinitely (memory explosion). Async I/O solves this by keeping N requests in flight simultaneously, so latency no longer dictates throughput.

The pattern typically involves callback systems, futures, or async/await syntax (Kafka Streams with async processors, Flink AsyncFunction, Spark Streaming with Future pooling). The key trade-off is complexity: you must handle out-of-order completion, timeouts, partial failures, and state management across asynchronous boundaries.

## Practice

**Problem:** You have a stream of job postings arriving in real time. For each posting, you need to call an external salary verification service (`verify_salary(job_id, salary)`) that returns `is_valid BOOLEAN` and `market_rate DECIMAL`. The service has 500ms p99 latency. Your stream receives 100 events/second. Without async I/O, you'd process only 2 postings/second (1 / 0.5s).

**Solution (Flink-style pseudocode in SQL thinking):**

```sql
-- Pseudo: conceptual structure; actual implementation in Java/Scala
-- Kafka topic: job_postings (job_id, job_title_short, salary_year_avg, job_location, event_time)
-- External service: verify_salary_api(job_id, salary) → {is_valid, market_rate}

-- Use AsyncFunction to issue up to 20 concurrent requests
SELECT 
  jp.job_id,
  jp.job_title_short,
  jp.salary_year_avg,
  jp.job_location,
  sv.is_valid,
  sv.market_rate,
  CASE 
    WHEN sv.market_rate > jp.salary_year_avg * 1.2 THEN 'above_market'
    WHEN sv.market_rate < jp.salary_year_avg * 0.8 THEN 'below_market'
    ELSE 'competitive'
  END AS salary_positioning,
  jp.event_time
FROM job_postings jp
LEFT JOIN LATERAL TABLE(
  ASYNC(
    external_call('verify_salary_api', jp.job_id, jp.salary_year_avg),
    timeout = 2000,  -- ms
    capacity = 20    -- concurrent requests
  )
) AS sv
  ON TRUE
WHERE sv.is_valid = TRUE;
```

Key implementation details: set timeout to 2–3× expected latency to account for jitter; tune capacity (parallelism) based on external service limits; use a timeout handler to either drop, retry, or emit sentinel values for failed calls.

## Notes

- **Mistake: synchronous loops in async context** — wrapping blocking calls in async/await without actual concurrency defeats the purpose; ensure your HTTP client, database driver, or gRPC stub supports true non-blocking I/O.
- **Mistake: unbounded request buffer** — setting capacity too high will exhaust memory and shift the bottleneck; tune based on service SLA and downstream processing capacity.
- **Backpressure and flow control** — async I/O interacts tightly with stream backpressure; if requests queue faster than the external service processes them, you must slow the source or risk memory blowout.
- **Out-of-order completion and state consistency** — responses arrive in a different order than requests; use correlation IDs and local state stores to match responses to their original events, especially critical in windowed aggregations.
- **Adjacent: late-arriving data, session windows, and idempotency** — when enrichment is async, late events and retries become more likely; ensure your sink can handle duplicate-key inserts (e.g., upsert mode) and your enrichment cache doesn't become stale.
