# Guided Reading Path

## Step 1 — src/app/api/leads/route.ts
**Why read this:** It is the cleanest small example of the route-handler shape used throughout the backend.
**What to look for:** The order of operations: auth, tenant guard, Zod parse, service call.
**What to trace:** Called by `src/hooks/useLeads.ts` and `src/components/crm/lead-intake-form.tsx`; calls `src/lib/middleware/withAuth.ts`, `src/lib/middleware/withTenantGuard.ts`, `src/lib/validation/leadSchemas.ts`, and `src/services/leadService.ts`.
**What a junior would likely miss:** The route does almost no business logic on purpose. That is a feature, not missing code.

## Step 2 — src/lib/middleware/withAuth.ts
**Why read this:** This is where every authenticated request becomes a `RequestContext`.
**What to look for:** `requireAuthenticatedRequest()` and `requirePlatformAdminRequest()` are separate because platform access is not the same thing as tenant access.
**What to trace:** Called by nearly every file in `src/app/api/...`; calls `src/lib/auth/session.ts`.
**What a junior would likely miss:** A valid signed cookie is not enough until the user is reloaded and checked for active status.

## Step 3 — src/lib/auth/session.ts
**Why read this:** It shows how the code turns a signed cookie into live user and membership data.
**What to look for:** `getOptionalSession()` reloads the active membership and organization from Prisma instead of trusting JWT claims.
**What to trace:** Called by `src/lib/middleware/withAuth.ts`; calls `src/lib/db/prisma.ts` and `jose`.
**What a junior would likely miss:** Membership is part of session state here because org role is not stored on the `User` row.

## Step 4 — src/lib/middleware/withTenantGuard.ts
**Why read this:** This is the narrow gate between “authenticated” and “allowed to touch this tenant.”
**What to look for:** `requireOrgRequest()` checks membership status, org status, and permission in one place.
**What to trace:** Called by org-scoped route handlers such as `src/app/api/leads/route.ts`; calls `src/lib/db/tenantContext.ts` and `src/lib/permissions/policy.ts`.
**What a junior would likely miss:** If this guard is skipped in one route, the repo still might scope data, but the caller could gain capabilities they should not have.

## Step 5 — src/lib/permissions/policy.ts
**Why read this:** This file makes the role model reviewable.
**What to look for:** `ORG_PERMISSIONS`, `rolePermissions`, and `assertOrgPermission()`.
**What to trace:** Called by `src/lib/middleware/withTenantGuard.ts` and `src/lib/permissions/assignment.ts`; calls `src/lib/http/errors.ts`.
**What a junior would likely miss:** UI hiding is not authorization; this file is the server truth.

## Step 6 — src/lib/db/tenantContext.ts
**Why read this:** It is the simplest possible place to study tenant scoping without a lot of business noise.
**What to look for:** `withTenantScope()` and the `organizationId` injection pattern.
**What to trace:** Called by repository files like `src/repositories/leadRepository.ts` and `src/repositories/dealRepository.ts`; calls `src/lib/http/errors.ts`.
**What a junior would likely miss:** Repetition of `organizationId` is protective; removing it for “cleaner code” is dangerous.

## Step 7 — src/services/leadService.ts
**Why read this:** It is the best example of service-layer orchestration in the project.
**What to look for:** `createLead()`, `transitionStatus()`, `convertLead()`, and `assertAllowedLeadTransition()`.
**What to trace:** Called by `src/app/api/leads/route.ts`, `src/app/api/leads/[id]/status/route.ts`, and `src/app/api/leads/[id]/convert/route.ts`; calls `src/lib/permissions/assignment.ts`, `src/services/pipelineService.ts`, `src/repositories/leadRepository.ts`, `src/repositories/contactRepository.ts`, and `src/services/auditService.ts`.
**What a junior would likely miss:** Conversion is not “update lead, then maybe create contact”; it is a transactional state workflow.

## Step 8 — src/repositories/leadRepository.ts
**Why read this:** It shows what tenant-scoped persistence looks like once the service layer hands off the work.
**What to look for:** `withTenantScope()` on reads and the separate history write methods.
**What to trace:** Called by `src/services/leadService.ts`; calls Prisma via `src/lib/db/prisma.ts` through the injected db client.
**What a junior would likely miss:** History rows are load-bearing operational data, not optional nice-to-haves.

