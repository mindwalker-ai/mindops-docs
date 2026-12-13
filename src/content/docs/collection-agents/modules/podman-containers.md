---
title: Podman Containers Module
description: Find the logs of Podman containers in MindOps, and receive traces from applications in Podman containers, for containers run by root and by other users. The base agent already collects the logs; no container is restarted, and the server stays one node.
sidebar:
  order: 13
---

Podman runs containers without a background service, either as `root` or as an ordinary user ("rootless"). The commands look like Docker's, but for MindOps three things differ, so the [Docker Containers module](/mindops-docs/collection-agents/modules/docker-containers/) does **not** apply:

| | Docker | Podman |
|---|---|---|
| Container logs | JSON files under `/var/lib/docker/containers`: needs the Docker module | The system journal, by default. The **base agent already collects them**: nothing to install |
| Container name in MindOps | `container.name` | `syslog.identifier` |
| Traces from a container | A listener on the Docker network's gateway | Depends on who runs the container and its network: see [B](#b-traces-from-containers) |

The server stays **one node** in MindOps: everything carries the server's node name ([Monitored Nodes](/mindops-docs/collection-agents/nodes/)).

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) and the [privacy module](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) are installed, and you are `root`.

## 1. Look at Podman

```bash
podman --version
ps -eo user:16,args | awk '$2 ~ /conmon$/ { n=""; l=""; for (i=3; i<=NF; i++) { if ($i=="-n") n=$(i+1); if ($i=="-l") l=$(i+1) }; print $1, n, l }'
```

Every running container has one `conmon` process, for root's containers and for other users' containers alike. **Expected:** one line per container: its owner, its name and where its output goes, for example `root orders-api journald` or `appuser web journald`.

