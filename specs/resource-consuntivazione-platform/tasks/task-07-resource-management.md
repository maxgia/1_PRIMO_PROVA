# Task 07: Resource Management

## Status

pending

## Wave

3

## Description

Implement the resource registry managed by COO. Resources need unique codes, BU, professional profile, status, internal daily cost, theoretical monthly capacity, supplier links for external resources, and safe PM visibility that hides internal costs.

## Dependencies

**Depends on:** task-03-domain-schema.md, task-04-permission-guards-audit.md
**Blocks:** task-08-monthly-timesheets.md

**Context from dependencies:** Schema defines resources, suppliers, BU, and profiles. Guards define COO/PM/Admin visibility. This task provides the data needed for monthly consuntivazione and overbooking checks.

## Files to Create

- `src/app/(app)/resources/page.tsx` — COO resource registry.
- `src/app/(app)/resources/[resourceId]/page.tsx` — Resource detail and cost/capacity history.
- `src/app/(app)/resources/actions.ts` — Resource server actions.
- `src/components/resources/resource-form.tsx` — Create/edit resource form.
- `src/components/resources/resource-cost-form.tsx` — COO-only `CA gg` entry/update form.
- `src/components/resources/resource-capacity-form.tsx` — Monthly capacity form.
- `src/lib/validation/resources.ts` — Zod schemas.
- `src/lib/resources/visibility.ts` — DTO helpers that strip internal cost for PM.

## Files to Modify

- `src/components/app-sidebar.tsx` or navigation — Add resource route for COO.

## Technical Details

### Resource Fields

- Unique resource code.
- First name and last name.
- Optional email.
- BU required.
- Status: `dipendente`, `terza_parte`, `freelance`, `fornitore`.
- Active/inactive flag.
- Professional profile from configurable table.
- Daily internal cost `CA gg`, manually entered by COO.
- Theoretical monthly capacity.
- Supplier required for external statuses where appropriate.

### Visibility Rules

- COO can create, update, deactivate, and read all resource fields.
- PM can select/read resources only for operational project assignment and consuntivo entry, without `CA gg` or derived internal cost values.
- Admin does not manage resources under the initial policy.
- Resource BU must match project BU before assignment.

### Overbooking Foundation

Store enough capacity data to compare monthly consuntivated days across all projects for one resource against monthly theoretical capacity.

## Acceptance Criteria

- [ ] COO can manage resources and update `CA gg` manually.
- [ ] `CA gg` changes are audited.
- [ ] PM-facing resource data never includes internal cost fields.
- [ ] External resources can be linked to suppliers.
- [ ] Capacity records support future overbooking checks.
- [ ] Resource import/export hooks can use the same validation schema later.

## Notes

Do not implement monthly consuntivo entry here; this task only prepares resource data and safe visibility helpers.
