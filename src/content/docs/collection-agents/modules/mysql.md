---
title: MySQL and MariaDB Module
description: Collect MySQL and MariaDB metrics with the MindOps agent using a read-only monitoring user, with the password kept out of the configuration files.
sidebar:
  order: 4
---

This module adds **database metrics**: connections, threads, operations, buffer pool, locks and replication. The agent connects to `127.0.0.1` with its own user, which can read **status only**.

:::note[What changes on the server]
One new database user, `mindops_monitor`, with the privileges `PROCESS`, `REPLICATION CLIENT` and `SELECT` on `performance_schema`. It **cannot read the tables of your applications**, and it is limited to 3 simultaneous connections. Its password is stored in `/etc/otelcol-contrib/mindops.env` (readable by root only), not in the module file.
:::

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy, and you can run `mysql` as a user allowed to create users (usually `root`).

## 1. Check where MySQL listens

```bash
ss -tln | grep -E ':3306 '
```

**Expected:** a line for `127.0.0.1:3306` or `0.0.0.0:3306`. If the database listens only on another address, use that address in place of `127.0.0.1` in step 2 and in the module's `endpoint:`.

## 2. Create the monitoring user

```bash
PW=$(openssl rand -base64 30 | tr -dc 'A-Za-z0-9' | head -c 28)
mysql <<EOF
CREATE USER IF NOT EXISTS 'mindops_monitor'@'127.0.0.1' IDENTIFIED BY '$PW' WITH MAX_USER_CONNECTIONS 3;
ALTER USER 'mindops_monitor'@'127.0.0.1' IDENTIFIED BY '$PW';
GRANT PROCESS, REPLICATION CLIENT ON *.* TO 'mindops_monitor'@'127.0.0.1';
GRANT SELECT ON performance_schema.* TO 'mindops_monitor'@'127.0.0.1';
FLUSH PRIVILEGES;
EOF
sed -i '/^#\? *MYSQL_MONITOR_PASSWORD=/d' /etc/otelcol-contrib/mindops.env
echo "MYSQL_MONITOR_PASSWORD=$PW" >> /etc/otelcol-contrib/mindops.env
mysql -h 127.0.0.1 -u mindops_monitor -p"$PW" -e 'SHOW GLOBAL STATUS LIKE "Uptime";'
unset PW
```

**Expected:** a line `Uptime  <number>`. The password is never printed.

- `mysql` asks for a password: run it as `mysql -u root -p`, or give the SQL above to your database administrator.
- MySQL 5.6 does not know `IF NOT EXISTS` or `ALTER USER ... IDENTIFIED BY`: ask your administrator to create the user with the syntax of your version.

## 3. Write the module

```bash
cat > /etc/otelcol-contrib/modul-mysql.yaml <<'EOF'
receivers:
  mysql:
    endpoint: 127.0.0.1:3306
    username: mindops_monitor
    password: ${env:MYSQL_MONITOR_PASSWORD}
    collection_interval: 60s
    # Local connection to 127.0.0.1 (never leaves the server), so no TLS.
    tls:
      insecure: true
service:
  pipelines:
    metrics/mysql:
      receivers: [mysql]
      processors: [memory_limiter, resource_detection, batch]
      exporters: [otlp_http/mindops]
EOF
chown root:otelcol-contrib /etc/otelcol-contrib/modul-mysql.yaml && chmod 640 /etc/otelcol-contrib/modul-mysql.yaml
```

## 4. Register the module, validate and restart

```bash
grep -q "^OTELCOL_OPTIONS=.*/modul-mysql.yaml" /etc/otelcol-contrib/mindops.env || \
  sed -i 's#^OTELCOL_OPTIONS="\(.*\)"#OTELCOL_OPTIONS="\1 --config=/etc/otelcol-contrib/modul-mysql.yaml"#' /etc/otelcol-contrib/mindops.env
set -a; . /etc/otelcol-contrib/mindops.env; set +a
otelcol-contrib validate $OTELCOL_OPTIONS && echo CONFIG_VALID && systemctl restart otelcol-contrib
sleep 15; systemctl is-active otelcol-contrib
journalctl -u otelcol-contrib --since "-1 min" --no-pager | grep -E '[[:space:]](error|warn)[[:space:]]' | cut -c1-200 | head -5
```

**Expected:** `CONFIG_VALID`, `active`, and no error lines. If `validate` fails, the agent is **not** restarted and keeps running with its old configuration: fix the file, or remove the module (see [Roll back](#roll-back)).

## 5. Check in MindOps

Wait about two minutes, then open **Metrics Explorer** and search `mysql.threads` and `mysql.operations`, grouped by `host.name`.

## Roll back

Nothing in your application is touched. Remove the module:

```bash
sed -i 's# --config=/etc/otelcol-contrib/modul-mysql.yaml##' /etc/otelcol-contrib/mindops.env
rm -f /etc/otelcol-contrib/modul-mysql.yaml
systemctl restart otelcol-contrib
```

Remove the user and its password from the server:

```bash
mysql -e "DROP USER IF EXISTS 'mindops_monitor'@'127.0.0.1';"
sed -i '/^MYSQL_MONITOR_PASSWORD=/d' /etc/otelcol-contrib/mindops.env
```
