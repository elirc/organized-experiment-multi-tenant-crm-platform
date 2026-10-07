# Auth And Tenant Isolation

Auth flow:

- Session signing lives in `src/lib/auth/session.ts` in `signSessionToken()` and `setSessionCookie()`. The cookie name is `atlas_session`.
- Session hydration also lives in `src/lib/auth/session.ts` in `getOptionalSession()`. That function verifies the signed token, reloads the `User`, and reloads the active `Membership` with `organization`.
- Route handlers start auth resolution with `src/lib/middleware/withAuth.ts` in `requireAuthenticatedRequest()`. That function turns the hydrated session into a `RequestContext` with `tenantId`.
- Platform-only routes call `requirePlatformAdminRequest()` in `src/lib/middleware/withAuth.ts`. Example: `src/app/api/platform/organizations/route.ts`.

Tenant scoping enforcement:

- Org-only routes call `requireOrgRequest()` in `src/lib/middleware/withTenantGuard.ts`. This is where membership status, org availability, and org-scoped permission checks are enforced before service code runs.
- `requireOrgRequest()` delegates to `requireTenantContext()` in `src/lib/db/tenantContext.ts`. If the session carries no membership at all (`src/lib/db/tenantContext.ts:12-15`), it fails with `403 tenant_scope_required` before any repository query can run. The *active* status check is not in `tenantContext.ts`; it is the next statement in `requireOrgRequest()` (`src/lib/middleware/withTenantGuard.ts:17-19`).
- Repository query scoping happens in `withTenantScope()` in `src/lib/db/tenantContext.ts`. Example call sites:
  `src/repositories/leadRepository.ts`
  `src/repositories/contactRepository.ts`
  `src/repositories/dealRepository.ts`
  `src/repositories/activityRepository.ts`
  `src/repositories/savedViewRepository.ts`
  `src/repositories/exportJobRepository.ts`
  `src/repositories/importJobRepository.ts`
- The important review point is that the repository layer, not the React UI, injects `organizationId`.
- **Correction (verified against the code):** that injection protects the *row being read or written*. It does **not** validate foreign-key IDs that a caller passes inside the data (for example `dealId`, `contactId`, `companyId`, `primaryContactId`, `sourceLeadId`). See "Cross-tenant reference audit" below; several write paths accept such IDs without checking their tenant.

RBAC enforcement:

- Org permission definitions live in `src/lib/permissions/policy.ts` as `ORG_PERMISSIONS`.
- Role-to-permission mapping also lives in `src/lib/permissions/policy.ts` in `rolePermissions`.
- Permission rejection happens in `assertOrgPermission()` in the same file. `requireOrgRequest()` calls it before service logic.
- Assignment-specific authorization lives in `src/lib/permissions/assignment.ts` in `resolveAssignableMembership()`. That is where “can this caller assign work to another member?” is checked server-side.

Where platform and org permissions are separated:

- Platform scope: `src/lib/middleware/withAuth.ts` and `src/app/api/platform/organizations/route.ts`
- Org scope: `src/lib/middleware/withTenantGuard.ts` and all org CRM routes such as `src/app/api/leads/route.ts`
- There is no automatic platform-admin bypass in org CRM services. A user still needs an active org membership for org data routes because `requireOrgRequest()` depends on `ctx.session.membership`.
- Note that the seed gives the seeded platform admin (`platform@atlascrm.dev`) an `ORGANIZATION_ADMIN` membership in Northwind (`prisma/seed.ts:156`), so in the demo data that user *does* reach Northwind org routes, through the membership and not through a bypass.

Where a junior engineer would often get this wrong:

- Trusting session payload claims directly instead of reloading the active membership from the database in `src/lib/auth/session.ts`
- Checking roles in client components instead of `src/lib/permissions/policy.ts`
- Filtering the parent entity by tenant but forgetting child writes like `LeadStatusHistory` or `DealStageHistory` (this codebase *does* stamp both: `src/repositories/leadRepository.ts:84-95`, `src/repositories/dealRepository.ts:85-97`)
- Stamping `organizationId` on the new row but trusting the foreign-key IDs the client sent (this codebase *does* make this mistake; see below)
- Treating assignment fields as harmless metadata instead of authorization boundaries in `src/lib/permissions/assignment.ts`

Senior review hotspots:

- `src/lib/db/tenantContext.ts` because every missing `organizationId` there becomes a silent cross-tenant leak
- `src/lib/auth/session.ts` because stale or forged membership state would undermine every downstream guard
- `src/lib/permissions/policy.ts` because a single extra permission in a role map changes the security model for whole endpoint families
- The `create()` call sites in `src/services/*Service.ts` that pass client-supplied foreign keys straight into repository `create()` (listed below)

