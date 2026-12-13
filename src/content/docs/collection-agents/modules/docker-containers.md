---
title: Docker Containers Module
description: Collect the log of each Docker container with its name, and receive traces from applications in containers, with the MindOps agent on the host. No container is restarted, and the server stays one node.
sidebar:
  order: 12
---

On a server that runs Docker, the base agent sees the server: CPU, memory, disks and the journal. This page adds what happens **inside the containers**:

- **A. Container logs.** The log of each container, labelled with its name (`container.name`).
- **B. Traces from containers.** Applications in containers send their traces to the agent on the host, like applications installed directly on the server.

You can do A, B, or both. Either way the server stays **one node** in MindOps: everything carries the server's node name ([Monitored Nodes](/mindops-docs/collection-agents/nodes/)).

:::note[What changes on the server]
No container and no Docker setting is changed or restarted.
- **A:** the agent gets **read access** (ACLs) to the log files of the containers you choose. It gets no access to `config.v2.json`, which holds each container's environment variables and often passwords. The `acl` package is installed if missing.
- **B:** the agent listens on **one more address**, the Docker network's gateway, port `4318`. The host firewall gets one rule for that network if `ufw` is active, and the agent starts after Docker. To send traces, the application's container needs new environment variables. That is a change to the application, made and restarted by its owner.
:::

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) and the [privacy module](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) are installed, you are `root` and `docker ps` works, and the owner has agreed in writing which containers may be read.

## 1. Look at Docker

```bash
docker info --format '{{.LoggingDriver}} {{.DockerRootDir}}'
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Networks}}'
docker inspect -f '{{.Name}} {{.HostConfig.LogConfig.Type}}' $(docker ps -q)
```

**Expected:** `json-file /var/lib/docker`, then one line per container, and `json-file` for every container.

| What you see | What it means |
|---|---|
| `json-file` and `/var/lib/docker` | Part A works as written |
| `journald` (for Docker or for a container) | Those container logs already go to the journal, and the base agent already sends them. Skip part A for them |
| `local`, or another driver | The logs are not plain files. Part A does not apply |
| Another root folder than `/var/lib/docker` | Replace `/var/lib/docker` everywhere on this page with that folder |
| A container that writes thousands of lines a minute | It multiplies the log volume. Leave it out (`SKIP` in step A1), or ask its owner to lower its log level |

## A. Container logs

### A1. Grant read access and write the module

This block reads the containers running **now**. Only they are collected: a container started later, or one you leave out with `SKIP`, is not readable by the agent and its lines are dropped on the server. Run this block again **after every deploy that recreates containers**, because a new container gets a new ID.

```bash
SKIP='^$'   # containers NOT to collect, as a regular expression of names, for example '^(portainer|test-.*)$'
C=/var/lib/docker/containers
M=/etc/otelcol-contrib/modul-docker-logs.yaml
command -v setfacl >/dev/null || { NEEDRESTART_MODE=l apt-get install -y acl 2>/dev/null || yum install -y acl; }
LIST=$(docker ps --no-trunc --format '{{.ID}} {{.Names}}' | awk -v skip="$SKIP" '$2 !~ skip')
# Read access: the folders on the way, then each chosen container's folder and log files
for d in /var/lib /var/lib/docker; do [ "$(stat -c %A $d | cut -c10)" = x ] || setfacl -m u:otelcol-contrib:x $d; done
setfacl -m u:otelcol-contrib:rx $C
echo "$LIST" | while read -r id name; do
  [ -n "$id" ] || continue
  setfacl -m u:otelcol-contrib:rx $C/$id
  setfacl -d -m u:otelcol-contrib:r $C/$id      # also for the files Docker creates when it rotates the log
  setfacl -m u:otelcol-contrib:r $C/$id/$id-json.log*
done
# The module: one line per chosen container, from its ID to its name
{
cat <<'EOF'
# MindOps Docker logs module, written from `docker ps`. Containers not listed are dropped here.
receivers:
  file_log/docker:
    include: [/var/lib/docker/containers/*/*-json.log]
    start_at: end
    include_file_path: true
    storage: file_storage
    operators:
      - type: json_parser
        timestamp: {parse_from: attributes.time, layout_type: gotime, layout: '2006-01-02T15:04:05.999999999Z07:00'}
      - type: regex_parser
        parse_from: attributes["log.file.path"]
        regex: '/(?P<container_id>[0-9a-f]{64})-json\.log$'
      - type: move
        from: attributes.log
        to: body
      - type: move
        from: attributes.stream
        to: attributes["log.iostream"]
      - type: remove
        field: attributes.time
processors:
  transform/docker_names:
    error_mode: ignore
    log_statements:
EOF
echo "$LIST" | while read -r id name; do
  [ -n "$id" ] && printf '      - set(log.attributes["container.name"], "%s") where log.attributes["container_id"] == "%s"\n' "$name" "$id"
done
cat <<'EOF'
      # Web servers and proxies: remove query strings, which can hold personal data.
      - replace_pattern(log.body, "\\?[^ \"]*", "") where IsMatch(log.attributes["container.name"], "(?i)(nginx|apache|httpd|caddy|traefik|proxy)")
  filter/docker_known:
    error_mode: ignore
    logs:
      log_record:
        - 'log.attributes["container.name"] == nil'
  # One resource per container; without it, lines of different containers share one name.
  groupbyattrs/docker:
    keys: [container.name]
service:
  pipelines:
    logs/docker:
      receivers: [file_log/docker]
      processors: [memory_limiter, transform/docker_names, filter/docker_known, transform/masking_pii, groupbyattrs/docker, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
} > $M
chown root:otelcol-contrib $M && chmod 640 $M
# Checks
echo "$LIST" | while read -r id name; do
  [ -n "$id" ] || continue
  runuser -u otelcol-contrib -- head -c1 $C/$id/$id-json.log >/dev/null 2>&1 && echo "readable  $name" || echo "NOT READABLE  $name"
  runuser -u otelcol-contrib -- head -c1 $C/$id/config.v2.json >/dev/null 2>&1 && echo "STOP: config.v2.json readable  $name"
done
grep -c '^      - set(log.attributes\["container.name"\]' $M
```

