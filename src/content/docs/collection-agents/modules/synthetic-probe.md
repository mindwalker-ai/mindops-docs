---
title: Synthetic Probes for Services and Traces
description: Make software that cannot be instrumented (mail servers, vendor applications, databases) appear in Services and Traces by checking it once a minute and recording each check as a trace.
sidebar:
  order: 10
---

Some software cannot send traces: a mail server, a vendor application you cannot change, a database, a legacy system. A **synthetic probe** checks it from outside, once a minute, and records each check as one trace. The software then appears in **Services** (checks per minute, failures, response time), and every check is a trace in **Traces**.

A probe answers one question: **does the service answer, and how fast?** It does not see inside the software.

| Use | When |
|---|---|
| **This page** (probes) | You want the service in **Services** and **Traces**, or an alert on the failure rate of a service |
| [Local Web Check](/mindops-docs/collection-agents/modules/local-web-check/) | You only need response time and status as **metrics** |
| [Trace a PHP application](/mindops-docs/collection-agents/modules/php-tracing/) | You can change the application and want one trace per real request |

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy (it listens for traces on `127.0.0.1:4318`).

## What it checks

Two kinds of target, each line of a small list file:

- **`http`**: a `GET` request to a URL. The check passes when the server answers with a status **below 500** (a `301` or `401` still means "the service is up"). It fails on a status of 500 or above, a timeout, or no connection.
- **`tcp`**: opens a connection to `host:port` and closes it. It passes when the connection is accepted. Use this for databases, mail ports, and anything that is not HTTP.

Only the address you list is contacted, from the server itself (usually `127.0.0.1`). The probe runs as the unprivileged user `nobody`, reads one file and changes nothing.

**Sent:** the service name you give, the route (for `http` the URL path **without** the query string; for `tcp` the `host:port`), the status code, the duration, and the host name. **Not sent:** query strings, headers, response bodies.

## 1. Check the server

```bash
command -v curl timeout od >/dev/null && echo "tools present" || echo "MISSING a tool: install curl and coreutils"
ls /etc/cron.d >/dev/null 2>&1 && (systemctl is-active cron crond 2>/dev/null | grep -q '^active' && echo "cron is running" || echo "cron is NOT running")
ss -tln | grep ':4318 ' || echo "agent is NOT listening on 4318"
```

**Expected:** `tools present`, `cron is running`, and a line with `127.0.0.1:4318`. If the server uses systemd timers and has no cron, run the script from a timer instead; the script itself does not change.

## 2. List what to check

One line per target, `service|kind|target`, plus an optional fourth field with a `Host` header for web servers that host several sites. Lines starting with `#` are ignored.

```bash
cat > /etc/mindops-probe.conf <<'EOF'
# Applies to every check below
NAMESPACE=mycompany
ENVIRONMENT=production

# service name | http or tcp | target | Host header (optional)
shop-web|http|http://127.0.0.1/|www.example.com
shop-db|tcp|127.0.0.1:3306
EOF
chmod 644 /etc/mindops-probe.conf
cat /etc/mindops-probe.conf
```

Replace the examples with your own. Use one **service name** per thing you want to see as its own service in MindOps (letters, digits, `.`, `_`, `-`). Pick a light page for `http`, not a heavy home page.

## 3. Install the script and the schedule

