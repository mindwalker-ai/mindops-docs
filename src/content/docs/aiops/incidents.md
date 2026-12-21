---
title: Incidents
description: The Incidents queue groups latency anomalies and error traces into one problem per service, worst first. How problems are found, what severity means, and how to investigate.
sidebar:
  order: 3
---

**Incidents** shows the services that have a problem **right now**, one row per service, worst first. Many alerts about the same service become one problem, so you start with the service that matters most. It needs the Mindy service: see [Mindy & AIOps Overview](/mindops-docs/aiops/overview/).

The list refreshes every 15 seconds.

## How a problem is found

Each time the list loads, Mindy reads two kinds of signals from ClickHouse:

| Signal | Rule |
|---|---|
| **Latency anomaly** | The service's p95 latency in the **last 30 minutes** is at least **2 times** its p95 over the 24 hours before. Always counted as high severity. |
| **Error trace** | Up to **10 error traces** of the last 24.5 hours (the 30-minute window plus the 24-hour baseline), the slowest first. |

All signals of the same service become **one problem**:

| Severity | When |
|---|---|
| **High** | A latency anomaly, or 5 or more error traces |
| **Medium** | 1 to 4 error traces |

The list is computed fresh each time. A problem disappears by itself once its signals are gone. You can also **resolve** it yourself and leave a note: see [Resolve a problem](#resolve-a-problem). To track who handles what beyond that, use [alerts](/mindops-docs/alerts/overview/) with your ticketing or on-call channel.

:::note[Limits of this version]
At most 10 error traces are read across **all** services together, so a busy system may show errors from only a few services. Use the **Services** page or an error-rate [alert](/mindops-docs/alerts/overview/) to see every erroring service.
:::

## The list

| Column | Meaning |
|---|---|
| **Severity** | High or medium, as above |
| **Service** | The service with the problem |
| **Signals** | For example *1 anomali latensi · 3 trace error* |
| **Errors** | Number of error traces |
| **Exemplar trace** | The ID of one trace to start with |

## Investigate a problem

Click a row to open its details. The service name and the exemplar trace there open the service's page and the trace.

- **Anomalies**: the latency anomalies, with the current value and the baseline in milliseconds.
- **Error traces**: each trace with its operation and duration; click one to open it.
- **Resolve**: closes the problem with an optional note (see below).
- **Analyze with Mindy**: starts a [Mindy](/mindops-docs/aiops/mindy/) conversation that asks for the likely cause and what to do, with the service as context.

If the details say *Could not load this incident*, its signals are gone since the list loaded: the problem has resolved itself.

## Resolve a problem

The queue has two tabs, **Open** and **Resolved**.

1. Open a problem and fill in the **Resolve** form. The note is optional (up to 2000 characters).
2. The problem moves to **Resolved**. Its details show who resolved it, when, and the note. The **Last resolved** column shows the time.
3. Each resolution is also written to the audit trail.

**It can reopen.** A resolved problem comes back to **Open**, marked **REOPENED**, when a newer signal arrives: an error trace after the time you resolved it, or a latency anomaly whose whole 30-minute window starts after it. Resolving does not silence a service that keeps failing.

Resolutions are kept in a file on the Mindy service (`MINDOPS_INCIDENT_STATE_PATH`, on the `mindy-data` volume in the Mindy compose file), so a restart or an update does not reopen them. If you run Mindy without that volume, resolutions are lost when the container is re-created.

When the MindOps [subscription](/mindops-docs/manage/subscription/) is read-only, resolving is refused; the queue stays viewable.

## Tune it

On the Mindy service (re-create the container after changing):

| Setting | Variable | Default |
|---|---|---|
| "Recent" window for latency | `MINDOPS_CLICKHOUSE_LOOKBACK_MINUTES` | `30` |
| Baseline period before it | `MINDOPS_CLICKHOUSE_BASELINE_MINUTES` | `1440` (24 hours) |
| How many times slower counts as an anomaly | `MINDOPS_CLICKHOUSE_ANOMALY_RATIO` | `2.0` |

A lower ratio finds smaller slowdowns but shows more problems.
