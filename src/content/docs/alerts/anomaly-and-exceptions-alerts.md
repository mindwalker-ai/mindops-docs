---
title: Anomaly & Exceptions Alerts
description: Anomaly alerts through the Mindy seasonal scan, and exceptions alerts built on a ClickHouse query over captured exceptions.
---

## Anomaly alerts

There is no separate *Anomaly* choice when you create an alert: the choices are **Metrics**, **Logs**, **Traces** and **Exceptions**. Anomaly alerts are built in two steps instead:

1. The [Anomaly Engine](/mindops-docs/aiops/anomaly-engine/) of the Mindy service scores every service against what is normal for this time of day, for latency, error rate and traffic, and exports the score as the metric `mindops.anomaly.score`.
2. A **Metrics** alert fires on that score.

The setup, the settings and the two ready-made alert definitions are in [Anomaly Engine: seasonal scan and anomaly alerts](/mindops-docs/aiops/anomaly-engine/#seasonal-scan-and-anomaly-alerts). This needs the Mindy service.

Without Mindy, use a fixed threshold over a longer window, for example "error rate above 5% for 10 minutes" instead of "above 1% right now". See [Building Metric, Log & Trace Alerts](/mindops-docs/alerts/metric-log-trace-alerts/).

## Exceptions alerts

An exceptions alert counts the exceptions that your instrumentation records with traces (exception type, message and stack trace), and fires when the count crosses a threshold.

**Before you start:** your applications send traces with exceptions recorded on the spans. Check that they appear under **Exceptions** in MindOps. See [Exception Monitoring](/mindops-docs/exceptions/overview/).

### How it is built

When you choose **Exceptions** as the alert type, MindOps opens the alert with a **ClickHouse query** already filled in. It counts exceptions per service in each minute:

```sql
SELECT
  count() as value,
  toStartOfInterval(timestamp, toIntervalMinute(1)) AS interval,
  serviceName
FROM signoz_traces.distributed_signoz_error_index_v2
WHERE exceptionType !='OSError'
AND timestamp BETWEEN {{.start_datetime}} AND {{.end_datetime}}
GROUP BY serviceName, interval;
```

| Part | Meaning |
|---|---|
| `value` | The number the threshold is compared with; the alias is required |
| `interval` | The time bucket; the alias is required |
| `serviceName` | Each service gets its own alert series |
| `{{.start_datetime}}`, `{{.end_datetime}}` | Filled in by MindOps with the evaluation window |
| `exceptionType !='OSError'` | An example filter; change or remove it |

Then set the condition (for example **above 50**), the evaluation window, the severity and the notification channel, as for any other alert.

### Examples

Change the `WHERE` part of the query:

| Goal | `WHERE` part |
|---|---|
| Only one service | `WHERE serviceName = 'payments' AND timestamp BETWEEN {{.start_datetime}} AND {{.end_datetime}}` |
| Only one exception type | `WHERE exceptionType = 'TimeoutError' AND timestamp BETWEEN {{.start_datetime}} AND {{.end_datetime}}` |
| All exceptions | `WHERE timestamp BETWEEN {{.start_datetime}} AND {{.end_datetime}}` |

There is no built-in "new exception type" mode: an exceptions alert fires on a count. To be told about exception types you have not seen before, alert on a low count (above 0) for a narrow filter, or review the **Exceptions** list after each release.

For other thresholds, return to [metric, log & trace alerts](/mindops-docs/alerts/metric-log-trace-alerts/).