---

## Line-level auth trace

Every line number below was read from the file at the commit these docs describe.

### 1. Getting a cookie: `POST /api/auth/demo-login`

| Step | Location | What the code does |
| --- | --- | --- |
| 1 | `src/app/api/auth/demo-login/route.ts:12-17` | No `requireAuthenticatedRequest()`, no environment check. Parses the body and calls `authService.demoLogin()`. |
| 2 | `src/lib/validation/authSchemas.ts:9-13` | Schema is `{ email, organizationId? }`. There is **no password field**; extra keys are stripped. |
| 3 | `src/services/authService.ts:15-35` | Loads the user by lowercased email with only `ACTIVE` memberships in `ACTIVE`/`TRIALING` organizations, oldest first. |
| 4 | `src/services/authService.ts:37-39` | Unknown or disabled user → `401 login_failed` ("No active user was found for that email."). |
| 5 | `src/services/authService.ts:41-47` | If `organizationId` was sent and the user has no active membership there → `404 membership_not_found`. Otherwise picks the requested membership or the oldest one. |
| 6 | `src/services/authService.ts:49-53` → `src/lib/auth/session.ts:34-45` | Signs an HS256 JWT (`session.ts:22-32`, 7-day expiry at line 30) and sets `atlas_session` with `httpOnly`, `sameSite: "lax"`, `secure` only when `NODE_ENV === "production"`, `maxAge` 7 days. |
| 7 | `src/services/authService.ts:55` | `userRepository.updateLastLogin()` runs *after* the cookie is set and outside any transaction. |

What this means in practice: anyone who can reach the server and knows (or guesses) a seeded email can become that user, including the platform admin `platform@atlascrm.dev` (`prisma/seed.ts:105-110`). The emails are also printed in the UI (`src/components/crm/demo-login-card.tsx:14-19`). The file header calls it "local development" (`demo-login/route.ts:3`), but nothing in the code enforces that. The two different error codes (401 vs 404) also tell a caller whether an email exists.

### 2. Reading the cookie on every request: `getOptionalSession()`

| Step | Location | What the code does |
| --- | --- | --- |
| 1 | `src/lib/auth/session.ts:53-57` | No cookie → returns `null` (the caller turns that into 401). |
| 2 | `src/lib/auth/session.ts:61-69` | `jwtVerify` with the `CRM_SESSION_SECRET`; any failure → `401 invalid_session`. If the env var is missing, `getRequiredEnv()` (`src/lib/env.ts:7-15`) throws a plain `Error`, which `route()` turns into a generic `500`. |
| 3 | `src/lib/auth/session.ts:59-66` | Only `sub` and `activeMembershipId` are read from the token. The `activeOrganizationId` claim written at `session.ts:25` is never read back. |
| 4 | `src/lib/auth/session.ts:75-92` | Reloads the user. If the token named a membership, it loads *that* membership through the user relation (so it cannot belong to a different user) **without a status filter** (lines 78-82). If not, it loads one `ACTIVE` membership in an `ACTIVE`/`TRIALING` org (lines 83-90). |
| 5 | `src/lib/auth/session.ts:95-97` | User missing or not `ACTIVE` → `401 user_inactive`. Disabling a `User` therefore revokes all existing cookies on the next request. |
| 6 | `src/lib/auth/session.ts:99-117` | Returns the live role, membership status and organization status from the database. |

Because step 4 has no status filter, a disabled membership is still *returned*; it is rejected one layer later by `requireOrgRequest()` (`withTenantGuard.ts:17-19`). The result is correct, but a user whose cookie points at a now-disabled membership gets `403 inactive_membership` even if they hold another active membership; there is no org-switch route, so they must log in again.

### 3. Turning a session into a context

- `src/lib/middleware/withAuth.ts:17-34`: `requireAuthenticatedRequest()` throws `401 auth_required` on `null` (lines 21-23), re-checks `userStatus` (lines 25-27, redundant with `session.ts:95` but harmless), and returns `{ requestId, session, tenantId }` where `tenantId` is the membership's organization or `null` (line 32).
- `requestId` comes from the caller's `x-request-id` header or a random UUID (`withAuth.ts:13-15`). Nothing in `src/` logs it or returns it, so it is not yet useful for tracing.
- `src/lib/middleware/withAuth.ts:36-44`: `requirePlatformAdminRequest()` adds a `PLATFORM_ADMIN` check (line 39).
- `src/lib/middleware/withTenantGuard.ts:13-30`: `requireOrgRequest()` = membership present (`tenantContext.ts:13`) → membership `ACTIVE` (line 17) → org `ACTIVE`/`TRIALING` (line 21) → optional permission (lines 25-27).

