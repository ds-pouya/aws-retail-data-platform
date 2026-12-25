# M5 — Event-driven order validation | Architecture

[Requirements](../business-requirements/m5-lambda-validation.md) · [Test results and troubleshooting](m5-lambda-results.md)

## 1. Event flow

In Canada Central, S3 invokes `olist-orders-validation` asynchronously. The Python 3.14 function uses 128 MB of memory. Both output prefixes sit outside the watched path in the same bucket.

```text
m5/orders/landing/*.csv
          │
          ▼
  S3 ObjectCreated → Lambda
                       ├── All rows valid → m5/orders/accepted/
                       └── Any row invalid → m5/orders/quarantine/
```

Configure one S3 notification for `s3:ObjectCreated:*` with the literal prefix `m5/orders/landing/` and suffix `.csv`. The asterisk in the diagram represents filenames. Do not put a wildcard or spaces in the filter fields. The handler also checks the event type, decoded key and lowercase extension before reading.

The Lambda resource policy lets S3 invoke the function. The execution role `AWSLambdaExecutionRole-olist-orders-validation` lets the handler read landing CSVs, write CSVs to the two output prefixes and emit CloudWatch logs. Retaining the originals avoids a delete permission. See [AWS guidance on S3 triggers and permissions](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html).

## 2. Validation contract

The handler reads the object with an ETag condition to avoid processing replacement content from a stale notification. The lab caps each file at 1 MiB. Oversized files stay in landing with a `skipped` result. The cap is an application choice.

Require a UTF-8 CSV with this exact header order, eight fields per row and at least one data row.

```csv
order_id,customer_id,order_status,order_purchase_timestamp,order_approved_at,order_delivered_carrier_date,order_delivered_customer_date,order_estimated_delivery_date
```

| Field | Rule |
|---|---|
| `order_id` | Required and unique within the file after trimming. |
| `customer_id` | Required after trimming. |
| `order_status` | One of `approved`, `canceled`, `created`, `delivered`, `invoiced`, `processing`, `shipped` or `unavailable`. |
| `order_purchase_timestamp` | Required, valid calendar date and time in `YYYY-MM-DD HH:MM:SS` format. |
| Remaining four dates | Allow blanks. Validate populated values using the same format. |

For a completed decision the handler writes the original bytes under the same relative filename in the chosen destination. It logs the accepted row count or the first rejection reason. An S3 access or write failure propagates as an execution error.

## 3. Operational boundaries

- File validation checks duplicates within one delivery. M4 checks order IDs against previously published data.
- Repeated delivery of the same event can repeat reads, writes and charges. Reusing a destination key does not guarantee exactly-once processing. Use a unique source key per delivery to avoid stale copies in opposite destinations.
- The output prefixes avoid a self-triggering loop. No crawler, schedule or downstream Glue execution is required.
- The messages omit object keys. During this controlled test the distinct outcomes, timestamps and S3 keys let us correlate deliveries. At higher volume, log a delivery identifier alongside each outcome.
