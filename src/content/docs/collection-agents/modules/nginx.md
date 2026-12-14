---
title: NGINX Module
description: Collect NGINX connection and request metrics plus access and error logs with the MindOps agent, including the localhost-only status endpoint and log permissions.
sidebar:
  order: 2
---

This module adds **metrics** (connections, requests) from NGINX's `stub_status` page and the **access and error logs**. Access log lines are split into client address, method, path, status code and browser, and the severity follows the status code (2xx and 3xx info, 4xx warning, 5xx error).

:::note[What changes on the server]
One new NGINX file that opens `127.0.0.1:8081` (localhost only) and a `reload`. A reload does not interrupt connections. Everything else is added to the agent.
:::

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy, and the **privacy module** ([step 9 of the agent install](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data)) is registered. Access logs contain visitors' URLs, which can hold personal data, so the pipeline below uses its processor `transform/masking_pii`; without the privacy module, `validate` fails.

## 1. Check NGINX

```bash
nginx -V 2>&1 | grep -o with-http_stub_status_module
grep -E 'include .*conf\.d' /etc/nginx/nginx.conf
grep -rhE '^\s*(access_log|error_log|log_format)' /etc/nginx/ | sort -u
ss -tln | grep -q '127.0.0.1:8081 ' && echo "PORT 8081 IN USE" || echo "port 8081 free"
```

**Expected:** `with-http_stub_status_module`, an `include /etc/nginx/conf.d/*.conf` line, and `port 8081 free`.

- Note every `access_log` and `error_log` path. The module reads `/var/log/nginx/*access*.log` and `*error*.log`; for logs elsewhere, add the paths to `include:` in the module file (step 4).
- Port 8081 in use? Pick a free port and use it in step 2 and in the module's `endpoint:`.
- The `combined` and `main` log formats are parsed automatically. Other formats are still sent, as plain text.

## 2. Add the status endpoint

```bash
cat > /etc/nginx/conf.d/mindops-status.conf <<'EOF'
# MindOps: NGINX metrics for the local agent. Localhost only.
server {
    listen 127.0.0.1:8081;
    server_name _;
    access_log off;
    location = /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
EOF
# RHEL family with SELinux enforcing: allow NGINX to use port 8081
getenforce 2>/dev/null | grep -q Enforcing && { semanage port -a -t http_port_t -p tcp 8081 2>/dev/null || semanage port -m -t http_port_t -p tcp 8081; }
nginx -t && systemctl reload nginx
curl -s http://127.0.0.1:8081/nginx_status
```

**Expected:** `syntax is ok` and `test is successful`, then `Active connections: ...`.

If `nginx -t` fails, nothing was reloaded: remove the file (`rm /etc/nginx/conf.d/mindops-status.conf`) and read the message. If `semanage: command not found`, install `policycoreutils-python-utils`.

## 3. Let the agent read the logs

```bash
command -v setfacl >/dev/null || { NEEDRESTART_MODE=l apt-get install -y acl 2>/dev/null || yum install -y acl; }
setfacl -m u:otelcol-contrib:rx /var/log/nginx
setfacl -m u:otelcol-contrib:r /var/log/nginx/*.log
setfacl -d -m u:otelcol-contrib:r /var/log/nginx
for f in /var/log/nginx/*.log; do runuser -s /bin/bash otelcol-contrib -c "head -c1 $f" >/dev/null 2>&1 && echo "OK     $f" || echo "FAILED $f"; done
```

**Expected:** every line starts with `OK`. The `-d` line sets the default for new files, so log rotation does not remove the permission.

## 4. Write the module

The error log has no time zone, so the module uses the server's own. This reads it from the system:

