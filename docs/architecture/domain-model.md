# Domain Model

Primary schema file: `prisma/schema.prisma`

```mermaid
erDiagram
  Organization ||--o{ Membership : has
  User ||--o{ Membership : joins
  Organization ||--o{ Pipeline : configures
  Pipeline ||--o{ PipelineStage : contains
  Organization ||--o{ Lead : owns
  Organization ||--o{ Contact : owns
  Organization ||--o{ Deal : owns
  Organization ||--o{ Activity : owns
  Organization ||--o{ SavedView : owns
  Organization ||--o{ ExportJob : owns
  Organization ||--o{ ImportJob : owns
  Organization ||--o{ AuditLog : owns
  Membership ||--o{ Lead : owns
  Membership ||--o{ Contact : owns
  Membership ||--o{ Deal : owns
  Membership ||--o{ Activity : owns
  PipelineStage ||--o{ Lead : stages
  PipelineStage ||--o{ Deal : stages
  Lead ||--o| Contact : converts_to
  Lead ||--o{ Deal : sources
  Contact ||--o{ Deal : primary_contact
  Lead ||--o{ Activity : timeline
  Contact ||--o{ Activity : timeline
  Deal ||--o{ Activity : timeline
```

Entity ownership map:

- `Organization`
  Prisma model: `prisma/schema.prisma` → `model Organization`
  Primary service: `src/services/organizationService.ts`
- `User`
  Prisma model: `prisma/schema.prisma` → `model User`
  Primary service: `src/services/authService.ts`
- `Membership`
  Prisma model: `prisma/schema.prisma` → `model Membership`
  Primary service: `src/services/organizationService.ts`
- `Invitation`
  Prisma model: `prisma/schema.prisma` → `model Invitation`
  Primary service: `src/services/organizationService.ts`
- `Pipeline`
  Prisma model: `prisma/schema.prisma` → `model Pipeline`
  Primary service: `src/services/pipelineService.ts`
- `PipelineStage`
  Prisma model: `prisma/schema.prisma` → `model PipelineStage`
  Primary service: `src/services/pipelineService.ts`
- `Lead`
  Prisma model: `prisma/schema.prisma` → `model Lead`
  Primary service: `src/services/leadService.ts`
- `LeadStatusHistory`
  Prisma model: `prisma/schema.prisma` → `model LeadStatusHistory`
  Primary service: `src/services/leadService.ts`
- `Contact`
  Prisma model: `prisma/schema.prisma` → `model Contact`
  Primary service: `src/services/contactService.ts`
- `Deal`
  Prisma model: `prisma/schema.prisma` → `model Deal`
  Primary service: `src/services/dealService.ts`
- `DealStageHistory`
  Prisma model: `prisma/schema.prisma` → `model DealStageHistory`
  Primary service: `src/services/dealService.ts`
- `Activity`
  Prisma model: `prisma/schema.prisma` → `model Activity`
  Primary service: `src/services/activityService.ts`
- `SavedView`
  Prisma model: `prisma/schema.prisma` → `model SavedView`
  Primary service: `src/services/savedViewService.ts`
- `ExportJob`
  Prisma model: `prisma/schema.prisma` → `model ExportJob`
  Primary service: `src/services/exportService.ts`
- `ImportJob`
  Prisma model: `prisma/schema.prisma` → `model ImportJob`
  Primary service: `src/services/importService.ts`
- `AsyncJob`
  Prisma model: `prisma/schema.prisma` → `model AsyncJob`
  Primary service: `src/services/jobService.ts`
- `AuditLog`
  Prisma model: `prisma/schema.prisma` → `model AuditLog`
  Primary service: `src/services/auditService.ts`
- `AssignmentHistory`
  Prisma model: `prisma/schema.prisma` → `model AssignmentHistory`
  Primary service: `src/services/leadService.ts` and `src/services/dealService.ts`

Why the `User` + `Membership` split matters:

