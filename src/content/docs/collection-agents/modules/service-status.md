---
title: Service Status Module
description: Record whether the important systemd services of a Linux server are active or failed, using the agent's systemd receiver.
sidebar:
  order: 7
---

This module records, once a minute, whether each service you list is **active** or **failed** (metric `systemd.unit.state`). It changes nothing on the server.

:::caution[Not available on old systemd]
The `systemd` receiver needs a systemd call (`ListUnitsByPatterns`) that systemd 219, the version of CentOS and RHEL 7, does not have. It was used on Ubuntu 20.04 (systemd 245). On older systems monitor the **ports** instead (for example with the `tcp_check` receiver, as in the [Zimbra module](/mindops-docs/collection-agents/modules/zimbra/)). Check yours: `systemctl --version | head -1`.
:::

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy.

## 1. List the services that matter here

This picks the well-known services that are running on this server:

```bash
UNITS=$(systemctl list-units --type=service --state=running --no-legend | awk '{print $1}' | grep -E '^(nginx|apache2|httpd|php[0-9.]*-fpm|mysql|mariadb|postgresql.*|ssh|sshd|redis.*|tomcat.*)\.service$' | sed "s/.*/'&'/" | paste -sd, -)
echo "$UNITS"
```

**Expected:** a list such as `'nginx.service','ssh.service','php8.2-fpm.service'`. Add other services by hand to the variable if you need them, for example `UNITS="$UNITS,'keycloak.service'"`. Patterns such as `'tomcat*.service'` are allowed; names that match nothing are ignored.

## 2. Write the module

```bash
[ -n "$UNITS" ] || echo "No known service found: set UNITS by hand before continuing"
cat > /etc/otelcol-contrib/modul-layanan.yaml <<EOF
receivers:
  systemd:
    collection_interval: 60s
    units: [$UNITS]
service:
  pipelines:
    metrics/layanan:
      receivers: [systemd]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-layanan.yaml && chmod 640 /etc/otelcol-contrib/modul-layanan.yaml
cat /etc/otelcol-contrib/modul-layanan.yaml | sed -n 3,5p
```

**Expected:** the `units:` line holds your list.

## 3. Register, validate and restart

```bash
for M in modul-layanan.yaml; do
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

Wait about two minutes, then open **Metrics Explorer**, search `systemd.unit.state`, filter `systemd.unit.active_state = 'active'`, and group by `systemd.unit.name`. Every service you listed should have the value **1**.

## Roll back

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-layanan.yaml##' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-layanan.yaml
systemctl restart otelcol-contrib
```