```bash
TZNAME=$(timedatectl show -p Timezone --value); echo "time zone: $TZNAME"
cat > /etc/otelcol-contrib/modul-nginx.yaml <<'EOF'
receivers:
  nginx:
    endpoint: http://127.0.0.1:8081/nginx_status
    collection_interval: 60s
  file_log/nginx_access:
    include: [/var/log/nginx/*access*.log]
    exclude: ['/var/log/nginx/*.gz']
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: nginx.access
    operators:
      # nginx default "combined" format. Lines that do not match are still sent as plain text.
      - type: regex_parser
        on_error: send_quiet
        regex: '^(?P<client_ip>\S+) \S+ (?P<remote_user>\S+) \[(?P<time_local>[^\]]+)\] "(?P<method>[A-Z]+) (?P<path>\S+) (?P<protocol>[^"]+)" (?P<status>\d{3}) (?P<bytes>\d+|-) "(?P<referer>[^"]*)" "(?P<ua>[^"]*)"'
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
      # MindOps parses user_agent.original into browser, OS and device.
      - type: move
        if: 'attributes.ua != nil'
        from: attributes.ua
        to: attributes["user_agent.original"]
      - type: remove
        if: 'attributes.time_local != nil'
        field: attributes.time_local
  file_log/nginx_error:
    include: [/var/log/nginx/*error*.log]
    exclude: ['/var/log/nginx/*.gz']
    include_file_name: true
    start_at: end
    storage: file_storage
    attributes:
      log.source: nginx.error
    operators:
      - type: regex_parser
        on_error: send_quiet
        regex: '^(?P<time>\d{4}/\d{2}/\d{2} \d{2}:\d{2}:\d{2}) \[(?P<level>\w+)\]'
        timestamp:
          parse_from: attributes.time
          layout: '%Y/%m/%d %H:%M:%S'
          location: __TZ__
        severity:
          parse_from: attributes.level
          overwrite_text: true
          mapping:
            warn: warn
            error: [error, crit, alert, emerg]
            info: [notice, info]
            debug: debug

service:
  pipelines:
    metrics/nginx:
      receivers: [nginx]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
    logs/nginx:
      receivers: [file_log/nginx_access, file_log/nginx_error]
      processors: [memory_limiter, transform/masking_pii, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
sed -i "s#__TZ__#${TZNAME}#" /etc/otelcol-contrib/modul-nginx.yaml
chown root:otelcol-contrib /etc/otelcol-contrib/modul-nginx.yaml && chmod 640 /etc/otelcol-contrib/modul-nginx.yaml
grep -n 'location:' /etc/otelcol-contrib/modul-nginx.yaml
```

**Expected:** your time zone (for example `Europe/Berlin`) on the `location:` line.

## 5. Register the module, validate and restart

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-nginx.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-nginx.yaml"#' /etc/otelcol-contrib/mindops.env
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
| **Logs**, filter `log.source = 'nginx.access' AND host.name = '<your host>'` | Requests with `http.response.status_code`, `url.path`, `client.address`, and the browser and OS |
| **Logs**, filter `log.source = 'nginx.error'` | Error log lines (may be empty on a healthy server) |
| **Metrics Explorer**, search `nginx.requests` | A series for the host |

## Optional: remove query strings from the logs

URLs often carry personal data or tokens (`?email=...&token=...`). This second module removes everything after `?` from the log body and from `url.path` **on the server**, before the data leaves it. Register it **after** the NGINX module:

```bash
cat > /etc/otelcol-contrib/modul-nginx-clean.yaml <<'EOF'
processors:
  transform/bersihkan_log_nginx:
    error_mode: ignore
    log_statements:
      - replace_pattern(log.attributes["url.path"], "\\?.*$", "")
      - replace_pattern(log.body, "\\?[^ \"]*", "")
service:
  pipelines:
    logs/nginx:
      processors: [memory_limiter, transform/bersihkan_log_nginx, transform/masking_pii, resource_detection, batch]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-nginx-clean.yaml && chmod 640 /etc/otelcol-contrib/modul-nginx-clean.yaml
```

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-nginx-clean.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-nginx-clean.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps running with its old configuration: fix the file, or remove the module (see [Roll back](#roll-back)).

:::note[Behind a CDN or load balancer]
`client.address` then holds the address of the CDN or balancer, not the visitor. For the real address, configure NGINX's `real_ip_header` and `set_real_ip_from` for your provider. That is a change to your web configuration, outside this module.
:::

## Roll back

Nothing in your application is touched. Remove the cleanup module (if you added it) **first**, because it only works together with the module before it, then the module itself:

```bash
for M in modul-nginx-clean.yaml modul-nginx.yaml; do
  sed -i "s# --config=/etc/otelcol-contrib/$M##" /etc/otelcol-contrib/mindops.env
  rm -f /etc/otelcol-contrib/$M
done
systemctl restart otelcol-contrib
```

Then undo the NGINX change:

```bash
rm -f /etc/nginx/conf.d/mindops-status.conf && nginx -t && systemctl reload nginx
```