### 4. Logout

`src/app/api/auth/logout/route.ts:10-15` deletes the cookie. The token itself is stateless and stays cryptographically valid until its 7-day expiry; revocation only happens indirectly through the database reload (user status, membership status, org status). The file header says it is "Called by the frontend app shell sign-out action" (`logout/route.ts:3`), but a search of `src/components` and `src/hooks` finds no caller; there is no sign-out button.

## Route inventory: guard and permission per handler

20 route files, 29 exported handlers (counted with `grep "export function (GET|POST|PATCH|PUT|DELETE)"` under `src/app/api`).

| Handler | Guard | Permission | Line |
| --- | --- | --- | --- |
| `POST /api/auth/demo-login` | none | none | `demo-login/route.ts:12` |
| `POST /api/auth/logout` | none | none | `logout/route.ts:10` |
| `GET /api/org/me` | org | **none** | `org/me/route.ts:16` |
| `GET /api/org/users` | org | `org.users.read` | `org/users/route.ts:18` |
| `PATCH /api/org/users/[membershipId]` | org | `org.users.write` | `org/users/[membershipId]/route.ts:18` |
| `GET /api/org/invitations` | org | `org.users.read` | `org/invitations/route.ts:20` |
| `POST /api/org/invitations` | org | `org.users.write` | `org/invitations/route.ts:28` |
| `GET /api/pipelines` | org | `leads.read` | `pipelines/route.ts:18` |
| `GET` / `POST /api/leads` | org | `leads.read` / `leads.write` | `leads/route.ts:18`, `:27` |
| `POST /api/leads/[id]/status` | org | `leads.write` | `leads/[id]/status/route.ts:18` |
| `POST /api/leads/[id]/convert` | org | `leads.convert` | `leads/[id]/convert/route.ts:18` |
| `GET` / `POST /api/contacts` | org | `contacts.read` / `contacts.write` | `contacts/route.ts:18`, `:27` |
| `GET` / `POST /api/deals` | org | `deals.read` / `deals.write` | `deals/route.ts:18`, `:27` |
| `POST /api/deals/[id]/stage` | org | `deals.stage.move` | `deals/[id]/stage/route.ts:18` |
| `GET` / `POST /api/activities` | org | `activities.read` / `activities.write` | `activities/route.ts:18`, `:27` |
| `GET` / `POST /api/saved-views` | org | `saved_views.manage` (both) | `saved-views/route.ts:18`, `:26` |
| `GET` / `POST /api/exports` | org | `exports.read` / `exports.write` | `exports/route.ts:18`, `:26` |
| `GET` / `POST /api/imports/contacts` | org | `contacts.write` (both) | `imports/contacts/route.ts:18`, `:26` |
| `GET /api/reports/dashboard` | org | `reports.read` | `reports/dashboard/route.ts:17` |
| `GET` / `POST /api/platform/organizations` | platform admin | n/a | `platform/organizations/route.ts:15`, `:22` |
| `POST /api/jobs/process-due` | platform admin | n/a | `jobs/process-due/route.ts:14` |

Every org route calls the guard **before** parsing the body, so a denied caller never reaches Zod or the service. That ordering is what `tests/permissionEnforcement.test.ts` relies on.

Permissions defined but never enforced by any route: `org.settings.manage`, `org.roles.manage`, `pipelines.manage`, `audit_log.read` (searching `src/` for `ORG_SETTINGS_MANAGE`, `ORG_ROLES_MANAGE`, `PIPELINES_MANAGE` and `AUDIT_LOG_READ` finds only `src/lib/permissions/policy.ts`). Role assignment is governed by `org.users.write`, not `org.roles.manage`.

## Repository scoping audit (every method)

How each repository method is scoped. "ctx" = uses `withTenantScope(ctx, …)` or stamps `ctx.tenantId`; "param" = takes an `organizationId` argument and puts it in `where`; "none" = no tenant filter.

