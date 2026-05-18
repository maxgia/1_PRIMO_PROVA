# Requirements: Resource Consuntivazione Platform

## Summary

The existing boilerplate must become a secure business web application that replaces the monthly Excel used for project/resource consuntivazione. The application tracks resources, project assignments, monthly days, external costs, revenues, margins, approval states, imports/exports, and executive reporting.

The implementation must use the installed boilerplate stack instead of starting from scratch: Next.js 16 App Router, React 19, TypeScript, PostgreSQL, Drizzle ORM, Better Auth, shadcn/ui, Tailwind CSS v4, and Vercel Blob. Old references to the generic boilerplate and AI chat must be removed from the product experience and documentation.

## Goals

- Replace the Excel workflow with role-based monthly consuntivazione for projects, resources, costs, revenues, margins, and approval state.
- Enforce authentication and role-based authorization for Admin, COO, and Project Manager.
- Let the COO manage all operational and economic data while keeping Admin limited to users, roles, permissions, and technical configuration.
- Let Project Managers manage only assigned projects, enter monthly consuntivi, associate allowed project resources, see revenues/margins, and never see internal resource costs (`CA gg`).
- Support project types `T&M`, `Task`, `Servizio`, and `Rivendita licenze` with distinct revenue rules.
- Support Excel/CSV import/export and CEO reporting in Excel and PDF.
- Track critical operations in audit logs.
- Store project documents on Vercel Blob with metadata in PostgreSQL.

## Non-Goals

- No notifications in the first version.
- No automatic HR integration beyond manual Excel import with free frequency.
- No CEO login role in the first version; CEO reports are generated/exported by COO.
- No staging environment requirement.
- No AI chat, OpenRouter, or agentic coding product functionality in the final business app.
- No multi-company/multi-tenant support unless added later.

## Acceptance Criteria

- [ ] All visible boilerplate/AI references are removed or replaced with the consuntivazione product identity.
- [ ] Users can authenticate through Better Auth with email/password and Microsoft Entra ID.
- [ ] Admin can manage users, roles, permissions, and technical settings without access to economic project data.
- [ ] COO can manage clients, BU, offers, projects, resources, suppliers, costs, revenues, documents, approvals, and reports.
- [ ] PM can access only assigned projects, enter monthly consuntivi, and cannot read `CA gg` or internal cost fields.
- [ ] Project value changes require a Change Request document and create history/audit records.
- [ ] Monthly project consuntivi support draft, submitted, rejected, approved, reopened, and locked states.
- [ ] Cost/revenue/margin calculations match the agreed rules for each project type.
- [ ] Dashboards provide filters by month, client, project, BU, resource, PM, type, and approval state.
- [ ] Import/export supports Excel/CSV for the agreed data sets.
- [ ] CEO report can be exported in Excel and PDF.
- [ ] `pnpm lint`, `pnpm typecheck`, and relevant automated tests pass before completion is claimed.

## Assumptions

- The current repository root is the application root.
- Package manager is `pnpm` based on the existing `pnpm` lock/config and scripts.
- Existing Better Auth tables in `src/lib/schema.ts` must be preserved.
- Existing Vercel Blob helper in `src/lib/storage.ts` can be adapted instead of replaced.
- PM-to-project assignment is one PM per project, per the final confirmed commessa requirements.
- Resources and projects must share the same BU for assignment.
- Where the user answered "fai come vuoi", implement pragmatic defaults: separate first/last name, optional email, configurable professional profiles, resource export, and optional resource documents.

## Technical Constraints

- Use Next.js App Router with Server Components by default; use Client Components only for interactive forms/tables.
- Use Server Actions for internal mutations and Route Handlers for imports/exports/downloads and auth callbacks.
- Use Drizzle ORM with PostgreSQL and migrations via existing scripts.
- Use Zod for client/server input validation.
- Use shadcn/ui components and existing aliases from `components.json` (`@/components`, `@/lib`, `@/components/ui`).
- Follow Better Auth best practices: `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`/app URL, provider configuration, route handler under `/api/auth/[...all]`.
- Use server-side permission checks for every mutation and sensitive read; UI hiding is not sufficient.
- Use Vercel Blob for document storage; store only metadata and access controls in PostgreSQL.
- Do not expose internal cost fields to PM queries or serialized client props.
