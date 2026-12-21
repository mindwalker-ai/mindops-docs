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

## 2. Check that URLs are cleaned

Web applications often put personal data in URLs, for example `/orders?id_number=...&token=...`, and traces record the URL. The **privacy module** from [step 9 of the agent install](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) removes, on the server and before anything is sent: query strings, SQL parameter values, visitor addresses, and identification numbers, e-mail addresses and tokens in span attributes and exception messages. Check that it is registered before the first application sends traces:

```bash
grep -o 'modul-masking-pii.yaml' /etc/otelcol-contrib/mindops.env || echo "NOT REGISTERED"
```

**Expected:** `modul-masking-pii.yaml`. If it prints `NOT REGISTERED`, do step 9 of the agent install first.

:::caution[Do not add a second module for the traces pipeline]
The privacy module sets the processor list of the `traces` pipeline. Another module that sets that list again (an older trace cleanup module, for example) replaces it when it is registered later, and masking stops without any error. Run [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered) after every change: the `traces` line must start with `protected`.
:::

**Check it:** send a test span with a fake secret in the URL.

```bash
NOW=$(date +%s%N)
TID=$(openssl rand -hex 16); SID=$(openssl rand -hex 8)
curl -s -o /dev/null -w 'HTTP %{http_code}\n' -X POST http://127.0.0.1:4318/v1/traces \
  -H 'Content-Type: application/json' \
  -d '{"resourceSpans":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"mindops-trace-test"}}]},"scopeSpans":[{"scope":{"name":"manual-test"},"spans":[{"traceId":"'$TID'","spanId":"'$SID'","name":"GET /orders?token=not-a-real-secret","kind":2,"startTimeUnixNano":"'$NOW'","endTimeUnixNano":"'$((NOW+50000000))'","attributes":[{"key":"url.full","value":{"stringValue":"https://app.example.com/orders?token=not-a-real-secret"}}],"status":{}}]}]}]}'
```

**Expected:** `HTTP 200`. In **Traces**, the new trace is named `GET /orders` and its `url.full` is `https://app.example.com/orders`, with no `?token=` anywhere. If you can still see the token, the privacy module is not active for traces: run the coverage check linked above.

:::caution[What this does not remove]
Masking works on patterns. Names, addresses and other values that **your own code** adds to spans can still hold personal data. Read a few traces of each new application before you roll it out widely.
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
The agent listens on `127.0.0.1` of the server, which a container cannot reach. Give the agent one more listener on the container network's gateway and point the application there: see [Docker Containers, part B](/mindops-docs/collection-agents/modules/docker-containers/#b-traces-from-containers) or [Podman Containers, part B](/mindops-docs/collection-agents/modules/podman-containers/#b-traces-from-containers). For PHP with the tracer file, see [PHP in a container](/mindops-docs/collection-agents/modules/php-tracing/#php-in-a-container).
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
| Query strings still visible | The privacy module is not registered, or a module registered after it replaced the `traces` processors | Step 2: the coverage check must show `protected` for `traces` |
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

If you changed the start command (Python `opentelemetry-instrument`, Java `-javaagent`), put the original line back from the backup file, then restart. The privacy module stays installed: it protects the logs too.
