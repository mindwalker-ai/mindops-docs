---
title: ClickHouse Queries
description: Write raw ClickHouse SQL for MindOps panels and alerts - the real table and column names for traces and logs, the time variables, and example queries.
---

MindOps stores every trace, log, and metric in ClickHouse. The ClickHouse query mode lets you write SQL directly against those tables when the Query Builder is not expressive enough: joins, window functions, subqueries, or unusual aggregates.

## When to use raw SQL

Switch a panel or alert to ClickHouse mode when you need to:

- Join across signals or against a lookup.
- Use window functions or `arrayJoin`.
- Compute a column the Builder cannot express.
- Reuse an existing SQL report.

For simpler questions, the [Query Builder](/mindops-docs/querying/query-builder/) is faster and less error-prone. For **metrics**, use the Query Builder or [PromQL](/mindops-docs/querying/promql/): metric samples and their labels are stored in separate tables, and the Builder joins them for you.

## Tables

Use the `distributed_` tables: they read from every ClickHouse node.

| Signal | Table | Resource table (for fast filtering) |
|---|---|---|
| Traces (spans) | `signoz_traces.distributed_signoz_index_v3` | `signoz_traces.distributed_traces_v3_resource` |
| Logs | `signoz_logs.distributed_logs_v2` | `signoz_logs.distributed_logs_v2_resource` |
| Exceptions | `signoz_traces.distributed_signoz_error_index_v2` | |

### Trace columns (`distributed_signoz_index_v3`)

| Column | Meaning |
|---|---|
| `timestamp` | Span start (a date-time) |
| `ts_bucket_start` | Start of the time bucket the row is stored in (Unix seconds); filter on it for speed |
| `resource_fingerprint` | Links the span to its resource attributes |
| `trace_id`, `span_id`, `parent_span_id` | Identifiers |
| `name` | Operation name |
| `kind_string` | Span kind as text (server, client, internal, ...) |
| `duration_nano` | Duration in nanoseconds |
| `status_code_string`, `has_error` | Span status |
| `response_status_code`, `http_method`, `http_host`, `db_name`, `db_operation` | Common attributes as their own columns |
| `resource_string_service$$name` | The service name |
| `attributes_string['key']`, `attributes_number['key']`, `attributes_bool['key']` | Span attributes |
| `resources_string['key']` | Resource attributes, for example `resources_string['host.name']` |

### Log columns (`distributed_logs_v2`)

| Column | Meaning |
|---|---|
| `timestamp` | Log time, in **nanoseconds** since 1970 (a number, not a date-time) |
| `ts_bucket_start`, `resource_fingerprint` | As for traces |
| `severity_text`, `severity_number` | Level (`INFO`, `ERROR`, ...) |
| `body` | The log message |
| `trace_id`, `span_id` | The trace the log belongs to, if any |
| `attributes_string['key']`, `attributes_number['key']`, `attributes_bool['key']` | Log attributes |
| `resources_string['key']` | Resource attributes, for example `resources_string['service.name']` |

## Time variables

MindOps replaces these variables with the selected time range before it runs the query. Without them the query scans the whole table.

| Variable | Value | Use with |
|---|---|---|
| `$start_datetime`, `$end_datetime` | a date-time | trace `timestamp` |
| `$start_timestamp_nano`, `$end_timestamp_nano` | nanoseconds | log `timestamp` |
| `$start_timestamp`, `$end_timestamp` | seconds | `ts_bucket_start` |
| `$start_timestamp_ms`, `$end_timestamp_ms` | milliseconds | your own columns |

In **alert** queries the same variables are written as `{{.start_datetime}}`, `{{.end_datetime}}`, `{{.start_timestamp}}`, `{{.end_timestamp}}`, as in the template MindOps fills in when you create an alert.

### Timestamp bucketing for distributed_signoz_index_v3

