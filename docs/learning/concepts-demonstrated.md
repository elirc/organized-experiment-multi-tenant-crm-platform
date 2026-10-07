# Concepts Demonstrated

## Tenant scoping
Where to look: `src/lib/db/tenantContext.ts` — `withTenantScope()` injects `organizationId` into repository queries. Also see `src/repositories/leadRepository.ts` and `src/repositories/dealRepository.ts`.
Risk if wrong: A missing tenant filter leaks customer data without throwing an error.

## RBAC
Where to look: `src/lib/permissions/policy.ts` — `ORG_PERMISSIONS`, `rolePermissions`, and `assertOrgPermission()`. See the call site in `src/lib/middleware/withTenantGuard.ts`.
Risk if wrong: Routes will look protected in the UI while remaining callable through direct API requests.

## Service layer
Where to look: `src/services/leadService.ts` — `createLead()`, `transitionStatus()`, and `convertLead()`.
Risk if wrong: Route handlers grow fat, transaction boundaries blur, and multi-entity workflows become inconsistent.

## Repository pattern
Where to look: `src/repositories/leadRepository.ts` and `src/repositories/dealRepository.ts`.
Risk if wrong: Query logic gets duplicated across services and tenant scope becomes impossible to audit.

## Zod validation boundary
Where to look: `src/lib/validation/leadSchemas.ts` and `src/app/api/leads/route.ts`.
Risk if wrong: Invalid input reaches services and database code, where errors become less predictable and less user-safe.

## Session/auth flow
Where to look: `src/lib/auth/session.ts` — `getOptionalSession()`, plus `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`.
Risk if wrong: Stale membership or disabled users could keep acting through old cookies.

## Status machine / state transition
Where to look: `src/services/leadService.ts` — `allowedLeadTransitions` and `assertAllowedLeadTransition()`.
Risk if wrong: Reporting and workflow automation will assume impossible lead states are legitimate.

## Audit logging
Where to look: `src/services/auditService.ts` — `logOrgEvent()` and `logPlatformEvent()`. Review call sites in `src/services/organizationService.ts` and `src/services/leadService.ts`.
Risk if wrong: Support and security teams lose the action trail needed to investigate tenant changes.

## Background job design
Where to look: `src/services/exportService.ts` — `requestExport()` and `src/services/jobService.ts` — `processDueJobs()`.
Risk if wrong: Large exports and imports will block request threads or disappear without retryable state.

## Assignment authorization
Where to look: `src/lib/permissions/assignment.ts` — `resolveAssignableMembership()`.
Risk if wrong: Sales reps could assign work to peers or managers through direct API calls.

## Membership-based multi-tenancy
Where to look: `prisma/schema.prisma` — `model User` plus `model Membership`, and `src/lib/auth/session.ts` where both are hydrated.
Risk if wrong: Role and tenant identity get collapsed into one row and future multi-org support becomes painful.

## Concurrency risk
Where to look: `src/services/organizationService.ts` — `updateMembership()`.
Risk if wrong: The “last active admin” guard is correct for most cases, but without row-level locking two simultaneous demotions could still race. A senior engineer would consider a stronger transaction or database constraint if this were revenue-critical.
Verified precision: the race is worse than "without row-level locking", because there is no transaction at all around find → count → update → audit (`src/services/organizationService.ts:191-236`). And the guard is not "correct for most cases" in one specific case: `status: "INVITED"` bypasses it (lines 198-201; check C5b).

---

# Each concept as this code implements it

The sections above name where to look. This section says exactly what the code does at those lines, where it stops short, and gives a **Check** you can perform. "[RUN]" marks checks that were executed as scratch `node --test` copies (19/19 pass; details in `docs/learning/testing-rationale.md`).

## Tenant scoping, precisely

