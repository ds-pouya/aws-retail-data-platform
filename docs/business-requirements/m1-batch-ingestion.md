# M1 — Batch Data Ingestion: Business Requirements

## 1. Business Context

The e-commerce company has accumulated historical transactional data across multiple business domains.

M1 consolidated nine historical CSV exports in Amazon S3. The [ingestion results](../architecture/m1-ingestion-results.md) document the completed upload and validation coverage.

The initial objective is to establish a reliable foundation for future data processing and analytics.

## 2. Business Problem

The company needs a consistent way to:

- Consolidate data from multiple source files.
- Preserve original source data without modification.
- Store historical datasets centrally.
- Organize data so that future processing services can access it.
- Support repeatable ingestion as new data becomes available.

## 3. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Ingest the Olist e-commerce CSV datasets into Amazon S3. |
| FR-02 | Preserve the original source files without modifying their contents. |
| FR-03 | Organize data using a consistent folder structure. |
| FR-04 | Separate raw data from future processed datasets. |
| FR-05 | Make ingested data accessible to authorized AWS services. |
| FR-06 | Document the ingestion process so it can be repeated. |

## 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Use a durable and scalable storage solution. |
| NFR-02 | Apply least-privilege access principles. |
| NFR-03 | Minimize unnecessary AWS infrastructure costs. |
| NFR-04 | Keep the ingestion process simple and maintainable. |
| NFR-05 | Use Canada Central (`ca-central-1`) as the primary AWS region. |

## 5. Initial Data Sources

Primary source: Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The [dataset inventory](olist-dataset-inventory.md) lists all nine source files, including the product category translation table.

## 6. Scope

### Included

- Downloading and preparing the source dataset.
- Creating an Amazon S3 bucket.
- Establishing a raw data folder structure.
- Uploading the original CSV files.
- Verifying successful ingestion.

### Excluded from M1

- Data transformation.
- Data cataloging.
- SQL analytics.
- Automated scheduling.
- Real-time ingestion.
- Data warehouse implementation.

These capabilities will be introduced in later milestones.

## 7. Acceptance Criteria

| Criterion | Status | Evidence |
|---|---|---|
| S3 bucket in Canada Central | Met | The destination region is `ca-central-1`. |
| Original Olist CSVs stored in S3 | Met | All nine CSVs were uploaded without transformation. |
| Documented raw storage structure | Met | The batch uses `raw/olist/source/`. |
| Uploads can be verified against local files | Demonstrated | File count and total bytes match. The orders file also passed a SHA-256 comparison. |
| Least-privilege permissions (NFR-02) | Deferred | M1 closed with a [security exception](../architecture/m1-ingestion-results.md#5-security-exception) for the personal practice environment. NFR-02 remains required for production. |
| Implementation and decisions documented | Met | See the [architecture](../architecture/m1-batch-ingestion.md) and [results](../architecture/m1-ingestion-results.md). |
