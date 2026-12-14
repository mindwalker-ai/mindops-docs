---
title: Upgrading MindOps
description: Upgrade a MindOps install from the release bundle - back up, get the new version, run the start script, verify, and roll back.
---

This page is for a MindOps stack installed with [Docker Standalone](/mindops-docs/install/docker-standalone/) (Podman or Docker, from the release bundle). An upgrade swaps the bundle and the container images to a new version and starts the stack again. Your data and settings stay in their volumes and `.env` files. MindOps is **unavailable for about 5 minutes** during the restart.

If you use Docker instead of Podman, replace `podman` with `docker` in every command.

## Before you start

:::caution
Back up **before** upgrading. A new version can change the format of the settings database, and going back to an older version does not undo that on its own.
:::

**1. Record the current version.** You need it to roll back.

```bash
grep DEPLOY_VERSION /opt/mindwalker-v2/deploy/ma/release.env
```

**2. Back up the settings database** (accounts, dashboards, alert rules). It is one SQLite file. Stop the server first so the file is not being written, copy it out, and the start script brings the server back later.

```bash
mkdir -p /var/backups/mindops
podman stop signoz-signoz-0
podman cp signoz-signoz-0:/var/lib/mindops/signoz.db /var/backups/mindops/signoz-$(date +%F-%H%M).db
ls -lh /var/backups/mindops/
```

**Expected:** a new `signoz-<date>.db` file, from a few hundred KB to a few MB.

**3. Back up the two `.env` files.** They hold the passwords and the salt that cannot be recreated.

```bash
cp -p /opt/mindwalker-v2/deploy/mindops/compose/.env /var/backups/mindops/compose.env-$(date +%F)
cp -p /opt/mindwalker-v2/deploy/mindops/.env.signoz /var/backups/mindops/env.signoz-$(date +%F)
```

Keep these copies somewhere safe: they contain secrets.

**Telemetry (ClickHouse).** The upgrade does not delete traces, metrics, or logs, and the steps below do not copy them. If you need a copy first, take a snapshot of the volume `signoz-telemetrystore-0-0-data` at the storage level, or use ClickHouse's own `BACKUP` to a disk you have configured.

## The upgrade procedure

1. **Read the release notes** that Mindwalker sends with the new version, for breaking changes.
2. **Get the new bundle and unpack it.** Set the new version and repeat steps 1 and 2 of [Docker Standalone](/mindops-docs/install/docker-standalone/) (login and pull, or load the offline archive, then unpack to `/opt/mindwalker-v2`). Your `.env` files, certificates, and passwords are not overwritten.
3. **Only if you use a MindOps-made certificate** (`tls internal`): the bundle brings the original `Caddyfile.ma`, so repeat the `sed` command from step 4 of Docker Standalone.
4. **Run the start script.** It pulls the new images, replaces the containers, waits for the schema migration, and prints the status.

   ```bash
   /opt/mindwalker-v2/deploy/ma/mindops-up.sh --pull
   ```

   On an offline server, leave out `--pull`.

## Verify version and health

```bash
grep DEPLOY_VERSION /opt/mindwalker-v2/deploy/ma/release.env
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/api/v1/health
podman ps --format '{{.Names}}\t{{.Status}}'
```

**Expected:** the new version, `200`, and the containers `Up` (the server and ClickHouse show `healthy`). Then sign in from a browser and check that your dashboards and alerts are still there, and that new data arrives (for example the **Nodes** page and a recent log line).

If the script ends with `ERROR:`, read it: a failed migration reads `signoz-telemetrystore-migrator exited ...`, and `podman logs signoz-telemetrystore-migrator` shows why.

## Rollback

If the new version misbehaves, go back to the version you recorded. The settings database is restored from your backup, so accounts, dashboards, and alerts created **after** that backup are lost. Telemetry is not affected.

```bash
ls -lh /var/backups/mindops/
```

Pick the `signoz-<date>.db` from **before** the upgrade, then:

```bash
BACKUP=/var/backups/mindops/signoz-2026-12-01-0900.db
podman stop signoz-signoz-0
podman cp "$BACKUP" signoz-signoz-0:/var/lib/mindops/signoz.db
```

Use the real name of your backup file in `BACKUP`. Then repeat the upgrade procedure with the **old** version in step 2 (unpack the old bundle, repeat the `sed` command if needed, and run the start script).

**Expected:** `DEPLOY_VERSION` shows the old version and you can sign in. If the server cannot write the database after the restore, check that the file belongs to the user the MindOps container runs as (`1001` in the MindOps image).

## Recommended cadence

- Apply patch releases promptly for fixes and security updates.
- Try minor and major upgrades on a non-production copy first.
- Keep at least one earlier backup until the new version has run cleanly for a few days.