## Step 9 — src/services/organizationService.ts
**Why read this:** It demonstrates cross-entity workflows outside the CRM record core, especially org bootstrap and membership admin.
**What to look for:** `createOrganization()`, `inviteUser()`, and the “last active admin” guard in `updateMembership()`.
**What to trace:** Called by `src/app/api/platform/organizations/route.ts`, `src/app/api/org/me/route.ts`, and `src/app/api/org/invitations/route.ts`; calls multiple repositories, `src/services/pipelineService.ts`, `src/repositories/asyncJobRepository.ts`, and `src/services/auditService.ts`.
**What a junior would likely miss:** Membership changes are a security workflow, not just CRUD.

## Step 10 — src/services/dealService.ts
**Why read this:** It shows how pipeline-stage transitions become durable operational state.
**What to look for:** `createDealInTransaction()` and `moveDealStage()`.
**What to trace:** Called by `src/app/api/deals/route.ts`, `src/app/api/deals/[id]/stage/route.ts`, and indirectly by `src/services/leadService.ts`; calls `src/services/pipelineService.ts`, `src/repositories/dealRepository.ts`, `src/repositories/assignmentHistoryRepository.ts`, and `src/services/auditService.ts`.
**What a junior would likely miss:** Stage change is not just a column update because status and history must move with it.

## Step 11 — src/services/exportService.ts
**Why read this:** It is the cleanest example of synchronous request -> async job handoff in the app.
**What to look for:** `requestExport()` writing both an `ExportJob` row and an `AsyncJob` row.
**What to trace:** Called by `src/app/api/exports/route.ts`; calls `src/repositories/exportJobRepository.ts`, `src/repositories/asyncJobRepository.ts`, and `src/services/auditService.ts`.
**What a junior would likely miss:** Returning a file immediately is tempting but fragile once datasets grow.

## Step 12 — src/services/jobService.ts
**Why read this:** It turns the async job design from “future architecture” into real code you can step through.
**What to look for:** `processDueJobs()` switching on `AsyncJobType` and updating job state transitions.
**What to trace:** Called by `src/app/api/jobs/process-due/route.ts`; calls `src/repositories/asyncJobRepository.ts`, `src/repositories/exportJobRepository.ts`, `src/repositories/contactRepository.ts`, and `papaparse`.
**What a junior would likely miss:** Background work still needs state transitions, retries, and job records; it is not just a deferred function call.
**Correction (verified):** this runner records state transitions, but it does **not** retry. `listDue()` selects only `QUEUED` jobs (`src/repositories/asyncJobRepository.ts:15-23`), and a failure sets `FAILED` (`src/services/jobService.ts:118-125`), so a failed job is never picked up again. There is also no atomic claim (`jobService.ts:24-28`), so two concurrent runs can process the same job.

## Step 13 — src/lib/permissions/assignment.ts
**Why read this:** It is the second authorization layer, after the route permission, and the one most reviewers skip.
**What to look for:** `targetMembershipId` defaults to the caller (line 18); assigning to anyone else needs `leads.assign` (lines 20-26), even for contacts, deals and activities; the target must be in the same tenant (line 28).
**What to trace:** Called by `leadService.createLead` (`leadService.ts:97`), `contactService.createContact` (`contactService.ts:66`), `createDealInTransaction` (`dealService.ts:123`), `activityService.createActivity` (`activityService.ts:52`).
**What a junior would likely miss:** It does not check the target membership's *status*, so `DISABLED` members can still be given work.

## Step 14 — src/lib/http/responses.ts
**Why read this:** Every route's error contract lives here.
**What to look for:** `errorResponse()` maps `ZodError` → 422 and `AppError` → its status, and turns everything else into an opaque 500 (lines 23-59).
**What to trace:** `route()` (lines 61-68) wraps every handler in `src/app/api`.
**What a junior would likely miss:** Prisma unique and foreign-key violations fall into the 500 branch, and the original error is not logged.

## Step 15 — prisma/seed.ts
**Why read this:** The demo data is what you will click through, and it contains one state the services would never create.
**What to look for:** Contact Casey is linked to lead B as `sourceLeadId` (lines 232-241) while lead B stays `WORKING` (line 208).
**What to trace:** `leadService.convertLead()`'s `convertedContact` check (`leadService.ts:221-223`).
**What a junior would likely miss:** Converting "Taylor Singh" in the demo will fail with `409 lead_already_converted`. That comes from the data, not a code bug in conversion.

