# Task 12: Document Storage

## Status

pending

## Wave

2

## Description

Adapt the existing Vercel Blob storage abstraction for secure business documents. Documents include final offers, SAL files, Change Requests, import files, and optional resource documents.

## Dependencies

**Depends on:** task-03-domain-schema.md
**Blocks:** task-06-project-management.md, task-14-ceo-reporting.md

**Context from dependencies:** Domain schema provides document metadata tables and entity relationships. Existing `src/lib/storage.ts` already supports Vercel Blob/local fallback, filename sanitization, size checks, and extension checks.

## Files to Create

- `src/lib/documents/types.ts` — Document categories and entity links.
- `src/lib/documents/service.ts` — Upload/delete/list helpers that combine Blob and DB metadata.
- `src/lib/validation/documents.ts` — Document validation schemas.
- `src/app/api/documents/[documentId]/route.ts` — Authorized document download/redirect route if direct Blob URLs are not acceptable.

## Files to Modify

- `src/lib/storage.ts` — Add Office document types and business-specific constraints.
- `src/lib/schema.ts` — Modify only if document metadata needs refinement from task 03.

## Technical Details

### Document Categories

- `offerta_finale`
- `sal`
- `change_request`
- `import_file`
- `resource_document`
- `other`

### Storage Rules

- Use Vercel Blob when `BLOB_READ_WRITE_TOKEN` exists.
- Store metadata in PostgreSQL: document ID, category, entity type, entity ID, filename, pathname, URL, MIME/extension, size, uploader, timestamp.
- Use sanitized filenames and scoped folders such as `projects/{projectId}/change-requests`.
- Add allowed file types for `.xlsx`, `.xls`, `.docx`, and `.pdf` at minimum.
- Audit upload/delete.

### Access Rules

- COO can access all project documents.
- PM can access documents only for assigned projects, except documents classified as COO-only if implemented.
- Admin cannot access business documents unless explicitly allowed for technical support and still must not see economic data.

## Acceptance Criteria

- [ ] Vercel Blob storage supports business document file types.
- [ ] Document metadata is persisted in DB.
- [ ] Upload/list/delete helpers enforce authorization.
- [ ] Change Request documents can be linked to project value changes.
- [ ] Upload/delete events are audited.

## Notes

Prefer authenticated document routes over public URL exposure for sensitive documents when feasible with Vercel Blob constraints.
