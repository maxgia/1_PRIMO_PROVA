# Task 04: Permission Guards Audit

## Status

pending

## Wave

2

## Description

Create reusable server-side authorization guards and audit logging. This protects the app from role bypasses and records all critical operations required by the business process.

## Dependencies

**Depends on:** task-02-auth-rbac-admin.md, task-03-domain-schema.md
**Blocks:** task-05-master-data-management.md, task-06-project-management.md, task-07-resource-management.md

**Context from dependencies:** Auth/RBAC provides roles and permissions. Domain schema provides audit tables and the operational entities to protect. This task exposes shared helpers that later server actions must use.

## Files to Create

- `src/lib/authz/guards.ts` — Server-side role/permission checks and assigned-project checks.
- `src/lib/audit.ts` — Audit log writer and typed event helpers.
- `src/lib/errors.ts` — Shared unauthorized/forbidden/validation error helpers if useful.
- `src/app/admin/audit/page.tsx` — COO/Admin-appropriate audit viewer, respecting Admin economic-data restrictions.

## Files to Modify

- `src/lib/session.ts` — Export current user helpers with roles/permissions.
- `src/proxy.ts` — Keep optimistic protection only; do not rely on proxy as the final authorization layer.

## Technical Details

### Guard Requirements

- Every protected read/mutation must call server-side guards.
- PM reads must filter to assigned projects.
- PM responses must never include resource internal cost fields such as `CA gg` or internal cost totals derived from them.
- Admin must not access project economics even if authenticated.
- COO can access and manage all operational/economic data.

### Audit Events

Track at least:

- User/role/permission changes
- Project create/update/delete/status changes
- Project value changes and Change Request attachment
- Resource create/update/deactivate
- `CA gg` changes
- T&M tariff changes
- Monthly consuntivo create/update/submit
- Approval, rejection, reopen, lock
- External cost changes
- COO overtime/reperibility/recovery/storno adjustments
- Imports/exports
- Document upload/delete

### Audit Log Shape

Audit records should include actor user ID, action, entity type, entity ID, previous value, new value, IP, user agent, and timestamp where available.

## Acceptance Criteria

- [ ] `requirePermission` or equivalent guard exists and is used by sample admin action.
- [ ] Project assignment guard exists for PM-only access.
- [ ] Audit writer can persist before/after values.
- [ ] Audit viewer exists with role-appropriate access.
- [ ] Admin cannot use audit viewer to inspect economic values if this would violate Admin restrictions.

## Notes

Use Next.js server APIs (`headers()`) only in server-only files. Keep client components from importing server auth helpers.
