# Task 05: Master Data Management

## Status

pending

## Wave

3

## Description

Build CRUD interfaces and server actions for foundational master data: clients, business units, offers, suppliers, and professional profiles. These records are required before projects and resources can be managed cleanly.

## Dependencies

**Depends on:** task-03-domain-schema.md, task-04-permission-guards-audit.md
**Blocks:** task-08-monthly-timesheets.md

**Context from dependencies:** Domain schema defines master tables. Permission guards define who can manage/read them. COO manages business data; Admin manages technical settings only and should not access economic project data.

## Files to Create

- `src/app/(app)/master-data/page.tsx` — Master data index.
- `src/app/(app)/master-data/actions.ts` — Server actions for CRUD operations.
- `src/components/master-data/client-form.tsx` — Client form.
- `src/components/master-data/business-unit-form.tsx` — BU form.
- `src/components/master-data/offer-form.tsx` — Offer form.
- `src/components/master-data/supplier-form.tsx` — Supplier form.
- `src/components/master-data/professional-profile-form.tsx` — Profile form.
- `src/lib/validation/master-data.ts` — Zod schemas.

## Files to Modify

- `src/components/site-header.tsx` or app navigation — Add COO-accessible master data links.
- `src/proxy.ts` and `src/lib/session.ts` — Protect `/master-data` if route group path requires matcher changes.

## Technical Details

### Access Rules

- COO can create, update, deactivate, and view all master data.
- PM can read only the master data necessary for assigned project work, filtered by BU where relevant.
- Admin should not manage these business records unless explicitly granted by configurable permissions, and must not see economics.

### Implementation Steps

1. Use Server Components for list pages and Server Actions for mutations.
2. Validate all inputs with Zod in `src/lib/validation/master-data.ts`.
3. Use shadcn/ui `Card`, `Button`, `Input`, `Textarea`, `Badge`, `Dialog`, and table/list patterns.
4. Audit all create/update/deactivate operations.
5. Prefer soft deactivation over hard delete where records may be referenced by projects/resources.

## Acceptance Criteria

- [ ] COO can manage clients, BU, offers, suppliers, and professional profiles.
- [ ] Inputs are validated server-side.
- [ ] Master data changes are audited.
- [ ] Inactive records are not offered as defaults for new operational records.
- [ ] PM sees only allowed reference data and cannot mutate it.

## Notes

Offers are associated to clients and later to projects. Suppliers are required for external resources and external costs.
