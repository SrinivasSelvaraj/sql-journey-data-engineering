---
date: 2026-12-15
phase: cloud
topic: Serverless vs containers: cost and latency trade-off
---

# Serverless vs containers: cost and latency trade-off

*Cloud platforms and storage*

## Concept

Serverless compute (Lambda, Cloud Functions) charges per invocation and execution time, with cold starts adding 100–1000ms latency. Containers (ECS, GKE) charge for compute units regardless of utilization, but warm instances respond in milliseconds. The trade-off: serverless saves money on intermittent workloads but becomes expensive at scale; containers suit predictable, sustained traffic.

In data engineering, this matters when deciding how to process ad-hoc queries or ETL jobs. A batch job that runs every 6 hours might pay 10× more on serverless if you're spinning up large memory allocations. But a spike-driven workload (e.g., sudden data import) may cost less serverless because you don't pre-provision idle capacity.

Without understanding this trade-off, you'll either over-pay for always-on containers handling bursty work, or watch serverless bills explode when a "simple" aggregation query runs 50,000 times per day.

## Practice

**Problem:** You're running a nightly job that scans `job_postings_fact` to summarize salary statistics by location. It runs once per day for ~2 minutes. Should you use Lambda or a containerized task, and why might the query itself be slow?

```sql
-- Slow query: full table scan without filtering, no index on job_location
SELECT 
  job_location,
  COUNT(*) as posting_count,
  AVG(salary_year_avg) as avg_salary,
  PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY salary_year_avg) as p75_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY job_location
ORDER BY posting_count DESC;

-- Optimized version: partition by date, index on location, reduce data scanned
CREATE INDEX idx_location_date ON job_postings_fact(job_location, job_posted_date);

SELECT 
  job_location,
  COUNT(*) as posting_count,
  AVG(salary_year_avg) as avg_salary,
  PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY salary_year_avg) as p75_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY job_location
ORDER BY posting_count DESC;
```

**Decision:** Use a container with 2–4 reserved instances. Latency is not critical (runs nightly), but Lambda cold start (200ms) + minimal memory overhead still costs ~$0.0015 per run. A $10/month reserved container is cheaper over a year.

## Notes

- **Cold start penalty**: Lambda with 1024 MB memory often takes 500ms+ to initialize; a repeated job doesn't benefit. Containers retain warm state across runs.
- **Query latency vs. compute latency**: Optimize the SQL first (indexes, partition pruning); choose compute *after* confirming query plan. A slow query on fast hardware still costs money.
- **Reserved capacity**: Most cloud platforms offer commitment discounts (1–3 year reservations). Containers benefit more if utilization is predictable; serverless breaks even only on truly sporadic loads (<10% utilization).
- **Concurrency costs**: Running 100 parallel serverless invocations is simpler to scale than managing 100 container replicas, but memory gets expensive fast ($0.0000166 per GB-second adds up). Check your AWS Lambda pricing tier.
- **Adjacent concern**: Spot instances and preemptible VMs lower container cost further but add complexity; worth revisiting when baseline infra is stable.
