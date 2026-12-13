---
title: Apache HTTP Server Module
description: Collect Apache httpd request and worker metrics plus access and error logs with the MindOps agent, on Debian, Ubuntu and RHEL-family servers.
sidebar:
  order: 3
---

This module adds **metrics** from Apache's `mod_status` (requests, workers, traffic) and the **access and error logs**. Access lines are split into client address, method, path, status code and browser, with severity following the status code.

:::note[What changes on the server]
One new Apache file that opens `127.0.0.1:8082` (localhost only) and a `reload`, which does not interrupt connections.
:::

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy, and the **privacy module** ([step 9 of the agent install](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data)) is registered. Access logs contain visitors' URLs, which can hold personal data, so the pipeline below uses its processor `transform/masking_pii`; without the privacy module, `validate` fails.

## 1. Check Apache

```bash
apachectl -M 2>/dev/null | grep -i status_module
grep -rhiE '^\s*(CustomLog|ErrorLog)' /etc/apache2/ /etc/httpd/ 2>/dev/null | sort -u
ss -tln | grep -q '127.0.0.1:8082 ' && echo "PORT 8082 IN USE" || echo "port 8082 free"
```

**Expected:** `status_module (shared)` and `port 8082 free`. On Debian and Ubuntu without `status_module`, run `a2enmod status` first. Logs live in `/var/log/apache2` (Debian family) or `/var/log/httpd` (RHEL family); the module reads both.

## 2. Add the status endpoint

```bash
CONF='# MindOps: Apache metrics for the local agent. Localhost only.
Listen 127.0.0.1:8082
<VirtualHost 127.0.0.1:8082>
    <Location "/server-status">
        SetHandler server-status
        Require ip 127.0.0.1
    </Location>
    CustomLog /dev/null common
</VirtualHost>'
if [ -d /etc/apache2 ]; then
  echo "$CONF" > /etc/apache2/conf-available/mindops-status.conf && a2enconf mindops-status
  apachectl configtest && systemctl reload apache2
else
  echo "$CONF" > /etc/httpd/conf.d/mindops-status.conf
  getenforce 2>/dev/null | grep -q Enforcing && { semanage port -a -t http_port_t -p tcp 8082 2>/dev/null || semanage port -m -t http_port_t -p tcp 8082; }
  apachectl configtest && systemctl reload httpd
fi
curl -s 'http://127.0.0.1:8082/server-status?auto' | head -3
```

**Expected:** `Syntax OK`, then lines such as `ServerVersion: ...` and `Total Accesses: ...`.

## 3. Let the agent read the logs

On RHEL-family servers, `/var/log/httpd` is readable by root only.

```bash
command -v setfacl >/dev/null || { NEEDRESTART_MODE=l apt-get install -y acl 2>/dev/null || yum install -y acl; }
L=$( [ -d /var/log/apache2 ] && echo /var/log/apache2 || echo /var/log/httpd )
setfacl -m u:otelcol-contrib:rx $L && setfacl -m u:otelcol-contrib:r $L/* && setfacl -d -m u:otelcol-contrib:r $L
for f in $L/*log; do runuser -s /bin/bash otelcol-contrib -c "head -c1 $f" >/dev/null 2>&1 && echo "OK     $f" || echo "FAILED $f"; done
```

**Expected:** every line starts with `OK`. Logs in other folders: add the paths to `include:` in step 4.

## 4. Write the module

```bash
cat > /etc/otelcol-contrib/modul-apache.yaml <<'EOF'
receivers:
  apache:
    endpoint: http://127.0.0.1:8082/server-status?auto
    collection_interval: 60s
  file_log/apache_access:
    include: [/var/log/apache2/*access*.log, /var/log/httpd/*access*log]
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: apache.access
    operators:
      - type: regex_parser
        on_error: send_quiet
        regex: '^(?P<client_ip>\S+) \S+ (?P<remote_user>\S+) \[(?P<time_local>[^\]]+)\] "(?P<method>[A-Z]+) (?P<path>\S+) (?P<protocol>[^"]+)" (?P<status>\d{3}) (?P<bytes>\d+|-)(?: "(?P<referer>[^"]*)" "(?P<ua>[^"]*)")?'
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
  file_log/apache_error:
    include: [/var/log/apache2/*error*.log, /var/log/httpd/*error*log]
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: apache.error

service:
  pipelines:
    metrics/apache:
      receivers: [apache]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
    logs/apache:
      receivers: [file_log/apache_access, file_log/apache_error]
      processors: [memory_limiter, transform/masking_pii, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-apache.yaml && chmod 640 /etc/otelcol-contrib/modul-apache.yaml
```

## 5. Register the module, validate and restart

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-apache.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-apache.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps running with its old configuration: fix the file, or remove the module (see [Roll back](#roll-back)).

## 6. Check in MindOps

Open your website once, wait a minute, then look at:

| Where | What to look for |
|---|---|
| **Logs**, filter `log.source = 'apache.access' AND host.name = '<your host>'` | Requests with status code, path, client address and browser |
| **Logs**, filter `log.source = 'apache.error'` | Error log lines (may be empty on a healthy server) |
| **Metrics Explorer**, search `apache.requests` | A series for the host |

## Optional: remove query strings from the logs

This module removes everything after `?` from the log body and from `url.path` on the server. Register it **after** the Apache module:

```bash
cat > /etc/otelcol-contrib/modul-apache-clean.yaml <<'EOF'
processors:
  transform/bersihkan_log_apache:
    error_mode: ignore
    log_statements:
      - replace_pattern(log.attributes["url.path"], "\\?.*$", "")
      - replace_pattern(log.body, "\\?[^ \"]*", "")
service:
  pipelines:
    logs/apache:
      processors: [memory_limiter, transform/bersihkan_log_apache, transform/masking_pii, resource_detection, batch]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-apache-clean.yaml && chmod 640 /etc/otelcol-contrib/modul-apache-clean.yaml
```

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-apache-clean.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-apache-clean.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps running with its old configuration: fix the file, or remove the module (see [Roll back](#roll-back)).

## Roll back

Nothing in your application is touched. Remove the cleanup module (if you added it) **first**, because it only works together with the module before it, then the module itself:

```bash
for M in modul-apache-clean.yaml modul-apache.yaml; do
  sed -i "s# --config=/etc/otelcol-contrib/$M##" /etc/otelcol-contrib/mindops.env
  rm -f /etc/otelcol-contrib/$M
done
systemctl restart otelcol-contrib
```

Then undo the Apache change:

```bash
if [ -d /etc/apache2 ]; then a2disconf mindops-status && rm -f /etc/apache2/conf-available/mindops-status.conf && apachectl configtest && systemctl reload apache2
else rm -f /etc/httpd/conf.d/mindops-status.conf && apachectl configtest && systemctl reload httpd; fi
```
