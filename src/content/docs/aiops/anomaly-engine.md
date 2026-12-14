---
title: Anomaly Engine
description: Compare a service with what is normal for this time of day, run the seasonal scan, and turn its score into anomaly alerts for latency, error rate and traffic drops.
sidebar:
  order: 5
---

A fixed threshold such as "p95 above 800 ms" is too tight at the busiest hour and too loose at night. The Anomaly Engine compares a service with **the same time of day on earlier days** instead, and says how unusual the latest value is. It needs the Mindy service: see [Mindy & AIOps Overview](/mindops-docs/aiops/overview/).

It is used in three places:

| Where | What it does |
|---|---|
| **Anomaly Engine** page | Shows the settings and checks one service on demand |
| **Seasonal scan** (background) | Scores every service every few minutes and exports the score as a metric |
| **Anomaly alerts** | Ordinary metric alerts on that score; they colour services in **Services** |

## How the score works

1. The service's values are grouped into time buckets, for example one per hour.
2. The **expected** value of the latest bucket is the median of the buckets at the same time of day on earlier days.
3. The usual spread is measured the same robust way (median absolute deviation), with a minimum so that a nearly flat history cannot turn a tiny change into an alarm.
4. **Score** = (latest − expected) ÷ (k × usual spread), with k = 3 (`MINDOPS_ANOMALY_K`, used by both the check and the scan). A score of 1 or more (or −1 or less) is unusual.

| Score (absolute) | Severity |
|---|---|
| below 1 | none |
| 1 to below 2 | low |
| 2 to below 3 | medium |
| 3 or more | high |

A service needs **at least two seasons of history** (two days with a daily season) before it gets a score. Until then the result is *insufficient data*, which is normal for a new service.

## Check one service

On the **Anomaly Engine** page:

- **Current thresholds** shows the settings of the on-demand check.
- **Run a check**: type the service name exactly as it appears in **Services**, then **Check**. The result shows the severity, the latest p95 latency, the expected value, the number of buckets used, and the reason.

The on-demand check looks at **p95 latency** only, in 1-hour buckets over the last 3 days. Mindy uses the same check when you ask whether a service is unusual.

| Setting on the page | Variable on the Mindy service | Default |
|---|---|---|
| Bucket (min) | `MINDOPS_ANOMALY_BUCKET_MINUTES` | `60` |
| Buckets / season | `MINDOPS_ANOMALY_PERIOD_BUCKETS` | `24` (one day of 1-hour buckets) |
| History lookback (min) | `MINDOPS_ANOMALY_SERIES_LOOKBACK_MINUTES` | `4320` (3 days) |
| k (MAD multiplier) | `MINDOPS_ANOMALY_K` | `3.0` |
| Ratio (heuristic) | `MINDOPS_CLICKHOUSE_ANOMALY_RATIO` | `2.0`; used by [Incidents](/mindops-docs/aiops/incidents/), not by this check |

## Seasonal scan and anomaly alerts

The background scan scores **every** service on three signals:

| Signal | Counts as a problem when it | Minimum spread |
|---|---|---|
| `requests_per_min` (traffic) | goes **up or down**; a drop gives a negative score | random variation of the request count |
| `error_rate` | goes up | 1 percentage point |
| `latency_p95` | goes up | 10% of the usual value, at least 5 ms |

Error rate and latency are scored only when the latest bucket has at least 20 requests, so a quiet service with a few slow requests does not raise an alarm.

### Settings

On the Mindy service:

```bash
MINDOPS_ANOMALY_SCAN_INTERVAL_SECONDS=300                      # 0 (default) = scan off
MINDOPS_OTLP_METRICS_ENDPOINT=http://<mindops-ingester>:4318   # where the score is sent
```

| Setting | Variable | Default |
|---|---|---|
| Time between scans | `MINDOPS_ANOMALY_SCAN_INTERVAL_SECONDS` | `0` (off) |
| Bucket size | `MINDOPS_ANOMALY_SCAN_BUCKET_MINUTES` | `15` |
| Buckets per season | `MINDOPS_ANOMALY_SCAN_PERIOD_BUCKETS` | `96` (one day) |
| History | `MINDOPS_ANOMALY_SCAN_LOOKBACK_MINUTES` | `4320` (3 days) |
| Score export address | `MINDOPS_OTLP_METRICS_ENDPOINT` | not set: no export, no alerts |
| Export interval | `MINDOPS_OTLP_EXPORT_INTERVAL_SECONDS` | `60` |

`MINDOPS_OTLP_METRICS_ENDPOINT` is the OTLP/HTTP address (port 4318) of the MindOps ingester as seen from Mindy, without `/v1/metrics`.

The history must cover at least two seasons plus one bucket. If it does not, the Mindy service **does not start** and its log names the minimum. Re-create the container after changing these settings.

:::tip[Weekly season]
When weekends are quieter than weekdays, a daily season reads every Saturday as a traffic drop. Once services have at least 15 days of traces, switch to a weekly season:

```bash
MINDOPS_ANOMALY_SCAN_PERIOD_BUCKETS=672      # 7 days of 15-minute buckets
MINDOPS_ANOMALY_SCAN_LOOKBACK_MINUTES=30240  # 21 days
```
:::

### The score metric

Each scan is exported as the gauge **`mindops.anomaly.score`**, one series per service and signal:

| Label | Value |
|---|---|
| `mindops.service` | The service name |
| `mindops.signal` | `requests_per_min`, `error_rate` or `latency_p95` |

Error rate and latency are exported as 0 when they go **down**, so only increases can fire. If scans stop for more than two intervals, the score is no longer exported; alerts then stop instead of firing on old data. Services with insufficient data are not exported.

Check it: within a few minutes after the first scan, the Metrics Explorer lists `mindops.anomaly.score`.

### Create the anomaly alerts

Create two metric alerts (**Alerts → New Alert → Metrics**). See [Building Metric, Log & Trace Alerts](/mindops-docs/alerts/metric-log-trace-alerts/) for the general steps.

| | Latency or error rate above usual | Traffic below usual |
|---|---|---|
| Metric | `mindops.anomaly.score` | `mindops.anomaly.score` |
| Aggregation | max over time, max over space | min over time, min over space |
| Filter | `mindops.signal IN ['latency_p95', 'error_rate']` | `mindops.signal = 'requests_per_min'` |
| Group by | `mindops.service` | `mindops.service` |
| Thresholds | **Add Threshold**: warning above `1`, critical above `3` | warning below `-1`, critical below `-3` |
| Evaluation | every 5 minutes over the last 15 minutes, condition met at least once | same |
| Notification grouping | by `mindops.service` | by `mindops.service` |

Grouping by `mindops.service` gives one alert per service, so a critical on one service never hides a warning on another. While such an alert fires, the service shows **Warning** or **Critical** in **Services**.

**How fast:** with the defaults an anomaly can take up to about 25 minutes to fire: up to 15 minutes for the bucket to close, 5 for the next scan, 1 for the export, and 5 for the next alert evaluation. Smaller buckets react faster but are noisier.

### Test it

1. Create the alerts with a test notification channel.
2. Cause a latency spike or stop one service's traffic for longer than one bucket.
3. Within about 25 minutes the alert fires with `mindops.service=<that service>`, and the service turns yellow or red in **Services**.
4. Normally quiet hours should stay green; if they do not, use a weekly season or a larger bucket.
