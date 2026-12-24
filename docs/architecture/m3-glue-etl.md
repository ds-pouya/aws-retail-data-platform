# M3 — AWS Glue ETL for orders | Architecture

[Requirements](../business-requirements/m3-glue-etl.md) · [Run evidence and validation SQL](m3-glue-results.md)

## 1. Data flow

The visual job `olist-orders-raw-to-parquet` runs in Canada Central. Paths below are relative to the existing retail bucket.

| Glue Studio node | Configuration |
|---|---|
| `Source_Raw_Orders_CSV` | Read `raw/olist/source/orders/` recursively. The prefix held one CSV. Use a header, comma delimiter and double quote for quoted fields. |
| `Select_Core_Order_Fields` | Keep `order_id`, `customer_id`, `order_status` and `order_purchase_timestamp` as strings. |
| `Parse_Order_Timestamp` | Bind the selected fields to the Spark SQL alias `orders_input`. Declare the first three outputs as strings and the last as a timestamp. |
| `Standardize_Order_Schema` | Keep the three strings. Rename the parsed timestamp to `purchased_at`, retaining the timestamp type. |
| `Target_Processed_Orders` | Write Snappy-compressed Glue Parquet to `processed/olist/orders/` with automatic file count, no partition keys and no catalog updates. |

The SQL Query node performs the conversion before the Parquet write.

```sql
SELECT order_id, customer_id, order_status,
       TRY_TO_TIMESTAMP(TRIM(order_purchase_timestamp),
                        'yyyy-MM-dd HH:mm:ss') AS order_purchase_timestamp
FROM orders_input
```

The alias must match the generated Spark temporary view. The SQL expression parses values and the visual output schema tells downstream nodes what to expect. Invalid values can become null, so validation includes a null count and both date boundaries.

## 2. Failure and recovery

The original catalog source declared the purchase time as a timestamp. The first mapping passed it through unchanged. During the write, the Glue Parquet writer encountered a string node where it expected a timestamp. All 99,441 local purchase timestamps parsed successfully. The logs establish the type mismatch but do not isolate its upstream cause.

The fix used the direct CSV reader and explicit conversion above. The raw catalog table remained available for the CSV comparison. A 156-byte object appeared after the failure. The prefix was empty when checked before the second attempt. The successful run produced one 7.2 MB file. The default column-count check was disabled and the business checks were run in Athena.

## 3. Operations and access

- Glue 6.0, two G.1X workers, Flex, 10-minute timeout, maximum concurrency one, zero job retries, no schedule and bookmarks off.
- The dedicated Glue role trusts the named job in the source account and region. Permissions cover the source CSV, script, processed and temporary prefixes, catalog reads and CloudWatch logs. The [M1 operator exception](m1-ingestion-results.md) is separate from job permissions.
- The script is at `glue/scripts/olist-orders-raw-to-parquet.py`. Temporary objects use `glue/tmp/olist-orders-raw-to-parquet/`. A preview session failed role assumption. Job execution succeeded without expanding trust for interactive sessions.
- Keep the recursive input prefix limited to the approved file. The role grants object reads for that file. Avoid partitioning this small output into many tiny files.

**Replay warning.** The writer can append files on another run. Check the destination before retrying. Preserve the last good dataset and isolate partial outputs. For a repeatable refresh, write to a separate staging prefix and validate before publishing. That safeguard is still planned.

[Glue CSV inputs](https://docs.aws.amazon.com/glue/latest/dg/edit-jobs-source-s3-files.html) · [SQL transforms](https://docs.aws.amazon.com/glue/latest/dg/transforms-sql.html)
