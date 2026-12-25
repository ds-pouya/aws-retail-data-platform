# M4 — Incremental ingestion and data quality | Run results

**Completed December 24, 2026.** The second run wrote four new orders. Both outputs together matched all 99,441 source rows across the four selected fields. All five [acceptance criteria](../business-requirements/m4-incremental-ingestion.md) passed.

[Architecture](m4-incremental-ingestion.md) · [Certification review](../certification-takeaways.md#incremental-ingestion) · [Roadmap](../../README.md)

## 1. Glue and CloudWatch evidence

| Metric | Historical | October |
|---|---:|---:|
| Status | Succeeded | Succeeded |
| Retries | 0 | 0 |
| Startup | 13 s | 12 s |
| Execution | 104 s | 114 s |
| Elapsed by start and end timestamps | 118 s | 127 s |
| Reported DPU-hours | 0.045556 | 0.048333 |
| Estimated Glue compute (USD) | $0.01321 | $0.01402 |
| Distinct incoming rows | 99,437 | 4 |
| New rows written | 99,437 | 4 |
| Snappy Parquet bytes | 7,567,235 | 1,844 |
| Cancellations in file | 621 | 4 |

CloudWatch reported four distinct rows **before** the anti join on the second run. That count shows the historical file was skipped. The write count alone could also result from rereading all orders and filtering existing IDs.

Combined usage was 0.093889 DPU-hours. At the [Canada Central Flex rate used for M3](m3-glue-results.md) of $0.29 per DPU-hour, estimated compute was **$0.02723 USD**, excluding storage, requests, logs, transfer and taxes. Elapsed time includes startup and rounding. Use reported Flex usage for cost estimates.

The second run took ten seconds longer despite receiving only four rows. It also read the existing destination for validation and duplicate checks. These measurements do not isolate the time spent on each operation.

## 2. Local validation with DuckDB

Place only the two downloaded Parquet files in a local `processed/` directory beside the original `olist_orders_dataset.csv`. Run this SQL from their parent directory. No Athena scan or additional Glue run is required.

```sql
CREATE TEMP VIEW expected AS
SELECT trim(order_id) AS order_id, trim(customer_id) AS customer_id,
       trim(order_status) AS order_status,
       CAST(order_purchase_timestamp AS TIMESTAMP) AS purchased_at
FROM read_csv('olist_orders_dataset.csv', all_varchar=true);

CREATE TEMP VIEW actual AS
SELECT order_id, customer_id, order_status, purchased_at
FROM read_parquet('processed/part-*.snappy.parquet');

SELECT count(*) AS orders, count(DISTINCT order_id) AS unique_ids,
       countif(order_status = 'canceled') AS cancellations,
       countif(order_id IS NULL OR customer_id IS NULL OR
               order_status IS NULL OR purchased_at IS NULL) AS incomplete,
       min(purchased_at) AS earliest, max(purchased_at) AS latest
FROM actual;

SELECT 'missing' AS difference, count(*) AS rows_found
FROM (SELECT * FROM expected EXCEPT ALL SELECT * FROM actual)
UNION ALL
SELECT 'unexpected', count(*)
FROM (SELECT * FROM actual EXCEPT ALL SELECT * FROM expected);
```

| Check | Observed |
|---|---:|
| Rows / unique order IDs | 99,441 / 99,441 |
| Cancellations | 625 |
| Rows with any required field null | 0 |
| Earliest purchase | 2016-09-04 21:15:19 |
| Latest purchase | 2018-10-17 17:30:18 |
| Missing / unexpected rows | 0 / 0 |

Using `EXCEPT ALL` in both directions preserves duplicate counts and catches substitutions that aggregate totals can miss.

## 3. Test boundaries

Local SQL tests replayed the October batch with zero additional inserts and detected a changed order status and a null timestamp. The two AWS runs used valid, disjoint inputs. We did not run a third Glue replay, inject a write failure or test a transactional update in AWS.
