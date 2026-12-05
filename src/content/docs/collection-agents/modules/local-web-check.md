---
title: Local Web Check Module
description: Have the agent call your web application from inside the server, bypassing any CDN or load balancer, and record whether it answers and how fast.
sidebar:
  order: 8
---

This module makes the agent request your site **from inside the server** (to `127.0.0.1`, with your site's name in the `Host` header), once a minute. It records whether the application answers and how long it takes (`httpcheck.status` and `httpcheck.duration`). Because the request never leaves the server, a failure points at the **application or web server on this machine**, not at the CDN, the internet, or the load balancer.

It sends one lightweight request per minute to a page you choose. Nothing is installed or changed on the server.

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy.

## 1. Find a URL that answers

```bash
VHOST="www.example.com"     # the site name this server answers to
URLPATH="/"                 # a light page that answers directly, for example /login
curl -sk -o /dev/null -w 'https %{http_code} %{time_total}s\n' --resolve $VHOST:443:127.0.0.1 https://$VHOST$URLPATH
curl -s  -o /dev/null -w 'http  %{http_code} %{time_total}s\n' -H "Host: $VHOST" http://127.0.0.1$URLPATH
```

**Expected:** at least one of the two lines shows `200`. That line tells you the `SCHEME` to use below (`https` or `http`).

:::caution[Choose a page that answers 200 directly]
The check follows redirects. If the root page answers `301`, `302` or `307` to another page, check that other page directly (for example `/en` or `/login`), so the result is stable. A very heavy home page should not be checked every minute: pick a light one.
:::

## 2. Write the module

```bash
SCHEME=https                # https or http, from the result above
cat > /etc/otelcol-contrib/modul-cek-web.yaml <<EOF
receivers:
  http_check/local:
    collection_interval: 60s
    targets:
      - endpoint: $SCHEME://127.0.0.1$URLPATH
        headers: {Host: $VHOST}
EOF
if [ "$SCHEME" = https ]; then cat >> /etc/otelcol-contrib/modul-cek-web.yaml <<EOF
        tls:
          server_name_override: $VHOST
          # Loopback only; the origin certificate is often not trusted by the operating system.
          insecure_skip_verify: true
EOF
fi
cat >> /etc/otelcol-contrib/modul-cek-web.yaml <<'EOF'
service:
  pipelines:
    metrics/local_web:
      receivers: [http_check/local]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-cek-web.yaml && chmod 640 /etc/otelcol-contrib/modul-cek-web.yaml
cat /etc/otelcol-contrib/modul-cek-web.yaml
```

**Expected:** the file shows your endpoint and `Host`. For several applications on one server, copy the whole `- endpoint:` block (with its `headers:` and `tls:`) once per application.

## 3. Register, validate and restart

```bash
for M in modul-cek-web.yaml; do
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

## 4. Check in MindOps

Wait about two minutes, then open **Metrics Explorer**:

| Metric | What to look for |
|---|---|
| `httpcheck.status` | Value **1** with `http.status_class = 2xx` (or `3xx`) for your URL |
| `httpcheck.duration` | The response time in milliseconds |

:::tip[Alert on it]
Create an alert on `httpcheck.status` for `http.status_class = 2xx` with the condition "below 1 for 5 minutes". See [Alerts](/mindops-docs/alerts/overview/).
:::

## Roll back

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-cek-web.yaml##' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-cek-web.yaml
systemctl restart otelcol-contrib
```
