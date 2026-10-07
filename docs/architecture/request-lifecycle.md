# Request Lifecycle

Request: Sales rep creates a lead
1. `src/app/api/leads/route.ts` — receives `POST` and starts the guarded flow inside `route()` (`src/lib/http/responses.ts:61-68`). **Correction:** the body is *not* parsed first. Auth (line 26) and the tenant guard (line 27) run before `request.json()` (line 28), so an unauthenticated or under-privileged caller never gets as far as body parsing.
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()` loads the signed session into `RequestContext`
3. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()` confirms active membership and `leads.write`
4. `src/lib/validation/leadSchemas.ts` — `createLeadSchema.parse()` validates the request body
5. `src/services/leadService.ts` — `createLead()` resolves owner assignment, pipeline/stage, and audit/history writes
6. `src/lib/permissions/assignment.ts` — `resolveAssignableMembership()` prevents unauthorized reassignment
7. `src/services/pipelineService.ts` — `requireDefaultPipeline()` or `requireStage()` validates tenant pipeline config
8. `src/repositories/leadRepository.ts` — `create()` inserts the lead with `organizationId`
9. `src/repositories/leadRepository.ts` — `createStatusHistory()` writes the initial lead status history row
10. `src/repositories/assignmentHistoryRepository.ts` — `create()` records initial ownership
11. `src/services/auditService.ts` — `logOrgEvent()` persists `lead.created`
12. Returns `201` with the created lead payload via `src/lib/http/responses.ts`

Request: Sales rep converts a lead to a contact
1. `src/app/api/leads/[id]/convert/route.ts` — receives `POST` for the lead conversion endpoint
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()` loads user and active membership
3. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()` confirms active membership and `leads.convert`
4. `src/lib/validation/leadSchemas.ts` — `convertLeadSchema.parse()` validates the conversion payload
5. `src/services/leadService.ts` — `convertLead()` loads the lead and checks convertibility
6. `src/repositories/leadRepository.ts` — `findById()` fetches the lead plus `convertedContact`, activities, and history
7. `src/repositories/contactRepository.ts` — `create()` inserts the converted contact scoped to `organizationId`
8. `src/repositories/leadRepository.ts` — `update()` moves the lead to `CONVERTED`
9. `src/repositories/leadRepository.ts` — `createStatusHistory()` records the conversion state transition
10. `src/services/dealService.ts` — `createDealInTransaction()` optionally creates a deal from the converted lead
11. `src/services/auditService.ts` — `logOrgEvent()` persists `lead.converted`
12. Returns `200` with the converted lead, new contact, and optional deal

Request: Sales Rep attempts an admin-only invitation action and is rejected
1. `src/app/api/org/invitations/route.ts` — receives `POST` for invitation creation
2. `src/lib/middleware/withAuth.ts` — `requireAuthenticatedRequest()` loads session and active membership
3. `src/lib/middleware/withTenantGuard.ts` — `requireOrgRequest()` confirms active membership, then asks for `org.users.write`
4. `src/lib/permissions/policy.ts` — `assertOrgPermission()` rejects `SALES_REP` for `org.users.write`
5. `src/lib/http/responses.ts` — `route()` catches the `AppError` and returns `403`
6. The request never reaches `src/lib/validation/orgSchemas.ts` or `src/services/organizationService.ts`, which is the correct rejection path

---

## The same requests, with line numbers and the branches that can fail

### Create a lead (`POST /api/leads`)

| # | Location | Can fail with |
| --- | --- | --- |
| 1 | `src/app/api/leads/route.ts:24-31` | — |
| 2 | `src/lib/middleware/withAuth.ts:17-34` → `src/lib/auth/session.ts:52-118` | `401 auth_required`, `401 invalid_session`, `401 user_inactive` |
| 3 | `src/lib/middleware/withTenantGuard.ts:13-30` | `403 tenant_scope_required`, `403 inactive_membership`, `403 organization_unavailable`, `403 permission_denied` (`policy.ts:95-103`) |
| 4 | `createLeadSchema.parse()` (`src/lib/validation/leadSchemas.ts:11-25`) | `422 validation_error` (`responses.ts:24-35`) |
| 5 | `prisma.$transaction` opens (`src/services/leadService.ts:96`) | — |
| 6 | `resolveAssignableMembership()` (`leadService.ts:97` → `src/lib/permissions/assignment.ts:13-35`) | `403 permission_denied` (assigning someone else without `leads.assign`), `404 membership_not_found` |
| 7 | pipeline: `requirePipeline` or `requireDefaultPipeline` (`leadService.ts:98-100` → `pipelineService.ts:60-78`) | `404 pipeline_not_found`, `409 default_pipeline_missing` |
| 8 | stage: `requireStage` or `pipeline.stages[0]` (`leadService.ts:102-104`) | `404 pipeline_stage_not_found` |
| 9 | stage/pipeline match (`leadService.ts:106-108`) | `409 stage_pipeline_mismatch` |
| 10 | `leadRepository.create()` (`leadService.ts:110-126` → `leadRepository.ts:34-51`) | generic `500` if `companyId` points at no row (FK violation) |
| 11 | status history, assignment history, audit (`leadService.ts:128-156`) | — |
| 12 | `created()` → `201` (`src/app/api/leads/route.ts:29`, `responses.ts:15-17`) | — |

