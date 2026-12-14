---
title: Docker Standalone
description: Install MindOps on one server with Podman or Docker, from the release bundle Mindwalker provides - addresses, HTTPS certificate, start, first admin, and what to back up.
---

This page installs the whole MindOps stack on **one Linux server** as containers: the MindOps server and UI, the collector, ClickHouse, and a web server (Caddy) that serves everything over HTTPS. You can run the containers with **Podman** or with **Docker**.

:::note[What is tested]
The Podman path (Ubuntu 24.04) runs in production. Docker is supported by the start script (one setting, see step 3), but it has not been verified as thoroughly. If you use Docker, replace `podman` with `docker` in every command on this page.
:::

## What you get

| Component | Container | Listens on |
|---|---|---|
| MindOps server and UI | `signoz-signoz-0` | `127.0.0.1:8080` (localhost only) |
| Collector (receives OTLP) | `signoz-ingester-1` | `127.0.0.1:4317` and `127.0.0.1:4318` (localhost only) |
| ClickHouse and its keeper | `signoz-telemetrystore-clickhouse-0-0`, `signoz-telemetrykeeper-clickhousekeeper-0` | internal network only |
| Schema migrator | `signoz-telemetrystore-migrator` | runs once at start, then exits |
| HTTPS entry point | `caddy` | `443` (and `80`, redirecting to HTTPS) |
| Mindy assistant (optional) | `mindops-intelligence` | `127.0.0.1:8085` (localhost only) |

Users and agents reach MindOps **only through Caddy over HTTPS**. Keep `8080`, `4317`, `4318`, and `8085` closed to the network: they are not meant to be reached from outside the server.

## Prerequisites