- **Mechanism:** an object spread with `organizationId` written last (`src/lib/db/tenantContext.ts:24-29`). Reads use it in `where`; creates stamp `organizationId: ctx.tenantId` after spreading `data` (for example `src/repositories/leadRepository.ts:39-43`); updates use `updateMany` with the scoped `where`, then re-read (`leadRepository.ts:74-82`, `dealRepository.ts:76-83`).
- **Repositories that use a parameter instead of `ctx`:** membership, pipeline, invitation (`membershipRepository.ts:21-65`, `pipelineRepository.ts:19-72`, `invitationRepository.ts:16-21`). Equivalent in effect, but a reviewer has to check each call site passes `ctx.tenantId`. They all do (for example `src/app/api/org/users/route.ts:19`, `src/app/api/pipelines/route.ts:19`).
- **Where it stops:** relations. Neither the schema (single-column FKs, `prisma/schema.prisma:461-464` and others) nor the services check that `leadId`/`contactId`/`dealId`/`companyId`/`primaryContactId`/`sourceLeadId` belong to the caller's tenant. **Check:** A3 in the guided reading path. [RUN] C1, C1b.

## RBAC, precisely

- **Mechanism:** a static `Record<MembershipRole, OrgPermission[]>` (`src/lib/permissions/policy.ts:39-85`) and an `includes()` lookup (lines 91-93). One permission per route, chosen at the route (see the table in `docs/architecture/auth-and-tenant-isolation.md`).
- **What it does not model:** ownership. A `SALES_REP` with `leads.write` can change the status of *any* lead in the org, including leads owned by others (`leadService.ts:162-199` never compares `lead.ownerMembershipId` to the caller). Whether that is intended is not stated anywhere in the code.
- **Dead permissions:** `org.settings.manage`, `org.roles.manage`, `pipelines.manage`, `audit_log.read` are granted but never required.
- **Bypass:** `/api/org/me` requires no permission and returns data that `org.users.read` / `audit_log.read` gate elsewhere (`src/app/api/org/me/route.ts:16`; `organizationService.ts:110-147`). **Check:** [RUN] C3, C3b.

## Service layer, precisely

- Every multi-write service method opens `prisma.$transaction` and passes `tx` down: `createLead` (`leadService.ts:96`), `transitionStatus` (163), `convertLead` (214), `createDeal` (`dealService.ts:68`), `moveDealStage` (72), `createContact` (`contactService.ts:65`), `createActivity` (`activityService.ts:51`), `requestExport` (`exportService.ts:27`), `requestContactImport` (`importService.ts:20`), `createSavedView` (`savedViewService.ts:29`), `createOrganization` (`organizationService.ts:57`), `inviteUser` (156).
- **Exceptions:** `updateMembership` (`organizationService.ts:191-236`) and `jobService.processDueJobs` (`jobService.ts:17-129`) use the root client throughout.
- `createDealInTransaction` is exported separately (`dealService.ts:122`) so conversion can reuse it inside its own transaction (`leadService.ts:261`). That is the cleanest example in the repo of "compose services by passing the transaction client".

## Repository pattern, precisely

- Repositories take `(ctx, db, …)` or `(db, organizationId, …)` where `db: DbClient = PrismaClient | Prisma.TransactionClient` (`src/types/db.ts:3`). That type is what lets the same method run inside or outside a transaction.
- **Leaks in the pattern:** some services and routes call Prisma directly instead of a repository: `organizationService.ts:114-127` (pipelines, audit log), `reportingService.ts:27-72` (all aggregates), `jobService.ts:52-54`, `93-101` (import jobs), and `authService.ts:15-35` (user + memberships). Each one carries its own `organizationId` filter, so they are scoped, but the "only repositories touch Prisma" rule is not absolute.
- **Unused repository methods:** `contactRepository.findById`, `exportJobRepository.findById`, `activityRepository.countOverdue`, `auditRepository.listByOrganization`.

## Zod validation boundary, precisely

- Body schemas run after the guard (for example `src/app/api/leads/route.ts:26-28`). Query strings are parsed with `Object.fromEntries(request.nextUrl.searchParams.entries())` (for example `leads/route.ts:19`), so repeated parameters collapse to the last value.
- `z.coerce` is used for numbers and one boolean. The boolean is wrong for `"false"` (`activitySchemas.ts:32`). [RUN] C6.
- Cross-field rules use `.refine()`: activity anchor (`activitySchemas.ts:26-28`), conversion deal fields (`leadSchemas.ts:51-53`), membership patch (`orgSchemas.ts:46-48`). [RUN] C8.
- Free-form JSON is accepted as `z.record(z.any())` for saved-view `filters`/`sort` and export `filtersSnapshot` (`savedViewSchemas.ts:15-16`, `exportSchemas.ts:14`). No size or shape limit.
- Unused schema: `updateMembershipSchema` (`orgSchemas.ts:30-38`); the route uses `updateMembershipBodySchema`.