- Identity is global in `model User`.
- tenant access is org-scoped in `model Membership`.
- org role lives on `Membership.role`, not `User`, which is why `src/lib/auth/session.ts` hydrates both user identity and active membership before `src/lib/middleware/withTenantGuard.ts` runs.
- `@@unique([organizationId, userId])` on `Membership` (`prisma/schema.prisma:247`) means one membership per user per org. The seed's `upsertMembership()` relies on that compound key (`prisma/seed.ts:46-67`).

---

## Schema facts that change how the code behaves

These are read directly from `prisma/schema.prisma`; line numbers are for that file unless stated.

### Foreign keys are single-column, so tenant consistency is the app's job

Every relation between tenant-owned models references only `id`, for example:

- `Lead.company` / `Lead.owner` / `Lead.stage`: lines 360-362
- `Contact.company` / `Contact.sourceLead`: lines 393, 396
- `Deal.company` / `Deal.primaryContact` / `Deal.sourceLead`: lines 427, 430-431
- `Activity.lead` / `.contact` / `.deal` / `.company`: lines 461-464

There is no composite `(organizationId, id)` key on any relation, so PostgreSQL will happily store an org-A activity pointing at an org-B deal. Services check tenant ownership for memberships, pipelines and stages, but not for company, contact, lead or deal references (see `docs/architecture/auth-and-tenant-isolation.md`, "Cross-tenant reference audit").

The ER diagram above draws `Organization ||--o{ Lead` and `Lead ||--o{ Activity` as if they were a tree. In the schema they are independent edges, and nothing forces the two paths to meet at the same organization.

### Unique constraints and what happens when they fire

| Constraint | Line | Who can trip it | What the API returns |
| --- | --- | --- | --- |
| `Organization.slug @unique` | 172 | `POST /api/platform/organizations` with a taken slug | generic `500` (`responses.ts:50-58` has no Prisma error mapping) |
| `User.email @unique` | 202 | not reachable via the API (org creation reuses an existing user, `organizationService.ts:58`, `72-79`) | n/a |
| `Invitation.token @unique` | 258 | random UUID (`organizationService.ts:162`) | n/a in practice |
| `Invitation @@unique([organizationId, email, status])` | 265 | inviting the same email twice while the first is `PENDING` | generic `500`: `inviteUser()` only checks existing *memberships* (`organizationService.ts:150-154`), not pending invitations |
| `Contact.sourceLeadId @unique` | 381 | double conversion of one lead (two concurrent `convert` calls) or `POST /api/contacts` with an already used `sourceLeadId` | generic `500`; the transaction rolls back |
| `SavedView @@unique([organizationId, ownerMembershipId, resource, name])` | 490 | creating a second view with the same name | generic `500` |
| `Pipeline @@unique([organizationId, key])` | 283 | only `provisionDefaultPipeline`, which checks first (`pipelineService.ts:24-29`) | n/a |
| `PipelineStage @@unique([pipelineId, key])`, `([pipelineId, position])` | 307-308 | only provisioning | n/a |

The pattern is consistent: the database is the last line of defence for uniqueness, but the HTTP layer reports every such collision as `internal_server_error`, not `409`.

### `Contact.sourceLeadId` is both a link and a state flag

`Lead.convertedContact` (line 365) is the back-relation of the unique `Contact.sourceLeadId` (lines 381, 396). `convertLead()` treats "a contact exists with this `sourceLeadId`" as "already converted" (`src/services/leadService.ts:221-223`), separately from `Lead.status`. Two consequences:

- `POST /api/contacts` accepts `sourceLeadId` (`src/lib/validation/contactSchemas.ts:21`, `src/services/contactService.ts:79`) without checking the lead's status or tenant, so a plain contact create can mark any lead as converted.
- The seed already produces this state: contact Casey Nguyen is created with `sourceLeadId: leadB.id` (`prisma/seed.ts:232-241`) while lead B (Taylor Singh) stays `WORKING` (`prisma/seed.ts:196-208`). Converting Taylor Singh in the demo returns `409 lead_already_converted`.

