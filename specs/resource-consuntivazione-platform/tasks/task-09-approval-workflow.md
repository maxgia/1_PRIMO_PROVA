# Task 09: Approval Workflow

## Status

pending

## Wave

4

## Description

Implement the monthly approval workflow for each project/month. PM submits a consuntivo, COO approves or rejects with mandatory comment, and COO can reopen or lock the period.

## Dependencies

**Depends on:** task-08-monthly-timesheets.md
**Blocks:** task-13-dashboards.md

**Context from dependencies:** Monthly consuntivi now exist with resource entries and COO adjustments. This task controls state transitions and editability for those records.

## Files to Create

- `src/app/(app)/approvals/page.tsx` — COO approval queue.
- `src/app/(app)/approvals/actions.ts` — Workflow server actions.
- `src/components/approvals/approval-actions.tsx` — Approve/reject/reopen/lock controls.
- `src/components/approvals/rejection-dialog.tsx` — Mandatory rejection comment UI.
- `src/lib/workflow/consuntivo-state.ts` — State transition rules.
- `src/lib/validation/approvals.ts` — Zod schemas.

## Files to Modify

- `src/app/(app)/consuntivi/[projectId]/[month]/page.tsx` — Show state and lock editability.
- `src/app/(app)/consuntivi/actions.ts` — Enforce editability based on workflow state.

## Technical Details

### States

- `bozza`
- `inviato`
- `respinto`
- `approvato`
- `riaperto`
- `bloccato`

### Transition Rules

- PM can move `bozza` or `respinto` to `inviato`.
- PM can edit only `bozza` or `respinto`.
- COO can approve `inviato`.
- COO can reject `inviato`; comment is required.
- COO can reopen `approvato` or `bloccato` where business policy allows.
- COO can lock approved periods.
- Locked periods are immutable unless reopened by COO.

### Audit

Every transition must write `approval_events` and `audit_logs` records with actor, timestamp, previous state, new state, and comment where applicable.

## Acceptance Criteria

- [ ] Approval queue lists submitted project/month consuntivi for COO.
- [ ] Reject requires comment.
- [ ] PM editability follows state rules.
- [ ] COO can approve, reject, reopen, and lock.
- [ ] All transitions are audited.
- [ ] Dashboards can consume approval state.

## Notes

No email or internal notifications in MVP.
