---
title: Agent Troubleshooting
description: Messages and symptoms you may see when installing or running the MindOps agent on a Linux server, what causes each one, and how to fix it.
sidebar:
  order: 4
---

Start by reading the agent's most recent messages:

```bash
journalctl -u otelcol-contrib -n 50 --no-pager
```

To check the configuration without restarting anything:

```bash
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID
```

## Sending data

| Message or symptom | Cause | Fix |
|---|---|---|
| `Permanent error ... 403` (or `HTTP 403` in the connection test) | The server's address is not in the networks MindOps accepts | Ask the MindOps administrator to [allow your network](/mindops-docs/collection-agents/endpoint-and-access/#allow-a-new-network) |
| `x509: certificate signed by unknown authority` | The CA file is missing or wrong, or a security proxy re-signs HTTPS traffic | Reinstall `mindops-ca.crt` (check its fingerprint), restart. If a proxy inspects traffic, ask for an exception for the MindOps address |
| `x509: certificate is valid for ..., not ...` | `MINDOPS_ENDPOINT` is not the name or IP the certificate was issued for | Use exactly the address in the certificate, in `/etc/otelcol-contrib/mindops.env`, then restart |
| `Exporting failed. Will retry the request after interval` with `connection refused` or `timeout` | MindOps cannot be reached | The agent queues data on disk (up to one hour) and sends it when the path recovers. Check the network, the firewall for outbound TCP 443, and the MindOps server |
| `data refused due to high memory usage` | The agent reached its memory limit (a burst of logs) | Usually temporary. If it persists, the log volume is too high: raise `priority: info` to `warning` in the `journald` receiver |
| Data arrives but charts are empty, or the host disappears from **Hosts** | The server's clock is wrong | `timedatectl` must show `System clock synchronized: yes` |

## Installing and starting

| Message or symptom | Cause | Fix |
|---|---|---|
| Ports `4317`, `4318`, `14268`, `14250`, `9411`, `55679` or `1777` are open on `*:` right after installing the `.deb` | The Debian package starts the agent with its default configuration | `systemctl stop otelcol-contrib`, then continue from [step 4](/mindops-docs/collection-agents/linux-agent/#4-create-the-service-user-and-folders). Only start it after `validate` passes |
| `validate` prints an error about an **unknown type** for a receiver, processor or exporter | The component is spelled differently in your collector version (`filelog` vs `file_log`, `hostmetrics` vs `host_metrics`) | Run `otelcol-contrib components` and use the names it lists |
| `Unknown lvalue 'MemoryMax'` (or the agent has no memory limit) on an old system | systemd older than 231 (CentOS 7) has `MemoryLimit`, not `MemoryMax` | Use `MemoryLimit=600M` in `/etc/systemd/system/otelcol-contrib.service.d/mindops.conf`, then `systemctl daemon-reload` |
| The status shows `activating (auto-restart)` again and again | Wrong configuration or missing permission | Run `validate` as above; read `journalctl -u otelcol-contrib -n 50` |
| `apt-get install` wants to remove or restart other packages or services | Another package is involved, or `needrestart` is set to restart services | Stop. Re-run the simulation with `NEEDRESTART_MODE=l` and read every `Remv` line before going on |
| Your terminal session is killed (`Killed`) while you run a step | An endpoint security product (EDR) stopped the shell, often when a script is decoded or run | Ask the security team to allow `/usr/bin/otelcol-contrib` and the scripts you run. Do not retry in a loop |

## Missing data

| Message or symptom | Cause | Fix |
|---|---|---|
| `open /var/log/...: permission denied` | The agent user cannot read that file | Grant read access to **that file** (`setfacl -m u:otelcol-contrib:r <file>`; install the `acl` package if `setfacl` is missing), restart |
| `No files match the configured criteria` | The path in `include:` does not exist or has another name | Check with `ls -l` and fix the `include:` list in the module |
| System logs do not appear, or `journalctl: permission denied` | The agent user is not in the `systemd-journal` group | `usermod -aG systemd-journal otelcol-contrib`, then `systemctl restart otelcol-contrib` |
| Everything arrives as `unknown_service` | `service.name` is missing | Check `OTEL_RESOURCE_ATTRIBUTES` in `/etc/otelcol-contrib/mindops.env` |
| Logs appear but a masked value is still readable | Masking works on patterns only | Look at the real line and add a pattern to `modul-masking-pii.yaml`; validate and restart |

## Check the agent from the server

```bash
systemctl is-active otelcol-contrib
curl -s --max-time 2 127.0.0.1:13133; echo       # {"status":"Server available",...}
ss -tlnp | grep otelcol | awk '{print $4}'       # every address must start with 127.0.0.1
```

If the problem is not solved and applications are affected, [roll the agent back](/mindops-docs/collection-agents/linux-agent/#roll-back). It touches no application.
