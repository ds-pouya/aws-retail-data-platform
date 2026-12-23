# M2 — Data Discovery and Athena Analytics: Business Requirements

## 1. Business Context

Retail analysts need to investigate cancellations and recent purchases across the nine [Olist datasets](olist-dataset-inventory.md) stored in S3. They need a way to query the source files directly and see how much data each query reads.

## 2. Business Problem

A small result can still require a full file scan. The team needs to distinguish the cost of previewing orders from the cost of identifying the latest orders and to stop unexpectedly large queries during practice.

## 3. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Discover a separate table for each source dataset and inspect the orders schema. |
| FR-02 | Query the raw data with SQL and check order and customer identifiers and relationships. |
| FR-03 | Find canceled orders and the ten most recent purchases. |
| FR-04 | Compare scan volume and run time across five query patterns. |
| FR-05 | Apply a per-query scan limit to a dedicated analytics workgroup. |

## 4. Non-Functional Requirements

- Keep the raw CSVs in Canada Central (`ca-central-1`) and store query output outside the crawler's source prefix.
- Leave the existing `primary` workgroup unchanged.
- Use recorded executions for validation wherever possible to minimize practice costs.

## 5. Data Sources

The [M1 ingestion results](../architecture/m1-ingestion-results.md) establish the source batch. M2 uses the [dataset folders and catalog tables](../architecture/m2-athena-analytics.md#3-source-mapping) created for discovery.

## 6. Scope

M2 covers catalog discovery, exploratory SQL, SQL-based quality checks, scan measurements and enforcement of a per-query limit. Glue ETL, automated Glue Data Quality rules, compression, Parquet conversion and partitioning remain outside this implementation.

## 7. Acceptance Criteria

| Criterion | Status | Evidence |
|---|---|---|
| Discover all nine datasets | Met | The crawler succeeded and the catalog contains nine tables. |
| Inspect the schema and run quality checks | Met | Athena completed the schema, count, uniqueness, null and relationship queries. Individual exception counts were not retained. |
| Validate the two business queries | Met | The 625 cancellations match the source CSV. The ten latest orders appear in descending timestamp order. |
| Compare five query patterns | Met | The [experiment results](../architecture/m2-athena-results.md#3-query-experiments) include scan volume and elapsed time for each run. |
| Demonstrate the scan limit | Met | Athena canceled the geolocation query in `olist-analytics-wg` and reported that the scan limit was exceeded. |