---

## Line anchors for steps 1-12

Read these alongside the steps above. Each was checked against the file.

| Step | File | Key lines |
| --- | --- | --- |
| 1 | `src/app/api/leads/route.ts` | GET 15-22, POST 24-31; guard before parse at 26-28 |
| 2 | `src/lib/middleware/withAuth.ts` | `requireAuthenticatedRequest` 17-34, `requirePlatformAdminRequest` 36-44 |
| 3 | `src/lib/auth/session.ts` | sign 22-32, cookie 34-45, verify 61-69, reload 75-92, active check 95-97 |
| 4 | `src/lib/middleware/withTenantGuard.ts` | 13-30 |
| 5 | `src/lib/permissions/policy.ts` | permissions 11-33, role map 39-85, assert 95-103 |
| 6 | `src/lib/db/tenantContext.ts` | `requireTenantContext` 12-22, `withTenantScope` 24-29, `assertSameTenant` 31-36 (unused) |
| 7 | `src/services/leadService.ts` | table 19-26, assert 54-62, create 95-160, transition 162-199, convert 201-291 |
| 8 | `src/repositories/leadRepository.ts` | list 13-26, findById 53-72, update 74-82, history 84-95 |
| 9 | `src/services/organizationService.ts` | createOrganization 56-108, workspace 110-147, invite 149-189, updateMembership 191-236 |
| 10 | `src/services/dealService.ts` | moveDealStage 71-119, createDealInTransaction 122-185 |
| 11 | `src/services/exportService.ts` | requestExport 26-60 |
| 12 | `src/services/jobService.ts` | processDueJobs 17-129; export branch 33-44; import branch 45-104 |

Step 2 says withAuth is "called by nearly every file in `src/app/api/...`": precisely, 27 of the 29 handlers. The exceptions are `demo-login` and `logout`. Step 9's "called by" list should also include `src/app/api/org/users/[membershipId]/route.ts` (`updateMembership`).

---

## Exercise ladder (Goal + Check)

Work top to bottom. Every **Check** names the lines that prove the answer. Exercises marked **[RUN]** were actually executed for these docs as pure-logic copies under `node --test` (see "Checks that were run" below). The rest are code-reading checks, or need a database and were *not* run.

### A. Tenant isolation

- **A1. Goal:** show that a caller cannot override the tenant in a scoped query. **Check:** `withTenantScope` spreads `where` first and writes `organizationId` last (`tenantContext.ts:25-28`). **[RUN]** C1: passing `organizationId: "org_B"` with `tenantId: "org_A"` yields `org_A`. Pass.
- **A2. Goal:** prove a wrong-tenant lead id cannot be updated. **Check:** `leadRepository.update` uses `updateMany` with the scoped `where` (`leadRepository.ts:75-79`), so it matches 0 rows; then `findById` returns `null`. But note that `transitionStatus` already 404s earlier at `leadService.ts:164-168`.
- **A3. Goal:** find every write path that stores a client-supplied foreign ID without a tenant check. **Check:** compare your list with `leadService.ts:115`, `contactService.ts:78-79`, `dealService.ts:145-147` and `activityService.ts:64-67`. **[RUN]** C1b demonstrates the mechanism: stamping `organizationId` leaves `dealId` untouched. Pass, which confirms the gap.
- **A4. Goal:** explain how the gap in A3 becomes a *read* leak. **Check:** `activityRepository.list` includes `lead`, `contact`, `deal`, `company` (`activityRepository.ts:16-22`) and only scopes the activity row (line 15). Not run (needs Postgres).
- **A5. Goal:** write the fix. **Check:** your fix should load each referenced row with `findFirst({ where: withTenantScope(ctx, { id }) })` inside the same `tx`, or call the existing but unused `assertSameTenant()` (`tenantContext.ts:31-36`) on the loaded row's `organizationId`.

### B. Authorization