| Repository method | Scope | Lines | Notes |
| --- | --- | --- | --- |
| `leadRepository.list/count/findById` | ctx | `leadRepository.ts:13-32`, `53-72` | |
| `leadRepository.create/createStatusHistory` | ctx (stamp) | `:34-51`, `:84-95` | FK fields in `data` not checked |
| `leadRepository.update` | ctx (`updateMany`) | `:74-82` | wrong-tenant id updates 0 rows, then scoped re-read returns `null` |
| `contactRepository.list/count/findById` | ctx | `contactRepository.ts:13-31`, `52-61` | `findById` has no callers |
| `contactRepository.create` | ctx (stamp) | `:33-50` | FK fields not checked |
| `dealRepository.list/count/findById/update` | ctx | `dealRepository.ts:13-33`, `55-83` | |
| `dealRepository.create/createStageHistory` | ctx (stamp) | `:35-53`, `:85-97` | FK fields not checked |
| `activityRepository.list/create/countOverdue` | ctx | `activityRepository.ts:13-57` | `countOverdue` has no callers |
| `savedViewRepository.list/create/findById` | ctx | `savedViewRepository.ts:13-43` | `findById` ignores visibility |
| `exportJobRepository.list/create/findById` | ctx | `exportJobRepository.ts:13-45` | `findById` has no callers |
| `exportJobRepository.update` | **none** (bare `id`) | `:47-53` | only called by the job runner |
| `importJobRepository.create/list` | ctx | `importJobRepository.ts:13-32` | |
| `membershipRepository.*` | param | `membershipRepository.ts:21-65` | `findById` has no status filter |
| `pipelineRepository.listByOrganization/findDefault/findById/findStage` | param | `pipelineRepository.ts:19-72` | |
| `pipelineRepository.createPipeline/createStages` | caller-supplied | `:11-17` | only called from `provisionDefaultPipeline` |
| `invitationRepository.listByOrganization` | param | `invitationRepository.ts:16-21` | returns every column, including `token` |
| `auditRepository.create` | caller-supplied | `auditRepository.ts:11-14` | `listByOrganization` (`:16-22`) has no callers |
| `assignmentHistoryRepository.create` | caller-supplied | `assignmentHistoryRepository.ts:11-14` | services pass `ctx.tenantId` |
| `asyncJobRepository.listDue/update` | **none** | `asyncJobRepository.ts:15-31` | global by design (platform runner) |
| `organizationRepository.*`, `userRepository.*` | n/a (global tables) | | |

Conclusion: no *read* of a tenant-owned table by a client-supplied ID is unscoped. The gaps are in (a) foreign keys inside written data and (b) the platform job runner.

## Cross-tenant reference audit (writes)

The schema uses single-column foreign keys (for example `prisma/schema.prisma:361` `Lead.company`, `:430` `Deal.primaryContact`, `:461-464` `Activity.lead/contact/deal/company`). The database will accept a reference to a row in **any** organization. So the application has to check, and `assertSameTenant()` (`src/lib/db/tenantContext.ts:31-36`) exists for this. **It has no callers.**

| Write path | Client-supplied IDs | Checked against tenant? | Evidence |
| --- | --- | --- | --- |
| `POST /api/leads` | `ownerMembershipId` | yes | `assignment.ts:28` |
| | `pipelineId`, `stageId` | yes | `pipelineService.ts:50-78` |
| | `companyId` | **no** | `leadService.ts:115` |
| `POST /api/contacts` | `ownerMembershipId` | yes | `contactService.ts:66` |
| | `companyId`, `sourceLeadId` | **no** | `contactService.ts:78-79` |
| `POST /api/deals` | `ownerMembershipId`, `pipelineId`, `stageId` | yes | `dealService.ts:123-132` |
| | `companyId`, `primaryContactId`, `sourceLeadId` | **no** | `dealService.ts:145-147` |
| `POST /api/activities` | `ownerMembershipId` | yes | `activityService.ts:52` |
| | `leadId`, `contactId`, `dealId`, `companyId` | **no** | `activityService.ts:64-67` |
| `POST /api/deals/[id]/stage` | deal `id`, `stageId` | yes | `dealService.ts:73`, `:79`, `:82-84` |
| `POST /api/leads/[id]/status` | lead `id` | yes | `leadService.ts:164` |
| `POST /api/leads/[id]/convert` | lead `id`, optional `stageId` | yes | `leadService.ts:215`; `stageId` goes through `requireStage` at `dealService.ts:128` |
| `PATCH /api/org/users/[membershipId]` | `membershipId` | yes | `organizationService.ts:192`, `membershipRepository.ts:55-65` |
| `POST /api/exports` | `savedViewId` | tenant yes, visibility no | `exportService.ts:28`, `savedViewRepository.ts:39-43` |

Why the unchecked IDs matter here, not just in theory:

