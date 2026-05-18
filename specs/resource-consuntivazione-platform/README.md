# Resource Consuntivazione Platform

## Overview

Transform the existing Next.js boilerplate into a secure full-stack monthly consuntivazione platform for managing resources, project costs, revenues, margins, approvals, imports/exports, and CEO reporting. The implementation must preserve the boilerplate's confirmed stack while removing old boilerplate/AI references and replacing them with the operational application agreed during planning.

## Quick Links

- [Requirements](./requirements.md) — full requirements and acceptance criteria
- [Action Required](./action-required.md) — manual steps needing human action

## Dependency Graph

```mermaid
graph TD
    task01["01: Clean Boilerplate Branding"]
    task02["02: Auth RBAC Admin"]
    task03["03: Domain Schema"]
    task04["04: Permission Guards Audit"]
    task05["05: Master Data Management"]
    task06["06: Project Management"]
    task07["07: Resource Management"]
    task08["08: Monthly Timesheets"]
    task09["09: Approval Workflow"]
    task10["10: Economic Calculations"]
    task11["11: Import Export"]
    task12["12: Document Storage"]
    task13["13: Dashboards"]
    task14["14: CEO Reporting"]
    task15["15: Tests Verification"]

    task01 --> task13
    task02 --> task04
    task03 --> task04
    task03 --> task05
    task03 --> task06
    task03 --> task07
    task04 --> task05
    task04 --> task06
    task04 --> task07
    task05 --> task08
    task06 --> task08
    task07 --> task08
    task08 --> task09
    task08 --> task10
    task09 --> task13
    task10 --> task13
    task10 --> task14
    task11 --> task13
    task12 --> task06
    task12 --> task14
    task13 --> task15
    task14 --> task15
```

## Waves

| Wave | Tasks | Description |
|------|-------|-------------|
| 1 | task-01, task-02, task-03 | Remove old boilerplate identity, configure Better Auth/RBAC, and define the database model foundation. |
| 2 | task-04, task-12 | Add security guards/audit and reusable Vercel Blob document storage. |
| 3 | task-05, task-06, task-07 | Build master data, projects, and resources on top of the secured schema. |
| 4 | task-08, task-09, task-10, task-11 | Implement monthly consuntivazione, approvals, calculations, and import/export. |
| 5 | task-13, task-14 | Build role-aware dashboards and CEO Excel/PDF reporting. |
| 6 | task-15 | Add automated tests and final verification. |

## Task Status

### Wave 1
- [ ] [task-01-clean-boilerplate-branding](./tasks/task-01-clean-boilerplate-branding.md) — Remove legacy boilerplate/AI identity and rebrand the app
- [ ] [task-02-auth-rbac-admin](./tasks/task-02-auth-rbac-admin.md) — Configure Better Auth, Entra ID, roles, permissions, and Admin area
- [ ] [task-03-domain-schema](./tasks/task-03-domain-schema.md) — Create Drizzle schema for the consuntivazione domain

### Wave 2
- [ ] [task-04-permission-guards-audit](./tasks/task-04-permission-guards-audit.md) — Add server-side authorization helpers and audit logging
- [ ] [task-12-document-storage](./tasks/task-12-document-storage.md) — Adapt Vercel Blob storage for offers, SAL, Change Requests, and imports

### Wave 3
- [ ] [task-05-master-data-management](./tasks/task-05-master-data-management.md) — Build CRUD for clients, BU, offers, suppliers, and profiles
- [ ] [task-06-project-management](./tasks/task-06-project-management.md) — Build project/commessa management with budgets and change requests
- [ ] [task-07-resource-management](./tasks/task-07-resource-management.md) — Build resource registry with CA gg, capacity, suppliers, and overbooking data

### Wave 4
- [ ] [task-08-monthly-timesheets](./tasks/task-08-monthly-timesheets.md) — Build monthly PM consuntivazione entry
- [ ] [task-09-approval-workflow](./tasks/task-09-approval-workflow.md) — Build COO approval, rejection, reopen, and lock workflow
- [ ] [task-10-economic-calculations](./tasks/task-10-economic-calculations.md) — Implement cost, revenue, margin, external cost, and variance calculations
- [ ] [task-11-import-export](./tasks/task-11-import-export.md) — Implement Excel/CSV import and export flows

### Wave 5
- [ ] [task-13-dashboards](./tasks/task-13-dashboards.md) — Build COO and PM dashboards with filters and KPIs
- [ ] [task-14-ceo-reporting](./tasks/task-14-ceo-reporting.md) — Build CEO report exports in Excel and PDF

### Wave 6
- [ ] [task-15-tests-and-verification](./tasks/task-15-tests-and-verification.md) — Add automated tests and run final checks
