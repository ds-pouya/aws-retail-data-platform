# M1 — Batch Data Ingestion: Business Requirements

## 1. Business Context

The e-commerce company has accumulated historical transactional data across multiple business domains.

These datasets are currently available as CSV exports and need to be consolidated into a centralized cloud storage platform.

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

Expected datasets include:

- Customers
- Orders
- Order items
- Payments
- Products
- Sellers
- Reviews
- Geolocation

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

M1 will be considered complete when:

1. An S3 bucket exists in Canada Central.
2. The original Olist CSV files are stored in the bucket.
3. Files are organized under a documented raw-data structure.
4. Uploaded files can be verified against the local source files.
5. Access permissions follow least-privilege principles.
6. The implementation and relevant architectural decisions are documented.