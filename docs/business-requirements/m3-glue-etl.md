# M3 — AWS Glue ETL for orders | Business requirements

## 1. Business question

Can analysts identify cancellations and the latest ten purchases with less data scanned while preserving the order population and purchase times from [M2](m2-athena-analytics.md)?

## 2. Scope

Process the historical Olist orders file once in Canada Central. Preserve the raw CSV and its catalog table. Publish one row per order with the order ID, customer ID, status and purchase time. Delivery and approval timestamps remain available in the raw layer.

## 3. Acceptance criteria

| ID | Check | Pass condition |
|---|---|---|
| M3-01 | Availability | Athena can read the Snappy Parquet output as `orders_processed` with three strings and one timestamp. |
| M3-02 | Completeness | 99,441 rows and distinct order IDs, with no null order IDs, customer IDs or purchase timestamps. |
| M3-03 | Business reconciliation | 625 cancellations and matching earliest and latest purchase timestamps. |
| M3-04 | Analytics | Return ten latest purchases and reduce scans against the corresponding CSV queries B, C and E. |
| M3-05 | Cost control | Use a manual Flex job, zero automatic job retries and the 50 MB Athena workgroup limit. Reuse historical CSV measurements. |

The [results](../architecture/m3-glue-results.md) cover these criteria. Incremental processing, safe repeat runs and automated quality gates remain future work.

[Implementation](../architecture/m3-glue-etl.md) · [Project roadmap](../../README.md)
