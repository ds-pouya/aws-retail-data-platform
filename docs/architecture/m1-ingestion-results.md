# M1 — Batch Ingestion Results

## 1. Execution Summary

Successfully ingested the nine original Olist CSV files into Amazon S3.

| Property | Result |
|---|---|
| AWS Region | ca-central-1 |
| Storage Service | Amazon S3 |
| Bucket | aws-retail-data-platform-<account-id>-ca-central-1-an |
| Destination | raw/olist/source/ |
| CSV files uploaded | 9 |
| Total data size | 126,186,995 bytes |
| Encryption | SSE-S3 (AES256) |

## 2. Ingestion Verification

The AWS CLI reported 10 objects because S3 also contains a zero-byte folder marker representing the `source/` prefix.

Actual data files: 9.

A metadata inspection of `olist_orders_dataset.csv` confirmed:

- Content length: 17,654,914 bytes.
- Content type: text/csv.
- Server-side encryption: AES256.

## 3. Data Integrity Verification

Downloaded `olist_orders_dataset.csv` from Amazon S3 and compared it with the original local file using SHA-256 checksums.

**Result:** Both checksums matched.

This confirms that the downloaded S3 object was byte-for-byte identical to the original source file.

## 4. Outcome

M1 batch ingestion was successfully implemented.

The original source data is now stored in Amazon S3 without transformation, providing the foundation for subsequent data discovery, querying, and ETL processing.