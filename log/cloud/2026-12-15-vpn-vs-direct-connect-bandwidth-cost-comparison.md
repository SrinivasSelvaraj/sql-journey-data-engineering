---
date: 2026-12-15
phase: cloud
topic: VPN vs direct connect: bandwidth cost comparison
---

# VPN vs direct connect: bandwidth cost comparison

*Cloud platforms and storage*

## Concept

VPN and Direct Connect represent two different pathways for moving data between your on-premises infrastructure and cloud platforms (AWS, GCP, Azure). **VPN** routes traffic over the public internet through encrypted tunnels—cheaper upfront but bandwidth costs scale with data volume. **Direct Connect** (or equivalent services like Google Cloud Interconnect) establishes a dedicated physical or logical connection—higher setup cost but lower per-GB egress rates, predictable pricing, and dramatically faster throughput for consistent high-volume transfers.

The choice matters most when you're regularly transferring large datasets, running real-time replication, or performing frequent ETL jobs between on-prem data warehouses and cloud analytics platforms. Without understanding these costs, a "simple" daily job pulling 500 GB of logs via VPN could quietly cost thousands in bandwidth charges, while the same workload over Direct Connect might be pennies per day. Query slowness often masks billing surprises: a slow cloud-to-on-prem join isn't just slow—it's accumulating transfer costs minute by minute.

## Practice

**Problem:** You have a job that runs every 6 hours, joining `job_postings_fact` (stored on-premises) with salary benchmarks in your cloud data warehouse. The join pulls 2 GB of job posting records per run. Using VPN at $0.09/GB egress, you're spending ~$1.44 per run. Your manager asks: how much would Direct Connect save?

```sql
-- Calculate monthly cost comparison
-- Assumptions: 2 GB per run, 4 runs/day, 30 days/month

WITH cost_analysis AS (
  SELECT
    'VPN' AS connection_type,
    2 AS gb_per_run,
    4 AS runs_per_day,
    30 AS days_per_month,
    0.09 AS cost_per_gb,
    1000 AS monthly_setup_cost
  UNION ALL
  SELECT
    'Direct Connect',
    2,
    4,
    30,
    0.02,  -- Direct Connect egress rate
    2000   -- Higher setup but amortized
)
SELECT
  connection_type,
  (gb_per_run * runs_per_day * days_per_month) AS total_gb_monthly,
  (gb_per_run * runs_per_day * days_per_month * cost_per_gb) AS transfer_cost,
  monthly_setup_cost,
  (gb_per_run * runs_per_day * days_per_month * cost_per_gb + monthly_setup_cost) AS total_monthly_cost
FROM cost_analysis
ORDER BY total_monthly_cost;

-- VPN: 240 GB × $0.09 = $21.60 + $1,000 setup = ~$1,021.60/month
-- Direct Connect: 240 GB × $0.02 = $4.80 + $2,000 setup = ~$2,004.80/month
-- Direct Connect breaks even after ~18 months; invest if multi-year commitment exists
```

## Notes

- **Don't conflate latency with cost**: a VPN might be fast enough for your query, but bandwidth charges compound silently over months—audit `INFORMATION_SCHEMA.JOB_EXECUTIONS` and correlate data transferred to your bill.
- **Data gravity matters**: if you're doing 90% reads from cloud and 10% writes back on-prem, Direct Connect still justifies itself only at scale (1+ TB/day); smaller orgs stay on VPN.
- **Adjacent consideration**: regional endpoints (querying from a data center geographically closer to cloud) can reduce transfer volumes without changing connection type.
- **Watch out for**: hidden egress charges on intermediate services (NAT gateways, load balancers, cross-region replication) that VPN cost calculators don't surface; always verify your cloud bill matches your data flow model.
- **Revisit when**: your workload grows beyond 500 GB/day, or when you add real-time streaming (Kafka, Kinesis) where VPN latency + jitter becomes intolerable—that's the inflection point to push for Direct Connect ROI to leadership.