Everything from step 5 to step 11 is one transaction, so a failure anywhere rolls back the lead and its history rows together.

### Convert a lead (`POST /api/leads/[id]/convert`)

| # | Location | Notes |
| --- | --- | --- |
| 1 | `src/app/api/leads/[id]/convert/route.ts:15-23` | guard with `leads.convert` (line 18); parse (line 19); `await params` (line 20) |
| 2 | `convertLeadSchema` (`leadSchemas.ts:40-53`) | `createDeal: true` requires `dealTitle` and a positive `dealValue` (refine at lines 51-53) |
| 3 | `leadRepository.findById()` (`leadService.ts:215`) | wrong tenant or unknown id → `404 lead_not_found` |
| 4 | `lead.convertedContact` (`leadService.ts:221-223`) | `409 lead_already_converted` |
| 5 | status must be `WORKING` or `QUALIFIED` (`leadService.ts:226-231`) | `409 lead_not_convertible` |
| 6 | contact create (`leadService.ts:233-244`) | owner is `lead.ownerMembershipId` with no assignment check |
| 7 | lead → `CONVERTED` + history (`leadService.ts:246-257`) | |
| 8 | optional deal (`leadService.ts:259-272` → `dealService.ts:122-185`) | runs `resolveAssignableMembership(lead.ownerMembershipId)`: a `SALES_REP` converting someone else's lead with `createDeal: true` gets `403 permission_denied` and the whole conversion rolls back |
| 9 | audit `lead.converted` (`leadService.ts:274-283`) | |
| 10 | `route()` returns `200` with `{ lead, contact, deal }` (`responses.ts:61-68`) | not `201`, unlike the create routes |

Step 5 disagrees with the transition table: `allowedLeadTransitions` only allows `QUALIFIED → CONVERTED` (`leadService.ts:22`), not `WORKING → CONVERTED` (line 21). And the status endpoint can move a `QUALIFIED` lead to `CONVERTED` *without* creating a contact; after that, step 5 rejects conversion forever. Checks C2 and C2b in `docs/learning/testing-rationale.md` confirm both.

### Move a deal stage (`POST /api/deals/[id]/stage`)

`src/app/api/deals/[id]/stage/route.ts:15-23` → `dealService.moveDealStage()` (`src/services/dealService.ts:71-119`): scoped `findById` (line 73, else `404 deal_not_found`), scoped `requireStage` (line 79), same-pipeline check (lines 82-84, `409 stage_pipeline_mismatch`), status derived from `isClosed`/`isWon` (lines 86-90), scoped `updateMany` + re-read (lines 92-96), stage history (lines 98-104), audit (lines 106-115).

Behaviours the code allows that a reviewer should know about:

- Moving a deal to the stage it is already in succeeds and writes a history row with `fromStageId === toStageId`.
- Moving a `WON`/`LOST` deal back to an open stage reopens it (`status` back to `OPEN`, `closedAt` back to `null`, line 95). There is no "closed deals are final" rule.
- `closedAt` is reset to *now* every time a deal moves between two closed stages (line 95).

### Update a membership (`PATCH /api/org/users/[membershipId]`)

`src/app/api/org/users/[membershipId]/route.ts:15-28` → `organizationService.updateMembership()` (`src/services/organizationService.ts:191-236`):

1. scoped `findById` (line 192) → `404 membership_not_found`
2. last-admin guard (lines 198-211) → `409 last_admin_guard`
3. scoped `updateMany` + re-read (lines 213-216; `membershipRepository.ts:55-65`)
4. audit (lines 222-233)

There is **no transaction** around steps 1-4, so two concurrent demotions of two different admins can both pass the count at line 202. Also, `status: "INVITED"` does not trigger the guard (check C5b). The audit write uses the root `prisma` client.

### Processing due jobs (`POST /api/jobs/process-due`)

