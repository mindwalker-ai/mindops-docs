---
title: Send Application Traces Through the Agent
description: Take an application from "the server is monitored" to "the application appears in Services and Traces" - test the path with one span, strip sensitive data from URLs, point the application at the agent, and verify.
sidebar:
  order: 11
---

The base agent from [Install the Agent on a Linux Server](/mindops-docs/collection-agents/linux-agent/) gives you the **server**: host metrics and logs. This page adds the **application**: how long each request takes, which requests fail, and which service calls which. That is what fills **Services**, **Traces** and the **Service Map**.

```
your application ──► agent on the same server ──► MindOps
   (OTLP, 127.0.0.1:4318)    (adds host name, cleans URLs)
```

The application sends traces **only to the agent on its own server**, at `http://127.0.0.1:4318`. It never needs the address or the certificate of MindOps: the agent already has them.

Do this **after** the base agent is stable. Tracing restarts the application, so plan a maintenance window and start with one non-critical application on one server.

## Before you start

```bash
systemctl is-active otelcol-contrib
ss -tln | grep -E '127.0.0.1:(4317|4318)'
```

**Expected:** `active`, and two listening lines (ports 4317 and 4318). If not, fix the agent first: [Agent Troubleshooting](/mindops-docs/collection-agents/agent-troubleshooting/).

## 1. Prove the path with one test span

This sends a single made-up request to the agent. It changes nothing on your application, so you learn whether the **agent-to-MindOps path** works before you touch the application.

```bash
NOW=$(date +%s%N)
TID=$(openssl rand -hex 16); SID=$(openssl rand -hex 8)
curl -s -o /dev/null -w 'HTTP %{http_code}\n' -X POST http://127.0.0.1:4318/v1/traces \
  -H 'Content-Type: application/json' \
  -d '{"resourceSpans":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"mindops-trace-test"}}]},"scopeSpans":[{"scope":{"name":"manual-test"},"spans":[{"traceId":"'$TID'","spanId":"'$SID'","name":"GET /trace-test","kind":2,"startTimeUnixNano":"'$NOW'","endTimeUnixNano":"'$((NOW+50000000))'","status":{}}]}]}]}'
echo "trace id: $TID"
```

