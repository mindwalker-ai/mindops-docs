---
title: Monitored Nodes
description: How MindOps counts the servers it monitors (nodes), how each server gets its node name, and how to use Settings → Nodes - statuses, registering, CSV import and export, and why a healthy server can show Silent.
sidebar:
  order: 5
---

A **node** is one server that MindOps monitors: a virtual machine or a physical server. MindOps builds that are licensed per node count the nodes and list them on **Settings → Nodes**, so the number in MindOps can be compared with the number in the contract.

:::note[Which MindOps builds]
Node counting, **Settings → Nodes**, the node dashboard and the node-silent alert belong to MindOps builds licensed per node. If your **Settings** menu has no **Nodes** item, your build does not include them. Install the agent the same way: the node name it sends is then one more label you can filter by.
:::

## What counts as one node

| Source | Counted as |
|---|---|
| A virtual machine or physical server | **1 node**, whatever runs on it. Its applications, databases and containers are part of that node |
| Kubernetes | 1 node per worker node. Pods are not counted |
| A log source that is not a server (firewall, CDN, managed database, SaaS) | 1 node each |
| A server that forwards the logs of other servers (rsyslog, Logstash) | Only the forwarding server. Do not forward: install the agent on each server |

The number billed is the **most nodes active at the same time** in the billing period, so a server that is replaced by a new one is not counted twice. The total log volume of all nodes together stays within the sizing of your installation ([Capacity Planning](/mindops-docs/install/capacity-planning/)).

## How a server gets its node name

Every log line carries the resource attribute `mindops.node.name`, and MindOps counts its distinct values.

1. **The agent sets it.** `mindops.node.name` and `mindops.node.role` are part of `OTEL_RESOURCE_ATTRIBUTES` in the agent's environment file ([step 5 of the agent install](/mindops-docs/collection-agents/linux-agent/#51-set-the-values-for-this-server)). The agent adds them to everything that passes through it, including the logs and traces of applications and containers on the same server.
2. **Otherwise MindOps takes `host.name`** when the data arrives.
3. **Never `service.name`.** An application is not a node. Data with neither attribute is not counted; the node dashboard lists it under *Sources without a node label*.

Rules for the name:

- Letters, digits, `.`, `_` and `-` only, at most 253 characters.
- **Case counts:** `DB01` and `db01` are two different nodes.
- **Choose it once.** Renaming a node on **Settings → Nodes** does not rename the data that arrives: the name on the server must change too.

## Settings → Nodes

The page lists the servers your administrator registered, and whether each one sends logs.

| Box | Meaning |
|---|---|
| **Package** | Nodes in your package. With a [subscription license](/mindops-docs/manage/subscription/) installed, it is the node count of the license. Without one, it is set by the MindOps administrator on the server, not in the UI |
| **Registered** | Entries in the list. More than the package shows a warning; nothing is blocked and data keeps flowing |
| **Active**, **Silent**, **No logs yet** | Registered nodes by status (below) |
| **Not registered** | Servers that sent a log line in the last 15 minutes but are not in the list |

### Statuses

| Status | Rule |
|---|---|
| **Active** | The node's newest log line is at most **15 minutes** old |
| **Silent** | The node has logs within the log retention, but none in the last 15 minutes |
| **No logs yet** | Registered, but no logs within the retention: the agent is not installed yet, or its node name differs from the registered one |

The status reads:

- **Logs only.** Metrics and traces do not count. A database server that writes a few log lines an hour is **Silent** between them, while its metrics arrive every minute.
- **The time the server wrote into each log line.** If the server's clock is behind, its logs look older than they are, and the node turns Silent that much earlier.
- **Names exactly as written.** A registered name matches only an identical `mindops.node.name`.

**Last log** is exact for the last hour. For older logs it is rounded to 30 minutes.

### Register the servers

There are two ways, and you can mix them:

- **Install first, register after.** Each server with a running agent appears under **Not registered** within a minute or two. **Register** adds one, **Register all** adds them all, with the role the agent sends. **Register all** only adds: an entry registered in the meantime keeps its role and description.
- **Register first, install after.** **Add node** or **Import CSV** with the names from your server inventory. Each entry shows **No logs yet** until its agent sends the first log line, then **Active**.

Everyone can view the page and export it. Only administrators can add, edit, delete, import or register; each change is recorded in the **Security log** (`node.created`, `node.updated`, `node.deleted`, `node.imported`).