## Session/auth flow, precisely

- Stateless HS256 JWT, 7-day expiry, `httpOnly` + `SameSite=Lax` cookie (`src/lib/auth/session.ts:22-45`).
- Every request reloads user, membership and org from the database (`session.ts:75-92`), so disabling a user, a membership or an org takes effect on the next request. That is the practical revocation mechanism, since logout only deletes the cookie client-side.
- Identity proof is **only** "knows a seeded email" (`src/services/authService.ts:14-39`; [RUN] C9). The flow is a demo, but nothing restricts it to development.

## Status machine, precisely

- Lead: a transition table (`leadService.ts:19-26`) enforced by `assertAllowedLeadTransition` (54-62) in `transitionStatus` only. `convertLead` has its own rule (226) that disagrees with the table. [RUN] C2, C2b, C2c.
- Deal: no table. Status is *derived* from the target stage's `isClosed`/`isWon` (`dealService.ts:86-90`, `134`), and any same-pipeline stage move is legal, including reopening a won deal.
- Async job: `QUEUED → RUNNING → SUCCEEDED | FAILED` (`jobService.ts:24-28`, `112-125`), with no transition back to `QUEUED`.

## Audit logging, precisely

- `logOrgEvent` records `organizationId`, `actorUserId` and `actorMembershipId` (`src/services/auditService.ts:32-44`); `logPlatformEvent` records only `actorUserId` (21-30).
- Written inside the same transaction as the change in every service except `updateMembership` (root client, `organizationService.ts:222`).
- **Not audited:** CSV-imported contacts, export completion, job failures, logins and logouts.
- Only one reader exists: the last 10 entries in `/api/org/me` (`organizationService.ts:123-127`). There is no audit-log endpoint, even though `audit_log.read` is defined.

## Background job design, precisely

- Request path writes a domain job row (`ExportJob`/`ImportJob`) and an `AsyncJob` in one transaction (`exportService.ts:27-59`, `importService.ts:20-50`). That part is solid: the request either queues both or neither.
- Worker path (`jobService.ts`) is a demo: in-process, triggered by an HTTP call, cross-tenant, non-atomic, no retries, no backoff, no dead-letter. [RUN] C10 (model).

## Assignment authorization, precisely

- Implemented once (`src/lib/permissions/assignment.ts:13-35`) and called from all four create paths.
- Not called by conversion's contact create (`leadService.ts:239` copies the lead owner directly) or by CSV import (`jobService.ts:88`). The deal branch of conversion *does* call it, which leads to the rep-conversion `403` (check C4d).
- No status check on the target; no reassignment endpoint exists to protect. [RUN] C4–C4d.

## Membership-based multi-tenancy, precisely

- `User` (global, `schema.prisma:200-213`) + `Membership` (per org, 215-249) + `platformRole` on `User` for the control plane.
- One active org per session, chosen at login (`authService.ts:41-43`) and pinned in the token (`session.ts:24`). No endpoint switches orgs.

## Concurrency, every place it matters

| Place | Pattern | Consequence | Lines |
| --- | --- | --- | --- |
| Last-admin guard | count then update, no transaction | two demotions can both pass | `organizationService.ts:202`, `213` |
| Invitation duplicate check | list then insert, outside the transaction | duplicate pending invite hits unique key → 500 | `organizationService.ts:150-157` |
| Lead conversion | `convertedContact` check then insert | second concurrent convert hits `sourceLeadId @unique` → 500, rolled back | `leadService.ts:221`, `233`; `schema.prisma:381` |
| Default pipeline provisioning | find then create | duplicate caught by `@@unique([organizationId, key])` | `pipelineService.ts:24-36`; `schema.prisma:283` |
| Job runner | read due jobs then update by id | same job processed twice | `jobService.ts:18-28` |
| Deal stage move | read deal then `updateMany` | last writer wins; history may record a `fromStageId` that was already stale | `dealService.ts:73`, `92-104` |
