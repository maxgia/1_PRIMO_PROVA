# Task 06: Project Management

## Status

pending

## Wave

3

## Description

Implement commessa/project management for COO. Projects are the central operational entity and must support code uniqueness, client/offer/BU association, PM assignment, contract value history, budgets, margin thresholds, states, types, notes, and documents.

## Dependencies

**Depends on:** task-03-domain-schema.md, task-04-permission-guards-audit.md, task-12-document-storage.md
**Blocks:** task-08-monthly-timesheets.md

**Context from dependencies:** Schema provides project tables. Guards/audit protect project operations. Document storage provides Vercel Blob uploads for offers, SAL documents, and Change Requests.

## Files to Create

- `src/app/(app)/projects/page.tsx` — Project list with filters.
- `src/app/(app)/projects/[projectId]/page.tsx` — Project detail.
- `src/app/(app)/projects/actions.ts` — Project server actions.
- `src/components/projects/project-form.tsx` — Create/edit project form.
- `src/components/projects/project-value-change-form.tsx` — Contract value change with required Change Request upload.
- `src/components/projects/project-budget-form.tsx` — Planned budget form.
- `src/components/projects/project-documents.tsx` — Project documents UI.
- `src/lib/validation/projects.ts` — Zod schemas.

## Files to Modify

- `src/components/app-sidebar.tsx` or navigation — Add project routes.
- `src/proxy.ts` and `src/lib/session.ts` — Protect project routes.

## Technical Details

### Project Fields

- Unique manually inserted code.
- Client and offer required.
- One BU required.
- One PM required.
- Total contract value required and set by COO at project start.
- Start and end dates required and editable.
- State: `attiva`, `sospesa`, `chiusa`, `annullata`.
- Type: `T&M`, `Task`, `Servizio`, `Rivendita licenze`.
- Planned budget for days, costs, revenues, and margin.
- Margin threshold set by COO per project and editable by COO.
- General notes.

### Value Change Rule

When contract value changes:

1. Only COO may perform the change.
2. A Change Request document is mandatory.
3. Write previous value, new value, reason/comment, document ID, actor, and timestamp to value history.
4. Write audit log.

## Acceptance Criteria

- [ ] COO can create/edit projects with all required fields.
- [ ] Project code uniqueness is enforced.
- [ ] Contract value changes require a Change Request upload.
- [ ] Project value history is visible to COO.
- [ ] PM can only access assigned project detail and cannot edit project economic setup except agreed monthly Task revenue entry.
- [ ] Project documents support offer, SAL, and Change Request categories.

## Notes

Although early planning mentioned multiple PMs, the final confirmed requirement is one PM per commessa.
