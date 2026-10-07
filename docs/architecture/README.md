# Architecture README

This repository is a backend-heavy Next.js SaaS application organized around explicit request boundaries, tenant-aware authorization, and service-layer workflow code.

Top-level folder map:

- `src/app/api/...` holds REST route handlers. Example: `src/app/api/leads/route.ts` receives list/create lead requests, runs auth and tenant guards, parses `createLeadSchema`, and hands off to `leadService.createLead()`.
- `src/lib/...` holds cross-cutting infrastructure. Example: `src/lib/auth/session.ts` hydrates the signed session cookie, `src/lib/middleware/withAuth.ts` creates the base request context, `src/lib/middleware/withTenantGuard.ts` enforces org access, and `src/lib/db/tenantContext.ts` injects `organizationId` into repository queries.
- `src/services/...` owns business logic and multi-entity workflows. Example: `src/services/leadService.ts` coordinates lead creation, state transitions, conversion, history writes, and audit logging.
- `src/repositories/...` owns tenant-scoped Prisma access. Example: `src/repositories/leadRepository.ts` and `src/repositories/dealRepository.ts` call `withTenantScope()` so queries remain reviewable.
- `src/hooks/...` holds React Query hooks that map UI actions to REST endpoints. Example: `src/hooks/useLeads.ts` hits `/api/leads`, and `useLeadConvert()`, which is exported from `src/hooks/useLeads.ts:33-51` (there is no `src/hooks/useLeadConvert` file), calls `/api/leads/:id/convert`. **Note:** no component calls `useLeadConvert()` today, so conversion is reachable only by calling the API directly.
- `src/components/...` holds thin client UI layers. Example: `src/components/layout/workspace-shell.tsx` composes hooks and panels but does not own CRM business rules.
- `prisma/schema.prisma` defines the shared-schema multi-tenant model: organizations, memberships, leads, contacts, deals, activities, exports, audit logs, and async jobs.
- `prisma/seed.ts` creates demo organizations, memberships, pipelines, and CRM records that match the workspace login UI.
- `tests/...` contains focused tests around isolation, permission denial, status transitions, and validation boundaries.

Folder relationship summary:

- Request entry starts in `src/app/api/...`.
- Auth and tenant context are resolved in `src/lib/...`.
- Business rules run in `src/services/...`.
- Prisma reads and writes happen in `src/repositories/...`.
- Client reads and mutations go through `src/hooks/...` into those same routes.

If you want one concrete path to study first, start with:

`src/components/crm/lead-intake-form.tsx` → `src/hooks/useLeads.ts` → `src/app/api/leads/route.ts` → `src/lib/middleware/withAuth.ts` → `src/lib/middleware/withTenantGuard.ts` → `src/lib/validation/leadSchemas.ts` → `src/services/leadService.ts` → `src/repositories/leadRepository.ts`

With line numbers: the form submits at `src/components/crm/lead-intake-form.tsx:23-35` (sending only `stageId` from the first pipeline, no `pipelineId`, line 31), `useCreateLead()` posts at `src/hooks/useLeads.ts:15-31`, the route runs at `src/app/api/leads/route.ts:24-31`, and the service transaction is `src/services/leadService.ts:95-160`. The full table of steps and failure codes is in `docs/architecture/request-lifecycle.md`.

---

## Size and shape (counted, not estimated)

- 20 route files under `src/app/api`, exporting 29 handlers (per-handler guard table in `docs/architecture/auth-and-tenant-isolation.md`).
- 13 service files, 15 repository files, 9 validation schema files.
- 4 test files under `tests/`, each with exactly one `it(...)`.
- `prisma/schema.prisma` declares 20 models; `Company` and `Attachment` have no code paths (see `docs/architecture/domain-model.md`).

## Running it: what the code requires

Read from `package.json`, `prisma/schema.prisma` and `src/lib/env.ts`. Nothing here was executed for these docs.

- Scripts: `dev`, `build`, `start`, `lint`, `db:push` (`prisma db push`), `db:seed` (runs `tsx prisma/seed.ts`), `test` (`vitest run`) (`package.json:5-17`).
- Environment: `DATABASE_URL` for PostgreSQL (`prisma/schema.prisma:10-13`) and `CRM_SESSION_SECRET` for JWT signing (`src/lib/auth/session.ts:18-20`). No `.env.example` is tracked; `.gitignore` excludes `.env*`.
- There are no migrations directory and no CI configuration. Schema changes go through `db push`.
- Login is `POST /api/auth/demo-login` with a seeded email and no password (`src/lib/validation/authSchemas.ts:9-13`). That route is not disabled in production builds; see the auth doc.

## Claimed vs. actual: the short list

The longer evidence lives in the linked docs. Each item was checked against the source.

| Claim (where it appears) | What the code does | Evidence |
| --- | --- | --- |
| "the repository layer … injects `organizationId`" so data cannot cross tenants | True for the row; **foreign-key IDs in written data are not tenant-checked**, and list `include`s return the referenced foreign rows | `activityService.ts:64-67`, `activityRepository.ts:16-22`; `assertSameTenant` in `tenantContext.ts:31-36` has no callers |
| Logout is "Called by the frontend app shell sign-out action" | No component or hook calls `/api/auth/logout` | `src/app/api/auth/logout/route.ts:3`; search of `src/components`, `src/hooks` |
| Demo login is for "local development" | No environment gate; any seeded email, including the platform admin, logs in without a password | `src/app/api/auth/demo-login/route.ts:12-17` |
| Org-user listing is permission-gated (`org.users.read`) | `/api/org/me` returns the same member list with emails, plus recent audit log, to every role | `src/app/api/org/me/route.ts:16`, `organizationService.ts:123-143` |
| Import "keeps the boundary explicit" for payload size | `csvText` has only `min(1)`; a 5,000,000-character body passes (check C7) | `src/lib/validation/exportSchemas.ts:20-21` |
| Jobs have "durable status writes" so retries are deterministic | No atomic claim, no retry of `FAILED`, CSV rows committed one by one outside a transaction | `src/services/jobService.ts:18-28`, `78-91`; `asyncJobRepository.ts:15-23` |
| Export jobs "generate" files | No file is generated; `totalRows: 0` | `src/services/jobService.ts:33-44` |

## How to use the rest of the docs

- New to the code: `docs/learning/guided-reading-path.md` (ordered reading with Goal/Check exercises and an honesty note on how far the docs could be expanded).
- Need a specific path traced: `docs/learning/flow-traces.md`.
- Reviewing security: `docs/architecture/auth-and-tenant-isolation.md`.
- Wondering what is tested: `docs/learning/testing-rationale.md` (includes the scratch checks that were actually run and their results).
