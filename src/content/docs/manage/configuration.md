---
title: Server Configuration
description: The environment variables the MindOps server reads, how their names are formed, and the settings you are most likely to change - external URL, JWT secret, ClickHouse, e-mail, alert e-mail, and log-on policy.
---

The MindOps server reads its settings from a configuration file and from **environment variables**. Environment variables override the file and are the usual way to change a setting. This page covers the settings you are most likely to change.

:::caution[Only variables that start with `SIGNOZ_` are read]
The server ignores every other variable, **without an error**. Names such as `MINDOPS_SMTP_HOST` or `MINDOPS_JWT_SECRET`, which appeared in earlier versions of these docs, have no effect: e-mail stays off and the default JWT secret stays in use. Use the names on this page.
:::

## How a variable name maps to a setting

Each setting has a path in the configuration, for example `emailing.smtp.address`. The variable name is that path in capitals, with `SIGNOZ_` in front and `_` between the parts. An underscore **inside** a part is written as a double underscore `__`.

| Setting | Variable |
|---|---|
| `emailing.smtp.address` | `SIGNOZ_EMAILING_SMTP_ADDRESS` |
| `global.external_url` | `SIGNOZ_GLOBAL_EXTERNAL__URL` |
| `user.password.policy.min_length` | `SIGNOZ_USER_PASSWORD_POLICY_MIN__LENGTH` |

Set the variables in the environment of the MindOps server (for a container, its environment file), then **restart the MindOps server**. A setting is read only at start.

:::caution
Several of these values are secrets: the JWT secret, the ClickHouse password, SMTP passwords. Keep the file that holds them readable only by its owner and out of version control.
:::

## External URL

The address users open in the browser. MindOps uses it to build links in invitations, password-reset e-mails and alert notifications.

```bash
SIGNOZ_GLOBAL_EXTERNAL__URL=https://mindops.example.com
SIGNOZ_ALERTMANAGER_SIGNOZ_EXTERNAL__URL=https://mindops.example.com
```

The second line sets the address used in links **inside alert notifications**; set it to the same value. If users reach MindOps through a reverse proxy, use the proxy's address.

`SIGNOZ_GLOBAL_INGESTION__URL` sets the address that MindOps shows as the place to send telemetry. See [Where Agents Send Data](/mindops-docs/collection-agents/endpoint-and-access/).

## JWT secret

Log-on sessions are signed with this secret. The built-in default is not secret, so **always set your own** random value, and keep it stable: changing it ends every session.

```bash
SIGNOZ_TOKENIZER_JWT_SECRET=<64 random hex characters, for example from: openssl rand -hex 32>
```

## Data stores

MindOps uses two stores:

| Store | Holds | Setting |
|---|---|---|
| **SQLite** (metadata) | Users, dashboards, alert rules, saved views | A file inside the MindOps server's data volume. SQLite is the only supported metadata store; there is no Postgres option. |
| **ClickHouse** (telemetry) | Traces, logs, metrics | `SIGNOZ_TELEMETRYSTORE_CLICKHOUSE_DSN` |

```bash
SIGNOZ_TELEMETRYSTORE_CLICKHOUSE_DSN=tcp://<user>:<password>@<clickhouse-host>:9000
```

The data volume of the MindOps server holds the SQLite file: back it up together with ClickHouse, and never delete it on an upgrade. For a ClickHouse you run yourself, see [Using an external ClickHouse](/mindops-docs/manage/external-clickhouse/).

## E-mail for invitations and password resets

MindOps can e-mail invitation links, password-reset links, and a notice to the account owner after repeated failed log-ons. E-mail is **off** by default.

```bash
SIGNOZ_EMAILING_ENABLED=true
SIGNOZ_EMAILING_SMTP_ADDRESS=smtp.example.com:587
SIGNOZ_EMAILING_SMTP_FROM=MindOps <mindops@example.com>
SIGNOZ_EMAILING_SMTP_AUTH_USERNAME=mindops@example.com
SIGNOZ_EMAILING_SMTP_AUTH_PASSWORD=<the SMTP password>
```

| Setting | Variable | Default |
|---|---|---|
| On or off | `SIGNOZ_EMAILING_ENABLED` | `false` |
| Server and port | `SIGNOZ_EMAILING_SMTP_ADDRESS` | `localhost:25` |
| Sender | `SIGNOZ_EMAILING_SMTP_FROM` | empty; most servers refuse mail without it |
| User name | `SIGNOZ_EMAILING_SMTP_AUTH_USERNAME` | empty: no authentication |
| Password | `SIGNOZ_EMAILING_SMTP_AUTH_PASSWORD` | empty |
| TLS from the start | `SIGNOZ_EMAILING_SMTP_TLS_ENABLED` | `false` |
| Skip certificate check | `SIGNOZ_EMAILING_SMTP_TLS_INSECURE__SKIP__VERIFY` | `false`; keep it off outside a lab |
| CA file for a private CA | `SIGNOZ_EMAILING_SMTP_TLS_CA__FILE__PATH` | empty: the system CAs |

