# M4 — Incremental ingestion and data quality | Business requirements

## 1. Business question

Can we add a late delivery of four canceled orders without losing history, double-counting sales or changing the [M3 snapshot](../architecture/m3-glue-results.md)?

## 2. Scope

Simulate two file arrivals from the historical Olist export. Split the CSV at midnight on October 1, 2018 using purchase time. The second delivery contains four new order IDs. These are simulated arrivals from a static export. A changed status for an existing ID requires review.

## 3. Acceptance criteria

| ID | Check | Pass condition |
|---|---|---|
| M4-01 | Historical load | Publish 99,437 orders including 621 cancellations. |
| M4-02 | Incremental load | Leave the original input in place. The second run reports four distinct incoming rows and writes four. |
| M4-03 | Integrity | Across both files, require 99,441 rows, 99,441 unique order IDs, 625 cancellations and no nulls in the four output fields. |
| M4-04 | Reconciliation | Compare both directions against the normalized source, including duplicate counts. Require zero differences. |
| M4-05 | Cost control | Use two manual Flex runs, zero retries and local validation. Record usage for each run. |

[Implementation](../architecture/m4-incremental-ingestion.md) · [Evidence](../architecture/m4-incremental-results.md) · [Roadmap](../../README.md)
