# M3 — Olist orders | Run results and Athena benchmarks

On December 24, 2026, the processed orders table passed all nine aggregate checks. The latest-ten query scanned **4.10 MB**, down **75.65%** from 16.84 MB for the CSV. Both queries returned ten rows with the same latest purchase time.

[Requirements](../business-requirements/m3-glue-etl.md) · [Design and recovery](m3-glue-etl.md) · [M2 baselines](m2-athena-results.md)

## 1. Glue execution

| Flex attempt | Outcome | Startup | Execution | DPU-hours | Estimated compute (USD) |
|---|---|---:|---:|---:|---:|
| 1 | Timestamp mismatch during write | 8 s | 54 s | 0.033333 | $0.00967 |
| 2 | Succeeded after explicit parsing | 9 s | 105 s | 0.045833 | $0.01329 |

At the [Canada Central Flex rate](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSGlue/current/ca-central-1/index.json) of $0.29 per DPU-hour, reported usage × rate gives about **$0.02296** for both attempts. This estimate excludes other services and taxes. Both runs had zero job retries.

S3 showed one 7.2 MB output versus 16.8 MB of input, about 57% smaller. The result combines dropping four fields, Parquet encoding and Snappy compression.

## 2. Registration and reconciliation

Select `olist-retail-db` in Athena. Replace the bucket placeholder for another deployment. The external table registration scanned 0 MB and required no additional crawler. The validation scanned 7.19 MB in 791 ms of query runtime.

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS orders_processed (
    order_id STRING, customer_id STRING, order_status STRING,
    purchased_at TIMESTAMP
)
STORED AS PARQUET
LOCATION 's3://<retail-bucket>/processed/olist/orders/';

SELECT COUNT(*) AS total_orders,
       COUNT(DISTINCT order_id) AS unique_orders,
       COUNT(*) - COUNT(DISTINCT order_id) AS duplicate_or_null_order_ids,
       COUNT_IF(order_id IS NULL) AS null_order_ids,
       COUNT_IF(customer_id IS NULL) AS null_customer_ids,
       COUNT_IF(purchased_at IS NULL) AS null_purchase_timestamps,
       COUNT_IF(order_status = 'canceled') AS canceled_orders,
       MIN(purchased_at) AS earliest_purchase,
       MAX(purchased_at) AS latest_purchase
FROM orders_processed;
```

| Check | Expected | Observed |
|---|---:|---:|
| Rows | 99,441 | 99,441 |
| Distinct order IDs | 99,441 | 99,441 |
| Duplicate or null order IDs | 0 | 0 |
| Null order IDs | 0 | 0 |
| Null customer IDs | 0 | 0 |
| Null purchase timestamps | 0 | 0 |
| Canceled orders | 625 | 625 |
| Earliest purchase | 2016-09-04 21:15:19 | 2016-09-04 21:15:19 |
| Latest purchase | 2018-10-17 17:30:18 | 2018-10-17 17:30:18 |

These checks establish aggregate agreement. Some sampled raw Athena IDs retained surrounding quotes while sampled processed IDs appeared clean. The local CSV contained 405 quoted and 220 unquoted canceled order IDs. Normalize identifiers before cross-layer joins. Full row-level equality remains untested.

## 3. Athena experiments

CSV baselines came from the original `primary` history. Parquet queries used `olist-analytics-wg` with a 50 MB per-query limit and result reuse off. Each comparison uses individual runs. Timings can vary across runs and workgroups.

| Pair | Question | CSV scan | Parquet scan | Scan reduction | CSV runtime | Parquet runtime |
|---|---|---:|---:|---:|---:|---:|
| B → F | IDs and statuses | 16.84 MB | 3.10 MB | 81.59% | 1,014 ms | 692 ms |
| C → G | Canceled orders | 16.84 MB | 3.11 MB | 81.53% | 806 ms | 501 ms |
| E → H | Latest ten | 16.84 MB | 4.10 MB | 75.65% | 699 ms | 575 ms |

### Runtime breakdown

All times are in milliseconds. Query runtime includes planning and execution. Total elapsed time also includes queueing and service overhead. Athena displays rounded measurements.

| Query | Queue | Preprocessing | Planning | Execution | Service processing | Runtime | Total | Output rows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Validation | 54 | 49 | 78 | 713 | 22 | 791 | 916 | 1 |
| C | 57 | 38 | 43 | 763 | 20 | 806 | 921 | 625 |
| F | 50 | 33 | 49 | 643 | 19 | 692 | 794 | 99,441 |
| G | 49 | 40 | 51 | 450 | 23 | 501 | 613 | 625 |
| E | 56 | 25 | 45 | 654 | 22 | 699 | 802 | 10 |
| H | 57 | 40 | 45 | 530 | 22 | 575 | 694 | 10 |

- **F → G.** Filtering reduced output from 3.89 MB to 30.52 KB with almost unchanged scans. The measurements alone cannot establish which row groups Athena skipped.
- **E → H.** Planning stayed at 45 ms. Execution fell by 124 ms, explaining the 17.74% query runtime reduction. Total time fell by 108 ms (13.47%). Both plans reported roughly 99,440 input rows despite returning ten.
- **F → H.** H also read the timestamp column and scanned 1.00 MB more. Ordering and output size changed too, so this comparison cannot isolate sorting cost.

[Athena scan pricing](https://aws.amazon.com/athena/pricing/) rounds up to the next MB with a 10 MB minimum per query. The paired runs correspond to 17 MB versus 10 MB billed per query, a 41.18% reduction. At $5/TB, validation and F–H together cost about $0.00020 in scan charges.

### Reproduction SQL

Use the existing measurements unless a fresh comparison is needed. Execute statements separately.

```sql
-- F
SELECT order_id, order_status FROM orders_processed;

-- G
SELECT order_id, order_status FROM orders_processed
WHERE order_status = 'canceled';

-- H
SELECT order_id, order_status, purchased_at FROM orders_processed
ORDER BY purchased_at DESC
LIMIT 10;
```
