---
date: 2026-12-12
phase: cloud
topic: Network costs: peering, direct connect, NAT gateway
---

# Network costs: peering, direct connect, NAT gateway

*Cloud platforms and storage*

## Concept

Network data transfer costs dominate cloud bills when data moves across regions, availability zones, or out to the internet. **Peering** (direct VPC-to-VPC connections) and **Direct Connect** (dedicated physical line to AWS) reduce per-GB costs compared to internet gateway egress, which charges $0.02–$0.09/GB depending on volume and destination. **NAT gateways** are stateful proxies that enable private subnets to reach the internet, but they charge per hour and per GB processed—often $0.045/GB—making them expensive for high-throughput workloads like distributed joins across regions or large data exports.

The cost trap emerges when you query across regions without understanding data locality. A job posting analytics pipeline that joins `job_postings_fact` in us-east-1 with a region-specific candidate database in eu-west-1 triggers cross-region data transfer charges. Similarly, exporting query results to S3 in a different region or piping data through a NAT gateway for compliance reasons silently multiplies costs. Without visibility into network paths, a "slow query" is often actually a query blocked by bandwidth limits or throttled by cost-control policies.

## Practice

**Problem:** You run a daily ETL that aggregates job postings from multiple regional data warehouses into a central analytics bucket. The query takes 90 minutes and costs spike on days with high posting volume. You suspect network transfer is the bottleneck.

```sql
-- Anti-pattern: Cross-region join without pushing down filtering
SELECT 
  us.job_id, 
  us.job_title_short, 
  us.salary_year_avg,
  eu.candidate_count
FROM job_postings_fact us
JOIN eu_region.candidate_matches eu ON us.job_id = eu.job_id
WHERE us.job_posted_date = CURRENT_DATE;

-- Better: Filter and aggregate locally, transfer only results
-- (Run this in each region separately, then UNION)
SELECT 
  job_id, 
  job_title_short, 
  salary_year_avg,
  COUNT(*) as match_count
FROM job_postings_fact
WHERE job_posted_date = CURRENT_DATE 
  AND job_work_from_home = true
GROUP BY job_id, job_title_short, salary_year_avg;

-- Then transfer only aggregated rows to central bucket via S3 
-- in same region, or use S3 Transfer Acceleration with VPC endpoint
```

## Notes

- **NAT gateway trap:** Each GB flowing through NAT is metered; for bulk exports or replication, use VPC endpoints (free) or Direct Connect instead.
- **Peering vs. Inter-region VPC:** Peering within a region is cheap (~$0.01/GB); cross-region is 10× more. Always filter and aggregate before moving data across regions.
- **S3 and compute locality:** Keep compute (Redshift, Athena, EC2) and S3 in the same region; cross-region S3 access incurs egress charges even without internet gateway.
- **Query pushdown is network optimization:** Moving WHERE and aggregation to the source database reduces transfer volume more than any network architecture choice.
- **Revisit:** CloudFormation network stack costs, VPC Flow Logs (itself a data transfer logging service), and Reserved Capacity discounts for predictable egress patterns.