| Third column | The container's logs |
|---|---|
| `journald` | Already collected by the base agent: go to [A](#a-container-logs) |
| `passthrough` | The container is run by a systemd service and writes to that service's journal: already collected, but under `syslog.identifier = podman`. In MindOps, filter `systemd.unit` = that service (for a user's container: `user@<uid>.service`) |
| `k8s-file:/.../ctr.log` | Written to a file and **not collected**. This page does not cover it: see [Not covered here](#not-covered-here) |
| `none` | The container keeps no output. Nothing to collect |
| No lines at all | No container is running |

The first column matters for traces: `root` means a container run by root, any other name a **rootless** container of that user.

## A. Container logs

Nothing to install: Podman writes every line a container prints to the journal, with the container's name, and the base agent sends the journal. The privacy module masks the lines before they leave the server.

### A1. Check the journal

```bash
journalctl -n 3 -o verbose CONTAINER_NAME=orders-api | grep -E '^ *(SYSLOG_IDENTIFIER|PRIORITY|MESSAGE)='
```

**Expected:** `SYSLOG_IDENTIFIER=orders-api`, a `PRIORITY` and the `MESSAGE` lines of the container's last output.

| What you see | What it means |
|---|---|
| `SYSLOG_IDENTIFIER` is the container name | In MindOps, find these lines with `syslog.identifier = orders-api` |
| `SYSLOG_IDENTIFIER` is another word | The container was started with `--log-opt tag=...`: that word is the name in MindOps |
| Nothing | The container printed nothing yet, or its output does not go to the journal: check the third column in step 1 |

### A2. Check in MindOps

Two minutes after the container prints something:

| Where | What to look for |
|---|---|
| **Logs**, filter `syslog.identifier = orders-api` | The container's lines, with `mindops.node.name` = this server's node name |
| The same lines | Lines the container wrote to its error output have severity `ERROR`, its normal output `INFO` |
| **Logs**, filter `syslog.identifier = podman` | Podman's own events, such as `container died ... name=orders-api`: useful for an alert when a container stops |
| URL data and e-mail addresses in the lines | Replaced by `[EMAIL]`, `[SECRET]`, `[ID16]` |

Many applications write normal messages to their error output. Their lines then show as `ERROR` even when nothing is wrong: check that before you build an alert on the severity.

If `systemd.unit` shows `[EMAIL]` instead of a name such as `user@1001.service`, the privacy module on the server is older than this page: copy [step 9](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) again.

## B. Traces from containers

The agent listens on `127.0.0.1:4318`. How a container reaches it depends on who runs the container (step 1) and on its network. Set the container and its owner, and look at its network:

```bash
APP=orders-api   # the container that will send traces
U=root           # its owner, from the first column in step 1
P() { if [ "$U" = root ]; then podman "$@"; else (cd / && runuser -u "$U" -- env HOME="$(getent passwd "$U" | cut -d: -f6)" XDG_RUNTIME_DIR="/run/user/$(id -u "$U")" podman "$@"); fi; }
P inspect -f '{{.HostConfig.NetworkMode}} {{range $n, $c := .NetworkSettings.Networks}}{{$n}} {{$c.Gateway}} {{end}}' $APP
```

`P` runs `podman` as the container's owner: a rootless container is only visible to its own user. **Expected:** the network mode, then the network name and gateway, for example `bridge podman 10.88.0.1` or `slirp4netns`.

| Owner | Network mode | What to do | The application sends to |
|---|---|---|---|
| Anyone | `host` | Nothing on the server | `http://127.0.0.1:4318` |
| `root` | `bridge` | [B1](#b1-root-containers-add-a-listener-on-the-network-gateway): a listener on the network's gateway | `http://<gateway>:4318`, for example `http://10.88.0.1:4318` |
| Another user | `slirp4netns` | [B2](#b2-rootless-containers-reach-the-agent-on-the-host): the owner adds one network option | `http://10.0.2.2:4318` |
| Another user | `pasta` | [B2](#b2-rootless-containers-reach-the-agent-on-the-host): the owner adds one network option | `http://<the server's default gateway>:4318` |
| Another user | `bridge` (its own network, as `podman-compose` creates) | Not covered: the container cannot reach the agent. Use [OBI](/mindops-docs/collection-agents/modules/obi/) instead | |

If the application cannot be changed at all, [OBI](/mindops-docs/collection-agents/modules/obi/) traces it from the host whatever its network, and needs none of the steps below.

### B1. Root containers: add a listener on the network gateway

```bash
NET=podman   # the network name from the line above
GW=$(podman network inspect $NET -f '{{(index .Subnets 0).Gateway}}')
SUBNET=$(podman network inspect $NET -f '{{(index .Subnets 0).Subnet}}')
echo "gateway $GW  subnet $SUBNET  ip_nonlocal_bind $(sysctl -n net.ipv4.ip_nonlocal_bind)"
ufw status 2>/dev/null | head -1
```

**Expected:** `gateway 10.88.0.1  subnet 10.88.0.0/16` (your values), `ip_nonlocal_bind` `0` or `1`, and the `ufw` status if `ufw` is installed.

Podman creates the gateway address **only while a container on that network runs**, and removes it when the last one stops. A program can normally listen only on an address that exists, so after a reboot the agent would fail to start, and with it **all** data from this server. The Linux setting `net.ipv4.ip_nonlocal_bind = 1` lets the agent listen on the address before it exists. HAProxy and keepalived use the same setting. If the line above already shows `1`, the setting is in place and is left alone.

```bash
[ "$(sysctl -n net.ipv4.ip_nonlocal_bind)" = 1 ] || { echo 'net.ipv4.ip_nonlocal_bind = 1' > /etc/sysctl.d/90-mindops-podman.conf; sysctl -p /etc/sysctl.d/90-mindops-podman.conf; }
cat > /etc/otelcol-contrib/modul-otlp-podman.yaml <<'EOF'
# Receives traces from root's containers on one Podman network, on its gateway address (OTLP_PODMAN_BIND).
receivers:
  otlp/podman:
    protocols:
      http:
        endpoint: ${env:OTLP_PODMAN_BIND}
service:
  pipelines:
    traces:
      receivers: [otlp, otlp/podman]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-otlp-podman.yaml && chmod 640 /etc/otelcol-contrib/modul-otlp-podman.yaml
sed -i '/^OTLP_PODMAN_BIND=/d' /etc/otelcol-contrib/mindops.env && echo "OTLP_PODMAN_BIND=$GW:4318" >> /etc/otelcol-contrib/mindops.env
ufw status 2>/dev/null | grep -q '^Status: active' && ufw allow from $SUBNET to $GW port 4318 proto tcp
grep -q "^OTELCOL_OPTIONS=.*/modul-otlp-podman.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-otlp-podman.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
ss -tln | grep ':4318 ' | awk '{print $4}'
```

**Expected:** `CONFIG_VALID`, `active`, and exactly two addresses: `127.0.0.1:4318` and your gateway, for example `10.88.0.1:4318`. Never `0.0.0.0:4318`. The module only adds a receiver, so the privacy module still masks these traces: the `traces` line of [the coverage check](/mindops-docs/collection-agents/linux-agent/#check-that-every-pipeline-is-covered) stays `protected`.

The agent keeps listening when the containers stop and start again. If the network is removed and created again **with another subnet**, its gateway changes: run B1 again.

### B2. Rootless containers: reach the agent on the host

A rootless container cannot reach `127.0.0.1` of the server unless it is started with one more network option. Nothing changes on the agent. The option is part of the container, so its **owner recreates the container** with it, in their maintenance window:

| Network mode | Add to `podman run` | The application sends to |
|---|---|---|
| `slirp4netns` | `--network slirp4netns:allow_host_loopback=true` | `http://10.0.2.2:4318` |
| `pasta` | `--network pasta:--map-gw` | `http://` + the server's default gateway + `:4318`. Find it with `ip route show default \| awk '{print $3; exit}'` |

:::caution[The container then reaches every local service]
With either option the container reaches **every** service on the server that listens only on `127.0.0.1`, not only the agent: databases, caches, admin pages. Tell the owner, and let them decide.
:::

### B3. Test from the container

`EP` is the address from the tables above:

```bash
EP=10.88.0.1   # or 10.0.2.2, or the default gateway, or 127.0.0.1
P exec $APP sh -c "curl -s -X POST -H 'Content-Type: application/json' -d '{}' http://$EP:4318/v1/traces || wget -qO- --header='Content-Type: application/json' --post-data='{}' http://$EP:4318/v1/traces"; echo
```

**Expected:** `{"partialSuccess":{}}`. That proves the container reaches the agent. Without `curl` or `wget` in the image, use the application's language as in [the Docker page](/mindops-docs/collection-agents/modules/docker-containers/#b3-test-from-the-container), with `P exec` instead of `docker exec`.

If the answer is `Connection refused` or nothing (a timeout), a firewall blocks it (B1): check the `ufw` rule, or allow TCP `4318` from the subnet to the gateway address in your firewall (`firewalld` on RHEL). Do not go on before this test passes.

### B4. Set up the application and check

Install the instrumentation for the application's language as described in [Send Application Traces Through the Agent](/mindops-docs/collection-agents/modules/application-traces/), with the address from B3:

```bash
OTEL_SERVICE_NAME=orders-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://10.88.0.1:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=none
OTEL_LOGS_EXPORTER=none
```

These are `-e` options of `podman run`, `Environment=` lines of a Quadlet `.container` file, or `environment:` of `podman-compose`. The container takes them only when it is **recreated**, which restarts the application: the owner does it. Then check in MindOps as in [the Docker page, B5](/mindops-docs/collection-agents/modules/docker-containers/#b5-check-in-mindops).

## Roll back

Part A installed nothing. Part B1: remove the listener, then the setting if this page added it:

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-otlp-podman.yaml##; /^OTLP_PODMAN_BIND=/d' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-otlp-podman.yaml
systemctl restart otelcol-contrib
[ -f /etc/sysctl.d/90-mindops-podman.conf ] && rm -f /etc/sysctl.d/90-mindops-podman.conf && sysctl -w net.ipv4.ip_nonlocal_bind=0
ufw status numbered 2>/dev/null | grep 4318      # delete that rule: ufw delete <number>
```

Part B2 is in the container: its owner recreates it without the network option and the variables.

## Not covered here

- **Containers with the `k8s-file` log driver.** Their log file sits in the same folder as `config.json`, which holds the container's environment variables and often passwords, and which is readable by anyone who can open that folder. This page gives the agent no access there. Ask the owner to recreate the container with `--log-driver journald` (the default), then use part A.
- **Traces from rootless containers on their own network** (`bridge` for a user other than root, typical for `podman-compose`). Use [OBI](/mindops-docs/collection-agents/modules/obi/).
- **CPU and memory per container.** Not collected by this page.
- **Podman 5.** This page was tested with Podman 4.9.3 (Ubuntu 24.04). Podman 5 uses `pasta` by default and changed some of its options: run B3 before you rely on B2.
