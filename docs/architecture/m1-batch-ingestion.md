# M1 — Batch Data Ingestion: Architecture

## 1. Architecture Overview

The first milestone establishes an Amazon S3-based data lake foundation.

Historical e-commerce CSV files will be transferred from a local environment into Amazon S3, where they will be preserved as raw source data.

No transformation will occur during this stage.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["Olist Dataset<br/>CSV Files"] --> B["Local Environment"]
    B -->|"Batch Upload"| C["Amazon S3"]
    C --> D["Raw Data Layer"]
    D --> E["Future Processing<br/>AWS Glue / Athena"]
```

## 3. AWS Services

| Service | Responsibility |
|---|---|
| Amazon S3 | Durable object storage for raw source files |
| AWS IAM | Identity and access management |

Additional services will be introduced in later milestones.

## 4. Proposed S3 Structure

```text
s3://<bucket-name>/
└── raw/
    └── olist/
        └── source/
            ├── olist_customers_dataset.csv
            ├── olist_orders_dataset.csv
            ├── olist_order_items_dataset.csv
            ├── olist_order_payments_dataset.csv
            ├── olist_order_reviews_dataset.csv
            ├── olist_products_dataset.csv
            ├── olist_sellers_dataset.csv
            ├── olist_geolocation_dataset.csv
            └── product_category_name_translation.csv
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

## 7. Future Evolution

The architecture will progressively evolve to include:

- Data discovery through AWS Glue Data Catalog.
- SQL querying through Amazon Athena.
- Transformation pipelines using AWS Glue.
- Automated ingestion and orchestration.
- Streaming and event-driven processing.
- Monitoring, security, and governance.