**Expected:** `HTTP 200`. Any other result means the agent is not listening (see [Before you start](#before-you-start)).

Wait about two minutes. In MindOps set the time range to **Last 30 minutes**:

| Where | What to look for |
|---|---|
| **Services** | A service named `mindops-trace-test` with 1 request |
| **Traces** | Filter `service.name = mindops-trace-test`: one trace `GET /trace-test`, 50 ms. Search for the trace id printed above to be sure it is yours |

`kind: 2` makes it a *server* span, which is what Services counts.

**Not there after five minutes?** The problem is between the agent and MindOps, not in your application: look at the agent log (`journalctl -u otelcol-contrib --since "-5 min" --no-pager | grep -iE "error|refused|403|certificate"`) and [Where Agents Send Data](/mindops-docs/collection-agents/endpoint-and-access/).

The test service stays in the lists until your data retention removes it. Use it only once per server.

## 2. Strip sensitive data from URLs

Web applications often put personal data in URLs, for example `/orders?id_number=...&token=...`. Traces record the URL, so the **agent removes the query string on the server before anything is sent**. Do this before the first application sends traces.

```bash
cat > /etc/otelcol-contrib/modul-trace-clean.yaml <<'EOF'
processors:
  transform/clean_traces:
    error_mode: ignore
    trace_statements:
      # Remove the query string from span names and URL attributes
      - replace_pattern(span.name, "\\?\\S*", "")
      - replace_all_patterns(span.attributes, "value", "(/[^\\s?\"]*)\\?[^\\s\"]*", "$$1")
      - replace_pattern(span.attributes["http.target"], "\\?.*$", "")
      - replace_pattern(span.attributes["http.url"], "\\?.*$", "")
      - replace_pattern(span.attributes["url.full"], "\\?.*$", "")
      - delete_key(span.attributes, "url.query")
      # Remove SQL parameter values, if the instrumentation records them
      - delete_key(span.attributes, "db.query.parameter")
service:
  pipelines:
    traces:
      processors: [memory_limiter, resource_detection, transform/clean_traces, batch]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-trace-clean.yaml && chmod 640 /etc/otelcol-contrib/modul-trace-clean.yaml
```

Register it, validate, and restart:

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-trace-clean.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-trace-clean.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps running with its old configuration.

The module replaces the processor list of the `traces` pipeline. If you add other modules that define traces processors later, register this one **last**. See [What Is on Your Server?](/mindops-docs/collection-agents/modules/overview/#how-a-module-works).

**Check it:** send a test span with a fake secret in the URL.

```bash
NOW=$(date +%s%N)
TID=$(openssl rand -hex 16); SID=$(openssl rand -hex 8)
curl -s -o /dev/null -w 'HTTP %{http_code}\n' -X POST http://127.0.0.1:4318/v1/traces \
  -H 'Content-Type: application/json' \
  -d '{"resourceSpans":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"mindops-trace-test"}}]},"scopeSpans":[{"scope":{"name":"manual-test"},"spans":[{"traceId":"'$TID'","spanId":"'$SID'","name":"GET /orders?token=not-a-real-secret","kind":2,"startTimeUnixNano":"'$NOW'","endTimeUnixNano":"'$((NOW+50000000))'","attributes":[{"key":"url.full","value":{"stringValue":"https://app.example.com/orders?token=not-a-real-secret"}}],"status":{}}]}]}]}'
```

**Expected:** `HTTP 200`. In **Traces**, the new trace is named `GET /orders` and its `url.full` is `https://app.example.com/orders`, with no `?token=` anywhere. If you can still see the token, the module is not registered: run the registration block again.

:::caution[What this does not remove]
Only the query string and SQL parameter values. Exception messages, and attributes that **your own code** adds to spans, can still hold personal data. Read a few traces of each new application before you roll it out widely.
:::

## 3. Point the application at the agent

Every language uses the same OpenTelemetry settings. Replace the service name with a short, stable name for **this component**: one name per component (`shop-web`, `shop-api`), because that name is what appears in Services.

```bash
OTEL_SERVICE_NAME=orders-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=none
OTEL_LOGS_EXPORTER=none
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production
```

The agent already sends the server's metrics and logs, so `OTEL_METRICS_EXPORTER=none` and `OTEL_LOGS_EXPORTER=none` prevent duplicates. The agent adds `host.name` and the other server details to every trace; the application does not need to.

For an application that runs as a **systemd service**, put the variables in a separate drop-in file, so that **rolling back is deleting one file**:

```bash
SVC=orders-api            # CHANGE: the service name (systemctl list-units | grep -i <part of the name>)
install -d /etc/systemd/system/$SVC.service.d
cp /etc/systemd/system/$SVC.service /root/$SVC.service.bak-$(date +%Y%m%d%H%M) 2>/dev/null || true
cat > /etc/systemd/system/$SVC.service.d/otel.conf <<'EOF'
[Service]
Environment=OTEL_SERVICE_NAME=orders-api
Environment=OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
Environment=OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
Environment=OTEL_TRACES_EXPORTER=otlp
Environment=OTEL_METRICS_EXPORTER=none
Environment=OTEL_LOGS_EXPORTER=none
Environment=OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production
EOF
systemctl daemon-reload
systemctl show $SVC -p Environment | head -c 400; echo
```

**Expected:** the `OTEL_...` variables in the output. The application does not use them until step 4.

Then add the **instrumentation** for the language, which loads when the application starts:

| Language | What to add | Page |
|---|---|---|
| **Python** | `pip install opentelemetry-distro opentelemetry-exporter-otlp`, then `opentelemetry-bootstrap -a install`, then start the application with `opentelemetry-instrument` in front of the usual command | [Python](/mindops-docs/instrumentation/python/) |
| **Java** | `-javaagent:/opt/otel/opentelemetry-javaagent.jar` in the JVM options | [Java](/mindops-docs/instrumentation/java/) |
| **Node.js** | The auto-instrumentation package, loaded at start | [Node.js](/mindops-docs/instrumentation/javascript-nodejs/) |
| **PHP** | The `opentelemetry` extension and packages, or the tracer file for older PHP without the extension | [PHP](/mindops-docs/instrumentation/php/), [PHP tracing without an extension](/mindops-docs/collection-agents/modules/php-tracing/) |
| **.NET, Go, Ruby, others** | See the page of the language | [Instrumentation Overview](/mindops-docs/instrumentation/overview/) |

**Pin versions.** Do not install `latest`. Download one specific version (the Java agent from its release page, Python packages with `pip freeze`), record the version and its `sha256`, and use the same one on every server. Servers without internet access need the files downloaded elsewhere and copied over.

**Python example.** For an application started as `gunicorn app:app` from a virtual environment in `/opt/orders/venv`:

```bash
/opt/orders/venv/bin/pip install opentelemetry-distro opentelemetry-exporter-otlp
/opt/orders/venv/bin/opentelemetry-bootstrap -a install
```

and in the service file, change the start line to:

```
ExecStart=/opt/orders/venv/bin/opentelemetry-instrument /opt/orders/venv/bin/gunicorn app:app
```

`opentelemetry-bootstrap` installs instrumentation only for the packages it **finds** (web framework, HTTP client, database driver), so run it in the application's own environment.

:::note[Applications in containers]
The agent listens on `127.0.0.1` of the server, which a container cannot reach. For containerised applications, see [Docker](/mindops-docs/collection-agents/docker/).
:::

## 4. Restart the application and generate traffic

```bash
systemctl restart $SVC
sleep 5; systemctl is-active $SVC
```

**Expected:** `active`, and the application's own page or health check works. Then open the application a few times, including a page that fails, so that there is something to see.

## 5. Check in MindOps

Wait about two minutes, and set the time range to **Last 30 minutes**.

| Where | What to look for |
|---|---|
| **Services** | Your service name (`orders-api`) with request rate, error rate and latency (p50, p90, p99) |
| **Traces** | Filter `service.name = orders-api`: one trace per request. Open one: the route (for example `GET /orders/<id>`), the duration, the status code |
| A failed request | The trace is marked as an error, with the exception type and message |
| **Service Map** | If the application calls another instrumented service or a database: a line between them |
| URL data | No `?` and no query values in any URL attribute (step 2) |
| Server | `host.name` on the trace, added by the agent |

Take a screenshot of each if you need evidence for an audit.

**Check that the application does not depend on the agent.** Stop the agent (`systemctl stop otelcol-contrib`), open the application: it must still answer normally. Start the agent again (`systemctl start otelcol-contrib`): traces resume.

## If something does not appear

| Symptom | Likely cause | What to do |
|---|---|---|
| The test span in step 1 gives no `HTTP 200` | The agent is not running, or the receiver is not listening | [Before you start](#before-you-start) |
| The test span returns `200` but never shows in MindOps | The agent cannot reach MindOps | The agent log, and [Where Agents Send Data](/mindops-docs/collection-agents/endpoint-and-access/) |
| The test span shows, the application does not | The application is not using the settings | `systemctl show $SVC -p Environment` must list the `OTEL_...` variables; the application must have been **restarted** after the change; the instrumentation must be installed in the application's own environment |
| Service name is `unknown_service` | `OTEL_SERVICE_NAME` is missing in the application's environment | Check the drop-in file and restart |
| Services shows the application but no database calls | No instrumentation for the database driver was found | Run `opentelemetry-bootstrap -a install` again, or check the language page for the driver; the database may also be hidden behind an unsupported driver |
| Query strings still visible | The cleanup module is not registered or the agent was not restarted | Step 2: run the registration block again |
| Request counts are lower than the real numbers | Sampling is on | Remove `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG` from the application's settings |
| The application got slower | Instrumentation adds some work per request | Measure CPU and memory before and after on one server; consider sampling (below) before rolling out |

## Reduce the volume

On a busy application, keep a share of the requests with standard OpenTelemetry sampling:

```bash
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

`0.1` keeps about 10% of the traces. The counts in Services then show about 10% of the real number: use them for trends, latency and error **rate**, and use your web server's log for exact counts. Choose the value after you have measured the volume.

## Roll back

```bash
SVC=orders-api
rm -f /etc/systemd/system/$SVC.service.d/otel.conf
systemctl daemon-reload && systemctl restart $SVC
systemctl is-active $SVC
```

If you changed the start command (Python `opentelemetry-instrument`, Java `-javaagent`), put the original line back from the backup file, then restart. The cleanup module can stay installed: it does nothing without traces.
