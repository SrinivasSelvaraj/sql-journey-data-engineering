---
date: 2026-12-15
phase: cloud
topic: NAT gateway pricing: expensive compared to NAT instance
---

# NAT gateway pricing: expensive compared to NAT instance

*Cloud platforms and storage*

## Concept

A NAT gateway is a managed AWS service that allows private EC2 instances to initiate outbound traffic to the internet while remaining unreachable from inbound internet connections. Unlike a NAT instance (a self-managed EC2 instance), a NAT gateway is a fully managed service with automatic scaling, built-in redundancy, and predictable performance. However, NAT gateways charge per hour of operation (~$0.045/hour) *plus* per gigabyte of data processed (~$0.045/GB), making them significantly more expensive than running a small t2.nano or t3.micro NAT instance for the same workload.

This cost difference matters when you have predictable, high-volume data transfer from private subnets—especially in data pipelines, ETL jobs, or analytics workloads that frequently download datasets or query external APIs. Without understanding these charges, a data engineering job that pulls 500 GB/month of raw data through a NAT gateway could unexpectedly cost $22.50 just for data transfer, plus hourly fees, while a NAT instance might cost $5–10/month total.

The pricing model breaks down when you underestimate egress volume. Many teams provision NAT gateways for reliability and forget to audit data flow; a single misconfigured job that repeatedly re-downloads the same dataset can rack up hundreds of dollars in NAT gateway charges within days.

## Practice

**Problem:** You have a nightly job that queries a public job postings API and loads results into your `job_postings_fact` table. The job runs in a private subnet and must traverse a NAT gateway to reach the API. Each night, the API returns 50,000 job records averaging 2 KB each (~100 MB per night). The NAT gateway costs $0.045/GB egress. How much will you spend on NAT gateway data transfer charges per month?

```sql
-- Calculate monthly NAT gateway data transfer cost
-- 100 MB/night × 30 nights = 3,000 MB = 3 GB/month
-- 3 GB × $0.045/GB = $0.135 on data transfer alone
-- Plus ~$0.045/hour × 24 hours × 30 days = $32.40 on hourly fees
-- Total: ~$32.54/month for one job

-- Solution: Use a NAT instance instead
-- Or: Move the data fetch outside the private subnet (use a Lambda with public IP)
-- Or: Cache responses locally to avoid re-downloading the same 100 MB nightly

SELECT 
  3.0 AS gb_per_month,
  3.0 * 0.045 AS data_transfer_cost,
  0.045 * 24 * 30 AS hourly_cost,
  (3.0 * 0.045) + (0.045 * 24 * 30) AS total_monthly_cost;
```

## Notes

- **NAT instance is cheaper for predictable workloads:** If your data transfer is steady and low-to-medium volume (< 50–100 GB/month), a small t3.micro NAT instance will almost always be cheaper than a managed NAT gateway; calculate your GB/month before choosing.
- **Egress charges apply to all outbound traffic, not just downloads:** Requests to external APIs, calls to S3 in other regions, and even CloudWatch Logs exports count toward your data transfer bill; audit your data flow with VPC Flow Logs.
- **NAT gateway shines for HA and burst workloads:** Use NAT gateways only when you need automatic failover, multi-AZ redundancy, or unpredictable traffic spikes that would overload a single instance.
- **Adjacent concern—cross-region data transfer:** Moving data between AWS regions incurs egress charges on the source side; always prefer same-region resources or use AWS DataTransfer pricing calculators before architecting multi-region pipelines.
- **Re-audit quarterly:** As data volumes grow, your cost-benefit analysis changes; a job that costs $5/month today might cost $200/month in six months if the job's data fetch scales linearly.
