# M4 — Incremental ingestion and data quality | Architecture

[Requirements](../business-requirements/m4-incremental-ingestion.md) · [Run results](m4-incremental-results.md)

## 1. Two arrivals, one destination

Use a separate S3 prefix for this experiment. The [M3 job](m3-glue-etl.md) continues to use its original source and destination. All paths below are relative to the retail bucket.

1. Split the original CSV into two files with the same header. Put purchases before 2018-10-01 in `orders_history.csv` and the remainder in `orders_october.csv`.
2. Start with an empty M4 destination. Upload only the historical file to `m4/orders/input/`. Run the job once and check its status and output.
3. After success, leave the first object unchanged. Upload the October file to the same input prefix and run the same job again.
4. Download both data files from `m4/orders/processed/` for [local reconciliation](m4-incremental-results.md). Keep both CSV and Parquet data outside Git.

## 2. Glue configuration

| Setting | Value |
|---|---|
| Job | `olist-orders-incremental` in Canada Central |
| Runtime | Glue 6.0, Python, Spark, Flex, two G.1X workers |
| Limits | One concurrent run, zero retries, ten-minute timeout |
| Execution role | `AWSGlueServiceRole-olist-incremental` |
| Script | `glue/scripts/olist-orders-incremental.py` |
| Temporary files | `glue/tmp/olist-orders-incremental/` |
| Bookmarks | Enabled, with source context `m4_orders_csv` |

## 3. How the job decides what to write

Call `job.init()` before reading the S3 source through a Glue DynamicFrame. Keep the source path and transformation context stable. [Glue bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html) use S3 object modification times. The purchase date only determined how we prepared the two test files.

Trim the identifiers and status, parse the purchase timestamp as `purchased_at` and collapse identical rows. Fail the batch on missing required values, invalid timestamps, conflicting versions within the batch or changes to an existing order. The script implements these checks in Spark SQL. Quarantine and managed Glue Data Quality evaluation remain outside this exercise.

On the first run, use an empty destination schema. On later runs, read the existing Parquet records and select unseen IDs.

```sql
SELECT i.*
FROM incoming i
LEFT ANTI JOIN existing e ON i.order_id = e.order_id
```

Append one Snappy Parquet file per nonempty result, then call `job.commit()`. A successful run with no new rows adds no file. The bookmark tracks source progress. The join protects against an order arriving again in a different file.

## 4. Recovery and limits

A failure after writing can leave data in S3 before the bookmark advances. Inspect the output and reconcile any partial files before retrying. The anti join assumes a single writer and readable committed files. Plain Parquet append provides no atomic transaction across the write and bookmark commit.

The job reads the existing output even for a small incoming batch. Monitor that cost and the number of small files as the dataset grows. For mutable statuses, define which update wins before implementing a transactional merge.