### Models and enum values with no code path

Verified by searching `src/`:

- `Company` (lines 312-332) has no route, service or repository. Leads, contacts, deals and activities accept `companyId`, but no API can create a company and the seed creates none.
- `Attachment` (lines 537-556) is never read or written.
- `ExportJobStatus.PROCESSING` and `FAILED`, `ImportJobStatus.PARSING` and `FAILED`, and every `InvitationStatus` except the default `PENDING` are never set by `src/`. The job runner jumps exports straight to `COMPLETED` (`src/services/jobService.ts:35-42`) and imports to `APPLIED` (`jobService.ts:93-101`).
- `ImportResource.LEAD` and `COMPANY` are unreachable: the import schema is `z.literal(ImportResource.CONTACT)` (`src/lib/validation/exportSchemas.ts:18`).
- `ActivityStatus` exists (lines 108-112, default `OPEN` at line 450), but no code path ever marks an activity `COMPLETED` or sets `completedAt`.

### Two definitions of "overdue"

- Dashboard: `status: OPEN` and `dueAt < now` (`src/services/reportingService.ts:52-58`).
- Activity list `overdueOnly`: `completedAt: null` and `dueAt < now` (`src/services/activityService.ts:32-36`).
- `activityRepository.countOverdue()` also uses `completedAt: null` (`src/repositories/activityRepository.ts:49-57`) but has no callers.

Today they agree only because nothing ever changes `status` or `completedAt`. The first "complete activity" feature will have to update both fields or the dashboard and the list will drift apart.

### Who writes which history table

| Table | Written by | Not written by |
| --- | --- | --- |
| `LeadStatusHistory` | `createLead`, `transitionStatus`, `convertLead` (`leadService.ts:128-134`, `178-184`, `251-257`) | the seed (seeded leads have no history rows) |
| `DealStageHistory` | `createDealInTransaction`, `moveDealStage` (`dealService.ts:154-160`, `98-104`) | the seed |
| `AssignmentHistory` | `createLead` (`leadService.ts:136-144`), `createDealInTransaction` (`dealService.ts:162-170`) | contacts, activities, conversion's contact, CSV import. There is also no "reassign" endpoint at all. |
| `AuditLog` | every service write except the job runner | `jobService.processDueJobs()`: imported contacts and completed exports leave no audit row |

### Seed shape (what you will see after `npm run db:seed`)

- Two orgs: Northwind (`ACTIVE`, `GROWTH`) and Apex (`TRIALING`, `ENTERPRISE`) (`prisma/seed.ts:70-103`).
- Six users; Northwind has admin, manager, rep, read-only and the platform admin as a second org admin (`prisma/seed.ts:137-157`). Apex has one admin and no CRM rows.
- CRM rows are created only when Northwind has zero leads (`prisma/seed.ts:173-177`), so re-running the seed does not duplicate them.
- Three leads (NEW, WORKING, QUALIFIED), one contact, one deal in the Proposal stage, two activities due in 24h/48h, one org-wide saved view, one pending invitation (`prisma/seed.ts:178-313`).

### Exercises

- **Goal:** prove to yourself that the schema alone cannot stop a cross-tenant reference. **Check:** for each relation listed above, find the `@relation(fields: …, references: …)` line and confirm `references: [id]` with no `organizationId`. Expected: all of them.
- **Goal:** predict the HTTP status for a duplicate invitation. **Check:** follow `organizationService.inviteUser()` (`:149-189`) into `invitationRepository.create()` and then `route()` → `errorResponse()` (`src/lib/http/responses.ts:23-59`). Expected answer: `500 internal_server_error`, because Prisma's unique-constraint error is neither a `ZodError` nor an `AppError`.
- **Goal:** explain why converting the seeded "Taylor Singh" lead fails. **Check:** the seed lines quoted above, then `leadRepository.findById()` including `convertedContact` (`src/repositories/leadRepository.ts:62`).
