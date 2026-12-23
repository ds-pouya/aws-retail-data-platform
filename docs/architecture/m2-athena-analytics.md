# M2 — Data Discovery and Athena Analytics: Architecture

## 1. Architecture Overview

In Canada Central (`ca-central-1`), AWS Glue discovers the structure of the raw [M1 batch](m1-batch-ingestion.md). Athena uses the catalog metadata to read CSVs directly from S3. Analysts can query orders without loading a second copy into a database.

## 2. Architecture Diagram

```mermaid
flowchart LR
    Raw["S3 raw/olist/source/"] -->|Schema discovery| Crawler["olist-raw-crawler"]
    Crawler -->|Table definitions| Catalog["Glue Data Catalog: olist-retail-db"]
    Catalog -->|Metadata| Athena["Athena SQL"]
    Raw -->|CSV data| Athena
    Group["olist-analytics-wg"] -->|50 MB per query| Athena
    Athena -->|Query output| Results["S3 athena-results/"]
```

## 3. Source Mapping

The crawler uses one folder per dataset under `raw/olist/source/`. The folders separate tables with different schemas. They do not partition the orders table by date.

| S3 folder | Table in `olist-retail-db` |
|---|---|
| `customers/` | `customers` |
| `geolocation/` | `geolocation` |
| `order-items/` | `order_items` |
| `order-payments/` | `order_payments` |
| `order-reviews/` | `order_reviews` |
| `orders/` | `orders` |
| `product-category/` | `product_category` |
| `products/` | `products` |
| `sellers/` | `sellers` |

## 4. Discovery and Query Setup

1. Point the on-demand Glue crawler `olist-raw-crawler` at `s3://<bucket-name>/raw/olist/source/`. Use the crawler service role `AWSGlueServiceRole-olist-crawler` and target database `olist-retail-db`.
2. Check the most recent crawler run and verify the nine tables above. The recorded run succeeded and created nine tables.
3. In Athena, select `AwsDataCatalog` and `olist-retail-db`. Use `DESCRIBE orders` to inspect the inferred columns before querying timestamps and statuses.
4. For the cost-control exercise, use the IAM-authenticated Athena SQL workgroup `olist-analytics-wg` (engine version 3). Under **Execution controls**, set **Data scanned limit** to **50 Megabytes**. Keep results separate from raw data under the intended prefix `s3://<bucket-name>/athena-results/olist-analytics-wg/`.

## 5. Architectural Decisions

### AD-001 — Discover schemas on demand

The historical batch changes infrequently. An on-demand crawler avoids recurring runs and keeps the discovery step separate from ingestion.

### AD-002 — Separate source data from query output

Keeping results outside the crawler path prevents subsequent discovery runs from treating analysis output as a source dataset.

### AD-003 — Limit individual scans in a dedicated workgroup

The [measured orders scan](m2-athena-results.md) was 16.84 MB. A 50 MB threshold allows that workload while catching a full scan of the roughly 58.44 MB geolocation CSV. The limit applies independently to each query in this workgroup. It does not cap monthly spending or affect `primary`.

The earlier 120.34 MB cross-table check would exceed this threshold. Review existing evidence before repeating a broad scan. See the [business requirements](../business-requirements/m2-athena-analytics.md) for the scope of the exercise.
