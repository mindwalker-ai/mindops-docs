---
title: SAML SSO (not available)
description: SAML single sign-on is not available in MindOps. What you can use instead to sign users in.
---

:::caution[Not available in MindOps]
MindOps does not support SAML single sign-on. You cannot connect Okta, Microsoft Entra ID, ADFS, JumpCloud or another SAML 2.0 provider. Under **Settings → Single Sign-on → Add Domain**, the SAML option does not appear.
:::

## What you can use instead

| Method | Where | Notes |
|---|---|---|
| **E-mail and password** | Default for every user | Password rules, expiry, history and account lock are set per installation: see [Log-on and password policy](/mindops-docs/manage/configuration/#log-on-and-password-policy) |
| **Google Workspace sign-in** | **Settings → Single Sign-on → Add Domain → Google Apps Authentication** (administrators only) | Lets members of your Google Workspace domain sign in with their Google account |

Invite users and give them a role: [Inviting team members](/mindops-docs/identity-access/invite-team-members/) and [Roles and permissions](/mindops-docs/identity-access/roles-and-permissions/).

If your organization requires sign-in through its own identity provider, raise it with your MindOps contact.
