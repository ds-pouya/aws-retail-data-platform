# M1 — Batch Ingestion Results

## 1. Execution Summary

The batch upload is complete. The nine CSVs match the [local inventory](../business-requirements/olist-dataset-inventory.md) in count and total size. The orders file also passed a SHA-256 comparison.

| Property | Result |
|---|---|
| AWS Region | ca-central-1 |
| Storage Service | Amazon S3 |
| Bucket | `aws-retail-data-platform-<account-id>-ca-central-1-an` |
| Destination | `raw/olist/source/` |
| CSV files uploaded | 9 |
| Total data size | 126,186,995 bytes |
| Encryption observed on the orders object | SSE-S3 (AES256) |

## 2. Ingestion Verification

The AWS CLI reported 10 objects because S3 also contains a zero-byte folder marker representing the `source/` prefix.

| Batch check | Local source | S3 CSVs | Result |
|---|---:|---:|---|
| File count | 9 | 9 | Match |
| Total bytes | 126,186,995 | 126,186,995 | Match |

A metadata inspection of `olist_orders_dataset.csv` confirmed:

- Content length: 17,654,914 bytes.
- Content type: text/csv.
- Server-side encryption: AES256.

## 3. Data Integrity Verification

Downloaded `olist_orders_dataset.csv` from Amazon S3 and compared it with the original local file using SHA-256 checksums.

Both checksums matched. The local orders file has the following SHA-256 digest for repeat checks.

```text
8df58ef3d2d7e9944010f7beecd9b75367f5588ec6e3c91cec19ae3345ef9ecf
```

## 4. Outcome

The batch passed the count and size checks. Only the orders file has a recorded checksum comparison. The other eight files have no individual checksum results on record.

The [acceptance criteria](../business-requirements/m1-batch-ingestion.md#7-acceptance-criteria) also require least-privilege access. The successful download demonstrates read access for the caller. A review of the permissions granted remains undocumented.
