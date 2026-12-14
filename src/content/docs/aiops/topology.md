---
title: Topology
description: The Topology map shows which services call which, built from traces, with edges coloured by error rate.
sidebar:
  order: 4
---

**Topology** draws your services and the calls between them, built from your traces. It needs the Mindy service: see [Mindy & AIOps Overview](/mindops-docs/aiops/overview/).

## Read the map

- Each **circle** is a service, database or message queue. Hover over it to see its name.
- Each **arrow** points from the calling service to the called one. The moving dot shows the direction.
- The **colour** of an arrow is the share of calls that failed over the last 30 minutes:

| Colour | Error rate |
|---|---|
| Grey | No errors |
| Orange | Some errors, below 50% |
| Red | 50% or more |

The map covers the **last 30 minutes** (the setting `MINDOPS_CLICKHOUSE_LOOKBACK_MINUTES` on the Mindy service) and refreshes every 30 seconds. You can drag circles and zoom to untangle it.

## What appears on the map

| Edge | Appears when |
|---|---|
| Service → service | A span of one service has a child span in **another** service in the same trace. Both services are instrumented and pass trace context (W3C `traceparent`, which OpenTelemetry does by default). |
| Service → database | A span of the service has the attribute `db.system` (for example `mysql`, `postgresql`, `redis`). The circle is named after that value, so all MySQL servers appear as one `mysql` circle. |
| Service → message queue | A span has `messaging.system` (for example `kafka`, `rabbitmq`). |

OpenTelemetry database and messaging libraries set these attributes for you. Calls that carry none of them (for example a plain HTTP call to a system that sends no traces) do not appear.

*No dependency edges yet* means no such call was seen in the last 30 minutes.

## Ask Mindy

To find out what an issue in one service affects, ask [Mindy](/mindops-docs/aiops/mindy/), for example *What depends on `payments-db`?* Mindy reads the same map and follows it upstream and downstream.