- A 64-bit Linux server (`x86_64`) with **4 vCPU, 16 GB RAM, and 100 GB free** under `/var`, and root access.
- **Podman 4.4 or newer** (Ubuntu 24.04 and Debian 13 qualify; Ubuntu 22.04 and Debian 12 ship an older Podman), **or Docker** running.
- The server clock synchronized (`timedatectl` shows `System clock synchronized: yes`). A wrong clock breaks HTTPS certificates and data timestamps.
- **Access to the release.** MindOps images are delivered by Mindwalker, who gives you the **registry address**, the **version**, and a read-only access token, or an offline archive with a checksum.
- A **hostname** (or the server's IP address) that users type in the browser, and ports `80` and `443` free (or choose another port in step 3).
- A **TLS certificate** and key for that hostname, or you can let MindOps issue its own (step 4).

## 1. Get the release bundle

Everything the stack needs is in a `mindops-bundle` image. Run as root:

```bash
sudo -i
export REG=<registry address from Mindwalker>
export V=<version from Mindwalker>
podman login <registry host> -u <user>
podman pull $REG/mindops-bundle:$V
```

`podman login` asks for the access token as the password; it is not shown while you type. **Expected:** `Login Succeeded!`, then the pull ends with an image ID.

**Offline server:** copy the archive and its checksum file to the server, then:

```bash
sha256sum -c mindops-ma-$V.tar.gz.sha256
podman load -i mindops-ma-$V.tar.gz
```

**Expected:** `OK`, then `Loaded image: ...` lines including `mindops-bundle:<version>`. The archive name comes from Mindwalker.

## 2. Unpack the bundle

The stack runs from `/opt/mindwalker-v2`. Opening the bundle only copies files out; nothing runs.

```bash
mkdir -p /opt/mindwalker-v2
podman rm -f mindops-bundle >/dev/null 2>&1
podman create --name mindops-bundle $REG/mindops-bundle:$V >/dev/null
podman cp mindops-bundle:/bundle/. /opt/mindwalker-v2/
podman rm mindops-bundle >/dev/null
restorecon -R /opt/mindwalker-v2 2>/dev/null || true
cd /opt/mindwalker-v2
touch deploy/mindops/compose/.env && chmod 600 deploy/mindops/compose/.env
grep DEPLOY_VERSION deploy/ma/release.env
```

`restorecon` sets SELinux labels and is skipped on systems without SELinux. **Expected:** `DEPLOY_VERSION=` shows the version you chose.

## 3. Set the address

`DEPLOY_DOMAIN` is the address users type in the browser: a hostname, or an IP address, and `:port` if port `443` is not free. The browser address must match it exactly, or the page shows an SSL error.

```bash
cd /opt/mindwalker-v2
sed -i '/^DEPLOY_DOMAIN=/d' deploy/mindops/compose/.env
echo "DEPLOY_DOMAIN=mindops.example.com" >> deploy/mindops/compose/.env
grep '^DEPLOY_DOMAIN=' deploy/mindops/compose/.env
```

Replace `mindops.example.com` with your hostname or IP address.

**Using Docker instead of Podman:** also run

```bash
echo "MINDOPS_ENGINE=docker" >> /opt/mindwalker-v2/deploy/mindops/compose/.env
```

## 4. Choose the HTTPS certificate

MindOps always uses HTTPS. Choose **one** way to get the certificate.

**Your own certificate (recommended for production).** You need the server certificate plus the intermediate certificate (PEM) and the private key **without a password**. The certificate must list the host from `DEPLOY_DOMAIN` as a subject alternative name.

```bash
cd /opt/mindwalker-v2
cat /root/server.crt /root/intermediate.crt > deploy/ma/certs/tls.crt
cp /root/server.key deploy/ma/certs/tls.key
chmod 600 deploy/ma/certs/tls.key
restorecon -R deploy/ma/certs 2>/dev/null || true
openssl x509 -in deploy/ma/certs/tls.crt -noout -pubkey | sha256sum
openssl pkey -in deploy/ma/certs/tls.key -pubout | sha256sum
```

Use the real names of your files instead of `server.crt`, `intermediate.crt`, and `server.key`. **Expected:** the two `sha256sum` lines are **identical**, which means the key belongs to the certificate.

**A certificate made by MindOps (for a trial).** Traffic is just as encrypted, but browsers show a warning until you install the MindOps root CA on the users' computers, and agents must trust that CA.

```bash
cd /opt/mindwalker-v2
sed -i -E 's#^(\s*)tls /etc/caddy/certs/tls\.crt /etc/caddy/certs/tls\.key#\1tls internal#; /Strict-Transport-Security/d' deploy/ma/Caddyfile.ma
grep -n 'tls ' deploy/ma/Caddyfile.ma
```

**Expected:** one line with `tls internal`. Without one of the two choices, the start in step 6 stops with `put ... certificate`.

## 5. Choose whether to run Mindy

[Mindy](/mindops-docs/aiops/mindy/) is the AI assistant. It needs access to a language model. To run MindOps **without** Mindy:

```bash
echo "MINDOPS_MINDY=off" >> /opt/mindwalker-v2/deploy/mindops/compose/.env
```

To run it, fill `/opt/mindwalker-v2/mindops-intelligence/.env` from `.env.example` in the same folder (the model key). If that file is missing and Mindy is not turned off, the start stops with a message that names the file.

## 6. Start MindOps

```bash
/opt/mindwalker-v2/deploy/ma/mindops-up.sh --pull
```

Leave out `--pull` on an offline server. The script generates the internal passwords once, pulls the images, starts ClickHouse and the server, **waits for the schema migration**, starts Mindy and Caddy, and prints the status. The first run takes 5 to 10 minutes. The script is safe to run again at any time.

**Expected** (end of the output):

```
UI via Caddy : 200  https://mindops.example.com
signoz-signoz-0                            Up ... (healthy)
signoz-telemetrystore-clickhouse-0-0       Up ... (healthy)
signoz-telemetrykeeper-clickhousekeeper-0  Up ... (healthy)
signoz-ingester-1                          Up ...
caddy                                      Up ...
```

If the last line starts with `ERROR:`, read it: it names the missing file or setting. A migration failure reads `signoz-telemetrystore-migrator exited ...`; look at `podman logs signoz-telemetrystore-migrator`.

## 7. Start automatically after a reboot

**Podman** has no background daemon, so `restart: unless-stopped` alone does not bring the containers back. Install the start unit:

```bash
cp /opt/mindwalker-v2/deploy/ma/mindops.service /etc/systemd/system/
systemctl daemon-reload && systemctl enable mindops.service
systemctl is-enabled mindops.service
```

**Expected:** `enabled`. **Docker** restarts the containers itself at boot (`restart: unless-stopped`), so this step is not needed.

## 8. Open MindOps and create the admin

1. From a computer on your network, open `https://` plus your `DEPLOY_DOMAIN`.
2. With a MindOps-made certificate the browser warns: choose **Advanced**, then **Continue**.
3. On **Create your account**, enter an e-mail and password. **Do this right away: the first person to register becomes the admin.**

| What you see | Cause |
|---|---|
| `ERR_CONNECTION_TIMED_OUT` | a firewall or security group blocks the port |
| `ERR_SSL_PROTOCOL_ERROR` or a blank page | the browser address is not the same as `DEPLOY_DOMAIN` |
| `ERR_CONNECTION_REFUSED` | Caddy is not running: run step 6 again and read the output |

## Where the data lives

| What | Where | Why it matters |
|---|---|---|
| Telemetry (traces, metrics, logs) | volume `signoz-telemetrystore-0-0-data` | the largest part |
| Dashboards, alerts, users (SQLite) | volume `signoz-metastore-sqlite-0-data` | small, but lose it and you lose all settings |
| ClickHouse keeper | volume `signoz-telemetrykeeper-0-data` | internal state |
| Passwords and salt | `deploy/mindops/compose/.env` and `deploy/mindops/.env.signoz` | **back both up; never regenerate them** |

:::caution
`MINDOPS_PII_SALT` in `compose/.env` hashes personal data in the collector. A new salt stops new hashes from matching old ones, and a new ClickHouse password locks out every client. If a file is lost, restore it from a backup; do not let the script generate new values on an installation that already has data.
:::

Next steps: back up the two `.env` files and the SQLite volume, see [Upgrading MindOps](/mindops-docs/manage/upgrade/) for the metadata backup, and see [Uninstall](/mindops-docs/install/uninstall/) before you delete any volume.

## Connect your servers

Agents send data to the same HTTPS address through Caddy. See [Where agents send data](/mindops-docs/collection-agents/endpoint-and-access/) and [Plan a server](/mindops-docs/collection-agents/plan-a-server/).

## Update to a new version

1. Back up the two `.env` files and the SQLite volume.
2. Repeat steps 1 and 2 with the new version in `V` (for a MindOps-made certificate, also repeat the `sed` command in step 4, because the bundle brings the original `Caddyfile.ma`).
3. Run `/opt/mindwalker-v2/deploy/ma/mindops-up.sh --pull` again. **Expected:** the same output as step 6, and `grep DEPLOY_VERSION /opt/mindwalker-v2/deploy/ma/release.env` shows the new version.
