# AWS Certified Data Engineer – Associate | Certification takeaways

Use the Olist project to practice DEA-C01 decisions. Answer each question before expanding the explanation. The examples distinguish measured results from estimates and design choices.

[Ingestion and discovery](#ingestion-and-discovery) · [Athena](#athena) · [Glue costs and budgets](#glue-costs-and-budgets) · [IAM and Glue execution](#iam-and-glue-execution) · [Glue ETL and Parquet](#glue-etl-and-parquet) · [Incremental ingestion](#incremental-ingestion) · [Lambda and S3 events](#lambda-and-s3-events)

## Ingestion and discovery

### Can nine matching file sizes prove a successful transfer?

<details>
<summary>Review the evidence from M1</summary>

The S3 listing contained ten objects. One was a zero-byte folder marker. The nine CSVs totaled 126,186,995 bytes, matching the local batch. Equal byte counts alone cannot detect a substitution of equal length.

Only the orders CSV had a recorded SHA-256 match after download. To verify the whole batch, compare a checksum for each file against its source.

[Ingestion evidence](architecture/m1-ingestion-results.md)

</details>

### Did creating nine Glue tables copy the CSVs into a database?

<details>
<summary>Trace the data and metadata</summary>

The crawler inferred schemas and registered table definitions and S3 locations in the Glue Data Catalog. Athena uses those definitions to read the objects in S3. Running the crawler again does not convert CSV to Parquet.

The nine folders represent nine different tables. Monthly folders inside a single orders table could support partition pruning if the partitions are defined and the query filters on the partition key.

[Source mapping](architecture/m2-athena-analytics.md#3-source-mapping)

</details>

## Athena

### Which query read less data, a cancellation filter or a ten-row preview?

<details>
<summary>Compare all five measured scans</summary>

| Orders query | Scanned | Why |
|---|---:|---|
| All columns | 16.84 MB | Full CSV scan |
| Two columns | 16.84 MB | Each CSV row still had to be read |
| Canceled orders | 16.84 MB | Athena evaluated the status for each row, returning 625 matches |
| Any ten orders | 3.40 MB | The engine could stop early in this run |
| Latest ten orders | 16.84 MB | Every timestamp was a candidate for the top ten |

**Takeaway.** Choose the query that answers the business question. An unordered preview cannot identify the latest purchases. A small result set does not guarantee a small scan. Under per-TB pricing, the 3.40 MB preview still reached the 10 MB billing minimum.

[SQL and measurements](architecture/m2-athena-results.md#3-query-experiments) · [Athena pricing](https://aws.amazon.com/athena/pricing/)

</details>

### How can three storage choices reduce the same scan?

<details>
<summary>Work through a hypothetical 1,000 GB dataset</summary>

1. **Compression** at 4 to 1 reduces the stored data to 250 GB.
2. **Column projection** on Parquet reads two of eight equally sized columns, about 62.5 GB.
3. **Partition pruning** selects one of twelve equal months, about 5.21 GB.

This simplified estimate ignores metadata overhead. GZIP alone reduces CSV bytes but does not give CSV columnar access. These are planning estimates for the project, not measured Parquet results.

</details>

### Which control stops one oversized query?

<details>
<summary>Choose between a scan limit, a workgroup alert and a budget</summary>

- **Per-query control** — Athena canceled the geolocation count at a reported 50.00 MB in the dedicated workgroup. Scanned bytes can still incur charges.
- **Workgroup usage alert** — monitors cumulative scan volume across queries over a time period.
- **AWS Budget** — monitors spending over a budget period. An email alert alone does not stop workloads.

A limit on one workgroup does not apply to queries submitted through another workgroup.

[Cancellation evidence](architecture/m2-athena-results.md#4-per-query-limit-validation) · [Athena usage controls](https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html)

</details>

## Glue costs and budgets

### Which Spark configuration meets a four-minute deadline at the lowest compute cost?

<details>
<summary>Compare DPU-minutes at the same price per DPU-hour</summary>

| Configuration | Duration | DPU-minutes | Meets deadline |
|---|---:|---:|---|
| 2 DPUs | 10 min | 20 | No |
| 5 DPUs | 3 min | 15 | Yes |
| 10 DPUs | 2 min | 20 | Yes |

**Five DPUs wins** in this hypothetical exercise. At an illustrative $0.44 per DPU-hour, the cost is 15 / 60 × $0.44 = $0.11. Compare total billable compute time among options that meet the deadline.

Flex suits delay-tolerant jobs. For variable capacity, sum worker usage over time. Retries can add compute cost, and a running preview session can incur charges even before the ETL job runs.

[Glue pricing](https://aws.amazon.com/glue/pricing/) · [Spark job settings](https://docs.aws.amazon.com/glue/latest/dg/add-job.html)

</details>

### Why can a practice budget show spend when credits cover the bill?

<details>
<summary>Distinguish consumption from the amount owed</summary>

Excluding the training subscription removes that service charge. Excluding Tax removes taxes across services. Excluding Credit reveals usage before credits offset it. Keep credits included when the goal is to track charges after credits. These filters alone do not isolate one project from other account activity.

[AWS Budgets filters](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create-filters.html)

</details>

## IAM and Glue execution

### Who can assume a role, and what can they do afterward?

<details>
<summary>Separate trust, permissions and role assignment</summary>

- The **trust policy** lets the Glue service assume the role subject to the source account and job ARN conditions. A same-named job in a different region has a different ARN.
- The **permissions policy** grants the assumed role access to specific resources. Reading catalog metadata, reading S3 objects and writing logs are separate operations.
- **iam:PassRole** lets an authorized caller assign the role to Glue. It does not grant the job access to its input data.

| Policy type | Who maintains it? | How is it used? |
|---|---|---|
| AWS managed | AWS | Reusable across identities |
| Customer managed | Account administrators | Reusable, independently versioned and tailored to the workload |
| Inline | Account administrators | Embedded in one user, group or role |

The Olist job uses a dedicated execution role with a customer-managed policy. An attachment confirms configuration. The [M3 run and validation](architecture/m3-glue-results.md) confirmed the job could read the input and write the expected output. Success alone cannot establish least privilege.

[IAM policy types](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html) · [Passing roles to AWS services](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

</details>

### A job is saved in the right region. Why might it still fail before reading orders?

<details>
<summary>Diagnose the Olist script path mismatch</summary>

The Canada Central job initially referenced the default Glue assets bucket. The role policy allowed the script and temporary files in the retail bucket. Matching regions alone could not resolve those different S3 resources.

Before running, compare the job configuration with the policy, including the script filename and trailing folder prefixes.

| Resource in the retail bucket | Intended access |
|---|---|
| `glue/scripts/olist-orders-raw-to-parquet.py` | Read the job script |
| `raw/olist/source/orders/olist_orders_dataset.csv` | Read the original CSV |
| `processed/olist/orders/` | Manage processed output |
| `glue/tmp/olist-orders-raw-to-parquet/` | Manage temporary objects |

**Takeaway.** Align the paths with the approved resources before broadening permissions. Inspect trust conditions if role assumption fails. Inspect object permissions and the exact path if a script read fails. This was a pre-run finding, not a recorded failed execution.

[Glue ETL permissions](https://docs.aws.amazon.com/glue/latest/dg/getting-started-min-privs-job.html)

</details>

## Glue ETL and Parquet

### Why did the writer fail when the catalog showed a timestamp?

<details>
<summary>Follow the purchase timestamp through the job</summary>

The Parquet writer received a string where it expected a timestamp. The direct CSV reader kept the input as text. Spark SQL parsed it with `TRY_TO_TIMESTAMP`, the SQL node declared the result as a timestamp, and Change Schema renamed it to `purchased_at`. A conversion failure can yield null, so check the null count and both date boundaries.

[Failure and recovery](architecture/m3-glue-etl.md#2-failure-and-recovery)

</details>

### Why did returning 625 orders scan about as much as returning 99,441?

<details>
<summary>Separate projection, filtering and billing</summary>

F and G read the same two columns. A filter can reduce output even when file statistics cannot exclude blocks. H read a third column to find the latest ten orders. All three scans fell below the 10 MB billing floor. For latency, compare planning, execution and total time separately.

[Measured comparisons](architecture/m3-glue-results.md#3-athena-experiments)

</details>

### Is it safe to retry a failed full refresh immediately?

<details>
<summary>Check the destination before retrying</summary>

The failed job left a 156-byte object visible in S3. Spark task retries can occur within a job even with zero job retries. A repeat run can append duplicates. For an idempotent full refresh, stage a new snapshot, reconcile it and publish only the validated version. Bookmarks alone cannot replace this publication step.

[Run evidence](architecture/m3-glue-results.md#1-glue-execution)

</details>

## Incremental ingestion

### Which count tells us whether Glue skipped the historical file?

<details>
<summary>Compare input and output counts</summary>

The second run reported four distinct incoming rows before filtering and four writes. If Glue had reread the unchanged historical file, the anti join could still have produced four writes from 99,441 incoming rows. A bookmark tracks source progress. The destination check handles repeated business keys.

[Run evidence](architecture/m4-incremental-results.md)

</details>

### Why did four orders consume slightly more DPU-hours than 99,437?

<details>
<summary>Identify work that remains after bookmarking</summary>

Spark still initializes, and this job reads existing orders to detect conflicts and duplicates. The incremental run consumed 0.048333 DPU-hours versus 0.045556 for the initial load. A smaller input alone cannot predict total cost.

</details>

### Can a left anti join update a delivered order?

<details>
<summary>Choose a strategy for changes to existing keys</summary>

An existing ID will be excluded by the join. M4 flags conflicting values for review. If the business needs the latest status, define event ordering and merge updates by key into a transactional table.

[Design and limitations](architecture/m4-incremental-ingestion.md)

</details>

## Lambda and S3 events

### S3 invoked Lambda, but GetObject failed. Which permission should you inspect?

<details>
<summary>Follow the request from the trigger to the file</summary>

A function log showing a failed S3 read means invocation already occurred. Check the execution role actually attached to the function and its access to the landing key. The function’s resource policy determines whether S3 can invoke it. M5 recorded six failed reads under the earlier role.

[Incident evidence](architecture/m5-lambda-results.md#2-troubleshooting-and-recovery)

</details>

### Can an invalid delivery produce a successful Lambda invocation?

<details>
<summary>Separate data quality from execution health</summary>

Yes. Quarantining the bad timestamp and returning normally fulfilled the validation contract. Count quarantine outcomes separately from Lambda Errors. A log metric filter could track them at scale. The lab used existing logs to avoid extra monitoring costs.

With one event per file and no duplicate deliveries, 1,000 handled rejections take 1,000 attempts. Persistent unhandled function errors can take 3,000 attempts under the default asynchronous retry policy.

</details>

### How can one bucket accept uploads and store results without a loop?

<details>
<summary>Define which object keys can invoke the function</summary>

Filter on the landing prefix and lowercase CSV suffix. Write accepted and quarantined files outside that prefix. Check the key again in the handler. Duplicate notifications can still incur repeated work even when the destination key stays the same.

[Routing design](architecture/m5-lambda-validation.md)

</details>

### Why did a 422 ms handler receive 1,545 ms of billed duration?

<details>
<summary>Read the REPORT fields</summary>

The first invocation spent 1,123.02 ms initializing and 421.63 ms running the handler. Together they rounded up to 1,545 ms. Use billed duration for compute estimates and include failed attempts. The two final tests accounted for only 1,816 of the 4,004 billed milliseconds.

[Usage calculation](architecture/m5-lambda-results.md#3-lambda-performance-and-usage)

</details>
