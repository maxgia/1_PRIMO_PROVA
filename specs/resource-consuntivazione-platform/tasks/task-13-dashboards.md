# Task 13: Dashboards

## Status

pending

## Wave

5

## Description

Build role-aware dashboards for COO and PM. Dashboards expose operational/economic KPIs, approval states, filters, alerts, and tables based on the monthly consuntivazione model.

## Dependencies

**Depends on:** task-01-clean-boilerplate-branding.md, task-09-approval-workflow.md, task-10-economic-calculations.md, task-11-import-export.md
**Blocks:** task-15-tests-and-verification.md

**Context from dependencies:** Branding is cleaned, workflow states exist, calculation queries exist, and export helpers exist. This task replaces the placeholder dashboard with production role dashboards.

## Files to Create

- `src/app/(app)/dashboard/page.tsx` — Server-rendered dashboard router by role, or replace existing route.
- `src/components/dashboard/coo-dashboard.tsx` — COO dashboard.
- `src/components/dashboard/pm-dashboard.tsx` — PM dashboard.
- `src/components/dashboard/dashboard-filters.tsx` — Shared filters.
- `src/components/dashboard/kpi-card.tsx` — KPI display.
- `src/components/dashboard/project-status-table.tsx` — Project table with approval/economic state.
- `src/lib/dashboard/queries.ts` — Aggregated dashboard queries.

## Files to Modify

- `src/app/dashboard/page.tsx` — Replace old boilerplate dashboard or route to new location.
- `src/components/site-header.tsx` or `src/components/app-sidebar.tsx` — Navigation to dashboard and filters.

## Technical Details

### Filters

- Month.
- Client.
- Project.
- BU.
- Resource.
- PM.
- Project type.
- Approval state.

### COO Dashboard

- Company-wide view.
- Revenues, costs, margin EUR, margin %, days/uomo.
- External costs and external cost incidence.
- Planned vs actual variance.
- Margin threshold alerts.
- Consuntivi not submitted/approval queue.

### PM Dashboard

- Assigned projects only.
- Monthly entry status.
- Revenues and margin visible.
- Internal `CA gg` and internal per-resource costs hidden.
- Quick links to draft/submitted/rejected consuntivi.

### UI Rules

- Use shadcn/ui components and semantic tokens.
- Avoid generic boilerplate layout. Use a business-control-room aesthetic: dense but readable, strong tabular hierarchy, clear approval/margin status badges.
- Keep Server Components for data fetches and Client Components for filters/interactions.

## Acceptance Criteria

- [ ] COO dashboard shows full KPI set and filters.
- [ ] PM dashboard shows only assigned projects.
- [ ] PM dashboard does not serialize internal costs.
- [ ] Margin threshold and approval alerts are visible.
- [ ] Filtered data can be exported through task 11 routes.
- [ ] Dashboard route no longer shows boilerplate AI/profile cards.

## Notes

If client-side filtering becomes heavy, use server-side search params and links/forms rather than loading all data into the browser.
