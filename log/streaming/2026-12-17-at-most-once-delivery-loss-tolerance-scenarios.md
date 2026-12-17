---
date: 2026-12-17
phase: streaming
topic: At-most-once delivery: loss tolerance scenarios
---

# At-most-once delivery: loss tolerance scenarios

*Streaming and distributed processing*

## Concept

At-most-once delivery means each message is processed zero or one time—never duplicated, but messages may be lost without retry or recovery. This model is appropriate when the cost of reprocessing (duplicates corrupting aggregates, violating uniqueness constraints, or creating billing errors) outweighs the cost of occasional data loss. Typical scenarios include lossy telemetry (metrics that can tolerate a 0.1% gap), clickstream sampling, or best-effort monitoring feeds where a few missed events don't break the system.

The alternative—at-least-once delivery—retries aggressively and can produce duplicates; it's safer for financial transactions but risky for idempotence-unsafe operations. At-most-once shines in high-volume, low-consequence scenarios: losing one log entry among millions is acceptable; losing a payment twice is not.

Without deliberate at-most-once architecture, systems often accrue silent duplicates during network partitions or consumer restarts. At-most-once demands the opposite: acknowledge (commit offset) *before* processing, not after, so a crash means that message is gone forever—the trade-off is explicit and intentional.

## Practice

**Problem:** A streaming job ingests job postings in real time and updates a summary fact table. Post-deduplicate events are acceptable; losing a few postings during a deployment is tolerable. However, if a posting appears twice in the fact table, your salary_year_avg sums will inflate.

**Solution:** Commit the offset *before* inserting, and do not use transactions that rollback on insert failure. This guarantees at-most-once semantics.

```sql
-- Pseudo-code: Kafka consumer pattern for at-most-once
WHILE true DO
  messages = consumer.poll(timeout=5000)
  FOR EACH msg IN messages DO
    INSERT INTO job_postings_fact (
      job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
    ) VALUES (
      msg.job_id, msg.title, msg.salary, msg.remote, msg.posted_date, msg.location
    )
    ON CONFLICT(job_id) DO NOTHING  -- Idempotent: ignore re-inserted IDs
  END FOR
  consumer.commitOffset(messages[-1].offset)  -- Commit AFTER insert; loss on crash
END WHILE
```

The `ON CONFLICT DO NOTHING` provides idempotence *within* a batch; the offset commit *after* processing ensures that if the consumer dies, that batch is skipped forever.

## Notes

- **Offset commit timing is critical:** commit before = at-most-once (lose data on crash), commit after = at-least-once (risk duplicates). Choose consciously.
- **Idempotence is not automatic:** at-most-once only prevents *redelivery*; duplicates from out-of-order arrival or logic bugs still corrupt state. Use natural keys and upserts.
- **Sampling vs. dropping:** at-most-once is not the same as deliberate downsampling. Downsampling is intentional loss; at-most-once is unintentional-but-acceptable loss on failure.
- **Connects to:** exactly-once semantics (via distributed snapshots or idempotent writes), consumer group rebalancing (which can trigger re-reads if offset not committed), and backpressure (at-most-once is easier to implement when you can afford to drop messages).
- **Revisit:** test failure scenarios explicitly—kill your consumer mid-batch and verify messages are truly lost, not duplicated in the target table.
