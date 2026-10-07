# Testing Rationale

## Tenant isolation
- Test file: `tests/tenantIsolation.test.ts`
- What it tests: `leadRepository.list()` must always apply `organizationId` from `OrgRequestContext`.
- Why this matters in a multi-tenant SaaS system: The most dangerous isolation failures are silent leaks, not crashes. This test protects the repository seam where tenant filters become real Prisma queries.
- What a more thorough production test suite would add here: Integration tests against a real Postgres database, plus coverage across every repository method instead of one representative query path.

## Permission enforcement
- Test file: `tests/permissionEnforcement.test.ts`
- What it tests: A `SALES_REP` calling `POST /api/org/invitations` receives `403`.
- Why this matters in a multi-tenant SaaS system: Admin-only endpoints are attractive targets for privilege escalation because they change org membership and therefore future access.
- What a more thorough production test suite would add here: A matrix of route-level tests across every permission family, plus negative tests for platform routes and assignment-only actions.

## Invalid state transition
- Test file: `tests/leadStateMachine.test.ts`
- What it tests: `assertAllowedLeadTransition()` rejects `NEW -> CONVERTED`.
- Why this matters in a multi-tenant SaaS system: Operational dashboards, automation, and rep workflows depend on state meaning something. Invalid jumps are data corruption, not just UX bugs.
- What a more thorough production test suite would add here: Full state table coverage, route-level transition tests, and tests that verify history rows are written whenever valid transitions succeed.

## Validation boundary
- Test file: `tests/validationBoundary.test.ts`
- What it tests: `createLeadSchema` rejects a blank name and invalid email.
- Why this matters in a multi-tenant SaaS system: Boundary validation stops malformed tenant data before it reaches shared services and shared infrastructure.
- What a more thorough production test suite would add here: Coverage for every route schema, query-string parsing cases, and contract tests that snapshot the exact API error shape returned by `src/lib/http/responses.ts`.

---

## What the four tests actually prove (read line by line)

Each file contains exactly one `it(...)` (counted).

| Test | What it really asserts | What it does *not* prove |
| --- | --- | --- |
| `tests/tenantIsolation.test.ts:6-45` | `leadRepository.list()` passes a `where` containing `organizationId: "org_A"` and `status: "NEW"` to a mocked `findMany` (lines 37-44) | Any other repository method; that the *included* relations (`owner`, `stage`, `pipeline`, `company`) belong to the same tenant; any write path; any real database behaviour |
| `tests/permissionEnforcement.test.ts:12-47` | With `getOptionalSession` mocked to a `SALES_REP` (lines 15-29), `POST /api/org/invitations` returns `403` with code `permission_denied` (lines 45-46) | The real session path (it is mocked); any other route; that body parsing is skipped (true in the code, `org/invitations/route.ts:27-29`, but not asserted) |
| `tests/leadStateMachine.test.ts:7-14` | `assertAllowedLeadTransition(NEW, CONVERTED)` throws an `AppError` whose message matches `/Lead status cannot move/` | Any allowed transition; the `convertLead` status rule at `leadService.ts:226`, which disagrees with the table |
| `tests/validationBoundary.test.ts:5-21` | `createLeadSchema.safeParse` fails with field errors on `name` and `email` | Any other schema, coercion behaviour, or the route's 422 envelope |

Note on the "tenant isolation" name: the one test pins down the *row filter* on one read. The isolation gap this codebase actually has, client-supplied foreign keys on writes, is outside what it can see.

## Could the suite be run for these docs?

No. `node_modules` is not present in the repo, and the rules for this documentation pass forbid installing packages. `tests/permissionEnforcement.test.ts` would additionally need a generated Prisma Client, because the route module imports `src/lib/db/prisma.ts` transitively, even though the session lookup is mocked. Pass/fail status of the four Vitest tests is therefore **unknown** and is not claimed anywhere in these docs.

## Scratch checks that were run instead

Method: the pure logic was copied verbatim into one scratch `.mjs` file outside the repo (not committed) and run with `node --test` on Node 22. Zod-based checks loaded an already-installed zod 3.25.76 from another project on the same machine, read-only (this repo pins `zod ^3.24.2`). Final output: `tests 19, pass 19, fail 0`.