Trace and log rows are stored in time buckets. Add a condition on `ts_bucket_start` next to the one on `timestamp`, so ClickHouse reads only the buckets in range. Start it 30 minutes (1800 seconds) earlier, because a bucket that started before the range can hold rows inside it:

```sql
AND timestamp >= $start_datetime AND timestamp <= $end_datetime
AND ts_bucket_start >= $start_timestamp - 1800 AND ts_bucket_start <= $end_timestamp
```

## Required output shape

| Panel or use | Return |
|---|---|
| Time series panel, alert | a time column (`ts` or `interval`) and a number column named `value`; other columns become series labels |
| Table or value panel | any columns; a single `value` for a value panel |

## Example queries

Spans per minute:

```sql
SELECT toStartOfInterval(timestamp, INTERVAL 60 SECOND) AS ts, count() AS value
FROM signoz_traces.distributed_signoz_index_v3
WHERE timestamp >= $start_datetime AND timestamp <= $end_datetime
  AND ts_bucket_start >= $start_timestamp - 1800 AND ts_bucket_start <= $end_timestamp
GROUP BY ts
ORDER BY ts
```

Average duration per service, per minute (the same query MindOps fills in for a new trace alert in ClickHouse mode):

```sql
SELECT
  toStartOfInterval(timestamp, INTERVAL 1 MINUTE) AS interval,
  resource_string_service$$name AS `service.name`,
  toFloat64(avg(duration_nano)) AS value
FROM signoz_traces.distributed_signoz_index_v3
WHERE resource_string_service$$name != ''
  AND timestamp BETWEEN {{.start_datetime}} AND {{.end_datetime}}
  AND ts_bucket_start BETWEEN {{.start_timestamp}} - 1800 AND {{.end_timestamp}}
GROUP BY (`service.name`, interval);
```

The 100 most recent error logs:

```sql
SELECT timestamp, body
FROM signoz_logs.distributed_logs_v2
WHERE timestamp >= $start_timestamp_nano AND timestamp <= $end_timestamp_nano
  AND ts_bucket_start >= $start_timestamp - 1800 AND ts_bucket_start <= $end_timestamp
  AND severity_text = 'ERROR'
ORDER BY timestamp DESC
LIMIT 100
```

Exceptions per service, per minute (the template of an [exceptions alert](/mindops-docs/alerts/anomaly-and-exceptions-alerts/#exceptions-alerts)):

```sql
SELECT
  count() AS value,
  toStartOfInterval(timestamp, toIntervalMinute(1)) AS interval,
  serviceName
FROM signoz_traces.distributed_signoz_error_index_v2
WHERE timestamp BETWEEN {{.start_datetime}} AND {{.end_datetime}}
GROUP BY serviceName, interval;
```

:::tip[Filter on a resource attribute quickly]
To filter by a resource attribute such as `service.name`, select the matching `fingerprint` from the resource table first, and keep only spans or logs whose `resource_fingerprint` is in that list:

```sql
WITH __resource_filter AS (
  SELECT fingerprint FROM signoz_logs.distributed_logs_v2_resource
  WHERE seen_at_ts_bucket_start >= $start_timestamp - 1800 AND seen_at_ts_bucket_start <= $end_timestamp
)
SELECT timestamp, body
FROM signoz_logs.distributed_logs_v2
WHERE resource_fingerprint GLOBAL IN (SELECT fingerprint FROM __resource_filter)
  AND timestamp >= $start_timestamp_nano AND timestamp <= $end_timestamp_nano
  AND ts_bucket_start >= $start_timestamp - 1800 AND ts_bucket_start <= $end_timestamp
ORDER BY timestamp DESC
LIMIT 100
```

Add your condition to the `WHERE` of the resource query.
:::

## Using SQL in alerts

The same SQL drives alerts: return a `value` column and a time column, and set a threshold condition on the value. Use the `{{.variable}}` form of the time variables in alert queries.

:::caution
Always limit the time range with the variables above. A query over the whole table is slow and puts load on ClickHouse for every user.
:::