**Expected:** one `readable` line per container you chose, **no** `STOP` line, and a count equal to the number of those containers. `NOT READABLE` means the ACL was not applied: read the `setfacl` message above it. A `STOP` line means the agent could read container secrets: [roll back part A](#roll-back) and do not go on.

### A2. Register the module, validate and restart

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-docker-logs.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-docker-logs.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. Then run [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered): the new `logs/docker` line starts with `protected`.

### A3. Check in MindOps

Use the application once, wait a minute, then look at:

| Where | What to look for |
|---|---|
| **Logs**, filter `container.name = '<container>' AND host.name = '<your host>'` | The container's lines, with `log.iostream` (`stdout` or `stderr`) |
| The same lines | E-mail addresses and identification numbers masked; no `?` query string in lines of web server or proxy containers |
| **Logs**, filter `container.name` for a container you left out | Nothing |
| **Settings → Nodes** | Still one node for this server |

`stderr` does not mean error: many programs (PostgreSQL, for example) write all their log lines there.

### After every deploy

A deploy that recreates a container gives it a new ID. Until you run step A1 again, the agent cannot read the new container's log, and its lines are dropped by design. This shows which running containers the module does not know:

```bash
docker ps --no-trunc --format '{{.ID}} {{.Names}}' | while read -r id name; do
  grep -q "$id" /etc/otelcol-contrib/modul-docker-logs.yaml || echo "NOT COLLECTED  $name"
done
```

If it prints any line that should be collected, run step A1 and step A2 again. Ask the application owner to run the same two blocks at the end of their deploy, if they agree.

## B. Traces from containers

The agent listens on `127.0.0.1`, which a container cannot reach. It gets a second listener on the address of the **Docker network's gateway**: the host's own address on that network, reachable from containers on that network and from the host, not from other servers.

If the application in the container cannot be changed, [OBI](/mindops-docs/collection-agents/modules/obi/) traces it from the host instead, and needs none of the steps below.

### B1. Find the network

```bash
APP=orders-api   # the container that will send traces
docker inspect -f '{{range $n, $c := .NetworkSettings.Networks}}{{$n}} {{$c.Gateway}}{{"\n"}}{{end}}' $APP
```

**Expected:** the network name and its gateway, for example `shop_default 172.19.0.1`. If the container is on several networks, take the one other application containers share. If it prints `host`, the container uses the server's network: it reaches `127.0.0.1:4318` directly, so skip to [B4](#b4-set-up-the-application).

```bash
NET=shop_default   # from the line above
GW=$(docker network inspect $NET -f '{{(index .IPAM.Config 0).Gateway}}')
SUBNET=$(docker network inspect $NET -f '{{(index .IPAM.Config 0).Subnet}}')
echo "gateway $GW  subnet $SUBNET"; ip -4 -br addr | grep -F "$GW/"
ufw status 2>/dev/null | head -1
```

**Expected:** `gateway 172.19.0.1  subnet 172.19.0.0/16` (your values), one interface line with that address (a `br-...` or `docker0` interface), and the `ufw` status if `ufw` is installed.

### B2. Add the listener

In the same shell (it uses `GW` and `SUBNET` from B1):

```bash
cat > /etc/otelcol-contrib/modul-otlp-docker.yaml <<'EOF'
# Receives traces from containers on one Docker network, on its gateway address (OTLP_DOCKER_BIND).
receivers:
  otlp/docker:
    protocols:
      http:
        endpoint: ${env:OTLP_DOCKER_BIND}
service:
  pipelines:
    traces:
      receivers: [otlp, otlp/docker]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-otlp-docker.yaml && chmod 640 /etc/otelcol-contrib/modul-otlp-docker.yaml
sed -i '/^OTLP_DOCKER_BIND=/d' /etc/otelcol-contrib/mindops.env && echo "OTLP_DOCKER_BIND=$GW:4318" >> /etc/otelcol-contrib/mindops.env
cat > /etc/systemd/system/otelcol-contrib.service.d/docker.conf <<'EOF'
[Unit]
# The agent listens on a Docker network address, which exists only once Docker runs.
After=docker.service
EOF
systemctl daemon-reload
ufw status 2>/dev/null | grep -q '^Status: active' && ufw allow from $SUBNET to $GW port 4318 proto tcp
grep -q "^OTELCOL_OPTIONS=.*/modul-otlp-docker.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-otlp-docker.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
ss -tln | grep ':4318 ' | awk '{print $4}'
```

**Expected:** `CONFIG_VALID`, `active`, and exactly two addresses: `127.0.0.1:4318` and your gateway, for example `172.19.0.1:4318`. Never `0.0.0.0:4318`. The module only adds a receiver, so the privacy module still masks these traces: the `traces` line of [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered) stays `protected`.

:::caution[If the Docker network goes away]
The agent can only start while the gateway address exists. If the network is removed (`docker compose down` removes it) and the agent restarts before the network is back, the agent does not start, and **all** data from this server stops, not only the traces. Its journal then shows `bind: cannot assign requested address`; `validate` does not catch this. If the network is created again with another subnet, its gateway changes. After either, run B1 and B2 again; to stop depending on the network, [roll back part B](#roll-back).
:::

### B3. Test from the container

```bash
docker exec $APP sh -c "curl -s -X POST -H 'Content-Type: application/json' -d '{}' http://$GW:4318/v1/traces || wget -qO- --header='Content-Type: application/json' --post-data='{}' http://$GW:4318/v1/traces"; echo
```

**Expected:** `{"partialSuccess":{}}`. That proves the container reaches the agent. Many images have neither `curl` nor `wget`; use the application's language instead:

```bash
docker exec $APP node -e "fetch('http://$GW:4318/v1/traces',{method:'POST',headers:{'content-type':'application/json'},body:'{}'}).then(r=>r.text()).then(console.log)"
docker exec $APP php -r 'echo file_get_contents("http://'$GW':4318/v1/traces", false, stream_context_create(["http"=>["method"=>"POST","header"=>"Content-Type: application/json","content"=>"{}"]]));'
docker exec $APP python3 -c "import urllib.request as u; print(u.urlopen(u.Request('http://$GW:4318/v1/traces', b'{}', {'Content-Type': 'application/json'})).read().decode())"
```

If the answer is `Connection refused` or nothing (a timeout), a firewall blocks the network: check the `ufw` rule from B2, or allow TCP `4318` from the subnet to the gateway address in your firewall. Do not go on before this test passes.

### B4. Set up the application

Install the instrumentation for the application's language as described in [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/) and its language page, then point it at the gateway instead of `127.0.0.1`. With Docker Compose, in the service's `environment:`:

```yaml
      OTEL_SERVICE_NAME: orders-api
      OTEL_EXPORTER_OTLP_ENDPOINT: http://172.19.0.1:4318
      OTEL_EXPORTER_OTLP_PROTOCOL: http/protobuf
      OTEL_TRACES_EXPORTER: otlp
      OTEL_METRICS_EXPORTER: none
      OTEL_LOGS_EXPORTER: none
```

The container takes new variables only when it is **recreated** (`docker compose up -d <service>`). That restarts the application: the owner does it, in their maintenance window.

### B5. Check in MindOps

| Where | What to look for |
|---|---|
| **Services** | The service name, with request rate, errors and latency |
| **Traces**, filter `service.name = orders-api` | One trace per request. `host.name` is the container ID, `mindops.node.name` is the server's node name |
| URL data | No `?` and no query values in any URL attribute |

## Roll back

Nothing in the containers is touched. Part A: remove the module, then the read access:

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-docker-logs.yaml##' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-docker-logs.yaml
systemctl restart otelcol-contrib
C=/var/lib/docker/containers
for d in $C/*/; do
  setfacl -x u:otelcol-contrib "$d" 2>/dev/null; setfacl -d -x u:otelcol-contrib "$d" 2>/dev/null
  for f in "$d"*-json.log*; do setfacl -x u:otelcol-contrib "$f" 2>/dev/null; done
done
for d in $C /var/lib/docker /var/lib; do setfacl -x u:otelcol-contrib $d 2>/dev/null; done
```

Part B: remove the listener first, then the application's variables (its owner recreates the container):

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-otlp-docker.yaml##; /^OTLP_DOCKER_BIND=/d' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-otlp-docker.yaml /etc/systemd/system/otelcol-contrib.service.d/docker.conf
systemctl daemon-reload && systemctl restart otelcol-contrib
ufw status numbered 2>/dev/null | grep 4318      # delete that rule: ufw delete <number>
```

## Not covered here

- **CPU and memory per container.** The `docker_stats` receiver reads the Docker socket, and access to that socket is equal to `root` on the server. This page does not use it.
- **Podman:** see the [Podman Containers module](/mindops-docs/collection-agents/modules/podman-containers/).
- **Rootless Docker, Docker Swarm and Kubernetes.** Their log files live elsewhere or in another format.
