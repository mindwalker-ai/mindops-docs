---
title: Zimbra Mail Server Module
description: Monitor a Zimbra proxy or MTA server with the MindOps agent through port checks, proxy access logs and the antivirus update log, with mail logs masked before they leave the server.
sidebar:
  order: 6
---

Zimbra is installed software with no OpenTelemetry SDK, so MindOps watches it from the outside: **is every mail port answering**, what does the **web and mail proxy** log, and is the **antivirus database** updating. The mail logs themselves (Postfix, Amavis, SASL authentication, OpenDKIM, ClamAV) already arrive through the system journal that the [base agent](/mindops-docs/collection-agents/linux-agent/) reads.

This page was written from Zimbra 8.8.15 servers: a proxy-only server and an MTA-only server on CentOS 7, and a combined proxy and MTA server on Ubuntu 20.04. **Mailbox and LDAP servers are not covered yet.**

| You get | From |
|---|---|
| `tcpcheck.status` per mail port (1 = answering, 0 = not) | Port-check module (step 2) |
| Proxy access log with client address, method, path, status, browser | Proxy log module (step 3) |
| Antivirus update log, warnings and errors | Antivirus log module (step 4) |
| Postfix, Amavis, SASL, DKIM and ClamAV logs | The base agent, through the journal |

:::note[Why port checks and not service status]
On Zimbra servers the systemd unit `zimbra.service` often shows `failed` even though Zimbra runs, because Zimbra is started by `zmcontrol`, not by systemd. CentOS 7 also lacks the systemd call the status receiver needs. A port that answers is the dependable signal of a healthy service.
:::

:::note[What changes on the server]
Nothing in Zimbra. The agent gets **read access to two log files** through ACLs, and the small `acl` package is installed if missing. Zimbra services are not restarted.
:::

## Before you start

