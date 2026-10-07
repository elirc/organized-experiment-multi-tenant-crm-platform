# Flow Traces

## Flow: Demo login to create a session
1. `src/components/crm/demo-login-card.tsx` — form submit calls the mutation created in the component
2. `src/lib/http/client.ts` — `apiFetch()` sends `POST /api/auth/demo-login`
3. `src/app/api/auth/demo-login/route.ts` — `POST()` parses the body with `demoLoginSchema`
4. `src/lib/validation/authSchemas.ts` — `demoLoginSchema.parse()`
5. `src/services/authService.ts` — `demoLogin()` loads the user and active membership
6. `src/lib/auth/session.ts` — `setSessionCookie()` signs and stores `atlas_session`
7. `src/repositories/userRepository.ts` — `updateLastLogin()`
8. Returns session bootstrap info to the client

## Flow: Sales rep creates a lead from the workspace form
1. `src/components/crm/lead-intake-form.tsx` — submit handler calls `useCreateLead()`
2. `src/hooks/useLeads.ts` — mutation sends `POST /api/leads`
3. `src/lib/http/client.ts` — `apiFetch()`
4. `src/app/api/leads/route.ts` — `POST()`
5. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`
6. `src/lib/auth/session.ts` — `getOptionalSession()`
7. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()`
8. `src/lib/permissions/policy.ts` — `assertOrgPermission()`
9. `src/lib/validation/leadSchemas.ts` — `createLeadSchema.parse()`
10. `src/services/leadService.ts` — `createLead()`
11. `src/lib/permissions/assignment.ts` — `resolveAssignableMembership()`
12. `src/repositories/membershipRepository.ts` — `findById()`
13. `src/services/pipelineService.ts` — `requireDefaultPipeline()` or `requireStage()`
14. `src/repositories/pipelineRepository.ts` — `findDefault()` or `findStage()`
15. `src/repositories/leadRepository.ts` — `create()`
16. `src/repositories/leadRepository.ts` — `createStatusHistory()`
17. `src/repositories/assignmentHistoryRepository.ts` — `create()`
18. `src/services/auditService.ts` — `logOrgEvent()`
19. `src/repositories/auditRepository.ts` — `create()`
20. Returns `201` and React Query invalidates `["leads"]` and `["dashboard"]`

## Flow: Converting a lead to a contact
1. `src/hooks/useLeads.ts` — `useLeadConvert()` (lines 33-51) fires `POST /api/leads/:id/convert`. **Correction:** no component imports `useLeadConvert()`, so in the current UI this flow starts from a direct API call, not from a button.
2. `src/lib/http/client.ts` — `apiFetch()`
3. `src/app/api/leads/[id]/convert/route.ts` — `POST()`
4. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`
5. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()`
6. `src/lib/validation/leadSchemas.ts` — `convertLeadSchema.parse()`
7. `src/services/leadService.ts` — `convertLead()`
8. `src/repositories/leadRepository.ts` — `findById()`
9. `src/repositories/contactRepository.ts` — `create()`
10. `src/repositories/leadRepository.ts` — `update()`
11. `src/repositories/leadRepository.ts` — `createStatusHistory()`
12. `src/services/dealService.ts` — `createDealInTransaction()` when `createDeal` is true
13. `src/repositories/dealRepository.ts` — `create()`
14. `src/services/auditService.ts` — `logOrgEvent()`
15. Returns updated lead, created contact, and optional deal

## Flow: Sales rep attempts admin-only invitation and is rejected
1. `src/app/api/org/invitations/route.ts` — `POST()`
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`
3. `src/lib/auth/session.ts` — `getOptionalSession()`
4. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()`
5. `src/lib/permissions/policy.ts` — `assertOrgPermission()`
6. `src/lib/http/errors.ts` — `forbiddenError()`
7. `src/lib/http/responses.ts` — `route()` converts the thrown `AppError` into `403`
8. The request never reaches `src/lib/validation/orgSchemas.ts` or `src/services/organizationService.ts`

## Flow: Deal stage transition
1. `src/app/api/deals/[id]/stage/route.ts` — `POST()`
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`
3. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()`
4. `src/lib/validation/dealSchemas.ts` — `moveDealStageSchema.parse()`
5. `src/services/dealService.ts` — `moveDealStage()`
6. `src/repositories/dealRepository.ts` — `findById()`
7. `src/services/pipelineService.ts` — `requireStage()`
8. `src/repositories/pipelineRepository.ts` — `findStage()`
9. `src/repositories/dealRepository.ts` — `update()`
10. `src/repositories/dealRepository.ts` — `createStageHistory()`
11. `src/services/auditService.ts` — `logOrgEvent()`
12. Returns the updated deal

