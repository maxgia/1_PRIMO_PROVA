# Task 08: Monthly Timesheets

## Status

pending

## Wave

4

## Description

Build monthly consuntivazione entry for PMs and COO. PMs enter monthly resource days for assigned projects and can save drafts or submit for approval. COO can also enter/manage overtime, reperibility, recoveries, and stornos.

## Dependencies

**Depends on:** task-05-master-data-management.md, task-06-project-management.md, task-07-resource-management.md
**Blocks:** task-09-approval-workflow.md, task-10-economic-calculations.md

**Context from dependencies:** Master data, projects, and resources now exist. Project/resource rules define BU matching, PM assignment, and cost visibility. This task creates monthly operational entries consumed by workflow and calculations.

## Files to Create

- `src/app/(app)/consuntivi/page.tsx` — Monthly consuntivo list by role.
- `src/app/(app)/consuntivi/[projectId]/[month]/page.tsx` — Monthly project entry page.
- `src/app/(app)/consuntivi/actions.ts` — Server actions for draft/save/submit data.
- `src/components/consuntivi/month-selector.tsx` — Month selector.
- `src/components/consuntivi/resource-consuntivo-table.tsx` — Resource rows for PM entry.
- `src/components/consuntivi/coo-adjustments-form.tsx` — COO-only overtime/reperibility/recovery/storno form.
- `src/lib/validation/consuntivi.ts` — Zod schemas.
- `src/lib/consuntivi/overbooking.ts` — Capacity/overbooking checks.

## Files to Modify

- `src/components/app-sidebar.tsx` or navigation — Add consuntivi route.

## Technical Details

### PM Entry

- PM can access only assigned projects.
- Entry is monthly by project/resource, not daily.
- PM enters days/uomo, notes, and project-resource associations from allowed resource registry.
- PM can save draft.
- PM can submit month/project for approval.
- PM can modify only `bozza` or `respinto` consuntivi.
- PM cannot see `CA gg` or internal cost values.

### COO Entry

- COO can manage all monthly entries.
- COO exclusively manages overtime, reperibility, recoveries, and stornos.
- These adjustments can impact costs, revenues, or both depending on fields configured in the adjustment row.

### Overbooking

- On save/submit, calculate resource total monthly days across all projects.
- Warn or block when days exceed theoretical monthly capacity. Use a clear validation/result state; if business policy is uncertain, warn on draft and block on submit.

## Acceptance Criteria

- [ ] PM can create and update monthly draft consuntivi for assigned projects.
- [ ] PM cannot access unassigned project consuntivi.
- [ ] PM cannot see internal costs.
- [ ] COO can enter overtime, reperibility, recoveries, and stornos.
- [ ] Overbooking is detected against resource monthly capacity.
- [ ] All saves/submissions are audited.

## Notes

Use decimal days to support values such as `18.8125` from the Excel sample.
