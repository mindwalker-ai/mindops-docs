---
title: Subscription License
description: How a MindOps subscription license works, the four states, what read-only mode refuses, and how an administrator installs or renews a license.
---

On builds sold per subscription, the period comes from a **license signed by Mindwalker**. MindOps checks the signature with a public key built into the program, so editing a setting cannot extend the period.

**Without a license nothing changes:** no banner, no **Subscription** tab and no read-only mode.

## States

All dates are in WIB (UTC+7).

| State | When | What users see | Changes | Mindy |
|---|---|---|---|---|
| **Active** | Until 3 months before the end | Nothing | Allowed | Allowed |
| **Reminding** | The last 3 months | A banner for administrators; they can dismiss it until the next stage | Allowed | Allowed |
| **Grace** | After the end date, for the grace days in the license | A red banner for administrators that cannot be dismissed | Allowed | Allowed |
| **Read-only** | After the grace period | A red banner for everyone that cannot be dismissed | Refused | Asking and changing refused |

**Reminder stages:** 3, 2 and 1 months before the end, then 3, 2 and 1 weeks before it, then every day of the last week.

## Read-only mode

Every change through MindOps answers **403** `subscription_ended`, and each refusal is in the security log.

**Still allowed**
- Viewing everything, including queries and downloads of logs and traces.
- Log-on (also SSO), log-off and password changes.
- **Installing a renewal**, which lifts read-only at once.
- Removing access: deleting a user, revoking a role, unlocking an account, deleting a service account or one of its API keys.
- Your own display preferences.

**Refused:** inviting users, creating or editing dashboards and alert rules, and every other change.

**Not affected:** data ingestion, alert evaluation and notifications. Monitoring keeps working; only changes stop.

**Mindy** checks the state every minute. While read-only, chat, root-cause analysis, resolving incidents and anomaly settings are refused. The Incident Queue, Anomaly Config, past conversations and reports stay viewable.

## Install or renew a license

- **First install:** put `SIGNOZ_SUBSCRIPTION_LICENSE=<license text>` in `.env.signoz` and restart the MindOps server. It is used only when it ends later than the license already stored, so an old value left in the file never undoes a renewal.
- **Renewal:** an administrator pastes the new license in **Settings → Subscription**. It works in read-only mode too and takes effect without a restart.
- **Node count:** the license's node count is the **Package** on [Settings → Nodes](/mindops-docs/collection-agents/nodes/#settings--nodes).
- **Audit:** every install is recorded in the security log as `subscription.license_installed`, with the license ID, customer and period. The license text itself is never logged.

Mindwalker issues the license. Ask your Mindwalker contact for a renewal before the reminders start.

## Limits

Someone with root access to the server can still replace the program, edit the database or set the clock back. The license stops an easy edit, not a determined administrator.
