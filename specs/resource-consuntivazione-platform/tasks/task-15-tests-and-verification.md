# Task 15: Tests And Verification

## Status

pending

## Wave

6

## Description

Add automated tests for the highest-risk business and security logic, then run project verification commands. This task prevents regressions in calculations, RBAC, workflow, import/export, and role-based data segregation.

## Dependencies

**Depends on:** task-13-dashboards.md, task-14-ceo-reporting.md
**Blocks:** None

**Context from dependencies:** All feature surfaces should exist before final tests. This task adds test coverage and verifies the implementation with the repository's scripts.

## Files to Create

- `src/lib/economics/calculations.test.ts` — Unit tests for calculation functions.
- `src/lib/workflow/consuntivo-state.test.ts` — Unit tests for workflow transitions.
- `src/lib/authz/guards.test.ts` — Authorization/data segregation tests where feasible.
- `src/lib/import-export/validators.test.ts` — Import validation tests.
- `tests/e2e/approval-flow.spec.ts` — Optional Playwright-style E2E if a test runner is added.

## Files to Modify

- `package.json` — Add test scripts and test dependencies if missing.
- Any implementation files needed to make pure functions testable without browser/server side effects.

## Technical Details

### Required Test Coverage

- Resource cost = `CA gg * days/uomo`.
- T&M revenue = billable days * T&M tariff.
- Task revenue manual advancement.
- Margin EUR and margin % including zero revenue edge cases.
- External cost incidence.
- Planned vs actual variance.
- Workflow transitions and forbidden transitions.
- PM cannot access unassigned project data.
- PM DTOs do not include `CA gg` or internal cost fields.
- Project value change requires Change Request document.
- Import validation catches malformed rows.

### Verification Commands

Run at the end:

```bash
pnpm lint
pnpm typecheck
pnpm check
pnpm build:ci
```

If test scripts are added, also run the relevant test command, for example:

```bash
pnpm test
```

## Acceptance Criteria

- [ ] Automated tests cover calculation, workflow, import validation, and authorization risks.
- [ ] PM cost-field segregation is tested.
- [ ] `pnpm lint` passes.
- [ ] `pnpm typecheck` passes.
- [ ] `pnpm check` passes.
- [ ] `pnpm build:ci` passes or any failure is documented with root cause.

## Notes

Do not claim work is complete unless verification output supports it. If a test framework is not present, add a minimal one that fits the Next.js/TypeScript stack.