1. **Read leak through `include`.** The list queries eagerly include the referenced rows: `activityRepository.ts:16-22` includes `lead`, `contact`, `deal`, `company`; `dealRepository.ts:16-22` includes `company` and `primaryContact`; `contactRepository.ts:16-20` includes `company` and `sourceLead`. The outer row is tenant-scoped, the included row is not. A member of org A who stores an org-B `dealId` on an activity will get the full org-B deal back from `GET /api/activities`. The attacker needs the foreign ID (cuids are not guessable), so the realistic trigger is an ID that leaked elsewhere, such as a pasted URL or a log.
2. **Cross-tenant interference through a unique key.** `Contact.sourceLeadId` is `@unique` (`schema.prisma:381`) and backs `Lead.convertedContact` (`schema.prisma:365`). If org A creates a contact with an org-B lead's ID as `sourceLeadId`, org B's `convertLead()` sees `lead.convertedContact` and rejects with `409 lead_already_converted` (`leadService.ts:221-223`), and org B's `leadRepository.findById()` (which includes `convertedContact`, `leadRepository.ts:62`) returns org A's contact row.
3. **`companyId` cannot be valid today.** There is no Company route or service, and the seed creates no companies, so any `companyId` a client sends either points at nothing (foreign-key error, which surfaces as a generic `500`; see `responses.ts:50-58`) or at another tenant's row.

How to check it: Exercise A3 in `docs/learning/guided-reading-path.md`. The fix pattern is to load each referenced row with a tenant-scoped `findFirst` (or call `assertSameTenant` on its `organizationId`) inside the same transaction before the `create()`.

## Other verified gaps

- **`/api/org/me` skips the permission model.** It calls `requireOrgRequest(baseCtx)` with no permission (`org/me/route.ts:16`), and `getCurrentOrganizationWorkspace()` returns every membership with its full `user` row (`organizationService.ts:137-143`, from `membershipRepository.ts:21-28` with `include: { user: true }`) plus the 10 most recent audit entries (`organizationService.ts:123-127`). A `SALES_REP`, who has neither `org.users.read` nor `audit_log.read` (`policy.ts:60-75`), is denied `GET /api/org/users` but gets the same member list, emails included, and the audit trail from `/api/org/me`.
- **Invitation tokens are returned to managers.** `GET /api/org/invitations` needs only `org.users.read`, which `SALES_MANAGER` holds (`policy.ts:42`), and `invitationRepository.listByOrganization()` returns every column including `token` (`schema.prisma:258`). There is no accept-invitation route yet, so the token cannot be redeemed today. It will matter once one exists.
- **Owners can be disabled members.** `resolveAssignableMembership()` checks only tenant and permission (`assignment.ts:20-32`); `membershipRepository.findById()` has no status filter (`membershipRepository.ts:41-53`). A manager can assign new work to a `DISABLED` or `INVITED` membership. Verified with check C4c (below).
- **Last-admin guard misses `INVITED`.** The guard fires only for a role change away from admin or `status === DISABLED` (`organizationService.ts:198-201`). `countAdmins()` counts only `ACTIVE` admins (`membershipRepository.ts:31-38`). Setting the last admin's status to `INVITED` passes the guard and leaves zero active admins. Verified with check C5b. The guard and update are also not in one transaction (`organizationService.ts:192-216`), and the audit write uses `prisma`, not a transaction client (`:222`).
- **The job runner is cross-tenant and forges an admin context.** See `docs/architecture/request-lifecycle.md`, "Processing due jobs". In short, `jobService.ts:57-76` builds an `OrgRequestContext` with role `ORGANIZATION_ADMIN` and blank session fields, then inserts contacts outside a transaction and without audit rows (`jobService.ts:78-91`).

## Checks that were actually run

The repo's own Vitest suite was **not** run: `node_modules` is absent and nothing was installed. Instead, pure logic was copied verbatim into a scratch `.mjs` file and run with `node --test` (Node 22). Zod-dependent checks used an existing, already-installed zod 3.25.76 elsewhere on disk, read-only (the repo pins `^3.24.2`). Result: **19 tests, 19 pass, 0 fail.** The ones relevant to this page:

- C1: `withTenantScope()` overwrites a caller-supplied `organizationId` (the spread happens first, `tenantContext.ts:25-28`). Pass.
- C1b: a `create()` that stamps `organizationId` leaves a foreign `dealId` in the data untouched. Pass, which confirms the gap.
- C3/C3b: role sizes are admin 21, manager 17, rep 14, read-only 7; `SALES_REP` lacks `leads.assign`, `org.users.read`, `audit_log.read`. Pass.
- C4–C4d: assignment rules, including a disabled member being accepted as owner. Pass, which confirms the gap.
- C5/C5b: last-admin predicate, including the `INVITED` bypass. Pass, which confirms the gap.
- C9: the demo-login schema has no password; a `password` key is silently stripped. Pass.

Not run: anything needing Postgres, Prisma Client or Next.js (route handlers, includes, unique-constraint behaviour). Those claims rest on reading the code and schema.
