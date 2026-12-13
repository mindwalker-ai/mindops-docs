---
title: Trace an Application Without Changing It (OBI)
description: Use OpenTelemetry eBPF Instrumentation (OBI) to get Services and Traces for an application you cannot change - a compiled Go program, a vendor product - by watching it from the kernel. The application is not changed and not restarted.
sidebar:
  order: 14
---

**OBI** (OpenTelemetry eBPF Instrumentation) is a program from the OpenTelemetry project that watches an application's requests **from the Linux kernel**. The application gets no library, no setting and no restart. OBI sends one trace per request to the MindOps agent on the same server, and the application appears in **Services** and **Traces**.

Use it when you cannot instrument the application yourself: a compiled program (Go, Rust, C++), a vendor product, or code nobody may change. When you can change the application, [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/) gives more detail. For PHP, see [PHP tracing without an extension](/mindops-docs/collection-agents/modules/php-tracing/).

| You get | You do not get |
|---|---|
| Per request: method, route, status code, duration, errors | Anything the application knows only inside: user, order number, business steps |
| HTTP, HTTPS, HTTP/2 and gRPC servers; calls to PostgreSQL, MySQL, Redis and more | Exact routes for paths OBI cannot recognise: they become patterns such as `/*` |
| Java, .NET, Go, Python, Ruby, Node.js, C, C++ and Rust | Traces that continue across servers (context propagation is not turned on here) |

:::caution[OBI runs with root privileges]
To watch other programs from the kernel, OBI runs as `root` (a privileged container or a root service). It can read the memory of every process on the server. Get the owner's **written** approval for this, tell the security team before you start, and give OBI only this one application to watch. The application itself is not touched, and OBI is removed with one command.
:::

**Before you start:**
1. The [base agent](/mindops-docs/collection-agents/linux-agent/) and the [privacy module](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) are installed. This is **required**: OBI records the query string of each request (`url.query`) by default, and it sees the visitor's address. The privacy module removes query strings and visitor addresses on the server, before they leave it.
2. You are `root` on the server.

## 1. Check the server

```bash
uname -r; uname -m
ls -l /sys/kernel/btf/vmlinux
```

**Expected:** a kernel version, `x86_64` or `aarch64`, and the file `/sys/kernel/btf/vmlinux`.

| What you see | What it means |
|---|---|
| Kernel `5.8` or newer, and the BTF file | Supported |
| Kernel `4.18` on RHEL, Rocky or AlmaLinux 8 | Supported (Red Hat backports the needed features) |
| Kernel `3.10` (CentOS 7) or another kernel older than `5.8` | **Not supported.** Stop |
| `No such file or directory` for the BTF file | **Not supported:** the kernel was built without BTF. Stop |

## 2. Find the application's program

OBI must be told which program to watch. Find the process that listens on the application's port, and its full path:

```bash
ss -tlnp | grep -E ':8080 '        # your application's port
readlink /proc/12345/exe            # the pid= from the line above
```

**Expected:** a line such as `users:(("orders-api",pid=12345,...))`, then a path such as `/opt/orders/orders-api`.

| What you see | What to choose |
|---|---|
| A program of its own (`/opt/orders/orders-api`, `/app/main`) | Select by **program**: `SEL="OTEL_EBPF_AUTO_TARGET_EXE=/opt/orders/orders-api"` |
| `docker-proxy` | The application runs in a container. Find its real process: `readlink /proc/$(docker inspect -f '{{.State.Pid}}' <container>)/exe`, and select by that **program**. Do not select by port: `docker-proxy` holds the same port |
| A language runtime (`java`, `python3`, `node`, `dotnet`) | That program runs every application of that language. Select by **port**: `SEL="OTEL_EBPF_OPEN_PORT=8080"` |
| Nothing on the host, the port exists only inside a container | Select by the container's port: `SEL="OTEL_EBPF_OPEN_PORT=3001"` |

`OTEL_EBPF_AUTO_TARGET_EXE` matches the **full path** and accepts wildcards (`*/orders-api`). OBI skips applications that already send OpenTelemetry traces themselves.

## 3. Test run: print to the screen only

For one minute, OBI prints what it sees to your screen and sends **nothing**. Set the values first:

```bash
SEL="OTEL_EBPF_AUTO_TARGET_EXE=/opt/orders/orders-api"   # from step 2
SVC=orders-api                                           # the name in Services
```

Then run OBI in **one** of the two ways below, and **during that minute** use the application, or send a few requests from a second terminal (`curl -s -o /dev/null http://127.0.0.1:8080/`).

**With Docker** (the way used in production so far). The image is about 62 MB:

```bash
docker pull otel/ebpf-instrument:v1.0.0
timeout 60 docker run --rm --name obi-test --pid=host --privileged -e "$SEL" -e OTEL_EBPF_TRACE_PRINTER=text otel/ebpf-instrument:v1.0.0 2>&1 \
  | grep -E 'instrumenting process| HTTP|level=(WARN|ERROR)' | cut -c1-160
docker rm -f obi-test 2>/dev/null
```

