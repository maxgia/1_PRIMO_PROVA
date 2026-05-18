# Task 01: Clean Boilerplate Branding

## Status

pending

## Wave

1

## Description

Remove the old generic Agentic Coding Boilerplate product identity and AI chat surface. The application must become a business consuntivazione platform while preserving the usable technical foundation: Next.js, Better Auth, Drizzle, shadcn/ui, and Vercel Blob.

## Dependencies

**Depends on:** None (Wave 1)
**Blocks:** task-13-dashboards.md

**Context from dependencies:** This is a starting task. It should not depend on domain schema or authorization work. It prepares the shell, documentation, and navigation for the new business application.

## Files to Create

- `src/app/(app)/layout.tsx` — Authenticated app shell if needed for future role-aware pages.
- `src/components/app-sidebar.tsx` — Product navigation for COO, PM, and Admin sections if a sidebar is introduced.

## Files to Modify

- `package.json` — Rename package and remove AI dependencies if unused after deleting chat.
- `README.md` — Replace boilerplate README with product-specific setup and deployment docs.
- `src/app/page.tsx` — Replace boilerplate landing page with consuntivazione app landing or authenticated redirect.
- `src/app/dashboard/page.tsx` — Remove AI/profile boilerplate cards and leave a placeholder for role dashboards.
- `src/proxy.ts` — Remove `/chat` from protected matcher and add future protected app routes.
- `src/lib/session.ts` — Remove `/chat` from protected routes.
- `src/lib/env.ts` — Remove OpenRouter env vars and warnings; add Microsoft Entra ID vars.
- `src/hooks/use-diagnostics.ts` — Remove or simplify if it only supports boilerplate/AI diagnostics.
- `src/components/setup-checklist.tsx` — Remove or rewrite as product setup checklist.
- `src/components/site-header.tsx` — Update navigation and branding.
- `src/components/site-footer.tsx` — Update footer branding.
- `src/app/api/diagnostics/route.ts` — Remove AI diagnostics or rewrite to health checks for auth/db/blob.

## Technical Details

### Implementation Steps

1. Search for visible strings and file references related to `Agentic`, `Boilerplate`, `OpenRouter`, `Chat AI`, `AI`, `/chat`, and the old image/link.
2. Delete `src/app/chat/` and `src/app/api/chat/route.ts` if no longer used.
3. Remove unused dependencies after chat deletion: `@ai-sdk/react`, `@openrouter/ai-sdk-provider`, `ai`, and `react-markdown` unless another task explicitly needs them.
4. Rename the package from `agentic-coding-boilerplate` to a neutral project name such as `resource-consuntivazione-platform`.
5. Update README with the actual stack: Next.js 16, React 19, TypeScript, Better Auth, PostgreSQL, Drizzle, shadcn/ui, Vercel Blob, Excel/PDF export.
6. Keep existing auth pages and profile page unless later tasks replace them.
7. Use `next/image` instead of raw `<img>` if a product image is retained.

### Environment Variables

- Remove `OPENROUTER_API_KEY` and `OPENROUTER_MODEL` from docs and env validation.
- Add placeholders for `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, and `MICROSOFT_TENANT_ID` or equivalent provider vars used by Better Auth.

## Acceptance Criteria

- [ ] No product-facing page refers to Agentic Coding Boilerplate, OpenRouter, Vercel AI SDK, or Chat AI.
- [ ] `/chat` and `/api/chat` are removed or no longer linked/routable.
- [ ] README describes the consuntivazione platform and current stack.
- [ ] `package.json` no longer includes unused AI dependencies after removal.
- [ ] Protected route lists no longer include `/chat`.

## Notes

Do not remove Better Auth, Drizzle, shadcn/ui, Vercel Blob, or core auth/profile components. Those are part of the confirmed foundation.
