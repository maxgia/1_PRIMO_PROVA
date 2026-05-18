# Task 11: Import Export

## Status

pending

## Wave

4

## Description

Implement Excel/CSV import and export for resources, projects, HR monthly consuntivi, dashboard data, and operational reports. Imports must be validated and audited; exports must respect role visibility.

## Dependencies

**Depends on:** task-08-monthly-timesheets.md
**Blocks:** task-13-dashboards.md

**Context from dependencies:** Master data, projects, resources, and monthly consuntivi exist. Document storage can store uploaded import files if needed. Audit can record import/export events.

## Files to Create

- `src/app/(app)/imports/page.tsx` — Import center.
- `src/app/(app)/imports/actions.ts` — Import upload/preview/commit actions.
- `src/app/api/exports/[exportType]/route.ts` — Route handlers for downloads.
- `src/lib/import-export/excel.ts` — Excel parsing/writing helpers.
- `src/lib/import-export/csv.ts` — CSV parsing/writing helpers.
- `src/lib/import-export/mappings.ts` — Column mapping definitions.
- `src/lib/import-export/validators.ts` — Import validation helpers.
- `src/components/import-export/import-preview.tsx` — Preview and error display.

## Files to Modify

- `package.json` — Add Excel/PDF/CSV dependencies if needed, e.g. `xlsx`, `exceljs`, or a safer maintained library selected by implementer.
- `src/lib/env.ts` — No new env vars expected unless library requires them.

## Technical Details

### Import Types

- Projects from Excel/CSV.
- Resources from Excel/CSV.
- HR monthly consuntivi from Excel with free frequency.
- Optional initial import from the provided Excel-like structure.

### Import Flow

1. Upload file.
2. Validate extension, size, and content type using storage/file validation.
3. Parse rows.
4. Preview valid rows and row-level errors.
5. Commit only after explicit confirmation.
6. Audit import job and per-row failures.

### Export Types

- Project list.
- Resource registry.
- Monthly consuntivi.
- Filtered dashboard data.
- Audit log where authorized.

### Security

- Never export `CA gg` or internal cost details to PM.
- Log exports containing economic or sensitive data.
- Sanitize spreadsheet cells to avoid formula injection by prefixing risky values starting with `=`, `+`, `-`, or `@`.

## Acceptance Criteria

- [ ] COO can import projects, resources, and HR monthly consuntivi.
- [ ] Imports show preview with row-level validation errors.
- [ ] Imports are committed only after confirmation.
- [ ] Exports respect role visibility.
- [ ] Spreadsheet formula injection is mitigated.
- [ ] Import/export actions are audited.

## Notes

The exact HR Excel mapping may require a sample file from the user; document assumptions in code/comments and `action-required.md` until provided.