## Flow: Export request becomes async work
1. `src/app/api/exports/route.ts` — `POST()`
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`
3. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()`
4. `src/lib/validation/exportSchemas.ts` — `requestExportSchema.parse()`
5. `src/services/exportService.ts` — `requestExport()`
6. `src/repositories/savedViewRepository.ts` — `findById()` if a saved view was referenced
7. `src/repositories/exportJobRepository.ts` — `create()`
8. `src/repositories/asyncJobRepository.ts` — `create()`
9. `src/services/auditService.ts` — `logOrgEvent()`
10. Returns the queued `ExportJob`

## Flow: Processing queued jobs
1. `src/app/api/jobs/process-due/route.ts` — `POST()`
2. `src/lib/middleware/withAuth.ts` — `requirePlatformAdminRequest()`
3. `src/services/jobService.ts` — `processDueJobs()`
4. `src/repositories/asyncJobRepository.ts` — `listDue()`
5. `src/repositories/asyncJobRepository.ts` — `update()` moves each job to `RUNNING`
6. For export jobs: `src/repositories/exportJobRepository.ts` — `update()` marks the export complete with file metadata
7. For CSV import jobs: `papaparse` parses text, then `src/repositories/contactRepository.ts` — `create()` inserts contacts
8. `src/repositories/asyncJobRepository.ts` — `update()` marks the job `SUCCEEDED` or `FAILED`
9. Returns a summary of processed jobs

## Flow: Contact CSV import request
1. `src/app/api/imports/contacts/route.ts` — `POST()`
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()`
3. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()`
4. `src/lib/validation/exportSchemas.ts` — `createContactImportSchema.parse()`
5. `src/services/importService.ts` — `requestContactImport()`
6. `src/repositories/importJobRepository.ts` — `create()`
7. `src/repositories/asyncJobRepository.ts` — `create()`
8. `src/services/auditService.ts` — `logOrgEvent()`
9. Returns the queued import job

---

# Line-annotated traces

The flows above give the call order. The traces below add line numbers (each one read from the file) and point out the branch where each flow can go wrong. Flows marked *new* were not in the original list.

## Demo login, annotated

| Step | Location |
| --- | --- |
| Email chips and default (`admin@northwindcrm.dev`) | `src/components/crm/demo-login-card.tsx:14-22` |
| Mutation posts `{ email }` only, never `organizationId` | `demo-login-card.tsx:26-31` |
| `apiFetch` sets JSON header and `cache: "no-store"`, throws `payload.error.message` on non-2xx | `src/lib/http/client.ts:7-24` |
| Route: no guard | `src/app/api/auth/demo-login/route.ts:12-17` |
| Lookup + membership choice | `src/services/authService.ts:15-47` |
| Cookie | `authService.ts:49-53` → `src/lib/auth/session.ts:34-45` |
| `lastLoginAt` | `authService.ts:55` → `src/repositories/userRepository.ts:22-27` |
| Response `{ user, membership }`, `200` | `authService.ts:57-72` |
| On success the card invalidates **all** queries | `demo-login-card.tsx:32-35` |

Where it goes wrong: the UI never sends `organizationId`, so a user with two orgs always lands in the *oldest* active membership (`authService.ts:30-32`, `41-43`). There is no org switcher.

## Workspace bootstrap (*new*)

1. `src/app/workspace/page.tsx:3-5` renders `WorkspaceShell`.
2. `src/components/layout/workspace-shell.tsx:24` → `useWorkspace()` → `GET /api/org/me` (`src/hooks/useWorkspace.ts:13-18`).
3. Dashboard, leads, contacts, deals, activities hooks are enabled only after the workspace query succeeds (`workspace-shell.tsx:25-30`).
4. `src/app/api/org/me/route.ts:13-19` → `requireOrgRequest(baseCtx)` **without a permission**.
5. `organizationService.getCurrentOrganizationWorkspace()` (`src/services/organizationService.ts:110-147`) runs four queries in parallel: org with counts, memberships with `user`, active pipelines with active stages, last 10 audit rows.
6. Any error → `DemoLoginCard` (`workspace-shell.tsx:32-38`).

