# Task 10: Economic Calculations

## Status

pending

## Wave

4

## Description

Implement the calculation engine for costs, revenues, margins, external cost incidence, matured totals, invoice totals, and planned-vs-actual variances. Calculations must respect role visibility and project type.

## Dependencies

**Depends on:** task-08-monthly-timesheets.md
**Blocks:** task-13-dashboards.md, task-14-ceo-reporting.md

**Context from dependencies:** Monthly entries now provide days/uomo, COO adjustments, external costs, and project type. Resource records provide `CA gg`; project resource rates provide T&M sell rates. PM visibility must hide internal costs while still allowing margin visibility as agreed.

## Files to Create

- `src/lib/economics/calculations.ts` — Pure calculation functions.
- `src/lib/economics/queries.ts` — Server-side aggregate queries.
- `src/lib/economics/visibility.ts` — Role-specific economic DTO shaping.
- `src/lib/validation/economics.ts` — Zod schemas for manual revenue/cost inputs.

## Files to Modify

- `src/app/(app)/consuntivi/[projectId]/[month]/page.tsx` — Display calculated totals by role.
- `src/app/(app)/projects/[projectId]/page.tsx` — Display planned vs actual and margin threshold status.

## Technical Details

### Cost Rules

- Resource cost = `CA gg * days/uomo`.
- Total cost = resource costs + external costs + COO adjustments.
- External costs include external resources and non-person supplier costs.
- External cost incidence = external costs / total costs.

### Revenue Rules

- `T&M`: revenue = billable days/uomo * manually entered T&M tariff on project/resource assignment.
- `Task`: monthly revenue is manually entered as advancement by PM and/or COO.
- `Servizio`: revenue is configured/manual recurring or monthly amount depending on project setup.
- `Rivendita licenze`: revenue and cost are dedicated import/manual amounts.

### Margin Rules

- Margin EUR = revenues - costs.
- Margin % = margin EUR / revenues.
- Show margin threshold alerts when margin % is below the COO-configured project threshold.
- Handle zero revenue safely; never emit `#CALC!`-style output.

### Variance Rules

- Compare actual days, costs, revenues, and margin against planned budget.
- Support monthly and cumulative/YTD-style aggregates.

## Acceptance Criteria

- [ ] Pure calculation functions are covered by tests in task 15.
- [ ] T&M, Task, Servizio, and Rivendita licenze revenue rules are implemented.
- [ ] Zero revenue cases do not crash or show invalid values.
- [ ] COO sees full cost breakdown.
- [ ] PM does not receive internal `CA gg` or per-resource internal costs in serialized data.
- [ ] Aggregates support dashboard/report filters.

## Notes

Use decimal-safe handling. PostgreSQL numeric values may arrive as strings; normalize carefully in calculation functions.