**TLS:** on port 465, or with `SIGNOZ_EMAILING_SMTP_TLS_ENABLED=true`, the connection is encrypted from the start. On other ports (587, 25) MindOps upgrades with STARTTLS when the server offers it.

**With e-mail off**, invitations and reset links are still created, but nothing is sent and no error is shown. An administrator hands the link over instead: **Settings → Members**, open the user, **Generate Password Reset Link** (or copy the invite link), and send it through a channel you trust.

**Check it:** invite yourself (**Settings → Members**). If no e-mail arrives, search the MindOps server log for `failed to send invite email`; the line contains the SMTP server's answer. No such line at all means e-mail is still off.

## E-mail for alert notifications

Alert notifications to an **Email** channel use a **separate** SMTP setting, read by the built-in Alertmanager:

```bash
SIGNOZ_ALERTMANAGER_SIGNOZ_GLOBAL_SMTP__SMARTHOST=smtp.example.com:587
SIGNOZ_ALERTMANAGER_SIGNOZ_GLOBAL_SMTP__FROM=mindops-alerts@example.com
SIGNOZ_ALERTMANAGER_SIGNOZ_GLOBAL_SMTP__AUTH__USERNAME=mindops-alerts@example.com
SIGNOZ_ALERTMANAGER_SIGNOZ_GLOBAL_SMTP__AUTH__PASSWORD=<the SMTP password>
SIGNOZ_ALERTMANAGER_SIGNOZ_GLOBAL_SMTP__REQUIRE__TLS=true
```

Setting up one of the two e-mail paths does not set up the other. Then create the channel: [Notification Channels](/mindops-docs/alerts/notification-channels/).

## Alertmanager

The Alertmanager is **built into** the MindOps server. There is no setting to use an external Alertmanager.

## Log-on and password policy

| Setting | Variable | Default |
|---|---|---|
| Minimum password length | `SIGNOZ_USER_PASSWORD_POLICY_MIN__LENGTH` | 12 (never below 8) |
| Passwords that cannot be reused | `SIGNOZ_USER_PASSWORD_POLICY_HISTORY` | 8 |
| Password expiry | `SIGNOZ_USER_PASSWORD_POLICY_MAX__AGE` | `2160h` (90 days); `0` turns expiry off |
| Expiry notice | `SIGNOZ_USER_PASSWORD_POLICY_EXPIRY__WARNING` | `168h` (7 days) |
| Banned words | `SIGNOZ_USER_PASSWORD_POLICY_BANNED__WORDS` | a built-in list, comma-separated |
| Failed log-ons before a lock | `SIGNOZ_USER_LOGON_LOCKOUT_THRESHOLD` | 3; `0` turns locking off |
| Lock duration | `SIGNOZ_USER_LOGON_LOCKOUT_DURATION` | `15m` |
| E-mail the owner every n failures | `SIGNOZ_USER_LOGON_NOTIFY__EVERY` | 2; `0` turns it off |
| Warning text on the log-on page | `SIGNOZ_USER_LOGON_BANNER` | a built-in notice; empty shows none |

Durations use the form `90m`, `2h`, `168h`. For an administrator who cannot log on, see [Resetting the Admin Password](/mindops-docs/manage/reset-admin-password/).

## Log-on sessions

| Setting | Variable | Default |
|---|---|---|
| Idle time before a session ends | `MINDOPS_SESSION_IDLE` | `15m` |
| Longest a session lasts | `MINDOPS_SESSION_MAX` | `12h` |
| Log-ons one account can hold at once | `MINDOPS_SESSION_MAX_PER_USER` | `1` |

These go in `compose/.env` of the bundle, not in the server's `SIGNOZ_` environment; restart the stack with `start-server.sh` afterwards.

- **Idle and total time** can be lengthened on a demo or test server. Keep the defaults on a production server if your client's rules ask for them.
- **One session per account (default).** A new log-on ends the account's previous session. Set `MINDOPS_SESSION_MAX_PER_USER=10` when one account is used from several devices or by a team: the 11th log-on then ends the oldest session. The MA bundle (`compose.ma.yaml`) already allows 10.
- **Shared accounts.** The security log and audit trail record the account, not the person behind it. Give each person their own account where you must show who did what.

## Applying and checking

1. Change the variables in the MindOps server's environment.
2. Restart the MindOps server.
3. Check that the server is running again. If it does not start, its log gives the reason. A variable with a wrong name is **not** reported, so check the effect of the change itself (for example by sending a test invitation).