Where it goes wrong: step 4 makes member emails and the audit trail visible to `SALES_REP` and `READ_ONLY` users even though `/api/org/users` denies them (see `docs/architecture/auth-and-tenant-isolation.md`). The dashboard hook then calls `/api/reports/dashboard`, which requires `reports.read`; every seeded role has it (`src/lib/permissions/policy.ts:57`, `74`, `82`).

## Lead status transition (*new*)

1. `src/app/api/leads/[id]/status/route.ts:15-23`: guard `leads.write` (line 18), parse `leadStatusTransitionSchema` (`src/lib/validation/leadSchemas.ts:35-38`).
2. `leadService.transitionStatus()` (`src/services/leadService.ts:162-199`) in one transaction.
3. Scoped `findById` (line 164) → `404 lead_not_found`.
4. `assertAllowedLeadTransition()` (line 170 → lines 54-62) → `409 invalid_lead_transition`.
5. Scoped update sets `status`, `archivedAt` (set for `ARCHIVED`, otherwise **cleared to `null`**), `updatedByMembershipId` (lines 172-176).
6. Status history (lines 178-184), audit `lead.status.changed` (lines 186-195).

Where it goes wrong: `QUALIFIED → CONVERTED` is allowed here (line 22), with no contact created. After that, `convertLead` refuses the lead (line 226). No permission distinguishes "change status" from "convert": a `READ_ONLY` user cannot do either, but any role with `leads.write` can mark leads `CONVERTED`.

## Activity creation with a foreign reference (*new*; shows the isolation gap)

1. `src/app/api/activities/route.ts:24-31`: guard `activities.write` (line 27).
2. `createActivitySchema` (`src/lib/validation/activitySchemas.ts:11-28`): each of `leadId`/`contactId`/`dealId`/`companyId` must be a cuid, and at least one must be present (refine at lines 26-28). Nothing checks that they exist or which tenant owns them.
3. `activityService.createActivity()` (`src/services/activityService.ts:50-83`): owner resolved (line 52); IDs copied verbatim (lines 64-67).
4. `activityRepository.create()` (`src/repositories/activityRepository.ts:29-47`) stamps the caller's `organizationId` and **includes** `lead`, `contact`, `deal`, `company` in the response (lines 39-45).
5. Later, `GET /api/activities` → `activityRepository.list()` returns the same includes (lines 16-22).

Result: if the `dealId` belongs to another organization, the database accepts it (single-column FK, `prisma/schema.prisma:463`) and both the `201` response in step 4 and every later list call return the other organization's deal row. If the ID does not exist at all, the FK fails and the client gets a generic `500`.

## Membership role/status change (*new*)

1. `src/app/api/org/users/[membershipId]/route.ts:15-28`: guard `org.users.write` (only `ORGANIZATION_ADMIN` has it, `policy.ts:40`); body `updateMembershipBodySchema` requires `role` or `status` (`src/lib/validation/orgSchemas.ts:40-48`).
2. `organizationService.updateMembership()` (`src/services/organizationService.ts:191-236`): scoped find (192), last-admin guard (198-211), scoped update (213-216), audit (222-233). No transaction.

Where it goes wrong: `status: "INVITED"` on the last admin skips the guard; an admin can also demote or disable *themselves* as long as another active admin exists, and the change applies on their very next request, because `getOptionalSession()` reloads membership every time (`src/lib/auth/session.ts:75-92`).

## Platform organization creation (*new*)

1. `src/app/api/platform/organizations/route.ts:20-26`: `requirePlatformAdminRequest` (line 22), `createOrganizationSchema` (`src/lib/validation/orgSchemas.ts:11-23`).
2. `organizationService.createOrganization()` (`src/services/organizationService.ts:56-108`) in one transaction: find owner by email (58), create org with default settings (59-70), reuse or create the owner user (72-79), create an `ORGANIZATION_ADMIN` membership (81-87), provision the default 6-stage pipeline (89 → `src/services/pipelineService.ts:23-48`), platform audit row with no `organizationId` (91-101 → `src/services/auditService.ts:21-30`).

Where it goes wrong: an existing user is reused regardless of `status`, so a `DISABLED` user becomes the new org's admin (and still cannot log in). A taken slug produces a generic `500` from the unique constraint (`prisma/schema.prisma:172`).

## Saved view create and export reference (*new*)

