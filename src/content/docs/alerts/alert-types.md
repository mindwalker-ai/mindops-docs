---
title: Alert Types
description: Understand the alert types available in MindOps - metric, log, trace and exceptions - and learn when to reach for each one.
---

MindOps lets you turn any signal flowing into ClickHouse into a proactive alert. Picking the right alert type keeps your rules accurate and your on-call rotation calm. This page walks through every type and the situations it fits best.

## The alert catalog

| Type | Evaluates | Typical use |
|------|-----------|-------------|
| Metric | Time series from metrics | SLOs, saturation, throughput, latency percentiles |
| Log | Counts or aggregations over logs | Error keyword spikes, audit events, missing heartbeats |
| Trace | Aggregations over spans | Endpoint error rate, p99 latency, slow dependencies |
| Exceptions | Captured application exceptions | New or surging crashes and stack traces |

## Metric alerts

Metric alerts fire on numeric time series such as CPU usage, request rate, queue depth, or any custom gauge. Use them when you already emit a clean metric and want a static threshold, for example "memory above 85% for 5 minutes."

## Log alerts

Log alerts run an aggregation over your log stream and compare the result to a threshold. They shine when the symptom only appears in text: counting `level=error` lines, watching for a specific message, or alerting when an expected log stops arriving.

## Trace alerts

Trace alerts aggregate over spans, so they understand service, operation, and status. Reach for them to watch an endpoint's error percentage, its p95/p99 duration, or the latency of a downstream call. They are the most direct way to alert on distributed-tracing health.

## Exceptions alerts

Exceptions alerts count the exceptions captured by your instrumentation, per service, and fire when the count crosses a threshold. They start from a ready-made ClickHouse query: see [Exceptions alerts](/mindops-docs/alerts/anomaly-and-exceptions-alerts/#exceptions-alerts).

:::tip
Pair an exceptions alert on one critical service with a trace alert for "error rate" to catch both specific failures and broad regressions.
:::

## Not available

- **Anomaly alerts** (a learned baseline): MindOps has no such alert type. See [Anomaly alerts: not available](/mindops-docs/alerts/anomaly-and-exceptions-alerts/#anomaly-alerts-not-available).
- **Apdex alerts:** Apdex is shown per service in **Services**, but it is not an alert type. Alert on latency with a trace alert instead.

## Choosing quickly

- Need a hard limit on a number you already emit? **Metric.**
- The evidence lives in log text? **Log.**
- It is about an endpoint or span behavior? **Trace.**
- You care about crashes and stack traces? **Exceptions.**

See [Building metric, log & trace alerts](/mindops-docs/alerts/metric-log-trace-alerts/) to assemble your first rule.
