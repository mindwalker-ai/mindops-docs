---
title: What Is on Your Server?
description: Find out what runs on a server, which MindOps agent module each service needs, and how modules are added to the base agent.
sidebar:
  order: 1
---

The base agent from [Install the Agent on a Linux Server](/mindops-docs/collection-agents/linux-agent/) is the same on every server: host metrics and system logs. What differs from server to server is **what runs on it**: a web server, a database, an application that writes its own log files. Each of those gets a **module**: one small file that adds the receivers and pipeline for that service. The base file is never edited.

## 1. Find out what runs on this server

```bash
systemctl list-units --type=service --state=running --no-pager --no-legend | awk '{print $1}' | grep -Ei 'nginx|apache2|httpd|mysql|mariadb|postgres|docker|podman|php|tomcat|redis' || echo "none of the known services found"
ss -tlnp | awk 'NR>1 {print $4, $6}' | sort -u
ls -d /var/log/nginx /var/log/apache2 /var/log/httpd 2>/dev/null
```

The first command lists known services that are running, the second lists every listening port with its process, and the third shows which web server log folders exist.

## 2. Pick the modules

| You found | Add | What you get |
|---|---|---|
| `nginx` | [NGINX module](/mindops-docs/collection-agents/modules/nginx/) | Connection and request metrics, access and error logs |
| `apache2` or `httpd` | [Apache module](/mindops-docs/collection-agents/modules/apache/) | Request and worker metrics, access and error logs |
| `mysql` or `mariadb` | [MySQL and MariaDB module](/mindops-docs/collection-agents/modules/mysql/) | Connections, queries, buffer pool, locks, replication |
| `postgresql` | [PostgreSQL module](/mindops-docs/collection-agents/modules/postgresql/) | Backends, commits, rollbacks, database size |
| `/opt/zimbra` (a Zimbra proxy or MTA server) | [Zimbra module](/mindops-docs/collection-agents/modules/zimbra/) | Port checks, proxy access log, antivirus update log, masked mail logs |
| `docker` | [Docker Containers module](/mindops-docs/collection-agents/modules/docker-containers/) | The log of each container with its name; traces from applications in containers |
| `podman` | [Podman Containers module](/mindops-docs/collection-agents/modules/podman-containers/) | Where the container logs are (the base agent already collects them); traces from applications in containers |
| Any server with web or application services | [Service Status module](/mindops-docs/collection-agents/modules/service-status/) (systemd 245 or newer) | `active` or `failed` for each service you list |
| A web application served from this server | [Local Web Check module](/mindops-docs/collection-agents/modules/local-web-check/) | Whether the site answers from inside the server, and how fast |
| An application that writes log files | Step 10 of [Install the Agent](/mindops-docs/collection-agents/linux-agent/#10-add-more-log-files-optional) | Its log lines, with the file name as a label |
| A PHP application you cannot instrument with the extension (older PHP, no Composer) | [PHP tracing without an extension](/mindops-docs/collection-agents/modules/php-tracing/) | The application in Services, one trace per sampled request |
| An application you cannot change: a compiled program (Go, Rust, C++), a vendor product (kernel 5.8 or newer, or RHEL 8) | [OBI](/mindops-docs/collection-agents/modules/obi/) | The application in Services, one trace per request, without changing or restarting it |
| Software that cannot send traces (mail server, vendor application, database) | [Synthetic probes](/mindops-docs/collection-agents/modules/synthetic-probe/) | The service in Services and Traces: does it answer, and how fast |
| An application you wrote (Java, Python, Node.js, Go, ...) | [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/), then the page of its language under [Instrumentation](/mindops-docs/instrumentation/overview/) | Traces, and from them the Services view |

Add the modules one at a time, and check each one in MindOps before the next. A server with a web server **and** a database gets two modules.

:::note[Not covered yet]
Zimbra mailbox and LDAP servers have no module page yet. Until they do, install the base agent and use step 10 to collect their log files.
:::

:::caution[The privacy module comes first]
Every module in this section that sends logs or traces lists the processor `transform/masking_pii` in its pipeline. Register the [privacy module](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) before any of them; otherwise `validate` fails with an error about an undefined processor, and the agent keeps its old configuration.
:::

## How a module works

A module is one file, `/etc/otelcol-contrib/<name>.yaml`, plus one `--config=` entry in `OTELCOL_OPTIONS`. The pages in this section give you the file and the registration command; the registration block is always the same and is safe to run twice:

- It adds the module to `/etc/otelcol-contrib/mindops.env` only if it is not there yet.
- It runs `validate` first. If the configuration is wrong, the agent is **not** restarted and keeps running with the old one.

**Order matters when two files set the processors of the same pipeline:** the file registered later replaces the list of the earlier one. That is how a cleanup module (for example one that removes query strings from web logs) works, so register it **after** the module it cleans. It is also why the privacy module, which sets the base `logs` and `traces` pipelines, must not be followed by another file that sets those two. After every module, run [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered).

## Check the agent before adding anything

```bash
systemctl is-active otelcol-contrib
curl -s --max-time 2 127.0.0.1:13133; echo
```

**Expected:** `active` and `{"status":"Server available",...}`. If not, fix that first: [Agent Troubleshooting](/mindops-docs/collection-agents/agent-troubleshooting/).