1. `src/app/api/saved-views/route.ts:23-30` (`saved_views.manage`) → `savedViewService.createSavedView()` (`src/services/savedViewService.ts:28-55`) → `savedViewRepository.create()` stamps tenant (`src/repositories/savedViewRepository.ts:26-37`).
2. Listing returns org-visible views plus the caller's own personal views (`savedViewRepository.ts:13-24`).
3. `POST /api/exports` with `savedViewId` → `savedViewRepository.findById()` (`:39-43`) checks the tenant only, **not visibility or owner**, so a member can attach a colleague's `PERSONAL` view to an export and copy its filters into `filtersSnapshot` (`src/services/exportService.ts:28-36`).

`READ_ONLY` lacks `saved_views.manage` (`policy.ts:76-84`), so it cannot even *list* org-shared views, though it can list exports.

## Contact import, end to end (*expanded*)

| Phase | Location | Notes |
| --- | --- | --- |
| Request | `src/app/api/imports/contacts/route.ts:23-30` | `contacts.write`, also required for **listing** imports (line 18) |
| Validate | `src/lib/validation/exportSchemas.ts:17-22` | no size cap (check C7) |
| Persist `ImportJob` | `src/services/importService.ts:22-29` | `summary.queuedBytes` is `csvText.length`, i.e. UTF-16 code units, not bytes |
| Enqueue `AsyncJob` with full CSV in `payload` | `importService.ts:31-40` | the whole file is stored as JSON in the jobs table |
| Audit | `importService.ts:42-47` | |
| Run (platform admin) | `src/services/jobService.ts:45-104` | header row required (`header: true`); rows without `firstName`/`lastName` silently skipped (79-81); per-row insert with root client (83-90) |
| Finish | `jobService.ts:93-101` | `summary` replaced with `{ parsedRows }`, which counts rows *parsed*, including skipped ones, not rows inserted |

## Deal creation, annotated (*new*)

| Step | Location | Failure / behaviour |
| --- | --- | --- |
| Route | `src/app/api/deals/route.ts:24-31` | `deals.write` (line 27) |
| Schema | `src/lib/validation/dealSchemas.ts:11-23` | `value` coerced and `positive()`; `currency` exactly 3 chars, default `USD` |
| Transaction | `src/services/dealService.ts:67-69` | wraps `createDealInTransaction` |
| Owner | `dealService.ts:123` | `403`/`404` via `assignment.ts` |
| Pipeline | `dealService.ts:124-126` | explicit (`404 pipeline_not_found`) or default (`409 default_pipeline_missing`) |
| Stage | `dealService.ts:128-132` | explicit stage must be in the chosen pipeline, else `409 stage_pipeline_mismatch` |
| Status | `dealService.ts:134-135` | creating directly into "Won" yields a `WON` deal with `closedAt = now` |
| Insert | `dealService.ts:137-152` | `value` as `Prisma.Decimal`, currency uppercased; `companyId`/`primaryContactId`/`sourceLeadId` copied unchecked (145-147) |
| History | `dealService.ts:154-170` | stage history `fromStageId: null`, assignment history |
| Audit | `dealService.ts:172-182` | `deal.created` |

`DealStatus.ARCHIVED` exists in the schema (`prisma/schema.prisma:97`) but nothing derives or sets it.

## Contact creation, annotated (*new*)

`src/app/api/contacts/route.ts:24-31` (`contacts.write`) → `createContactSchema` (`src/lib/validation/contactSchemas.ts:11-23`) → `contactService.createContact()` (`src/services/contactService.ts:64-96`): owner via assignment (66), insert with lowercased email (69-81), audit (83-92).

Compared with lead creation, this path writes **no** assignment history and no status history, and it accepts `sourceLeadId` (79), which silently marks that lead as converted for `convertLead`'s purposes (see `docs/architecture/domain-model.md`).

## List endpoints: filtering, search, pagination (*new*)

All four list services build a `where` from optional query fields and let Prisma drop `undefined` keys:

| Endpoint | Filters | Search fields | Total | Lines |
| --- | --- | --- | --- | --- |
| `GET /api/leads` | status, source, owner, stage | name, email, companyName (case-insensitive) | real `count()` | `leadService.ts:65-93` |
| `GET /api/contacts` | status, owner | firstName, lastName, email | real `count()` | `contactService.ts:36-62` |
| `GET /api/deals` | status, owner, stage | title | real `count()` | `dealService.ts:42-65` |
| `GET /api/activities` | owner, overdueOnly | none | `rows.length` (wrong) | `activityService.ts:28-48` |

