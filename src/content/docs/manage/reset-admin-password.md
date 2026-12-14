---
title: Resetting the Admin Password
description: How a user or administrator gets back into MindOps - reset link from another administrator, self-service reset, an account lock, and the break-glass reset of the root account when the only administrator is locked out.
---

Pick the first case that fits. Each one needs less access than the next.

| Situation | What to do | Needs |
|---|---|---|
| A user forgot the password, and another administrator can log on | [1. Reset link from an administrator](#1-reset-link-from-an-administrator) | another administrator |
| A user forgot the password, and e-mail is set up | [2. Forgot password on the log-on page](#2-forgot-password-on-the-log-on-page) | working e-mail |
| The account is locked after wrong passwords | [3. Account locked](#3-account-locked) | nothing, or another administrator |
| The **only** administrator cannot log on | [4. Break-glass: reset the root account](#4-break-glass-reset-the-root-account) | access to the MindOps server's settings and a restart |

## 1. Reset link from an administrator

1. Another administrator opens **Settings → Members** and opens the user.
2. **Generate Password Reset Link**, then copy it.
3. Hand the link to the user through a channel you trust. It works once and is valid for 6 hours by default.

Using the link ends every open session of that account. This works whether or not e-mail is set up.

## 2. Forgot password on the log-on page

On the log-on page, **Forgot password?** sends a reset link to the account's e-mail address. It needs e-mail to be set up: see [E-mail for invitations and password resets](/mindops-docs/manage/configuration/#e-mail-for-invitations-and-password-resets). With e-mail off nothing is sent; use case 1.

## 3. Account locked

After 3 wrong passwords in a row (the default) the account is locked for 15 minutes, and every log-on attempt gets the same answer as a wrong password.

- **Wait:** the lock ends by itself after 15 minutes.
- **Sooner:** an administrator opens **Settings → Members**, opens the user, **Unlock Account**.

If an account keeps getting locked, someone is guessing its password: the Security log (**Settings → Security log**) shows the client address of each attempt. Block that address at your firewall or reverse proxy.

## 4. Break-glass: reset the root account

Use this only when no administrator can log on. MindOps sets the password of the **root** administrator from its configuration at start.

:::caution
Anyone who can change the MindOps server's settings and restart it can take over the instance this way. Restrict who has that access, and record every use.
:::

**Before you start:** back up the MindOps server's data volume (it holds the user accounts), and find two values:

- the **e-mail address** of the administrator account you want to recover;
- the **organization name** exactly as it exists in MindOps. If the name does not match, MindOps creates a **new, empty organization** instead of recovering yours.

**Steps:**

1. Add these variables to the MindOps server's environment (see [Server Configuration](/mindops-docs/manage/configuration/) for how variables are read):

   ```bash
   SIGNOZ_USER_ROOT_ENABLED=true
   SIGNOZ_USER_ROOT_ORG_NAME=<the existing organization name>
   SIGNOZ_USER_ROOT_EMAIL=<the administrator's e-mail address>
   SIGNOZ_USER_ROOT_PASSWORD=<the new password>
   ```

   The password must meet the password rules (12 characters by default, upper and lower case, a number and a symbol, and no part of the user's name or e-mail). If it does not, the server does not start and its log says why.
2. Restart the MindOps server. At start it makes that account the root administrator, sets its password, and ends any lock on it.
3. Log on with the e-mail address and the new password.
4. **Remove the four variables and restart again.** While `SIGNOZ_USER_ROOT_ENABLED=true` is set, the root account's password is managed by the configuration and cannot be changed in the user interface.

**Which account is changed:**

- **No root account yet** (the usual case the first time): the account with that e-mail address becomes the root administrator. If no account has that address, a new root administrator is created.
- **A root account already exists** (from an earlier break-glass reset): that root account gets the new password, **and its e-mail address is changed to the one you set**. To keep its address, set `SIGNOZ_USER_ROOT_EMAIL` to the root account's current address.

## After any reset

- Ask the user to change the password at the next log-on if it was sent through a shared channel.
- Check the Security log for log-ons you do not expect.
