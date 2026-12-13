---
title: Plan a Server Integration
description: What to agree, check and decide before you install the MindOps agent on a server - access through a jump host or a remote desktop, servers without internet, old and minimal systems, SELinux, containers, quiet database servers, personal data, and the evidence to hand over.
sidebar:
  order: 2
---

Every server is a little different: how you reach it, what runs on it, what its owner allows. Spend ten minutes on this page before you [install the agent](/mindops-docs/collection-agents/linux-agent/), and the install itself goes in one pass.

## 1. Agree with the server owner

Get these in writing before you touch the server:

| Item | Why |
|---|---|
| Permission for **this** server, with what will change: one package, one service user, read access to the log files you name, and restarts of the agent only | The agent install restarts no application. A module that changes a web server's configuration says so on its page, and needs its own agreement |
| The **node name** from their server inventory | MindOps counts and lists servers by it ([Monitored Nodes](/mindops-docs/collection-agents/nodes/)). Choose it once |
| What must not be touched | For example a database's data directory, a vendor application, a service that must not be reloaded |
| Who answers when something looks wrong | Keep them reachable during the install |

## 2. How you reach the server

| Situation | What to do |
|---|---|
| SSH from your computer | Follow the install guide as it is |
| SSH only through a jump host | `ssh -J <user>@<jump-host> root@<server>`, and `scp -J` to copy files |
| A remote desktop (AnyDesk and the like) or a web console, where you paste commands | Paste one block at a time and compare the output with **Expected** before the next. Files are created by pasting their `cat > ... <<'EOF'` block, so nothing needs copying except the package. Before each paste, check that you are on the right server with `hostname -I`: prompts look the same on servers named `localhost`. Paste Linux commands into the Linux terminal, never into a Windows command prompt |
| The owner runs the commands for you | Send them the section, and ask for the output of each **Expected** check |
| No internet on the server | A web proxy, or copy the package in: see the tip in [step 2 of the install](/mindops-docs/collection-agents/linux-agent/#2-download-and-verify-the-package) |

## 3. Look at the server

This block only reads. Run it and keep the output with your notes:

```bash
hostname; hostname -I
grep -E '^(PRETTY_NAME|ID_LIKE)=' /etc/os-release
uname -m; systemctl --version | head -1
timedatectl | grep -E 'synchronized|NTP service'; date -u
getenforce 2>/dev/null
free -m | awk 'NR==2{print "memory MB, total and available:", $2, $7}'
df -hP / /var | awk 'NR>1{print $6, $4, "free"}'
systemctl list-units --type=service --state=running --no-pager --no-legend | awk '{print $1}' | grep -E 'nginx|httpd|apache2|php|mysql|mariadb|postgres|docker|podman|zimbra|tomcat|java|node|pm2'
ps -eo comm= | grep -iE 'falcon|sentinel|wazuh|ossec|zabbix|filebeat|fluent|otelcol|datadog|elastic' | sort -u
```

What the output means for the install:

| What you see | What to do |
|---|---|
| Host name `localhost`, `localhost.localdomain`, or a name another server also has | Set the node name, and `host.name` as well ([step 5.1](/mindops-docs/collection-agents/linux-agent/#51-set-the-values-for-this-server)). Do not rename the server |
| `ID_LIKE` and `uname -m` | The install picks the package (`.deb` or `.rpm`, `amd64` or `arm64`) for you. Anything other than `x86_64` or `aarch64`: not supported |
| `systemd 219` (CentOS 7), or any version below 231 | Supported: the install writes `MemoryLimit` instead of `MemoryMax`. Below 245 the [Service Status module](/mindops-docs/collection-agents/modules/service-status/) does not work |
| `System clock synchronized: no`, or `date -u` differs from a clock you trust | Tell the owner and let them fix it. Note the difference: until it is fixed, data from this server looks that much older (see [the caution in Before you start](/mindops-docs/collection-agents/linux-agent/#before-you-start)) |
| `getenforce` prints `Enforcing` | Leave SELinux on. The agent package brings no SELinux policy, so systemd runs it unconfined and SELinux does not block it. Check after the agent starts: `ausearch -m avc -ts recent 2>/dev/null \| grep -c otelcol` must print `0`. Modules that add a port for a web server status page include the `semanage` command they need |
| Less than about 700 MB of memory available | The agent may use up to 600 MB under load. Tell the owner, and start with the base agent only |
| `/var` nearly full | The agent queues data in `/var/lib/otelcol-contrib` while MindOps cannot be reached. Free space first |
| A web server, a database, Zimbra | The matching module: see [What Is on Your Server?](/mindops-docs/collection-agents/modules/overview/) |
| `docker` or `podman` | See [Containers](#containers) below |
| `otelcol` already running | Another collector is installed. Find out who owns it before you go on |
| An endpoint security product (`falcon`, `sentinel`, `wazuh`, ...) | Tell its owner before you start: it may stop your shell when you run a script. See [Agent Troubleshooting](/mindops-docs/collection-agents/agent-troubleshooting/#installing-and-starting) |

## 4. Decide what to collect

**Every server gets** the base agent (system metrics and the journal) and the [privacy module](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data), in that order. Then add one module per thing that runs on it, one at a time, checking each in MindOps before the next.

**Log files that the agent must not open.** Some logs live where read access cannot be granted safely. The usual case is PostgreSQL, which by default writes its log inside its data directory (`log_directory = 'log'`). Do not run `setfacl` on a database's data directory: PostgreSQL checks the permissions of that directory and can refuse to start. Collect its metrics with the [PostgreSQL module](/mindops-docs/collection-agents/modules/postgresql/), and ask the database administrator whether the log can be written to a directory outside the data directory.

**Traces** need the application's help: see [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/). If the application cannot be changed (a vendor product, old PHP), see the options listed in [What Is on Your Server?](/mindops-docs/collection-agents/modules/overview/).

### Containers

A server that runs containers is still **one node**: install the agent on the server itself, not in each container.

- The base agent collects the server's metrics and journal as usual.
- An application in a container that sends traces or logs to the agent keeps its container ID as `host.name`. The agent adds the server's node name to it, so it is counted as this server, not as a node of its own.
- For Docker, the [Docker Containers module](/mindops-docs/collection-agents/modules/docker-containers/) adds the log of each container with its name, and traces from applications in containers. Agree with the owner which containers may be read: container logs often hold more personal data than system logs.
- After each deploy that recreates containers, the container log part must be run again: plan that with the application owner.
- For Podman, the base agent already collects the container logs from the journal. The [Podman Containers module](/mindops-docs/collection-agents/modules/podman-containers/) shows how to find them, and how applications in containers send traces: that differs for containers run by `root` and by other users.

### Quiet servers

A database, a standby or a mail relay can write only a few log lines an hour. On **Settings → Nodes** it then shows **Silent** between them, although its metrics arrive every minute. That is expected: the node status reads logs only. Write it in your handover notes, so nobody treats it as an outage.

For an alert that must tell whether such a server is up, use a **metric** (for example `system.cpu.utilization` filtered by `host.name`), and give the evaluation window some margin for the clock difference you measured: 15 minutes rather than 5. More in [Alert Pitfalls](/mindops-docs/alerts/alert-pitfalls/).

## 5. Install, then check

1. [Install the agent](/mindops-docs/collection-agents/linux-agent/) (steps 1 to 9).
2. Add the modules you chose, one at a time.
3. Run [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered): every line `protected`.
4. **Settings → Nodes**: the node is registered and **Active** (or **Silent**, explained in your notes).

## 6. Hand over

Keep per server:

- The output of step 1 and step 8 of the install: the state before and after, which proves that nothing was restarted.
- The list of files you created or changed, and the commands to [roll back](/mindops-docs/collection-agents/linux-agent/#roll-back).
- The output of the coverage check.
- Screenshots of **Logs**, **Metrics Explorer** and **Settings → Nodes** for the server.
- Anything that stays open: a wrong clock, a log you could not collect, a Silent status you explained.

When every server is done, **Export CSV** on **Settings → Nodes** gives the list of monitored servers with their status, for the report.
