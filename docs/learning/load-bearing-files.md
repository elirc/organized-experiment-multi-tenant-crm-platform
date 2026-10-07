# Load-Bearing Files

## src/lib/auth/session.ts
- What it does: Signs cookies and reloads the authenticated user plus active membership.
- What calls it: `src/lib/middleware/withAuth.ts` (`getOptionalSession`, line 18), `src/services/authService.ts` (`setSessionCookie`, line 49), `src/app/api/auth/logout/route.ts` (`clearSessionCookie`, line 12). **Correction:** `src/app/api/auth/demo-login/route.ts` does not import `session.ts`; it reaches it through `authService.demoLogin()`.
- Key lines: secret 18-20, sign 22-32 (7-day expiry at 30), cookie flags 38-44, verify 61-69, reload 75-92 (membership by id has no status filter at 78-82), user-active check 95-97.
- What it calls: `src/lib/db/prisma.ts`, `src/lib/env.ts`, `jose`
- What would break or become insecure if this file were wrong: Forged or stale membership state could bypass downstream auth assumptions.
- What a junior engineer would likely miswrite here: Trusting the token payload without reloading membership and organization status.

## src/lib/middleware/withTenantGuard.ts
- What it does: Enforces active org membership and org-scoped permission checks.
- What calls it: Org route handlers such as `src/app/api/leads/route.ts`, `src/app/api/org/invitations/route.ts`, `src/app/api/deals/route.ts`
- What it calls: `src/lib/db/tenantContext.ts`, `src/lib/permissions/policy.ts`
- What would break or become insecure if this file were wrong: Users could hit org data routes without the right tenant or role.
- What a junior engineer would likely miswrite here: Treating “logged in” as equivalent to “authorized for this org.”

## src/lib/db/tenantContext.ts
- What it does: Makes `organizationId` injection explicit and reusable.
- What calls it: Repository files such as `src/repositories/leadRepository.ts`, `src/repositories/contactRepository.ts`, `src/repositories/dealRepository.ts` (`withTenantScope`), and `src/lib/middleware/withTenantGuard.ts:14` (`requireTenantContext`)
- What it calls: `src/lib/http/errors.ts`
- What would break or become insecure if this file were wrong: Cross-tenant data leakage would become silent and hard to spot.
- What a junior engineer would likely miswrite here: Making tenant scoping optional for “special cases.”
- Verified detail: `withTenantScope` (lines 24-29) cannot be overridden by the caller because `organizationId` is written after the spread (check C1, run, pass). `assertSameTenant` (lines 31-36) is the helper that would close the foreign-key gap, and it has **no callers** anywhere in `src/`.

## src/lib/permissions/policy.ts
- What it does: Maps org roles to explicit permission strings and throws on denied access.
- What calls it: `src/lib/middleware/withTenantGuard.ts`, `src/lib/permissions/assignment.ts`
- What it calls: `src/lib/http/errors.ts`
- What would break or become insecure if this file were wrong: Whole endpoint families would shift from least privilege to overbroad access.
- What a junior engineer would likely miswrite here: Collapsing roles directly into `if role === admin` checks all over the app.

## src/services/organizationService.ts
- What it does: Owns org bootstrap, invitation creation, membership updates, and workspace bootstrap reads.
- What calls it: `src/app/api/platform/organizations/route.ts`, `src/app/api/org/me/route.ts`, `src/app/api/org/invitations/route.ts`, `src/app/api/org/users/[membershipId]/route.ts`
- What it calls: `src/repositories/organizationRepository.ts`, `src/repositories/membershipRepository.ts`, `src/repositories/invitationRepository.ts`, `src/repositories/asyncJobRepository.ts`, `src/services/pipelineService.ts`, `src/services/auditService.ts`
- What would break or become insecure if this file were wrong: Tenant admin workflows would become partial, unaudited, or unrecoverable.
- What a junior engineer would likely miswrite here: Removing the “last admin” guard because it feels like an edge case.

## src/services/leadService.ts
- What it does: Owns lead creation, status transitions, conversion, assignment history, and audit events.
- What calls it: `src/app/api/leads/route.ts`, `src/app/api/leads/[id]/status/route.ts`, `src/app/api/leads/[id]/convert/route.ts`
- What it calls: `src/lib/permissions/assignment.ts`, `src/services/pipelineService.ts`, `src/repositories/leadRepository.ts`, `src/repositories/contactRepository.ts`, `src/services/dealService.ts`, `src/services/auditService.ts`
- What would break or become insecure if this file were wrong: Lead state, conversion, and ownership would drift from reporting and timeline history.
- What a junior engineer would likely miswrite here: Doing conversion outside a transaction or allowing illegal status jumps.

## src/services/dealService.ts
- What it does: Owns deal creation and stage transitions with status derivation and history.
- What calls it: `src/app/api/deals/route.ts`, `src/app/api/deals/[id]/stage/route.ts`, `src/services/leadService.ts`
- What it calls: `src/services/pipelineService.ts`, `src/repositories/dealRepository.ts`, `src/repositories/assignmentHistoryRepository.ts`, `src/services/auditService.ts`
- What would break or become insecure if this file were wrong: Pipeline views and won/lost reporting would silently diverge from deal state.
- What a junior engineer would likely miswrite here: Accepting a stage id from another pipeline or forgetting to update `closedAt`.

## src/repositories/leadRepository.ts
- What it does: Owns lead persistence with tenant filters and related includes.
- What calls it: `src/services/leadService.ts`
- What it calls: Prisma via the injected db client and `src/lib/db/tenantContext.ts`
- What would break or become insecure if this file were wrong: Tenant leaks and broken lead timelines.
- What a junior engineer would likely miswrite here: Filtering `findById()` by `id` only.