- **B1. Goal:** list each role's permission count without opening the file twice. **Check:** `policy.ts:39-85`. **[RUN]** C3: admin 21, manager 17, rep 14, read-only 7. Pass.
- **B2. Goal:** find a route that hands a `SALES_REP` data that `org.users.read` is supposed to gate. **Check:** `src/app/api/org/me/route.ts:16` passes no permission; `organizationService.ts:137-143` returns `user` rows. **[RUN]** C3b confirms the rep lacks `org.users.read` and `audit_log.read`. Pass.
- **B3. Goal:** find the permissions that exist but are enforced nowhere. **Check:** search `src/` for each `ORG_PERMISSIONS` key. Expected: `ORG_SETTINGS_MANAGE`, `ORG_ROLES_MANAGE`, `PIPELINES_MANAGE`, `AUDIT_LOG_READ`.
- **B4. Goal:** predict what happens when a rep converts a manager-owned lead with `createDeal: true`. **Check:** `leadService.ts:265` → `dealService.ts:123` → `assignment.ts:20-26`. **[RUN]** C4d: `permission_denied`. Pass.
- **B5. Goal:** find a way to leave an org with zero active admins. **Check:** `organizationService.ts:198-201` plus `membershipRepository.ts:31-38`. **[RUN]** C5b: `status: "INVITED"` does not trigger the guard. Pass, which confirms the gap.

### C. Workflow rules

- **C1. Goal:** draw the lead state machine and mark terminal states. **Check:** `leadService.ts:19-26`. **[RUN]** C2c: all 6 states reachable from `NEW`; `CONVERTED` and `ARCHIVED` have no exits. Pass.
- **C2. Goal:** find the two places that disagree about when a lead may become `CONVERTED`. **Check:** table line 21 vs `convertLead` line 226. **[RUN]** C2 and C2b. Pass.
- **C3. Goal:** decide which deal-stage moves the server rejects. **Check:** `dealService.ts:73-84`: only unknown deal, unknown or other-tenant stage, and other-pipeline stage. Same-stage and reopen moves are accepted.

### D. Validation boundary

- **D1. Goal:** find a query parameter whose parsing inverts the caller's intent. **Check:** `activitySchemas.ts:32`. **[RUN]** C6: `"false"` → `true`, `"0"` → `true`, `""` → `false`. Pass.
- **D2. Goal:** confirm whether the import endpoint limits payload size. **Check:** `exportSchemas.ts:21`. **[RUN]** C7: 5,000,000 characters accepted. Pass. (Next.js may still apply its own body limit; that was not tested.)
- **D3. Goal:** confirm a deal value of 0 cannot sneak through conversion. **Check:** `leadSchemas.ts:47` uses `.positive()`. **[RUN]** C8. Pass.

### E. Background jobs

- **E1. Goal:** explain why two admins clicking "process jobs" at once can double-import. **Check:** `asyncJobRepository.ts:15-23` reads, then `jobService.ts:24-28` updates without a status condition. **[RUN]** C10 is an in-memory *model* of that read-then-write shape, not the real Prisma code: both workers processed `j1`. Pass.
- **E2. Goal:** list what an imported contact is missing compared to one made through `POST /api/contacts`. **Check:** `jobService.ts:83-90` vs `contactService.ts:69-92`: no `status` (falls back to the schema default), no `tags`, no audit row, no owner-permission check, no transaction.

---

## Checks that were run

Script: one scratch `node --test` file (outside the repo, not committed) holding verbatim copies of the pure logic cited above. Zod checks used an already-installed zod 3.25.76 copy, read-only. Nothing was installed. **Result: 19 tests, 19 pass, 0 fail.** IDs C1–C10 are referenced throughout these docs and listed in `docs/learning/testing-rationale.md`.

Not run: the repo's own Vitest suite (no `node_modules` present), `next build`, the seed, and anything touching PostgreSQL. Claims about database behaviour (unique-key errors, FK acceptance, `include` leaks) come from reading `prisma/schema.prisma` and the repository code.

## Honesty cap on this expansion

These docs were expanded only as far as the source supports. The app is small (20 route files, 13 services, 15 repositories, 4 single-assertion tests), and the original docs were already about 5,400 words. Measured with `wc -w` across all ten docs, the total grew about 3.3x (5,422 → roughly 17,700 words), not the 5–7x target. Going further would have meant generic textbook material or repeating the same line references, so it stops here.