**Without Docker**, as a program (the OBI project's own procedure):

```bash
mkdir -p /root/obi && cd /root/obi
case "$(uname -m)" in x86_64) ARCH=amd64 ;; aarch64) ARCH=arm64 ;; esac
BASE=https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/download/v1.0.0
curl -fLO "$BASE/obi-v1.0.0-linux-$ARCH.tar.gz" && curl -fLO "$BASE/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing && tar -xzf obi-v1.0.0-linux-$ARCH.tar.gz obi && install -m 755 obi /usr/local/bin/obi
env "$SEL" OTEL_EBPF_TRACE_PRINTER=text OTEL_EBPF_KUBE_METADATA_ENABLE=false timeout 60 /usr/local/bin/obi 2>&1 \
  | grep -E 'instrumenting process| HTTP|level=(WARN|ERROR)' | cut -c1-160
```

**Expected:** `instrumenting process cmd=/opt/orders/orders-api ...`, then one line per request, for example `... HTTP(subType=0) 200 GET /orders/* ...`. Those lines also show the visitor's address: they stay on your screen.

`OTEL_EBPF_KUBE_METADATA_ENABLE=false` stops the program from looking for a Kubernetes configuration, which it otherwise does when `/root/.kube/config` exists.

| What you see | What it means |
|---|---|
| `instrumenting process`, then request lines | OBI sees the application. Go on |
| `instrumenting process` but no request lines | No request reached the application during the minute, or the requests went to another process. Send requests yourself and run it again |
| No `instrumenting process` line | The selector matches nothing. Check the path or the port from step 2 |
| `timed out while waiting for Cloud metadata` | OBI looked for a cloud provider. Harmless |
| `creating or accessing OTEL namespace in bpffs failed` | An optional feature is off. Harmless |
| `Required system capabilities not present` | OBI is not running as root. Use the commands as written |
| Your terminal session is killed (`Killed`) | An endpoint security product stopped OBI. Ask the security team to allow it |

## 4. Run it

OBI now sends to the agent at `127.0.0.1:4318`. It sends traces and request metrics. Use the same way as in step 3.

**With Docker:**

```bash
docker run -d --name obi-$SVC --restart unless-stopped --pid=host --privileged --network host \
  --memory 512m --cpus 0.5 -e "$SEL" -e OTEL_SERVICE_NAME=$SVC \
  -e OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318 -e OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf \
  otel/ebpf-instrument:v1.0.0
sleep 10; docker ps --filter name=obi-$SVC --format '{{.Names}} {{.Status}}'
docker logs obi-$SVC 2>&1 | grep -E 'instrumenting process|level=ERROR' | cut -c1-160
```

**Without Docker**, as a service:

```bash
cat > /etc/systemd/system/obi-$SVC.service <<EOF
[Unit]
Description=OpenTelemetry eBPF Instrumentation for $SVC
After=network-online.target otelcol-contrib.service

[Service]
ExecStart=/usr/local/bin/obi
Environment=$SEL
Environment=OTEL_SERVICE_NAME=$SVC
Environment=OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
Environment=OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
Environment=OTEL_EBPF_KUBE_METADATA_ENABLE=false
Environment=XDG_CACHE_HOME=/var/cache/obi
CacheDirectory=obi
MemoryMax=512M
CPUQuota=50%
Nice=10
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now obi-$SVC
sleep 10; systemctl is-active obi-$SVC
journalctl -u obi-$SVC --no-pager | grep -E 'instrumenting process|level=ERROR' | cut -c1-160
```

**Expected:** `Up` (or `active`), and `instrumenting process ... service=orders-api`. No `level=ERROR` line.

**Check that the application was not restarted:** its start time is the same as before (`ps -o lstart= -p <pid>`, or `docker inspect -f '{{.State.StartedAt}}' <container>`).

## 5. Check in MindOps

First see that traces reach the agent. Note the number, send three requests to the application, wait 20 seconds, and look again:

```bash
curl -s 127.0.0.1:8888/metrics | grep -E '^otelcol_receiver_accepted_spans' | awk '{s+=$2} END{print "spans received:", s+0}'
```

**Expected:** the number grew. Then, about two minutes later:

| Where | What to look for |
|---|---|
| **Services** | `orders-api`, with request rate, errors and latency |
| **Traces**, filter `service.name = orders-api` | One trace per request. For Go programs, three spans each: the request (for example `GET /orders/*`), `in queue` and `processing` |
| The same trace | `mindops.node.name` is this server's node name. `host.name` is the server's own host name: OBI sets it itself |
| URL data and attributes | No `?` in any URL, no `url.query`, no `client.address` |

Run [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered): the `traces` line must start with `protected`.

OBI only sends when requests come in: an application with no traffic shows nothing. Check its load after a day: `docker stats --no-stream obi-$SVC` (or `systemctl status obi-$SVC` for memory).

## Roll back

```bash
docker rm -f obi-orders-api
```

Or, without Docker:

```bash
systemctl disable --now obi-orders-api
rm -f /etc/systemd/system/obi-orders-api.service /usr/local/bin/obi
systemctl daemon-reload
```

The application was never changed, so nothing else needs undoing. Remove the image too if you want the disk space back: `docker rmi otel/ebpf-instrument:v1.0.0`.

## Good to know

- **No internet on the server:** pull the image on another machine, `docker save otel/ebpf-instrument:v1.0.0 -o obi.tar`, copy it, then `docker load -i obi.tar`. For the program, copy the `.tar.gz` and `SHA256SUMS`.
- **Narrower privileges.** The OBI project lists the Linux capabilities it needs instead of full root (`CAP_BPF`, `CAP_PERFMON`, `CAP_SYS_PTRACE`, `CAP_DAC_READ_SEARCH`, `CAP_CHECKPOINT_RESTORE`, `CAP_NET_RAW` for application traces). This page has not been tested with them.
- **Not inside the agent.** OBI can also run inside an OpenTelemetry Collector. That would give the whole agent root privileges, so this page keeps OBI separate.
- **Newer versions.** This page was tested with OBI `v1.0.0`. Test a newer release with step 3 before you use it.
