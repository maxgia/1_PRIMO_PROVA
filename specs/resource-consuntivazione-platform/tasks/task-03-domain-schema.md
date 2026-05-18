# Task 03: Domain Schema

## Status

pending

## Wave

1

## Description

Create the PostgreSQL/Drizzle schema for the consuntivazione domain while preserving existing Better Auth tables. This schema is the foundation for projects, resources, monthly consuntivi, workflow, calculations, documents, import/export tracking, and audit logs.

## Dependencies

**Depends on:** None (Wave 1)
**Blocks:** task-04-permission-guards-audit.md, task-05-master-data-management.md, task-06-project-management.md, task-07-resource-management.md

**Context from dependencies:** This task starts from `src/lib/schema.ts`, which currently contains Better Auth `user`, `session`, `account`, and `verification` tables. Keep those intact and add domain tables below them.

## Files to Create

- `src/lib/domain/enums.ts` — Shared domain enum literals for project/resource/workflow states if useful.

## Files to Modify

- `src/lib/schema.ts` — Add Drizzle tables, indexes, foreign keys, and enums.
- `drizzle.config.ts` — Modify only if schema files are split and config must include them.

## Technical Details

### Core Tables

Add tables for:

- `roles`, `permissions`, `user_roles`, `role_permissions`
- `business_units`
- `clients`
- `offers`
- `suppliers`
- `professional_profiles`
- `resources`
- `resource_cost_history` or audited cost fields for `CA gg`
- `projects`
- `project_value_history`
- `project_assignments` or `project_pm_assignment`
- `project_resource_rates` for T&M sell rates and resource assignment
- `project_budgets`
- `external_costs`
- `monthly_periods`
- `monthly_project_consuntivi`
- `monthly_resource_consuntivi`
- `coo_adjustments` for overtime, reperibility, recoveries/stornos
- `approval_events`
- `documents`
- `import_jobs`, `import_job_rows`
- `audit_logs`

### Required Domain Rules

- Project code is required and unique, manually insertable.
- Project has one client, one offer, one BU, one PM, total contract value, start/end dates, state, type, planned budget, and margin threshold.
- Project types: `tm`, `task`, `servizio`, `rivendita_licenze`.
- Project states: `attiva`, `sospesa`, `chiusa`, `annullata`.
- Resource has unique resource code, first name, last name, optional email, BU, status, professional profile, daily cost `CA gg`, monthly theoretical capacity, active flag, optional supplier.
- Resource statuses: `dipendente`, `terza_parte`, `freelance`, `fornitore`.
- Monthly consuntivo states: `bozza`, `inviato`, `respinto`, `approvato`, `riaperto`, `bloccato`.
- Resource BU must match project BU when assigned to a project. This can be enforced in service logic if cross-table DB constraint is impractical.

### Money and Decimal Types

Use numeric/decimal columns for money and day quantities. Avoid floating point for money.

Example:

```ts
import { numeric, uuid } from "drizzle-orm/pg-core";

// IMPORTANT: use UUID for new domain IDs. Existing Better Auth IDs remain text.
id: uuid("id").defaultRandom().primaryKey(),
contractValue: numeric("contract_value", { precision: 14, scale: 2 }).notNull(),
days: numeric("days", { precision: 8, scale: 4 }).notNull(),
```

## Acceptance Criteria

- [ ] Existing Better Auth tables remain compatible.
- [ ] Domain tables cover clients, BU, offers, resources, suppliers, projects, monthly consuntivi, approvals, documents, imports, and audit logs.
- [ ] New domain tables use UUID primary keys unless there is a clear reason not to.
- [ ] Unique indexes exist for project code and resource code.
- [ ] Foreign keys model client/project/resource/PM relationships.
- [ ] Migrations can be generated with `pnpm db:generate`.

## Notes

Keep schema names explicit and boring. Avoid over-generalizing into dynamic custom fields unless necessary for RBAC permissions.