| ID | Source copied | Assertion | Result |
| --- | --- | --- | --- |
| C1 | `tenantContext.ts:24-29` | caller-supplied `organizationId` is overwritten; empty `where` becomes `{ organizationId }` | pass |
| C1b | `activityRepository.ts:35-38` pattern | stamping `organizationId` leaves a foreign `dealId` in data unchanged | pass (gap confirmed) |
| C2 | `leadService.ts:19-26`, `226` | table forbids `WORKING → CONVERTED`; `convertLead` accepts `WORKING` | pass (inconsistency confirmed) |
| C2b | same | table allows `QUALIFIED → CONVERTED` via the status route; `convertLead` then refuses `CONVERTED` | pass (dead end confirmed) |
| C2c | same | all 6 statuses reachable from `NEW`; `CONVERTED`, `ARCHIVED` terminal | pass |
| C3 | `policy.ts:11-85` | permission counts 21 / 17 / 14 / 7 | pass |
| C3b | same | rep lacks `leads.assign`, `org.users.read`, `audit_log.read`; read-only has `audit_log.read`, lacks `saved_views.manage` | pass |
| C4 | `assignment.ts:13-35` + `membershipRepository.ts:41-53` | rep defaults to self; rep → other member denied | pass |
| C4b | same | other-tenant membership → `membership_not_found` | pass |
| C4c | same | `DISABLED` same-tenant membership accepted as owner | pass (gap confirmed) |
| C4d | same, as called from `dealService.ts:123` during conversion | rep converting a manager-owned lead with a deal → `permission_denied` | pass |
| C5 | `organizationService.ts:198-201` | guard fires on demotion and on `DISABLED` | pass |
| C5b | same | guard does **not** fire on `status: "INVITED"` | pass (gap confirmed) |
| C6 | `activitySchemas.ts:30-33` | `overdueOnly: "false"` → `true`; `"0"` → `true`; `""` → `false`; absent → `undefined` | pass (bug confirmed) |
| C6b | `commonSchemas.ts:11-14` | `pageSize` 101 rejected; `page` 0 rejected; defaults 1/25 | pass |
| C7 | `exportSchemas.ts:17-22` | 5,000,000-character `csvText` accepted | pass (no cap confirmed) |
| C8 | `leadSchemas.ts:40-53` | `createDeal` without title/value rejected; `dealValue: 0` rejected; `"1200"` coerced | pass |
| C9 | `authSchemas.ts:9-13` | `{ email, password }` parses to `{ email }`; no password field exists | pass |
| C10 | `jobService.ts:17-28` + `asyncJobRepository.ts:15-31` | *in-memory model* of read-then-update: two concurrent runs both process job `j1` | pass. This is a model of the code's shape, not a run of the code. |

Limits of this method: copied code can drift from the source. Every copy was made from the line ranges listed, at the same commit as these docs. Nothing above exercises Prisma, PostgreSQL or Next.js.

## Tests worth adding, ranked by what they would catch here

Each one targets a behaviour verified above, not a generic category.

1. **Cross-tenant foreign key on activity create.** Seed two orgs, create a deal in org B, `POST /api/activities` as org A with that `dealId`. Expected after a fix: `404`/`403`. Today: `201`, and the response includes org B's deal (`activityRepository.ts:39-45`).
2. **`sourceLeadId` hijack.** As org A, `POST /api/contacts` with org B's lead id; then as org B, convert that lead. Today: `409 lead_already_converted` for org B.
3. **`/api/org/me` as `SALES_REP`.** Assert the response does not contain other members' emails or `recentAudit`. Today it does (`organizationService.ts:123-143`).
4. **State-machine table test.** Iterate all 36 `(from, to)` pairs against `allowedLeadTransitions` and pin the expected set, then add a test that `convertLead` uses the same rule.
5. **Last-admin guard with `INVITED`.** Expected `409 last_admin_guard`; today the update succeeds.
6. **`overdueOnly=false`.** Expected: not filtered; today: filtered (check C6).
7. **Job claim.** Two concurrent `processDueJobs()` against a real database with one CSV job. Expected: one import; today: possibly two.
8. **Prisma error mapping.** Duplicate pending invitation and duplicate saved-view name should be `409`, not `500`.
9. **Demo login gate.** If the route is meant to be dev-only, assert it returns `404` when `NODE_ENV === "production"`. Today there is no such branch to test.

## Debugging a failing test in this layout

- `tests/permissionEnforcement.test.ts:4-6` replaces the whole `@/lib/auth/session` module. If that mock is removed or renamed, the route uses the real `getOptionalSession()`. With no cookie on the test request, that returns `null` and the test gets `401 auth_required` (`withAuth.ts:21-23`), not the expected `403`.
- The `@` alias is set in `vitest.config.ts` to `src`. A test that imports from `prisma/seed.ts` would run the seed's top-level `seed()` call, because the seed file executes on import.
