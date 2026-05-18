# Action Required: Resource Consuntivazione Platform

Manual steps that must be completed by a human. These cannot be fully automated by implementation agents.

## Before Implementation

- [ ] **Create or confirm Microsoft Entra ID application** — Required for Better Auth OAuth/OIDC login with Microsoft Entra ID.
- [ ] **Provide Entra ID credentials** — Add client ID, client secret, tenant/issuer details, and callback URL configuration to local and Vercel environments.
- [ ] **Confirm production app URL** — Required for Better Auth URL, OAuth redirect URIs, and secure cookies.
- [ ] **Confirm Vercel Postgres connection** — `POSTGRES_URL` must point to the target PostgreSQL database.
- [ ] **Confirm Vercel Blob availability** — `BLOB_READ_WRITE_TOKEN` is required for production document storage.

## During Implementation

- [ ] **Provide representative HR Excel import sample** — Needed to finalize import mapping for monthly HR consuntivi.
- [ ] **Provide preferred product name/logo if different from default** — Otherwise the app will use a pragmatic consuntivazione platform identity.
- [ ] **Confirm CEO report visual layout** — Required before treating PDF/Excel report formatting as final.

## After Implementation

- [ ] **Create first Admin user** — Required to manage users, roles, and permissions.
- [ ] **Seed initial COO and PM users** — Required for operational testing.
- [ ] **Run production migrations on Vercel** — Required before first production use.
- [ ] **Validate OAuth redirect URLs in production** — Required to ensure Microsoft Entra ID login works after deployment.

---

> These tasks are also referenced in context within the relevant task files.
