# Task 02: Auth RBAC Admin

## Status

pending

## Wave

1

## Description

Extend the existing Better Auth setup to support both email/password and Microsoft Entra ID login, plus role-based access control. Add an Admin section for users, roles, permissions, and technical configuration. Admin must not have access to operational or economic project data.

## Dependencies

**Depends on:** None (Wave 1)
**Blocks:** task-04-permission-guards-audit.md

**Context from dependencies:** This task starts from the existing Better Auth files: `src/lib/auth.ts`, `src/lib/auth-client.ts`, `src/app/api/auth/[...all]/route.ts`, auth pages under `src/app/(auth)/`, and auth tables in `src/lib/schema.ts`.

## Files to Create

- `src/lib/authz/roles.ts` — Role and permission constants plus role helper types.
- `src/lib/authz/permissions.ts` — Permission matrix and utilities for UI checks.
- `src/app/admin/page.tsx` — Admin landing page for user/role management.
- `src/app/admin/users/page.tsx` — Admin user management UI.
- `src/app/admin/roles/page.tsx` — Admin role and permission management UI.
- `src/app/admin/actions.ts` — Server actions for admin-only user/role updates.

## Files to Modify

- `src/lib/auth.ts` — Add Microsoft Entra ID provider configuration and Better Auth options/plugins if needed.
- `src/lib/schema.ts` — Add role/permission/user-role tables or user role fields, preserving Better Auth tables.
- `src/lib/env.ts` — Validate Microsoft Entra ID environment variables.
- `src/proxy.ts` — Protect `/admin` routes.
- `src/lib/session.ts` — Add `/admin` to protected routes and provide role-aware helpers if appropriate.
- `src/components/site-header.tsx` or new app navigation — Add Admin links only for authorized users.

## Technical Details

### Implementation Steps

1. Keep email/password enabled in Better Auth.
2. Configure Microsoft Entra ID as an OAuth/OIDC provider through Better Auth. Use Better Auth docs for the exact provider API and import path.
3. Add RBAC persistence. Minimum model: roles, permissions, user_roles, role_permissions.
4. Seed or define initial roles: `admin`, `coo`, `project_manager`.
5. Enforce that `admin` permissions cover only user/role/config management, not operational/economic data.
6. Build Admin pages using shadcn/ui components already installed. Add more shadcn components only through `pnpm dlx shadcn@latest add ...` or `npx shadcn@latest add ...` according to project package runner.
7. Every Admin mutation must run server-side permission checks, not only client-side hiding.

### Permission Baseline

```ts
export const roles = ["admin", "coo", "project_manager"] as const;

export const permissions = [
  "admin.users.manage",
  "admin.roles.manage",
  "config.manage",
  "projects.manage",
  "projects.read.assigned",
  "resources.manage",
  "timesheets.write.assigned",
  "timesheets.submit.assigned",
  "approvals.manage",
  "economics.read",
  "economics.manage",
  "reports.export",
  "audit.read",
] as const;
```

### Environment Variables

- `BETTER_AUTH_SECRET` — Already required.
- `BETTER_AUTH_URL` or existing app URL equivalent — Required in production.
- `MICROSOFT_CLIENT_ID` — Entra ID application client ID.
- `MICROSOFT_CLIENT_SECRET` — Entra ID application secret.
- `MICROSOFT_TENANT_ID` — Entra tenant ID if required by chosen Better Auth provider config.

## Acceptance Criteria

- [ ] Email/password login still works.
- [ ] Microsoft Entra ID login is configured behind env vars.
- [ ] Initial roles `Admin`, `COO`, and `Project Manager` exist.
- [ ] Admin UI can manage users, roles, and permissions.
- [ ] Admin routes do not expose project economics.
- [ ] Unauthorized users cannot access `/admin` server-side.

## Notes

Better Auth schema changes may require running the Better Auth CLI and Drizzle migrations. Re-run generation/migrations after adding plugins or tables.
