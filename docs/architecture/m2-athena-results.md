# M2 — Athena Query and Cost Control Results

## 1. Execution Summary

On December 23, 2026, the Olist analysis found **625 canceled orders out of 99,441** (0.63%). The cancellation query returned the same count as the local CSV. Both ten-row queries returned the requested number of orders, but identifying the latest ten required almost five times the scan volume of an unordered preview.

The [architecture](m2-athena-analytics.md) describes the catalog, workgroups and S3 layout. Measurements below come from Athena execution history in `ca-central-1` and the saved results inspected during the exercise.

## 2. Schema and Data Quality Checks

The Glue crawler created nine tables. In Athena, `DESCRIBE orders` completed and reported 0 MB scanned. The following SQL checks also completed in `primary`.

| Check | Data scanned |
|---|---:|
| Row counts across nine datasets | 120.34 MB |
| Customer identifier uniqueness | 8.62 MB |
| Order identifier uniqueness | 16.84 MB |
| Missing order identifiers | 16.84 MB |
| Orders without matching customers | 25.45 MB |
| Order items without matching orders | 31.56 MB |

Execution status confirms that the SQL ran. The recorded history does not establish whether duplicates, nulls or unmatched records were present. These were SQL checks, separate from AWS Glue Data Quality evaluations.

## 3. Query Experiments

Each row represents one completed execution in `primary` against the same unpartitioned orders CSV. Times are observed runs, not benchmark averages.

| Run | Query pattern | Data scanned | Run time | Rows |
|---|---|---:|---:|---:|
| A | All columns | 16.84 MB | 1,632 ms | 99,441 expected |
| B | Two columns | 16.84 MB | 1,014 ms | 99,441 expected |
| C | Canceled orders | 16.84 MB | 806 ms | 625 verified |
| D | Unordered preview | 3.40 MB | 423 ms | 10 verified |
| E | Latest purchases | 16.84 MB | 699 ms | 10 verified |

The expected counts for A and B come from the local source CSV. Athena's saved results confirmed C, D and E. The timestamps in E ran from October 17 back to September 13, 2018, in descending order.

### SQL in execution order

Select `olist-retail-db` and run statements individually only if a fresh measurement is needed. Disable result reuse for a comparable test.

```sql
SELECT * FROM orders;

SELECT order_id, order_status
FROM orders;

SELECT order_id, order_status
FROM orders
WHERE order_status = 'canceled';

SELECT order_id, order_status
FROM orders
LIMIT 10;

SELECT order_id, order_status, order_purchase_timestamp
FROM orders
ORDER BY order_purchase_timestamp DESC
LIMIT 10;
```

### Interpretation

- **A to B** — Selecting two columns reduced output width. Athena still read the entire CSV.
- **B to C** — The filter excluded about 99.37% of rows from the output. Athena still had to inspect each order's status.
- **B to D** — The unordered preview scanned about 80% less data in this run. `LIMIT` does not guarantee a fixed scan size or a consistent set of rows.
- **D to E** — The latest-ten query required examining timestamps across the file. It also selected one additional column. Sorting and output width can affect runtime, so the 276 ms difference cannot be attributed to sorting alone.

[Athena scan pricing](https://aws.amazon.com/athena/pricing/) rounds billable scans up to the next MB with a 10 MB minimum per query. Under that model, D corresponds to 10 billable MB versus 17 for B, a reduction of about 41%. This is a pricing illustration, not a measured invoice amount.

## 4. Per-Query Limit Validation

The dedicated workgroup `olist-analytics-wg` replaced its initial 1,000 TB scan threshold with 50 MB. The following statement was the only validation run in that workgroup.

```sql
SELECT COUNT(*) FROM geolocation;
```

| Metric | Recorded result |
|---|---|
| Status | Canceled |
| Data scanned | 50.00 MB |
| Run time | 587 ms |
| Athena message | `Bytes scanned limit was exceeded` |

The cancellation verified enforcement. [AWS documents that canceled queries can incur charges](https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html). To minimize practice costs, the below-limit orders query was not repeated in the new workgroup. Its previous success in `primary` provides a size comparison only.

## 5. Outcome

The [M2 acceptance criteria](../business-requirements/m2-athena-analytics.md#7-acceptance-criteria) were met for the practice environment. For a quick preview, an unordered limit reduced the observed scan. For a report on the latest purchases, ordering was necessary to answer the business question correctly.
