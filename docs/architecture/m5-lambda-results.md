# M5 — Event-driven order validation | Results

**Both routing tests passed on December 24, 2026 (UTC−04:00).** Lambda accepted four orders from the valid CSV and quarantined the entire second file after detecting an impossible purchase date. Both originals remained in S3.

[Requirements](../business-requirements/m5-lambda-validation.md) · [Architecture](m5-lambda-validation.md) · [Certification review](../certification-takeaways.md#lambda-and-s3-events) · [Roadmap](../../README.md)

## 1. Controlled test and S3 evidence

Use the four October orders from [M4](m4-incremental-results.md). Keep the original header and save a second copy with only the first data row’s purchase time changed from `2018-10-03 18:55:29` to `2018-02-30 12:00:00`. February 30 is invalid. Both inputs were 643 bytes, so a size check alone could not distinguish them.

Upload each file once to `m5/orders/landing/` after configuring the trigger. The table shows the final successful tests. S3 times are local, rounded to the displayed second. Paths are relative to `m5/orders/`.

| Input retained | Input time | Output observed | Output time | Output bytes |
|---|---|---|---|---:|
| `landing/orders_valid.csv` | 22:24:28 | `accepted/orders_valid.csv` | 22:24:31 | 643 |
| `landing/orders_invalid.csv` | 22:25:28 | `quarantine/orders_invalid.csv` | 22:25:29 | 643 |

CloudWatch recorded these application messages in `/aws/lambda/olist-orders-validation` on December 25 UTC.

```json
{"result": "accepted", "rows": 4}
```

```json
{"result": "quarantine", "reason": "Line 2: invalid order_purchase_timestamp"}
```

The invalid delivery counted as one rejected file and one successful invocation. The handler completed the quarantine write and returned normally. The observed outputs were checked by key and size. No byte-for-byte comparison of the S3 copies was performed.

## 2. Troubleshooting and recovery

1. **Notification filter.** The initial prefix contained spaces and the suffix was blank. The corrected rule targets `m5/orders/landing/` and `.csv`. The successful uploads confirmed routing for matching keys.
2. **Read permissions.** Two earlier request IDs each appeared in three failed attempts. All six logged `AccessDenied` on `s3:GetObject` under an automatically named execution role. Lambda had already received the events, isolating the failure to reading the objects.
3. **Recovery.** The function used the dedicated validation role when checked after recovery. The two later requests completed both writes. The earlier pattern matches [Lambda’s default asynchronous retries](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html). No additional uploads were needed for verification.

## 3. Lambda performance and usage

| Final test | Handler duration | Initialization | Billed duration | Allocated memory | Reported max used |
|---|---:|---:|---:|---:|---:|
| Accepted | 421.63 ms | 1,123.02 ms | 1,545 ms | 128 MB | 98 MB |
| Quarantined | 270.63 ms | None reported | 271 ms | 128 MB | 98 MB |

The first report included a cold start. The second appeared in the same stream without a new initialization. The invalid file also failed on the first data row, so the two timings cannot isolate the effect of environment reuse. [Maximum memory used](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) can reflect the high-water mark of a shared execution environment.

| CloudWatch evidence across three streams | Attempts | Billed ms | GB-seconds |
|---|---:|---:|---:|
| Earlier S3 read failures, including retries | 6 | 2,188 | 0.2735 |
| Final validation tests | 2 | 1,816 | 0.2270 |
| **Total** | **8** | **4,004** | **0.5005** |

Compute usage equals 4.004 billed seconds × 128/1,024 GB. The failed attempts consumed 54.6% of billed time. These are usage figures, not an invoice. Request, storage and logging charges depend on account usage and pricing.

The operator changed CloudWatch log retention from never expire to **one day** after the review. This page preserves the aggregate evidence beyond that window. No custom metric was created for this lab.
