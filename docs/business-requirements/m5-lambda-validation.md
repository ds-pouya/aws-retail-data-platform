# M5 — Event-driven order validation | Business requirements

## 1. Business question

Can the platform automatically separate usable Olist order files from invalid deliveries, preserve the originals for investigation and explain each decision?

## 2. Scope

Validate small CSV deliveries as they arrive in Amazon S3. A single invalid record sends the entire file to quarantine. A canceled order can legitimately lack approval and delivery dates. An impossible purchase date always fails validation.

This exercise ends at file routing. The [M4 incremental pipeline](../architecture/m4-incremental-ingestion.md) remains separate. No accepted file automatically starts Glue or changes the historical orders.

## 3. Acceptance criteria

| ID | Check | Pass condition |
|---|---|---|
| M5-01 | Event-driven processing | Uploading each test CSV under `m5/orders/landing/` invokes the validator without a manual Lambda test. |
| M5-02 | Valid file | Accept all four orders in `orders_valid.csv` and retain the original. |
| M5-03 | Invalid file | Quarantine `orders_invalid.csv` as a whole, identify the bad field on line 2 and retain the original. |
| M5-04 | Operational evidence | Distinguish handled data rejection from execution failures using both S3 and CloudWatch. |
| M5-05 | Cost visibility | Account for billed time across successful and failed attempts. Limit log retention to one day for this lab. |

[Architecture](../architecture/m5-lambda-validation.md) · [Results](../architecture/m5-lambda-results.md) · [Roadmap](../../README.md)
