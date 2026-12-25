# Retail Data Lake & Analytics Platform

An end-to-end data engineering portfolio project built progressively with AWS services. The project simulates the data platform of a growing international e-commerce business.

**Status:** In progress

## 1. Business Scenario

An international e-commerce company receives data from multiple business systems, including:

- Customer and seller management
- Orders and order items
- Payments and transactions
- Product catalog and inventory
- Customer reviews and delivery information

The company needs a scalable and reliable data platform to consolidate these sources, process raw data, and provide trusted datasets for analytics.

The platform will evolve from basic batch ingestion into a more complete architecture supporting automated pipelines, streaming data, monitoring, and analytics.

## 2. Project Objectives

The project aims to demonstrate practical data engineering skills, including:

- Designing and implementing data ingestion pipelines.
- Building a cloud-based data lake.
- Cataloging and querying datasets.
- Developing ETL and data transformation workflows.
- Handling incremental data ingestion and data quality.
- Implementing event-driven and streaming architectures.
- Orchestrating and monitoring data pipelines.
- Applying AWS security and governance best practices.
- Documenting architectural decisions and trade-offs.

## 3. Technology Stack

Technologies will be introduced progressively as the project develops.

| Area | Technologies |
|---|---|
| Cloud platform | Amazon Web Services |
| Object storage | Amazon S3 |
| Data catalog | AWS Glue Data Catalog |
| ETL | AWS Glue, Python, PySpark |
| Query engine | Amazon Athena |
| Event-driven processing | AWS Lambda |
| Streaming | Amazon Kinesis |
| Orchestration | AWS Step Functions |
| Security | AWS IAM, AWS KMS |
| Monitoring | Amazon CloudWatch |
| Analytics | SQL, Athena |
| Version control | Git, GitHub |

Additional technologies may be introduced when they solve a meaningful business or architectural problem.

## 4. Dataset

The primary dataset is the publicly available **Brazilian E-Commerce Public Dataset by Olist**.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

It contains realistic e-commerce information, including orders, customers, products, sellers, payments, and reviews.

The project uses these files for batch ingestion, catalog discovery and SQL analysis.

Additional datasets and synthetic event streams may be introduced for later scenarios.

Dataset files will not be committed to this repository.

## 5. Implementation Roadmap

The project will be developed in milestones aligned with practical data engineering concepts.

[Certification takeaways (DEA-C01)](docs/certification-takeaways.md) — Test yourself on AWS design decisions using Olist experiments and troubleshooting examples.

| Milestone | Focus |
|---|---|
| M1 | Batch data ingestion into Amazon S3 · [Results and security exception](docs/architecture/m1-ingestion-results.md) |
| M2 | Data discovery, cataloging, and Athena queries · [Requirements](docs/business-requirements/m2-athena-analytics.md) · [Architecture](docs/architecture/m2-athena-analytics.md) · [Experiment results](docs/architecture/m2-athena-results.md) |
| M3 | AWS Glue ETL for Olist orders · [Requirements](docs/business-requirements/m3-glue-etl.md) · [Architecture](docs/architecture/m3-glue-etl.md) · [Validation and benchmarks](docs/architecture/m3-glue-results.md) |
| M4 | Incremental ingestion and data quality · [Requirements](docs/business-requirements/m4-incremental-ingestion.md) · [Architecture](docs/architecture/m4-incremental-ingestion.md) · [Run results and reconciliation](docs/architecture/m4-incremental-results.md) |
| M5 | Event-driven ingestion with Lambda · [Requirements](docs/business-requirements/m5-lambda-validation.md) · [Architecture](docs/architecture/m5-lambda-validation.md) · [Routing results and Lambda usage](docs/architecture/m5-lambda-results.md) |
| M6 | Real-time streaming with Kinesis |
| M7 | Data lake optimization and partitioning |
| M8 | Analytical data warehouse |
| M9 | Pipeline orchestration |
| M10 | Monitoring, security, and governance |
| M11 | Production-readiness improvements |

Each milestone will include implementation instructions, technical explanations, relevant code, and documentation of architectural decisions.

## 6. Repository Structure

```text
aws-retail-data-platform/
├── README.md
├── docs/
│   ├── architecture/
│   ├── business-requirements/
│   └── decisions/
├── datasets/
│   └── README.md
├── infrastructure/
│   ├── iam/
│   └── s3/
├── src/
│   ├── ingestion/
│   ├── transformations/
│   └── orchestration/
├── sql/
├── tests/
├── labs/
│   ├── 01-data-ingestion/
│   ├── 02-athena/
│   └── ...
└── .gitignore
```

## 7. Learning and Cost Approach

This project prioritizes hands-on experience with actual AWS services rather than simply reproducing certification examples.

Infrastructure will be deployed progressively, with cost-conscious configurations wherever practical.

AWS resources will be monitored and cleaned up when no longer required. More expensive services will be introduced only when their capabilities are relevant to the business scenario.

## 8. Project Philosophy

The objective is not just to complete a collection of AWS exercises.

It is to understand how individual services fit together, why particular architectural decisions are made, and how to build, troubleshoot, and improve a data platform that addresses real business requirements.

All implementation work, technical documentation, and architectural decisions will be maintained in this repository.
