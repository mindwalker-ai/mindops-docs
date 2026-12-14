---
title: Mindy & AIOps Overview
description: What Mindy, Incidents, Topology and the Anomaly Engine do, the separate service they need, its settings, and what data leaves your network.
sidebar:
  order: 1
---

Four parts of MindOps are served by a separate service, **Mindy** (the MindOps intelligence service), not by the MindOps server itself:

| Menu | What it does | Page |
|---|---|---|
| **Mindy** | An assistant that answers questions about your systems from your traces, logs and metrics | [Mindy](/mindops-docs/aiops/mindy/) |
| **Incidents** | One problem per service, built from latency anomalies and error traces | [Incidents](/mindops-docs/aiops/incidents/) |
| **Topology** | A live map of which service calls which, with error rates | [Topology](/mindops-docs/aiops/topology/) |
| **Anomaly Engine** | Checks a service against what is normal for this time of day; feeds anomaly alerts | [Anomaly Engine](/mindops-docs/aiops/anomaly-engine/) |

## What you see without the Mindy service

- The **Mindy** menu item and its button in the header are hidden.
- **Incidents**, **Topology** and **Anomaly Engine** are still in the menu, but each shows *Could not load … from the MindOps backend*.

## How the parts connect

```
browser ──► https://mindops.example.com/api/v1/assistant/... ──► Mindy service (port 8085)
                                                                     │
                       MindOps server ◄── checks each user's session ┤
                       ClickHouse     ◄── reads traces and metrics  ─┤
                       language model ◄── questions to Mindy only   ─┘
```

- The browser reaches Mindy at **`<address in SIGNOZ_GLOBAL_AI__ASSISTANT__URL>/api/v1/assistant/`**. Put Mindy behind the same address as MindOps: your reverse proxy forwards `/api/v1/assistant/*` to Mindy's port 8085 and everything else to MindOps. One address means one certificate and no cross-origin problems.
- Mindy has no user accounts of its own. It sends each request's session to the MindOps server to check it, so a user who logs out of MindOps is logged out of Mindy too, and Mindy uses the user's role (viewer, editor, admin).
- Keep port 8085 reachable only from the reverse proxy (bind it to `127.0.0.1` when both run on one host).

## Settings

**On the MindOps server** (see [Server Configuration](/mindops-docs/manage/configuration/)):

```bash
SIGNOZ_GLOBAL_AI__ASSISTANT__URL=https://mindops.example.com
```

This turns the Mindy menu on. An empty or invalid value turns it off. Restart the MindOps server after changing it.

**On the Mindy service.** Mindy reads variables that start with `MINDOPS_` (from its environment or its `.env` file):

| Purpose | Variable | Notes |
|---|---|---|
| MindOps server, for session checks | `MINDOPS_SIGNOZ_API_URL` | Address of the MindOps server **as seen from Mindy**, for example `http://<mindops-server>:8080` |
| Never skip session checks | `MINDOPS_AUTH_DEV_BYPASS=false` | `true` lets anyone in without logging on. Never use it on a server. |
| ClickHouse | `MINDOPS_CLICKHOUSE_HOST`, `MINDOPS_CLICKHOUSE_PORT` (default `8123`, HTTP), `MINDOPS_CLICKHOUSE_USERNAME`, `MINDOPS_CLICKHOUSE_PASSWORD` | The same ClickHouse that MindOps writes to |
| ClickHouse over TLS | `MINDOPS_CLICKHOUSE_SECURE=true`, `MINDOPS_CLICKHOUSE_CA_CERT=<path to CA file>` | When ClickHouse is on another server |
| Language model | see [Mindy: language model](/mindops-docs/aiops/mindy/#language-model) | Needed for Mindy's answers only |
| Anomaly scan | see [Anomaly Engine](/mindops-docs/aiops/anomaly-engine/#settings) | Needed for anomaly alerts only |

:::danger[Without ClickHouse settings, Mindy shows example data]
When `MINDOPS_CLICKHOUSE_HOST` is not set, Mindy does not fail: it serves **built-in example data**. Incidents and Topology then show services that are not yours, for example `checkout-svc` or `modern-monolith`. If you see those names and they are not yours, ClickHouse is not configured.
:::

Settings are read only at start. After changing the `.env` file, **re-create** the container (for example `docker compose up -d` or `podman-compose up -d`); a plain restart keeps the old environment.

## Data and privacy

- Incidents, Topology and the Anomaly Engine are computed inside Mindy from ClickHouse. **No data goes to a language model** for them.
- Questions to **Mindy** go to the language model you configure, together with the telemetry Mindy reads to answer them: trace and span names, durations, error messages, log lines, metric values, host and service names. That telemetry is sent **as is**. Only log files that a user uploads into a conversation are masked first (card and ID numbers, account numbers, e-mail addresses, phone numbers, tokens and passwords).
- If telemetry must not leave your network, run the model yourself: see [Mindy: language model](/mindops-docs/aiops/mindy/#language-model).

## Check it

1. Log on to MindOps. **Mindy** appears in the menu.
2. Open **Topology**. You see your own services, or *No dependency edges yet* if no service has called another in the last 30 minutes.
3. Open **Incidents**. You see your own services, or *No open problems*.
4. Ask Mindy a question about one of your services. The answer should be about that service. *Mindy belum tersambung ke model bahasa* means the language model is not configured (see [Mindy](/mindops-docs/aiops/mindy/#language-model)).