### Edit and delete

- **Edit** changes the role and description. Renaming does not rename the data: change `mindops.node.name` on the server as well and restart its agent.
- **Delete** removes the entry only. Its logs stay. If the server still sends logs, it shows up again under **Not registered**.
- **A retired server:** delete it from the list, and silence its node-silent alert with a [planned maintenance](/mindops-docs/alerts/planned-maintenance-and-routing/) window. The alert stops by itself after 7 days.

### Import and export CSV

- The file has a header row naming `name`, `role` and `description`, in any order and any case. Other columns are ignored, so an exported file imports back.
- At most 1 MiB and 500 rows. Files saved by Excel work: byte order mark, Windows line endings, and semicolons or tabs instead of commas.
- You see a preview first: new, changed, unchanged, and rows with errors.
- The import is all or nothing: with any error row, nothing is saved.
- A row for an existing node replaces its role and description, so an empty cell clears that field. Nodes missing from the file are never deleted.
- **Export CSV** writes `name,role,description,status,last_log,registered_at`, with times in ISO 8601, UTC. A cell that a spreadsheet would run as a formula (starting with `=`, `+`, `-` or `@`) gets a leading `'`; importing the file removes it again.

The export is the list to attach to a report that must show the monitored servers.

## Dashboard and alert

Two more views come with the MindOps release:

| | Where | Shows |
|---|---|---|
| **Monitored nodes dashboard** | `deploy/mindops/dashboards/nodes.json`, imported with [Import JSON](/mindops-docs/dashboards/import-and-share/) | Nodes active now; nodes billed (the most active at the same time in the range, per 30 minutes); nodes over time; one row per node with role, status and log count; sources without a node label |
| **MindOps – node silent** alert | `deploy/mindops/alerts/mindops-node-silent.json`, installed with the built-in alert rules | One alert per node that sent logs in the last 7 days but none in the last 15 minutes: the server is down or its agent stopped |
| **Management view dashboard** | `deploy/mindops/dashboards/management.json`, imported the same way | Every application on one screen: applications, components not answering now, request error rate and active nodes; one row per application with availability, requests, error % and p95 latency; the components down with the last time they answered; and components down and failed requests per application over time |

An **application** is the first part of `service.name` (`simari-apache` and `simari-web` are both SIMARI). A **component** is an availability check (an `httpcheck.status` of class 2xx or a `tcpcheck.status`) that reported in the last hour, so a check you removed does not count as down. Requests are server spans, so an application that sends no traces shows empty request columns.

Neither the node dashboard nor the alert can see the registered list, so **No logs yet** appears only on **Settings → Nodes**. While you install agents, watch that page until every registered server is **Active**.

## When the page does not show what you expect

| What you see | Cause | What to do |
|---|---|---|
| A registered server stays **No logs yet**, and a similar name appears under **Not registered** | The names differ, often in case or by a domain suffix | Make them identical: edit the entry, or change `mindops.node.name` on the server and restart its agent |
| A container ID (such as `3f2a9c1d7e44`) or `localhost` under **Not registered** | That data has no `mindops.node.name`, so `host.name` was used | Set `mindops.node.name` in the agent of the server the data comes from ([step 5.4](/mindops-docs/collection-agents/linux-agent/#54-the-environment-file)) and restart it. Delete the wrong entry if someone registered it |
| Several servers appear as one node | They share a host name (for example `localhost`) and send no node name | Give each server its own `mindops.node.name` |
| A healthy server shows **Silent** | It writes few log lines (typical for a database server), or its clock is behind | Check its metrics: **Metrics Explorer**, `system.cpu.utilization`, filter `host.name`. Check the clock: `timedatectl`, and `date -u` against a clock you trust. If metrics arrive, Silent means "no recent log line", not "down" |
| The **Role** column is empty | The entry was registered while the agent sent no `mindops.node.role` | Edit the entry, or import a CSV with a `role` column. Set `mindops.node.role` on the agent for future registrations |
| The list shows no statuses | MindOps cannot read its telemetry database at the moment | The list and its changes still work. Statuses return when the database is reachable |

## Limits

- Logs stored before node counting was enabled have no node name. Time ranges that start before that show those sources as unlabelled.
- The Kubernetes agent that sets the node name from the worker node is not available yet.
- Firewall and CDN logs (for example Cloudflare) cannot be received yet: MindOps accepts OTLP only, no syslog or log push.
