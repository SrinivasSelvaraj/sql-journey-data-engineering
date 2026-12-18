---
date: 2026-12-18
phase: streaming
topic: Rebalancing during scaling: partition reassignment
---

# Rebalancing during scaling: partition reassignment

*Streaming and distributed processing*

## Concept

Partition reassignment is the process of moving partitions from one broker to nodes another during cluster scaling events (adding or removing brokers). In a streaming context, this is critical because data continues flowing while the topology changes—you cannot pause the world. Without proper reassignment, brokers become bottlenecks, some partitions concentrate on fewer nodes, and you lose the parallelism that makes distributed streaming viable.

The challenge is balancing *leadership* (which broker handles reads/writes) and *replica placement* (redundancy across brokers) while maintaining throughput and fault tolerance. A naive reassignment can cause severe latency spikes, rebalance storms, or data loss if replicas are removed before new ones catch up. Tools like Kafka's partition reassignment API or Confluent's auto.include.topics.regex handle this, but understanding the mechanics prevents cascading failures during cluster growth.

Without active reassignment management, you experience uneven load distribution: new brokers sit idle while existing brokers saturate, metadata conflicts occur, and consumer groups may lag indefinitely during the shuffle. In event-driven architectures (order processing, clickstreams), this directly translates to dropped events or delayed decision-making.

## Practice

**Problem:** You're ingesting job postings into Kafka with 3 brokers, partitioned by `job_location`. Traffic doubles overnight; you add 2 new brokers. Without reassignment, all 12 partitions stay on brokers 0–2, so the new brokers receive no traffic. Meanwhile, brokers 0–2 hit 95% CPU. Write a plan to redistribute partitions and verify balanced leadership.

```sql
-- Kafka partition reassignment (pseudo-code for reference)
-- 1. Generate reassignment JSON targeting even distribution
kafka-reassign-partitions.sh \
  --bootstrap-server broker-0:9092 \
  --topics job_postings_fact \
  --brokers 0,1,2,3,4 \
  --generate

-- 2. Apply the reassignment with controlled throttle (100MB/s per broker)
kafka-reassign-partitions.sh \
  --bootstrap-server broker-0:9092 \
  --reassignment-json-file reassign.json \
  --execute \
  --throttle 104857600

-- 3. Monitor progress; verify replica lag stays <1000ms
kafka-reassign-partitions.sh \
  --bootstrap-server broker-0:9092 \
  --reassignment-json-file reassign.json \
  --verify

-- 4. Query broker metrics to confirm balanced leader count
-- (Pseudo-metric: each broker should own ~12/5 ≈ 2–3 leader partitions)
SELECT broker_id, COUNT(*) as leader_partition_count
FROM __consumer_offsets  -- internal topic for validation
GROUP BY broker_id;
```

## Notes

- **Throttling is mandatory.** Unthrottled reassignment saturates network, starving consumer traffic. Start at 50–100 MB/s and monitor end-to-end latency; too low and rebalance takes hours.
- **Replica lag during migration.** Followers lag leaders while catching up. If a broker dies mid-reassignment before its replica is in-sync, you lose committed offsets. Always keep `min.insync.replicas ≥ 2` during scaling.
- **Consumer rebalancing cascades.** When partition leadership moves, consumer groups trigger rebalances; if many groups exist, this amplifies jitter. Stagger reassignments across topic groups to avoid thundering herds.
- **Adjacent: broker storage and ISR (in-sync replicas).** Understand disk I/O bottlenecks; reassignment is I/O-bound, not CPU-bound. ISR shrinks under load—monitor it closely.
- **Revisit: idempotency and exactly-once semantics.** Partition reassignment can replay offsets on certain failures; ensure your consumer logic is idempotent or uses transactional writes to avoid duplicate job postings in the fact table.