```bash
cat > /usr/local/bin/mindops-probe.sh <<'EOF'
#!/bin/bash
# MindOps synthetic probe: checks the targets listed in /etc/mindops-probe.conf and sends one span per check
# to the local agent (OTLP/HTTP JSON, 127.0.0.1:4318). Changes nothing on the server; run by cron as "nobody".
CONF=${MINDOPS_PROBE_CONF:-/etc/mindops-probe.conf}
OTLP=${MINDOPS_OTLP:-http://127.0.0.1:4318/v1/traces}
HN=$(hostname -s | tr -cd 'A-Za-z0-9._-')
NS=default; ENV=production
hex() { head -c "$1" /dev/urandom | od -An -tx1 | tr -d ' \n'; }
send() {  # service route start_ns end_ns ok|failed extra_attributes
  local err=''; [ "$5" = ok ] || err=',"status":{"code":2}'
  curl -s -o /dev/null --max-time 3 -X POST "$OTLP" -H 'Content-Type: application/json' -d "{\"resourceSpans\":[{\"resource\":{\"attributes\":[{\"key\":\"service.name\",\"value\":{\"stringValue\":\"$1\"}},{\"key\":\"service.namespace\",\"value\":{\"stringValue\":\"$NS\"}},{\"key\":\"deployment.environment\",\"value\":{\"stringValue\":\"$ENV\"}},{\"key\":\"host.name\",\"value\":{\"stringValue\":\"$HN\"}}]},\"scopeSpans\":[{\"scope\":{\"name\":\"mindops-probe\",\"version\":\"1\"},\"spans\":[{\"traceId\":\"$(hex 16)\",\"spanId\":\"$(hex 8)\",\"name\":\"$2\",\"kind\":2,\"startTimeUnixNano\":\"$3\",\"endTimeUnixNano\":\"$4\",\"attributes\":[{\"key\":\"synthetic\",\"value\":{\"boolValue\":true}},{\"key\":\"http.route\",\"value\":{\"stringValue\":\"$2\"}}$6]$err}]}]}]}" >/dev/null 2>&1
}
while IFS='|' read -r svc kind target host; do
  case $svc in ''|\#*) continue ;; NAMESPACE=*) NS=$(printf %s "${svc#*=}" | tr -cd 'A-Za-z0-9._-'); continue ;; ENVIRONMENT=*) ENV=$(printf %s "${svc#*=}" | tr -cd 'A-Za-z0-9._-'); continue ;; esac
  svc=$(printf %s "$svc" | tr -cd 'A-Za-z0-9._-'); [ -n "$svc" ] || continue
  t0=$(date +%s%N); ok=failed
  case $kind in
    http)
      code=$(curl -sk -o /dev/null --max-time 10 -w '%{http_code}' ${host:+-H "Host: $host"} "$target"); rc=$?
      [ "$rc" = 0 ] && [ "$code" -gt 0 ] 2>/dev/null && [ "$code" -lt 500 ] && ok=ok
      route=${target#*://}; case $route in */*) route=/${route#*/} ;; *) route=/ ;; esac
      route=$(printf %s "${route%%\?*}" | tr -cd 'A-Za-z0-9._/-' | cut -c1-80); [ -n "$route" ] || route=/
      extra=",{\"key\":\"http.request.method\",\"value\":{\"stringValue\":\"GET\"}},{\"key\":\"http.response.status_code\",\"value\":{\"intValue\":\"${code:-0}\"}}" ;;
    tcp)
      timeout 5 bash -c 'exec 3<>/dev/tcp/$0/$1' "${target%:*}" "${target##*:}" 2>/dev/null && ok=ok
      route=$(printf %s "$target" | tr -cd 'A-Za-z0-9._:-')
      extra=",{\"key\":\"network.transport\",\"value\":{\"stringValue\":\"tcp\"}}" ;;
    *) continue ;;
  esac
  t1=$(date +%s%N)
  send "$svc" "$route" "$t0" "$t1" "$ok" "$extra"
  [ -t 1 ] && echo "$svc $kind $route $(awk -v a="$t0" -v b="$t1" 'BEGIN{printf "%.3fs", (b-a)/1e9}') $ok"
done < "$CONF"
exit 0
EOF
chmod 755 /usr/local/bin/mindops-probe.sh
bash -n /usr/local/bin/mindops-probe.sh && echo SYNTAX_OK
runuser -s /bin/bash nobody -c /usr/local/bin/mindops-probe.sh
```

**Expected:** `SYNTAX_OK`, and one line per target, for example `shop-web http / 0.012s ok`. A line ending in `failed` is a real result: check the target. The output only appears when you run it by hand; the scheduled run is silent.

Now schedule it every minute:

```bash
cat > /etc/cron.d/mindops-probe <<'EOF'
* * * * * nobody /usr/local/bin/mindops-probe.sh >/dev/null 2>&1
EOF
chmod 644 /etc/cron.d/mindops-probe
ls -l /etc/cron.d/mindops-probe
```

**Expected:** a file owned by `root`. Cron picks it up within a minute; there is nothing to restart.

## 4. Check in MindOps

Wait about two minutes.

- **Services**: each `service` name from your list appears, with about one request per minute.
- **Traces**: filter `service.name = <name>`. Each trace has `synthetic = true`; failures have status **error**.

**Test the failure case once** so you know a failure is visible. Add a line that cannot succeed (port 9 is normally closed), wait two minutes, and look for an error trace:

```bash
echo 'probe-selftest|tcp|127.0.0.1:9' >> /etc/mindops-probe.conf
```

Remove it afterwards:

```bash
sed -i '/^probe-selftest|/d' /etc/mindops-probe.conf
```

:::tip[Alert on a failing service]
In [Trace alerts](/mindops-docs/alerts/metric-log-trace-alerts/) create an alert on the service: for example, error count above 0 for 5 minutes. A probe that stops reporting at all (the server or the agent is down) is a different failure; alert on that with the host metrics.
:::

## Roll back

```bash
rm -f /etc/cron.d/mindops-probe /usr/local/bin/mindops-probe.sh /etc/mindops-probe.conf
```

Checks stop within a minute. The traces already recorded stay until their retention period ends.