| # | Location | Behaviour |
| --- | --- | --- |
| 1 | `src/app/api/jobs/process-due/route.ts:12-17` | platform admin only (line 14) |
| 2 | `asyncJobRepository.listDue()` (`jobService.ts:18` → `asyncJobRepository.ts:15-23`) | **all** due `QUEUED` jobs across **all** tenants, no `take`; the limit of 20 is applied in memory (`jobService.ts:19`) |
| 3 | mark `RUNNING`, `attempts + 1` (`jobService.ts:24-28`) | unconditional `update` by id: no `where status = QUEUED` claim, so two concurrent calls process the same job twice (check C10 models this) |
| 4a | export (`jobService.ts:33-44`) | no data is read and no file is written; the export row is set `COMPLETED` with `totalRows: 0` and a `fileUrl` of `/generated/exports/<id>.csv` that no route serves |
| 4b | CSV import (`jobService.ts:45-104`) | parses with Papa (`:47-50`); loads the `ImportJob` by bare id (`:52-54`); builds a synthetic context with role `ORGANIZATION_ADMIN` and empty session (`:57-76`); inserts one contact per row with `firstName` and `lastName` (`:78-91`) using the root client, one insert at a time, no transaction, no audit, no dedupe; marks the import `APPLIED` (`:93-101`) |
| 4c | other job types (`jobService.ts:105-109`) | no-op; invitation emails are never sent |
| 5 | `SUCCEEDED` (`:112-117`) or `FAILED` with message (`:118-125`) | `FAILED` jobs are never retried, because `listDue` only selects `QUEUED` |

Failure mode to understand: if row 50 of a 100-row import violates a constraint, rows 1-49 are already committed, the async job is `FAILED`, the `ImportJob` stays `RECEIVED`, and nothing re-runs it. Re-submitting the file inserts rows 1-49 again.

## Error lifecycle: what the client sees

`route()` (`src/lib/http/responses.ts:61-68`) wraps every handler. `errorResponse()` maps:

| Thrown value | Status | Body `error.code` | Lines |
| --- | --- | --- | --- |
| `ZodError` | 422 | `validation_error` with `details: error.flatten()` | `responses.ts:24-35` |
| `AppError` | its `status` | its `code` | `responses.ts:37-48` |
| anything else (Prisma errors, missing env var, malformed JSON body) | 500 | `internal_server_error` | `responses.ts:50-58` |

Two things follow. A request with a non-JSON body makes `request.json()` throw a `SyntaxError`, which becomes a `500`, not a `400`. And no error is logged anywhere: the `catch` at `responses.ts:65-67` returns a response and discards the original error, so a `500` in development leaves no trace in the server output beyond what Next.js itself prints.

`validationError()` in `src/lib/http/errors.ts:35-37` is never called; all 422s come from Zod.

## Debugging scenarios

1. **"Every API call returns 500 right after I set up the repo."** Check `CRM_SESSION_SECRET`. `getSessionSecret()` calls `getRequiredEnv()` (`session.ts:18-20`, `env.ts:7-15`), which throws a plain `Error`, so `route()` turns it into a generic 500. No `.env.example` is tracked. Note that `GET /api/org/me` without a cookie returns `401` *before* the secret is read (`session.ts:55-57`), so the failure only shows up once a cookie exists, or on demo-login.
2. **"The workspace keeps showing the demo-login card even though I logged in."** `WorkspaceShell` renders `DemoLoginCard` on *any* error from `/api/org/me` (`src/components/layout/workspace-shell.tsx:32-38`), including `403 tenant_scope_required` (a user with no membership) and `500`. Look at the network response's `error.code` instead of assuming you were logged out.
3. **"Overdue-only filter shows overdue items even when I pass `overdueOnly=false`."** `activityListQuerySchema` uses `z.coerce.boolean()` (`src/lib/validation/activitySchemas.ts:32`), which turns the string `"false"` into `true`. Verified with check C6. Only omit the parameter or send an empty string to get `false`.
4. **"Activity list pagination says total = 8 but there are 200 activities."** `listActivities()` returns `total: rows.length` (`src/services/activityService.ts:45`), which is the page size, not a count. Leads, contacts and deals use a real `count()`.
5. **"A rep's lead conversion with a deal fails with 'You are not allowed to assign work to other members'."** The deal branch re-runs assignment rules with the lead's owner (`leadService.ts:265` → `dealService.ts:123`). If the rep does not own the lead, it is denied. Convert without `createDeal`, or have a manager do it.
6. **"Importing the same CSV twice doubled my contacts."** Import has no idempotency key and no dedupe (`jobService.ts:78-91`). Also check whether two people triggered `process-due` at the same time (step 3 above).
