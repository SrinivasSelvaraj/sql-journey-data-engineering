---
date: 2026-12-09
phase: pipelines
topic: Concurrency control: limiting parallel task execution
---

# Concurrency control: limiting parallel task execution

*Pipelines and orchestration*

## Concept

Concurrency control limits how many tasks run in parallel within a data pipeline, preventing resource exhaustion, database connection pool depletion, and cascading failures. Without limits, a scheduler like Airflow might spawn 50 parallel tasks that all try to write to the same database, hitting connection limits or overwhelming the warehouse. It's especially critical when downstream tasks depend on a shared resource—a data lake, API rate limit, or warehouse slot pool.

The problem surfaces as seemingly random task timeouts, "connection refused" errors, or mysterious deadlocks that disappear when you rerun the DAG. It manifests differently depending on where the bottleneck is: too many tasks reading from an API hits rate limits; too many writing to a database causes lock contention; too many Spark jobs competing for cluster memory causes executor OOM failures. Concurrency control is the mechanism that makes "fail loudly" possible—instead of silent resource starvation, you get predictable queuing.

## Practice

**Problem:** You're loading job postings into a data warehouse. Your DAG has 100 daily source feeds (each in a separate task), and each task inserts 10k–100k rows into `job_postings_fact`. Without concurrency limits, all 100 tasks fire simultaneously, exhausting your warehouse connection pool and causing random insertion failures.

**Solution:** Use task pools and resource limits to serialize or batch the inserts.

```sql
-- In Airflow DAG definition (Python):
with DAG('load_job_postings', default_view='graph') as dag:
    
    # Define a pool: max 5 concurrent inserts to warehouse
    # (created via Airflow UI or CLI: airflow pools set warehouse_insert 5)
    
    extract_tasks = []
    for feed_id in range(1, 101):
        extract = PythonOperator(
            task_id=f'extract_feed_{feed_id}',
            python_callable=extract_feed,
            op_kwargs={'feed_id': feed_id}
        )
        extract_tasks.append(extract)
    
    # Insert tasks use the pool to limit parallelism
    insert_tasks = []
    for i, extract_task in enumerate(extract_tasks):
        insert = PostgresOperator(
            task_id=f'insert_feed_{i}',
            sql='''
                INSERT INTO job_postings_fact 
                (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
                SELECT job_id, title, salary, remote, posted_date, location
                FROM temp_staging.feed_{i}
                WHERE posted_date = CURRENT_DATE
            ''',
            pool='warehouse_insert',  # Max 5 concurrent
            pool_slots=1
        )
        insert >> extract_task
        insert_tasks.append(insert)
```

## Notes

- **Pool naming matters:** Use semantic names (`warehouse_insert`, `api_calls`, `spark_jobs`) so future engineers understand *why* the limit exists, not just what it throttles.
- **Don't set pools too low:** 5 is good for a typical data warehouse; setting it to 1 serializes everything and wastes parallelism. Start with warehouse connection pool size ÷ 2 as a heuristic.
- **Queue tasks, not workers:** Concurrency control queues *tasks*, not worker slots. A queued task still occupies a scheduler slot but doesn't execute until a pool slot opens. Monitor queue depth in Airflow's UI.
- **Connects to XComs and sensor patterns:** If downstream tasks depend on upstream results, use `XComPull` or sensors before dispatching parallel work; if upstream is already serialized by pools, downstream can often run wider.
- **Revisit on scale:** As data volume grows, your bottleneck often shifts (API → database → warehouse slots). Retest pool sizes quarterly and add monitoring for queue wait times.
