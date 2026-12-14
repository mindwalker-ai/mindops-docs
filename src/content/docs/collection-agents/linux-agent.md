---
title: Install the Agent on a Linux Server
description: Step-by-step install of the OpenTelemetry Collector agent on a Linux server (Ubuntu, Debian, RHEL, CentOS) so its host metrics and logs flow into MindOps, with checks after every step and a full rollback.
sidebar:
  order: 2
---

This page installs the **agent**: one OpenTelemetry Collector (`otelcol-contrib`) on each server you want to monitor. It collects host metrics (CPU, memory, disk, network) and system logs, and sends them **out** to MindOps. The server opens no new inbound port, and your applications are not restarted.

Every step ends with **the result you should see**. If a step does not show it, stop and see [Agent Troubleshooting](/mindops-docs/collection-agents/agent-troubleshooting/) before going on.

## Before you start

New to this server? Read [Plan a Server Integration](/mindops-docs/collection-agents/plan-a-server/) first: access through a jump host or a remote desktop, old and minimal systems, SELinux, containers, and quiet servers.

| You need | Check |
|---|---|
| Root access on the server (`sudo -i`) | `whoami` prints `root` |
| A MindOps address, and permission to send from this server | The test in [Where Agents Send Data](/mindops-docs/collection-agents/endpoint-and-access/#check-which-case-you-have-and-whether-you-may-send) prints `HTTP 200` |
| The CA file and its fingerprint, if MindOps uses a private CA | See [Private CA certificates](/mindops-docs/collection-agents/endpoint-and-access/#private-ca-certificates-case-b) |
| The package for your OS | Step 2 |
| A **node name** for the server, and its role | Step 5. The node name is how MindOps counts and lists this server: see [Monitored Nodes](/mindops-docs/collection-agents/nodes/) |
| A correct clock | `timedatectl \| grep -E 'synchronized\|NTP service'` prints `System clock synchronized: yes` |

:::caution[A wrong clock looks like missing data]
MindOps places every log line and metric at the time **the server** gave it. On a server whose clock runs 7 minutes behind, data always looks 7 minutes old: the node turns **Silent** 7 minutes early, and alerts that fire when data stops coming fire even though data arrives. If the clock is not synchronized, tell the server owner and let them fix it; changing the clock of a production server can disturb databases and scheduled jobs. To measure the difference, compare `date -u` on the server with a clock you trust, in the same second.
:::

:::note[Tested on]
Ubuntu 20.04 (`.deb`, systemd 245) and CentOS 7 (`.rpm`, systemd 219), both on 64-bit Intel/AMD. The 64-bit ARM packages exist in the same release and use the same steps, but **have not been tried**. Other Debian, Ubuntu, RHEL, AlmaLinux and Rocky releases are expected to work with the same steps but have not been tried; the one difference for old systemd is marked in step 5.
:::

:::caution[Production servers]
Do this in a maintenance window the first time, and install on **one** server first. The steps are designed not to restart any service of the server, and step 8 proves it. If your organization runs an endpoint security product (EDR), ask for an exception for `/usr/bin/otelcol-contrib` before you start.
:::

## 1. Record the state of the server

This snapshot lets you prove later that no service was restarted.

```bash
mkdir -p /root/mindops-agent && cd /root/mindops-agent
for u in $(systemctl list-units --type=service --state=running --no-legend | awk '{print $1}'); do
  p=$(systemctl show -p MainPID --value "$u")
  [ "${p:-0}" -gt 0 ] && echo "$u $p $(awk '{print $22}' /proc/$p/stat)"
done > services-before.txt
wc -l services-before.txt
```

**Expected:** a line count above zero. Each line is a service, its process ID, and the time that process started.

## 2. Download and verify the package

First let the server tell you which package it needs: the CPU architecture and the package type (`.deb` or `.rpm`).

```bash
cd /root/mindops-agent
case "$(uname -m)" in x86_64) ARCH=amd64 ;; aarch64) ARCH=arm64 ;; *) ARCH="" ;; esac
if command -v dpkg >/dev/null 2>&1; then EXT=deb; elif command -v rpm >/dev/null 2>&1; then EXT=rpm; else EXT=""; fi
echo "architecture: ${ARCH:-unsupported ($(uname -m))}   package type: ${EXT:-unsupported}"
```

**Expected:** for example `architecture: amd64   package type: deb`. If either says `unsupported`, **stop**: this guide covers 64-bit Intel/AMD (`x86_64`) and 64-bit ARM (`aarch64`) servers with `dpkg` (Debian, Ubuntu) or `rpm` (RHEL, CentOS, AlmaLinux, Rocky).

Download the package and its checksum, and compare them. Version `0.164.0` is the one this guide was tested with.

```bash
BASE=https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.164.0
PKG="otelcol-contrib_0.164.0_linux_${ARCH:?unsupported CPU architecture}.${EXT:?unsupported package system}"
curl -fLO "$BASE/$PKG" && curl -fLO "$BASE/$PKG.sha256"
echo "$(cat $PKG.sha256)  $PKG" | sha256sum -c
```

**Expected:** `otelcol-contrib_0.164.0_linux_...: OK`. If it says `FAILED`, delete the files and download again. Do not install the package.

The checksum file comes from the same release, so it detects a damaged download. To compare against a value you already trust, these are the published values for the 64-bit Intel/AMD packages:

| Package | `sha256` |
|---|---|
| `otelcol-contrib_0.164.0_linux_amd64.deb` | `1995260c54cf5d74964a85e5e7d27834bb9a252c87a2582a4fb6a6c34565a90d` |
| `otelcol-contrib_0.164.0_linux_amd64.rpm` | `c79d8f9faea63c43265ea027f3c7c6e72f42d1a54e90be6b8d1fe531b1ad8fdc` |

:::tip[Server without direct internet]
- **Through your organization's web proxy:** run `export https_proxy=http://<proxy-host>:<port>` first, then the download block as it is.
- **No internet at all:** download the package and its `.sha256` file on another computer and copy both to `/root/mindops-agent/` on the server, for example `scp <files> root@<server>:/root/mindops-agent/`, or through a jump host with `scp -J <user>@<jump-host> <files> root@<server>:/root/mindops-agent/`. Then run the architecture block and the last line of the download block on the server. The `PKG` name must match the file you copied.
- **Only a remote desktop or a web console, no file copy:** the package is the only file you need to bring in. Every other file in this guide is created by pasting text, and the CA certificate is text too. Ask the server owner to place the package, or use the proxy route.
:::

## 3. Install the package without restarting anything

### Debian and Ubuntu

First **simulate** the install and read what it would change:

```bash
cd /root/mindops-agent
PKG=$(ls otelcol-contrib_0.164.0_linux_*.deb | head -1); echo "package: $PKG"
NEEDRESTART_MODE=l DEBIAN_FRONTEND=noninteractive apt-get install -s ./$PKG | grep -E '^(Inst|Remv)'
```

**Expected:** only `Inst otelcol-contrib ...`. If you see `Remv` or other packages, stop.

Install, and **stop the agent immediately**:

```bash
NEEDRESTART_MODE=l DEBIAN_FRONTEND=noninteractive apt-get install -y ./$PKG
systemctl stop otelcol-contrib
systemctl is-active otelcol-contrib
ss -tln | grep -E ':(4317|4318|14268|14250|9411|55679|1777|8888|13133) ' || echo "agent ports free"
```

**Expected:** `inactive` and `agent ports free`.

:::danger[The .deb starts the agent on its own]
The Debian package starts the agent right after installation **with its default configuration, which listens on every network interface** (ports 4317, 4318, 14268, 14250, 9411, 55679 and 1777). Run `systemctl stop` straight away, as above, and do not leave the server in that state while you edit files.
`NEEDRESTART_MODE=l` makes Ubuntu only *list* services that need a restart instead of restarting them.
:::

### RHEL, CentOS, AlmaLinux and Rocky

```bash
cd /root/mindops-agent
PKG=$(ls otelcol-contrib_0.164.0_linux_*.rpm | head -1); echo "package: $PKG"
rpm -ivh --test ./$PKG
rpm -ivh ./$PKG
systemctl stop otelcol-contrib 2>/dev/null; systemctl is-active otelcol-contrib
```

**Expected:** the test prints no error, and `is-active` prints `inactive`. The RPM does not start the agent itself, but the stop is harmless and keeps both paths the same.

## 4. Create the service user and folders

The agent runs as its own unprivileged user, never as root.

```bash
getent passwd otelcol-contrib >/dev/null || useradd --system --user-group --no-create-home --shell /usr/sbin/nologin otelcol-contrib
install -d -m 755 /etc/otelcol-contrib /etc/systemd/system/otelcol-contrib.service.d
install -d -o otelcol-contrib -g otelcol-contrib -m 750 /var/lib/otelcol-contrib /var/lib/otelcol-contrib/storage
usermod -aG systemd-journal,adm otelcol-contrib
id otelcol-contrib
```

**Expected:** a line such as `uid=994(otelcol-contrib) gid=994(otelcol-contrib) groups=994(otelcol-contrib),4(adm),...(systemd-journal)`. The group `systemd-journal` lets the agent read system logs; `adm` lets it read most files in `/var/log`.

## 5. Write the configuration

### 5.1 Set the values for this server

Replace the example values on the left with your own. Keep them short and without spaces.

```bash
MINDOPS_ADDR="mindops.example.com"   # your MindOps address (a name or an IP)
NODE_NAME="billing-db-01"            # this server, as MindOps counts it: unique, never changes
APP_CODE="billing"                   # stable name of what runs on this server
ORG="example-org"                    # your organization
ENVIRONMENT="production"             # production, staging, ...
ROLE="db"                            # web, app, db, mail, ...
echo "$NODE_NAME" | grep -qE '^[A-Za-z0-9._-]+$' && [ "${NODE_NAME%%.*}" != localhost ] && echo "node name OK" || echo "STOP: choose another node name"
```

**Expected:** `node name OK`.

These become the labels you filter by in MindOps:

| Label | Meaning | Rule |
|---|---|---|
| `mindops.node.name` | The **node**: this server, as MindOps counts it and lists it on **Settings → Nodes** | Unique per server and never changed afterwards. Letters, digits, `.`, `_` and `-` only, and case counts. Use the name from your server inventory |
| `mindops.node.role` | The role shown next to the node on **Settings → Nodes** | Same value as `host.role` |
| `service.name` | The application (or system) this server belongs to | Stable; every server of the same application uses the same value |
| `service.namespace` | Your organization or department | One value for the whole organization |
| `deployment.environment` | `production`, `staging`, ... | |
| `host.role` | What this server does for the application | `web`, `app`, `db`, `mail`, ... |

For a multi-tier application, give the web, API and database servers the **same** `service.name` and different `host.role` values, and each server its **own** node name.

:::note[Why set the node name instead of relying on the host name]
Without `mindops.node.name`, MindOps uses `host.name`. That goes wrong in two common cases:
- **Host names that are not unique.** Several servers named `localhost` (common on minimal installs) are counted as **one** node. Such a server also shows as `localhost` on **Hosts**: in step 5.4, put `host.name=${NODE_NAME},` at the start of `OTEL_RESOURCE_ATTRIBUTES` as well. The agent then uses that name instead of the system's, without renaming the server.
- **Applications in containers.** An application in Docker that sends traces or logs to this agent carries its own `host.name`: the container ID. The agent keeps that value, so each container would show up as a node of its own. With `mindops.node.name` set here, the agent adds it to everything that passes through, and the container's data counts as this server.
:::

### 5.2 The base configuration

Create the base file. It is identical on every server; per-server values come from the environment file in 5.4.

```bash
cat > /etc/otelcol-contrib/mindops-base.yaml <<'EOF'
# MindOps base agent config: the same on EVERY Linux server. Do not edit it per server:
# per-server values live in /etc/otelcol-contrib/mindops.env.
extensions:
  health_check:
    endpoint: 127.0.0.1:13133
  file_storage:
    directory: /var/lib/otelcol-contrib/storage

receivers:
  # Applications on this server (optional, for tracing) send here. Localhost only.
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

  host_metrics:
    collection_interval: 60s
    scrapers:
      cpu:
        metrics:
          system.cpu.utilization:
            enabled: true
      load: {}
      memory:
        metrics:
          system.memory.utilization:
            enabled: true
      paging: {}
      disk: {}
      network: {}
      processes: {}
      filesystem:
        metrics:
          system.filesystem.utilization:
            enabled: true
        exclude_fs_types:
          match_type: strict
          fs_types: [autofs, binfmt_misc, bpf, cgroup, cgroup2, configfs, debugfs, devpts, devtmpfs, fusectl, hugetlbfs, iso9660, mqueue, nsfs, overlay, proc, procfs, pstore, rpc_pipefs, securityfs, selinuxfs, squashfs, sysfs, tracefs, tmpfs]
        exclude_mount_points:
          match_type: regexp
          mount_points: ['^/(dev|proc|sys|run|snap)(/|$)', '^/var/lib/(docker|containers|kubelet)/']

  # System and security logs (SSH logins, sudo, failed services) from journald.
  journald:
    priority: info
    start_at: end
    storage: file_storage
    operators:
      # Body = message text; unit and program become attributes; severity comes from journald PRIORITY.
      - type: move
        if: 'body._SYSTEMD_UNIT != nil'
        from: body._SYSTEMD_UNIT
        to: attributes["systemd.unit"]
      - type: move
        if: 'body.SYSLOG_IDENTIFIER != nil'
        from: body.SYSLOG_IDENTIFIER
        to: attributes["syslog.identifier"]
      - type: severity_parser
        if: 'body.PRIORITY != nil'
        parse_from: body.PRIORITY
        overwrite_text: true
        mapping:
          fatal: ['0', '1', '2']
          error: '3'
          warn: '4'
          info: ['5', '6']
          debug: '7'
      - type: move
        if: 'body.MESSAGE != nil'
        from: body.MESSAGE
        to: body

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 400
    spike_limit_mib: 100
  # host.name, os.type and host.id come from the OS; service.name etc. from OTEL_RESOURCE_ATTRIBUTES.
  # override: false keeps the service.name set by an application that sends OTLP.
  resource_detection:
    detectors: [env, system]
    override: false
    system:
      hostname_sources: [os]
      resource_attributes:
        host.id:
          enabled: true
  batch:
    send_batch_size: 2048
    timeout: 10s

exporters:
  otlp_http/mindops:
    endpoint: ${env:MINDOPS_ENDPOINT}
    compression: gzip
    timeout: 30s
    tls:
      ca_file: /etc/otelcol-contrib/mindops-ca.crt
    retry_on_failure:
      enabled: true
      max_elapsed_time: 1h
    # Disk queue: data survives an agent restart or a short MindOps outage.
    sending_queue:
      enabled: true
      storage: file_storage
      queue_size: 2000

service:
  extensions: [health_check, file_storage]
  pipelines:
    metrics:
      receivers: [host_metrics, otlp]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
    logs:
      receivers: [journald, otlp]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
  telemetry:
    metrics:
      level: basic
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 8888
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/mindops-base.yaml && chmod 640 /etc/otelcol-contrib/mindops-base.yaml
```

What it collects:

| Source | What you get |
|---|---|
| `host_metrics` (every 60 s) | CPU, load, memory, swap, disk, network, processes, file system |
| `journald` | System and security logs at priority `info` and above (SSH logins, `sudo`, failed services, plus the logs of any service that logs to the journal) |
| `otlp` on `127.0.0.1` | Telemetry from applications on the same server (optional, for tracing) |

:::note[Component names]
This configuration uses the component names of collector `0.164.0` (`host_metrics`, `resource_detection`, `otlp_http`, `file_log`). Older collector releases spell the same components `hostmetrics`, `resourcedetection`, `otlphttp` and `filelog`. If you use another version, list the names it accepts with `otelcol-contrib components`.
:::

### 5.3 The CA file (only for a private CA)

Copy the CA file you verified earlier to the server, then:

```bash
install -m 644 /root/mindops-agent/mindops-ca.crt /etc/otelcol-contrib/mindops-ca.crt
openssl x509 -in /etc/otelcol-contrib/mindops-ca.crt -noout -fingerprint -sha256
```

**Expected:** the fingerprint your administrator gave you. If MindOps uses a publicly trusted certificate, skip this step and delete the `ca_file:` line from the base file.

### 5.4 The environment file

```bash
cat > /etc/otelcol-contrib/mindops.env <<EOF
OTELCOL_OPTIONS="--config=/etc/otelcol-contrib/mindops-base.yaml"
MINDOPS_ENDPOINT=https://${MINDOPS_ADDR}
OTEL_RESOURCE_ATTRIBUTES=mindops.node.name=${NODE_NAME},mindops.node.role=${ROLE},service.name=${APP_CODE},service.namespace=${ORG},deployment.environment=${ENVIRONMENT},host.role=${ROLE}
EOF
chmod 600 /etc/otelcol-contrib/mindops.env
cat /etc/otelcol-contrib/mindops.env
```

**Expected:** three lines with your values filled in, and your node name after `mindops.node.name=`. If you use direct OTLP ports ([case A](/mindops-docs/collection-agents/endpoint-and-access/)), set `MINDOPS_ENDPOINT` to `http://<mindops-address>:4318` and remove the `tls:` block from the base file.

### 5.5 The service limits

The agent must never hurt the applications on the server, so it gets a memory ceiling, a CPU cap and a low priority. These go in a drop-in file, so a package upgrade does not overwrite them.

```bash
if [ "$(systemctl --version | awk 'NR==1{print $2}')" -ge 231 ]; then MEM=MemoryMax; else MEM=MemoryLimit; fi   # systemd older than 231 (CentOS 7) has no MemoryMax
cat > /etc/systemd/system/otelcol-contrib.service.d/mindops.conf <<EOF
[Service]
EnvironmentFile=/etc/otelcol-contrib/mindops.env
${MEM}=600M
CPUQuota=50%
Nice=10
Restart=always
RestartSec=10
EOF
grep -E '^(MemoryMax|MemoryLimit)=' /etc/systemd/system/otelcol-contrib.service.d/mindops.conf
```

**Expected:** `MemoryMax=600M` (or `MemoryLimit=600M` on CentOS 7).

## 6. Validate, then start

`validate` reads the configuration and checks it without starting the agent.

```bash
systemctl daemon-reload
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID
```

**Expected:** `CONFIG_VALID`. **Do not continue if it prints an error.**

Start the agent and check it:

```bash
systemctl enable otelcol-contrib && systemctl restart otelcol-contrib
sleep 15
curl -s --max-time 2 127.0.0.1:13133; echo
systemctl is-active otelcol-contrib
ss -tlnp | grep otelcol | awk '{print $4}'
```

**Expected:**
- `{"status":"Server available",...}` and `active`.
- Every listening address starts with `127.0.0.1`. If you see `*:` or `0.0.0.0:`, run `systemctl stop otelcol-contrib` and see troubleshooting.

Look for errors in the agent's own log:

```bash
journalctl -u otelcol-contrib --since "5 min ago" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head
```

**Expected:** no output.

## 7. Check the data in MindOps

Send a test log line from the server:

```bash
logger "mindops test from $(hostname -s)"
```

Wait about a minute, then open MindOps and set the time range to **Last 30 minutes**:

| Where | What to look for |
|---|---|
| **Infrastructure Monitoring → Hosts** | Your server's host name appears with CPU and memory |
| **Logs** | Filter `body CONTAINS 'mindops test'`: your line appears, with `mindops.node.name`, `service.name`, `host.role` and `host.name` set |
| **Metrics Explorer** | Search `system.cpu.utilization` and group by `host.name` |
| **Settings → Nodes** (MindOps builds with node counting) | Your node name under **Not registered**. Click **Register**: the node moves to the list with status **Active**. If an administrator registered it beforehand, its status changes from **No logs yet** to **Active**. See [Monitored Nodes](/mindops-docs/collection-agents/nodes/) |

Take a screenshot of each if you need evidence for an audit.

This proves the **server**: its host metrics and logs. For the **applications** on it (traces, **Services**, the Service Map), continue with [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/), which starts with a test span that proves the trace path before you touch any application.

## 8. Prove that nothing was restarted, and check the load

```bash
cd /root/mindops-agent
for u in $(systemctl list-units --type=service --state=running --no-legend | awk '{print $1}'); do
  p=$(systemctl show -p MainPID --value "$u")
  [ "${p:-0}" -gt 0 ] && echo "$u $p $(awk '{print $22}' /proc/$p/stat)"
done > services-after.txt
diff <(grep -v otelcol-contrib services-before.txt) <(grep -v otelcol-contrib services-after.txt) && echo "OK no service was restarted"
top -b -n 2 -d 5 -p $(pgrep -x otelcol-contrib | head -1) | tail -n 1 | cut -c1-90
```

**Expected:** `OK no service was restarted`, and for the agent a `%CPU` well below 50 and `RES` well below 600 MB. If `diff` lists a service, that service restarted: note it down and report it.

:::note
A busy mail server (about 37 log lines per second) used about 1% CPU and 260 MB of memory. If your server logs far more, raise `priority: info` to `priority: warning` in the `journald` receiver of the base file to send only warnings and errors.
:::

## 9. Protect personal data

The base file sends every journal entry at priority `info` and above, and the modules and applications you add later send web logs and traces. These can contain identification numbers, e-mail addresses, tokens and the addresses of visitors. This module replaces them **on the server**, before anything leaves it. Install it on every server, **before** you add any module: the module pages in this documentation use its processor in their own pipelines.

```bash
cat > /etc/otelcol-contrib/modul-masking-pii.yaml <<'EOF'
# MindOps privacy module: personal data is replaced ON THIS SERVER, before anything is sent.
# It sets the processor lists of the base `logs` and `traces` pipelines: register it AFTER
# any other module that sets the processors of those two pipelines.
processors:
  transform/masking_pii:
    error_mode: ignore
    log_statements:
      - replace_pattern(log.body, "\\b\\d{16}\\b", "[ID16]")
      - replace_pattern(log.body, "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}", "[EMAIL]")
      - replace_pattern(log.body, "(?i)(bearer\\s+)[A-Za-z0-9._~+/=-]+", "$$1[TOKEN]")
      - replace_pattern(log.body, "(?i)((token|password|passwd|secret|api[_-]?key)=)[^&\\s\"]+", "$$1[SECRET]")
      # systemd unit names such as postgresql@14-main.service are not e-mail addresses: keep them.
      - set(log.cache["unit"], log.attributes["systemd.unit"])
      - replace_all_patterns(log.attributes, "value", "\\b\\d{16}\\b", "[ID16]")
      - replace_all_patterns(log.attributes, "value", "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}", "[EMAIL]")
      - replace_all_patterns(log.attributes, "value", "(?i)(bearer\\s+)[A-Za-z0-9._~+/=-]+", "$$1[TOKEN]")
      - replace_all_patterns(log.attributes, "value", "(?i)((token|password|passwd|secret|api[_-]?key)=)[^&\\s\"]+", "$$1[SECRET]")
      - set(log.attributes["systemd.unit"], log.cache["unit"]) where log.cache["unit"] != nil
    trace_statements:
      # Query strings: from span names and from every URL attribute.
      - replace_pattern(span.name, "\\?\\S*", "")
      - replace_all_patterns(span.attributes, "value", "(/[^\\s?\"]*)\\?[^\\s\"]*", "$$1")
      - replace_pattern(span.attributes["http.target"], "\\?.*$", "")
      - replace_pattern(span.attributes["http.url"], "\\?.*$", "")
      - replace_pattern(span.attributes["url.full"], "\\?.*$", "")
      - delete_key(span.attributes, "url.query")
      - delete_key(span.attributes, "db.query.parameter")
      # The same patterns as in logs.
      - replace_pattern(span.name, "\\b\\d{16}\\b", "[ID16]")
      - replace_pattern(span.name, "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}", "[EMAIL]")
      - replace_all_patterns(span.attributes, "value", "\\b\\d{16}\\b", "[ID16]")
      - replace_all_patterns(span.attributes, "value", "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}", "[EMAIL]")
      - replace_all_patterns(span.attributes, "value", "(?i)(bearer\\s+)[A-Za-z0-9._~+/=-]+", "$$1[TOKEN]")
      - replace_all_patterns(span.attributes, "value", "(?i)((token|password|passwd|secret|api[_-]?key)=)[^&\\s\"]+", "$$1[SECRET]")
      - set(span.attributes["http.request.header.authorization"], "[SECRET]") where span.attributes["http.request.header.authorization"] != nil
      - set(span.attributes["http.request.header.cookie"], "[SECRET]") where span.attributes["http.request.header.cookie"] != nil
      # Visitor addresses.
      - delete_key(span.attributes, "client.address")
      - delete_key(span.attributes, "client.port")
      - delete_key(span.attributes, "network.peer.address")
      - delete_key(span.attributes, "network.peer.port")
      - delete_key(span.attributes, "http.client_ip")
      - delete_key(span.attributes, "net.sock.peer.addr")
      - delete_key(span.attributes, "net.peer.ip")
  # Span events (exception messages) need a processor of their OWN: in one processor with the
  # span statements above, spans without events (most spans) are skipped entirely.
  transform/masking_pii_events:
    error_mode: ignore
    trace_statements:
      - replace_all_patterns(spanevent.attributes, "value", "\\b\\d{16}\\b", "[ID16]")
      - replace_all_patterns(spanevent.attributes, "value", "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}", "[EMAIL]")
      - replace_all_patterns(spanevent.attributes, "value", "(?i)((token|password|passwd|secret|api[_-]?key)=)[^&\\s\"]+", "$$1[SECRET]")
service:
  pipelines:
    logs:
      processors: [memory_limiter, transform/masking_pii, resource_detection, batch]
    traces:
      processors: [memory_limiter, transform/masking_pii, transform/masking_pii_events, resource_detection, batch]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-masking-pii.yaml && chmod 640 /etc/otelcol-contrib/modul-masking-pii.yaml
```

Register it, validate, and restart:

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-masking-pii.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-masking-pii.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
```

**Expected:** `CONFIG_VALID`. Then test it, and look in MindOps → **Logs** (it takes about a minute):

```bash
logger "masking test: id 1234567890123456 mail jane@example.com token=abc123 Bearer abc.def.ghi"
```

**Expected:** the line shows `id [ID16] mail [EMAIL] token=[SECRET] Bearer [TOKEN]`, and searching `body CONTAINS 'jane@example.com'` finds nothing. For traces, the test in [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/#2-check-that-urls-are-cleaned) shows the same.

### Check that every pipeline is covered

A module can define its own `logs/...` pipeline, or set the processors of the base pipelines again. Only pipelines that list `transform/masking_pii` are protected. This reads the configuration the agent actually uses (the last file that sets a pipeline's processors wins) and prints one line per log and trace pipeline:

```bash
E=/etc/otelcol-contrib/mindops.env
for f in $(grep -E '^OTELCOL_OPTIONS=' $E | grep -oE '/etc/otelcol-contrib/[A-Za-z0-9._-]+\.yaml'); do
  awk '/^service:/{s=1} s&&/^    (logs|traces)(\/[A-Za-z0-9_.-]+)?:/{p=$1;sub(":","",p);next} s&&/^    [a-z]/{p=""} s&&p!=""&&/processors:/{sub(/^[^[]*/,"");print p "\t" $0}' "$f"
done | awk -F'\t' '{a[$1]=$2} END{for(k in a) print (a[k] ~ /masking_pii/ ? "protected  " : "NOT PROTECTED  ") k "  " a[k]}' | sort
```

**Expected:** every line starts with `protected`. A `NOT PROTECTED` pipeline sends its data unmasked: add `transform/masking_pii` to its `processors` list (for traces also `transform/masking_pii_events`), right after `memory_limiter`, then validate and restart. The check reads processor lists written on one line, `processors: [a, b, c]`, as everywhere in this documentation.

:::caution[Patterns are not a guarantee]
Masking works on patterns. Names, addresses, or numbers written with spaces are **not** detected, and any 16-digit number is masked, even when it is not an identification number. Look at real data after the first hour and adjust the patterns for your country and your applications (for example, phone numbers).
:::

## 10. Add more log files (optional)

The base file collects the journal. For NGINX, Apache, MySQL, MariaDB and PostgreSQL there are ready-made modules: see [What Is on Your Server?](/mindops-docs/collection-agents/modules/overview/). For any other application log files, add a **module**: a second configuration file that adds one receiver and one pipeline. Example for `/var/log/myapp/*.log`:

```bash
cat > /etc/otelcol-contrib/modul-myapp.yaml <<'EOF'
receivers:
  file_log/myapp:
    include: [/var/log/myapp/*.log]
    exclude: ['/var/log/myapp/*.gz']
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: myapp
service:
  pipelines:
    logs/myapp:
      receivers: [file_log/myapp]
      processors: [memory_limiter, transform/masking_pii, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-myapp.yaml && chmod 640 /etc/otelcol-contrib/modul-myapp.yaml
```

The agent needs permission to read the files. Prefer a permission on **only those files** over adding the agent to a powerful group:

```bash
command -v setfacl >/dev/null || { NEEDRESTART_MODE=l apt-get install -y acl 2>/dev/null || yum install -y acl; }
setfacl -m u:otelcol-contrib:r /var/log/myapp/app.log        # each file you list
setfacl -d -m u:otelcol-contrib:r /var/log/myapp             # new files created later
runuser -s /bin/bash otelcol-contrib -c "head -c1 /var/log/myapp/app.log" >/dev/null 2>&1 && echo "OK the agent can read it" || echo "FAILED"
```

Register the module and validate **before** restarting:

```bash
sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-myapp.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
```

Run the `sed` line **once** per module. Running it twice adds the module twice. Then run [the coverage check](#check-that-every-pipeline-is-covered) again: the new `logs/myapp` line must start with `protected`.

## Roll back

Each part can be undone on its own. None of them touches your applications.

**Remove one module** (replace the file name):

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-myapp\.yaml##' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-myapp.yaml
systemctl restart otelcol-contrib
```

**Remove the agent completely:**

```bash
systemctl disable --now otelcol-contrib
apt-get remove -y otelcol-contrib 2>/dev/null || yum remove -y otelcol-contrib
gpasswd -d otelcol-contrib adm; gpasswd -d otelcol-contrib systemd-journal
userdel otelcol-contrib 2>/dev/null
rm -rf /etc/otelcol-contrib /etc/systemd/system/otelcol-contrib.service.d /var/lib/otelcol-contrib
systemctl daemon-reload
```

If you granted file permissions in step 10, remove them too: `setfacl -x u:otelcol-contrib <file>` for each file and `setfacl -k <folder>` for each folder.

Keep the folder `/root/mindops-agent/` (the before and after snapshots) as a record.