`page` and `pageSize` come from `paginationSchema` (`src/lib/validation/commonSchemas.ts:11-14`; `pageSize` max 100; check C6b). `skip` is `(page - 1) * pageSize` with no upper bound on `page`. The UI requests only the first page of 8 (`src/hooks/useLeads.ts:10`).

Two queries run per list, `findMany` and `count`, via `Promise.all` *outside* a transaction (for example `leadService.ts:80-83`), so `total` and `rows` can disagree under concurrent writes. That is normal for list pages but worth knowing when a test asserts both.

## Dashboard, annotated (*new*)

`src/app/api/reports/dashboard/route.ts:14-20` (`reports.read`) → `reportingService.getDashboard()` (`src/services/reportingService.ts:13-106`) runs ten queries in one `Promise.all` (lines 26-74). Every one filters `organizationId: ctx.tenantId` (lines 29, 34, 39, 44, 49, 54, 61, 65, 68-71) or calls `membershipRepository.listByOrganization` with it (73). Owner names are joined in memory (76-78, 83-95).

Notes from the code:

- Pipeline value groups by `stageId` only and returns raw ids (47-51). The client has to map ids to names itself.
- `DashboardResponse` in `src/types/api.ts:22-30` types only two of the ten returned fields.

## Invitation creation, annotated (*new*)

`src/app/api/org/invitations/route.ts:25-32` (`org.users.write`) → `createInvitationSchema` (`src/lib/validation/orgSchemas.ts:25-28`, any role including `ORGANIZATION_ADMIN`) → `organizationService.inviteUser()` (`src/services/organizationService.ts:149-189`):

1. Load all memberships and compare emails (150-154) → `409 membership_exists`. Root client, before the transaction.
2. Transaction: invitation with random token and 7-day expiry (157-164), `INVITATION_NOTIFICATION` job (166-175), audit (177-185).

Not checked: an existing `PENDING` invitation for the same email (unique-key 500), or that the invited email belongs to a disabled user. Nothing consumes the invitation afterwards.

## Export request, annotated (*expanded*)

| Step | Location | Notes |
| --- | --- | --- |
| Route | `src/app/api/exports/route.ts:23-30` | `exports.write` |
| Schema | `src/lib/validation/exportSchemas.ts:11-15` | `filtersSnapshot` is any JSON object |
| Saved view | `src/services/exportService.ts:28` | tenant-scoped, visibility not checked |
| Snapshot | `exportService.ts:35` | client snapshot wins over the saved view's filters; `Prisma.JsonNull` if neither |
| Job rows | `exportService.ts:31-46` | `ExportJob` (status default `QUEUED`) + `AsyncJob` (`runAt: now`) |
| Audit | `exportService.ts:48-56` | `export.requested` |
| Listing | `exportJobRepository.ts:13-22` | every export in the org, with requester `user` rows, to anyone with `exports.read` (all four roles) |

## Debugging with these traces

- **Symptom:** `409 lead_already_converted` for a lead whose status is `WORKING`. **Trace:** `leadRepository.findById` includes `convertedContact` (`leadRepository.ts:62`); look for a contact whose `sourceLeadId` equals the lead id. In the seed data that is Casey Nguyen (`prisma/seed.ts:232-241`); in real data it can come from `POST /api/contacts` with `sourceLeadId` (`contactService.ts:79`).
- **Symptom:** a lead created from the form lands in an unexpected stage. **Trace:** the form sends `stageId: pipelines.data?.[0]?.stages?.[0]?.id` (`lead-intake-form.tsx:21`, `31`) and no `pipelineId`. If the pipelines query has not loaded yet, `stageId` is `undefined` and `createLead` falls back to `pipeline.stages[0]` of the default pipeline (`leadService.ts:102-104`). Either way the result is the first active stage ("Inbox", `pipelineService.ts:14`), because `listByOrganization` orders the default pipeline first (`pipelineRepository.ts:28`).
- **Symptom:** export shows `COMPLETED` but the file link 404s. **Trace:** `jobService.ts:35-42` writes `fileUrl` without generating a file; there is no route under `src/app` for `/generated/...`.
- **Symptom:** a disabled rep still owns new tasks. **Trace:** `assignment.ts:28` → `membershipRepository.findById` (`membershipRepository.ts:41-53`) has no status filter.