1. The [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy.
2. The **privacy module** ([step 9 of the agent install](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data)) is installed. This is **required**: mail logs and authentication logs contain e-mail addresses and user names, and the log modules below refer to its processor `transform/masking_pii`.

## 1. Look at the server

```bash
ls -l /opt/zimbra/log/nginx.access.log /opt/zimbra/log/freshclam.log 2>&1 | awk '{print $1, $3, $4, $5, $9}'
su - zimbra -c 'zmcontrol status' 2>/dev/null | head -20
journalctl -t postfix -n 3 --no-pager 2>/dev/null | cut -c1-160
```

- The first command shows which of the two logs exist. **Only a proxy has `nginx.access.log`**; only an MTA with antivirus has `freshclam.log`. Do the steps below only for the files that exist.
- `zmcontrol status` lists the services that run on this server and shows its role.
- If the third command prints nothing, the mail logs do not reach the journal on this server. In that case also collect `/var/log/zimbra.log` with step 9 of the agent install, with the same read permission as in step 5.

## 2. Port checks (every Zimbra server)

The agent connects to each local mail port every 60 seconds. This block detects which of the usual Zimbra ports are listening on this server and writes the module for exactly those:

| Role | Ports checked |
|---|---|
| Proxy | 80, 443 (web), 110, 143, 993, 995 (POP3 and IMAP), 11211 (memcached) |
| MTA | 25, 465, 587 (mail), 10024, 10025 (Amavis), 3310 (ClamAV), 8465 (OpenDKIM) |

```bash
TARGETS=""
for p in 80 443 110 143 993 995 11211 25 465 587 10024 10025 3310 8465; do
  a=$(ss -tln | awk -v p=":$p" 'NR>1 && $4 ~ p"$" {print $4; exit}')
  if [ -n "$a" ]; then
    h=${a%:*}
    case "$h" in "*"|"0.0.0.0"|"[::]"|"::") h=127.0.0.1 ;; esac
    TARGETS="$TARGETS $h:$p"
  fi
done
echo "checking:$TARGETS"
{ echo "receivers:"; echo "  tcp_check/zimbra:"; echo "    collection_interval: 60s"; echo "    targets:"
  for t in $TARGETS; do echo "      - endpoint: $t"; echo "        dialer:"; echo "          timeout: 5s"; done
  cat <<'EOF'
service:
  pipelines:
    metrics/zimbra:
      receivers: [tcp_check/zimbra]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
} > /etc/otelcol-contrib/modul-zimbra-ports.yaml
chown root:otelcol-contrib /etc/otelcol-contrib/modul-zimbra-ports.yaml && chmod 640 /etc/otelcol-contrib/modul-zimbra-ports.yaml
```

**Expected:** a `checking:` line listing the ports of this server's role (for example `127.0.0.1:25 127.0.0.1:465 ...`). A port that listens only on a specific address (not on all addresses) is checked on that address.

## 3. Proxy access log (only if `nginx.access.log` exists)

Give the agent read access, then write the module. Query strings are removed from the log (they can hold tokens and addresses), and the user name column and client port are not sent.

```bash
command -v setfacl >/dev/null || { NEEDRESTART_MODE=l apt-get install -y acl 2>/dev/null || yum install -y acl; }
setfacl -m u:otelcol-contrib:rx /opt/zimbra/log
setfacl -d -m u:otelcol-contrib:r /opt/zimbra/log
setfacl -m u:otelcol-contrib:r /opt/zimbra/log/nginx.access.log
runuser -s /bin/bash otelcol-contrib -c "head -c1 /opt/zimbra/log/nginx.access.log" >/dev/null 2>&1 && echo "OK the agent can read it" || echo "FAILED"
cat > /etc/otelcol-contrib/modul-zimbra-proxy-log.yaml <<'EOF'
receivers:
  file_log/zimbra_proxy_access:
    include: [/opt/zimbra/log/nginx.access.log]
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: zimbra.proxy.access
    operators:
      - type: regex_parser
        on_error: send_quiet
        regex: '^(?P<client_ip>\S+?)(?::(?P<client_port>\d+))? \S+ (?P<remote_user>\S+) \[(?P<time_local>[^\]]+)\] +"(?P<method>[A-Z]+) (?P<path>\S+) (?P<protocol>[^"]+)" (?P<status>\d{3}) (?P<bytes>\d+|-)(?: "(?P<referer>[^"]*)" "(?P<ua>[^"]*)")?'
        timestamp:
          parse_from: attributes.time_local
          layout: '%d/%b/%Y:%H:%M:%S %z'
        severity:
          parse_from: attributes.status
          overwrite_text: true
          mapping:
            info: [2xx, 3xx]
            warn: 4xx
            error: 5xx
      - type: move
        if: 'attributes.client_ip != nil'
        from: attributes.client_ip
        to: attributes["client.address"]
      - type: move
        if: 'attributes.method != nil'
        from: attributes.method
        to: attributes["http.request.method"]
      - type: move
        if: 'attributes.path != nil'
        from: attributes.path
        to: attributes["url.path"]
      - type: move
        if: 'attributes.status != nil'
        from: attributes.status
        to: attributes["http.response.status_code"]
      - type: move
        if: 'attributes.ua != nil'
        from: attributes.ua
        to: attributes["user_agent.original"]
      - type: remove
        if: 'attributes.time_local != nil'
        field: attributes.time_local
      - type: remove
        if: 'attributes.referer != nil'
        field: attributes.referer
      - type: remove
        if: 'attributes.remote_user != nil'
        field: attributes.remote_user
      - type: remove
        if: 'attributes.client_port != nil'
        field: attributes.client_port
processors:
  transform/bersihkan_log_zimbra:
    error_mode: ignore
    log_statements:
      - replace_pattern(log.attributes["url.path"], "\\?.*$", "")
      - replace_pattern(log.body, "\\?[^ \"]*", "")
service:
  pipelines:
    logs/zimbra_proxy:
      receivers: [file_log/zimbra_proxy_access]
      processors: [memory_limiter, transform/bersihkan_log_zimbra, transform/masking_pii, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-zimbra-proxy-log.yaml && chmod 640 /etc/otelcol-contrib/modul-zimbra-proxy-log.yaml
```

**Expected:** `OK the agent can read it`.

## 4. Antivirus update log (only if `freshclam.log` exists)

```bash
command -v setfacl >/dev/null || { NEEDRESTART_MODE=l apt-get install -y acl 2>/dev/null || yum install -y acl; }
setfacl -m u:otelcol-contrib:rx /opt/zimbra/log
setfacl -d -m u:otelcol-contrib:r /opt/zimbra/log
setfacl -m u:otelcol-contrib:r /opt/zimbra/log/freshclam.log
runuser -s /bin/bash otelcol-contrib -c "head -c1 /opt/zimbra/log/freshclam.log" >/dev/null 2>&1 && echo "OK the agent can read it" || echo "FAILED"
cat > /etc/otelcol-contrib/modul-zimbra-freshclam.yaml <<'EOF'
receivers:
  file_log/zimbra_freshclam:
    include: [/opt/zimbra/log/freshclam.log]
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: zimbra.freshclam
    operators:
      - type: regex_parser
        on_error: send_quiet
        regex: '^(?P<level>ERROR|WARNING|Warning|Error): '
        severity:
          parse_from: attributes.level
          overwrite_text: true
          mapping:
            warn: [WARNING, Warning]
            error: [ERROR, Error]
service:
  pipelines:
    logs/zimbra_freshclam:
      receivers: [file_log/zimbra_freshclam]
      processors: [memory_limiter, transform/masking_pii, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-zimbra-freshclam.yaml && chmod 640 /etc/otelcol-contrib/modul-zimbra-freshclam.yaml
```

**Expected:** `OK the agent can read it`.

## 5. Register, validate and restart

This registers only the modules you created.

```bash
for M in modul-zimbra-ports.yaml modul-zimbra-proxy-log.yaml modul-zimbra-freshclam.yaml; do
  [ -f /etc/otelcol-contrib/$M ] || continue
  grep -q "^OTELCOL_OPTIONS=.*/$M" /etc/otelcol-contrib/mindops.env || \
    sed -i "s#^OTELCOL_OPTIONS=\"\(.*\)\"#OTELCOL_OPTIONS=\"\1 --config=/etc/otelcol-contrib/$M\"#" /etc/otelcol-contrib/mindops.env
done
grep '^OTELCOL_OPTIONS=' /etc/otelcol-contrib/mindops.env | grep -o 'modul-[a-z-]*\.yaml' | tr '\n' ' '; echo
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** the list of modules you created, `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps its old configuration.

## 6. Check in MindOps

Wait about two minutes, set the time range to **Last 30 minutes**, then:

| Where | What to look for |
|---|---|
| **Metrics Explorer**, `tcpcheck.status` grouped by `tcpcheck.endpoint` | One series per port you checked, all with value **1** |
| **Logs**, filter `log.source = 'zimbra.proxy.access'` (proxy only) | Requests with `http.response.status_code` and `url.path`, **without** `?` in the path |
| **Logs**, filter `syslog.identifier CONTAINS 'postfix'` | Mail log lines with addresses shown as `[EMAIL]` |
| **Logs**, `body CONTAINS '@<your-mail-domain>'` | **No results**: no address leaves the server unmasked |
| **Logs**, filter `syslog.identifier CONTAINS 'saslauthd'` | Login lines, with the user name masked |

Take a screenshot of each. The last three rows are the proof that personal data is masked; do not skip them on a mail server.

Then prove that Zimbra was not restarted: run step 8 of [Install the Agent](/mindops-docs/collection-agents/linux-agent/#8-prove-that-nothing-was-restarted-and-check-the-load).

:::tip[Alert on a closed port]
Create an alert on `tcpcheck.status` with the condition "below 1 for 5 minutes", for the web port (443) and the mail ports (25, 465, 587). See [Alerts](/mindops-docs/alerts/overview/).
:::

## Roll back

Nothing in Zimbra is touched. Remove the modules and the permissions:

```bash
for M in modul-zimbra-ports.yaml modul-zimbra-proxy-log.yaml modul-zimbra-freshclam.yaml; do
  sed -i "s# --config=/etc/otelcol-contrib/$M##" /etc/otelcol-contrib/mindops.env
  rm -f /etc/otelcol-contrib/$M
done
systemctl restart otelcol-contrib
setfacl -x u:otelcol-contrib /opt/zimbra/log/nginx.access.log /opt/zimbra/log/freshclam.log 2>/dev/null
setfacl -k /opt/zimbra/log; setfacl -x u:otelcol-contrib /opt/zimbra/log
```
