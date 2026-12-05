---
title: PostgreSQL Module
description: Collect PostgreSQL metrics with the MindOps agent using a monitoring role that has only the built-in pg_monitor privilege, with the password kept out of the configuration files.
sidebar:
  order: 5
---

This module adds **database metrics**: backends, commits and rollbacks, block reads, database size, and replication lag. The agent connects to `127.0.0.1` with its own role.

:::note[What changes on the server]
One new role, `mindops_monitor`, with `LOGIN`, a limit of 3 connections, and the built-in `pg_monitor` membership. That role **reads statistics only**; it cannot read your application tables. Its password is stored in `/etc/otelcol-contrib/mindops.env` (readable by root only), not in the module file.
:::

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy, and you can run `psql` as the `postgres` user. PostgreSQL older than version 10 has no `pg_monitor`; this module does not support it.

## 1. Check where PostgreSQL listens

```bash
ss -tln | grep -E ':5432 '
```

**Expected:** a line for `127.0.0.1:5432` or `0.0.0.0:5432`.

## 2. Create the monitoring role

```bash
PW=$(openssl rand -base64 30 | tr -dc 'A-Za-z0-9' | head -c 28)
sudo -u postgres psql -v ON_ERROR_STOP=1 <<EOF
DO \$\$ BEGIN
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'mindops_monitor') THEN
    CREATE ROLE mindops_monitor LOGIN CONNECTION LIMIT 3;
  END IF;
END \$\$;
ALTER ROLE mindops_monitor PASSWORD '$PW';
GRANT pg_monitor TO mindops_monitor;
EOF
sed -i '/^#\? *PG_MONITOR_PASSWORD=/d' /etc/otelcol-contrib/mindops.env
echo "PG_MONITOR_PASSWORD=$PW" >> /etc/otelcol-contrib/mindops.env
PGPASSWORD="$PW" psql -h 127.0.0.1 -U mindops_monitor -d postgres -Atc 'select version();'
unset PW
```

**Expected:** one line starting `PostgreSQL <version> ...`. The password is never printed.

If you see `no pg_hba.conf entry for host "127.0.0.1"`, ask your database administrator to add this line to `pg_hba.conf` (use `md5` if your server does not know `scram-sha-256`) and reload PostgreSQL:

```text
host  all  mindops_monitor  127.0.0.1/32  scram-sha-256
```

## 3. Write the module

```bash
cat > /etc/otelcol-contrib/modul-postgresql.yaml <<'EOF'
receivers:
  postgresql:
    endpoint: 127.0.0.1:5432
    transport: tcp
    username: mindops_monitor
    password: ${env:PG_MONITOR_PASSWORD}
    collection_interval: 60s
    # Local connection to 127.0.0.1 (never leaves the server), so no TLS.
    tls:
      insecure: true
service:
  pipelines:
    metrics/postgresql:
      receivers: [postgresql]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-postgresql.yaml && chmod 640 /etc/otelcol-contrib/modul-postgresql.yaml
```

## 4. Register the module, validate and restart

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-postgresql.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-postgresql.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps running with its old configuration: fix the file, or remove the module (see [Roll back](#roll-back)).

## 5. Check in MindOps

Wait about two minutes, then open **Metrics Explorer** and search `postgresql.backends` and `postgresql.commits`, grouped by `host.name`.

## Roll back

Nothing in your application is touched. Remove the module:

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-postgresql.yaml##' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-postgresql.yaml
systemctl restart otelcol-contrib
```

Remove the role and its password from the server:

```bash
sudo -u postgres psql -c "DROP ROLE IF EXISTS mindops_monitor;"
sed -i '/^PG_MONITOR_PASSWORD=/d' /etc/otelcol-contrib/mindops.env
```