## src/services/exportService.ts
- What it does: Converts export requests into durable jobs plus async work.
- What calls it: `src/app/api/exports/route.ts`
- What it calls: `src/repositories/exportJobRepository.ts`, `src/repositories/savedViewRepository.ts`, `src/repositories/asyncJobRepository.ts`, `src/services/auditService.ts`
- What would break or become insecure if this file were wrong: Large exports would turn into synchronous timeouts or unaudited background work.
- What a junior engineer would likely miswrite here: Generating CSV inline during the API request instead of persisting a job.

## src/services/jobService.ts
- What it does: Processes queued async jobs for exports and contact CSV imports.
- What calls it: `src/app/api/jobs/process-due/route.ts`
- What it calls: `src/repositories/asyncJobRepository.ts`, `src/repositories/exportJobRepository.ts`, `src/repositories/contactRepository.ts`, `papaparse`
- What would break or become insecure if this file were wrong: Jobs would get stuck, repeat forever, or apply incorrect imports without state visibility.
- What a junior engineer would likely miswrite here: Treating job completion as a boolean instead of a lifecycle with `QUEUED` → `RUNNING` → `SUCCEEDED`/`FAILED`.
- What this file actually gets wrong today (verified): it has the lifecycle, but no atomic claim (lines 24-28 update by id after a separate read at line 18), no retry of `FAILED` jobs, a forged `ORGANIZATION_ADMIN` context for imports (lines 57-76), per-row inserts outside a transaction with no audit rows (lines 78-91), and an export branch that generates nothing (lines 33-44). It also reads `ImportJob` by bare id (lines 52-54); the id comes from the job payload the server wrote, so this is not client-controlled, but it is the one place a tenant-owned row is read without a tenant filter.

---

## Additional load-bearing files (not in the original list)

## src/lib/permissions/assignment.ts
- What it does: Decides who may own a new lead, contact, deal or activity (lines 13-35).
- What calls it: `leadService.ts:97`, `contactService.ts:66`, `dealService.ts:123`, `activityService.ts:52`.
- What it calls: `hasOrgPermission` (`policy.ts:91-93`), `membershipRepository.findById` (`membershipRepository.ts:41-53`).
- What would break or become insecure if this file were wrong: Reps could hand work to peers, or worse, to members of another org.
- What a junior engineer would likely miswrite here: Looking up the target membership by id alone. This file does scope by tenant (line 28). What it misses is the target's status: `DISABLED`/`INVITED` members are accepted (check C4c, run, pass). It also uses `leads.assign` for every entity type, so there is no separate "assign deals" permission.

## src/lib/http/responses.ts
- What it does: Defines the `{ data }` / `{ error }` envelope and maps thrown values to status codes (lines 11-68).
- What calls it: all 29 route handlers through `route()`; `created()` for 201s.
- What it calls: `NextResponse`, `ZodError`, `AppError`.
- What would break or become insecure if this file were wrong: Clients would see inconsistent error shapes, and internal error messages could leak.
- What a junior engineer would likely miswrite here: Returning `error.message` for every exception. This file correctly hides unknown errors behind `internal_server_error` (lines 50-58). The trade-off is that Prisma constraint violations (duplicate slug, duplicate pending invitation, duplicate saved-view name) also become opaque 500s, and nothing is logged.

## src/repositories/membershipRepository.ts
- What it does: All membership reads and writes, each with an explicit `organizationId` (lines 21-65).
- What calls it: `assignment.ts`, `organizationService.ts`, `reportingService.ts:73`, `src/app/api/org/users/route.ts:19`.
- What it calls: Prisma only.
- What would break or become insecure if this file were wrong: An admin of org A could edit or read memberships in org B through `PATCH /api/org/users/[membershipId]`.
- What a junior engineer would likely miswrite here: `update({ where: { id } })`. This file uses `updateMany` with `id` and `organizationId` (lines 56-62), then re-reads scoped (line 64).

## src/services/pipelineService.ts
- What it does: Provisions the default 6-stage pipeline (lines 13-48) and resolves pipelines and stages by tenant (lines 50-78).
- What calls it: `organizationService.createOrganization` (line 89), `prisma/seed.ts:159-160`, lead and deal services.
- What it calls: `pipelineRepository`.
- What would break or become insecure if this file were wrong: Leads and deals could be placed in another tenant's stages, and board metrics would mix tenants.
- What a junior engineer would likely miswrite here: Checking that a stage exists without checking its tenant. `findStage` filters on `organizationId` and `active` (`pipelineRepository.ts:60-72`). Provisioning is idempotent by checking `findDefault` first (lines 24-29). That is a read-then-write check, not a constraint, though `@@unique([organizationId, key])` (`schema.prisma:283`) would catch a concurrent duplicate.

## src/services/organizationService.ts — verified gaps to add to the entry above
- `updateMembership` is not transactional (lines 191-236) and the last-admin guard ignores `status: "INVITED"` (lines 198-201; check C5b, run, pass).
- `inviteUser` checks existing memberships outside its transaction (lines 150-154) and does not check pending invitations, so a duplicate pending invite hits `@@unique([organizationId, email, status])` (`schema.prisma:265`) and returns a generic 500.
- `getCurrentOrganizationWorkspace` returns member user rows and the last 10 audit entries to every role (lines 110-147), because `/api/org/me` passes no permission.

## How to verify an entry yourself

- **Goal:** confirm a "What calls it" list. **Check:** search the identifier across `src/` and `prisma/`; count call sites, not imports.
- **Goal:** confirm a claimed protection. **Check:** find the exact line that throws or filters. If you cannot point at a line, treat the protection as absent. That rule found every correction on this page.
