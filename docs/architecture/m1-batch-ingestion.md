# M1 — Batch Data Ingestion: Architecture

## 1. Architecture Overview

M1 uploaded the nine [Olist CSV files](../business-requirements/olist-dataset-inventory.md) from `datasets/olist/source/` to Amazon S3 in `ca-central-1` without transformation. The [ingestion results](m1-ingestion-results.md) record the batch size and integrity checks.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["Olist Dataset<br/>CSV Files"] --> B["Local Environment"]
    B -->|"Batch Upload"| C["Amazon S3"]
    C --> D["Raw Data Layer"]
    D --> E["Check file count and total bytes"]
    D --> F["Inspect orders metadata and compare SHA-256"]
```

## 3. AWS Services

| Service | Responsibility |
|---|---|
| Amazon S3 | Durable object storage for raw source files |
| AWS IAM | Identity and access management |

Additional services will be introduced in later milestones.

## 4. S3 Storage Layout

The batch landed under `s3://<bucket-name>/raw/olist/source/`. The upload retained the original filenames, including `olist_orders_dataset.csv`.

### Proposed layout by dataset

The tree below illustrates a proposed reorganization. Use the original filenames in the inventory when verifying the M1 upload.

```text
s3://<bucket-name>/
└── raw/
    └── olist/
        └── source/
            ├── customers/
            │   └── customers_dataset.csv
            ├── orders/
            │   └── orders_dataset.csv
            ├── order_items/
            │   └── order_items_dataset.csv
            ├── order_payments/
            ├── order_reviews/
            ├── products/
            ├── sellers/
            ├── geolocation/
            └── category_translation/
```

The `raw` prefix identifies data that has not been transformed.

The `olist` prefix identifies the source system.

The `source` prefix identifies the original source files.

## 5. Architectural Decisions

### AD-001: Amazon S3 as the storage foundation

**Decision:** Use Amazon S3 for the raw data layer.

**Reasoning:**
- Highly durable object storage.
- Scales without managing storage infrastructure.
- Integrates with AWS analytics and data processing services.
- Supports multiple data formats.

### AD-002: Preserve original source data

**Decision:** Upload original CSV files without modifying their contents.

**Reasoning:**
- Provides a reproducible source of truth.
- Allows future transformations to be repeated.
- Makes it easier to investigate data quality issues.
- Separates ingestion responsibilities from transformation responsibilities.

### AD-003: Separate raw data by source

**Decision:** Organize raw data under a source-specific prefix.

**Reasoning:**
- Supports multiple independent data sources.
- Makes future ingestion pipelines easier to organize.
- Establishes a foundation for a multi-layer data lake.

## 6. Initial Design Constraints

- Primary AWS region: `ca-central-1`.
- Avoid unnecessary infrastructure.
- No database or data warehouse is required in M1.
- No ETL processing is required in M1.
- Source files must remain unchanged.

## 7. Repeating the M1 checks

1. Compare the local CSV filenames and sizes with the [inventory](../business-requirements/olist-dataset-inventory.md).
2. For a new batch, upload the original CSVs to the raw prefix without renaming or transforming them.
3. List the objects under the prefix recursively. Count CSVs separately from the zero-byte folder marker and compare their total size with the local files.
4. Inspect the orders object's metadata. Download it to a separate location and compare its SHA-256 digest with the local original.

## 8. Future Evolution

The architecture will progressively evolve to include:

- Data discovery through AWS Glue Data Catalog.
- SQL querying through Amazon Athena.
- Transformation pipelines using AWS Glue.
- Automated ingestion and orchestration.
- Streaming and event-driven processing.
- Monitoring, security, and governance.
