<!--
File: DECISIONS.md
Author: BarreiroReSird
Contributors: BarreiroReSird
Summary: Architecture decision records for Member-Pulse: database, authentication, roles, dues, ingestion, email, and API documentation.
-->

# Architecture Decision Records

This document records the significant architecture and design decisions made
for Member-Pulse. Each entry states the decision and the reasoning behind it.
Decisions are recorded in past tense as accepted; the system behavior they
describe is planned and has not been implemented yet. Entries are append
only; superseded decisions are marked rather than removed.

## ADR-001: PostgreSQL in Docker Compose for local development

**Decision:** Local development will use PostgreSQL in Docker Compose with a
persistent named volume.

**Rationale:** A single container Compose setup keeps onboarding simple,
guarantees a consistent database version across machines, and the named volume
will preserve data between restarts without manual backup steps. It also
avoids any dependence on a locally installed database server.

## ADR-002: Local authentication with mandatory TOTP for privileged roles

**Decision:** Authentication will be handled locally by the application, with
no external identity provider. Mandatory TOTP two factor authentication will
be required for owner/admin and treasurer accounts.

**Rationale:** Local authentication avoids third party dependencies and keeps
data within the deployment. Mandatory two factor authentication for
privileged roles will protect financial and administrative actions, which are
expected to be the highest risk operations in the system.

## ADR-003: RBAC roles: owner/admin, treasurer, reviewer, viewer

**Decision:** Access will be controlled through four roles:

- **owner/admin**: full administrative access, including user management.
- **treasurer**: financial operations such as dues, payments, and reversals.
- **reviewer**: reviews ingestion exceptions and the email approval queue.
- **viewer**: read only access to member and association data.

**Rationale:** The four roles map directly to the real world responsibilities
of a small association, and will provide least privilege access without the
complexity of a fully configurable permission matrix.

## ADR-004: FIFO dues allocation with credit remainder

**Decision:** Payments will be allocated to dues oldest first (FIFO). If a
payment exceeds the outstanding balance, the remainder will be retained as
member credit and applied to future dues.

**Rationale:** FIFO matches member expectations and association accounting
practice. The remainder will be retained as explicit credit, which avoids
silent loss of overpayments and keeps the ledger auditable.

## ADR-005: Fee changes preserve historical dues

**Decision:** Changes to fee amounts or schedules will apply only to future
dues. Dues already recorded will keep the amounts in effect when they were
created.

**Rationale:** Members must be billed at the rate that applied when the charge
arose. Historical amounts will be preserved, which keeps past statements
accurate and avoids retroactive disputes over changed fees.

## ADR-006: Member billing exemptions, discounts, and plans

**Decision:** The system will support per member billing rules: exemptions
from specific dues, percentage or fixed discounts, and recurring billing
plans that define what a member owes and when.

**Rationale:** Real associations do not bill every member identically.
Exemptions, discounts, and plans will be encoded as first class data, which
keeps dues calculation correct and auditable instead of relying on manual
adjustments.

## ADR-007: Manual reversals only; no hard deletes

**Decision:** Financial and member records will never be hard deleted.
Corrections will be performed through manual reversal entries that reference
the original record.

**Rationale:** The full history will be preserved, which keeps the audit
trail intact and prevents accidental or malicious loss of financial records.
Reversals will be explicit, reviewable actions rather than destructive edits.

## ADR-008: Dual member IDs with atomic descending plus one shift

**Decision:** Members will carry two identifiers: a stable internal ID and a
display facing member number. When a member number is retired or reassigned,
subsequent display numbers will be shifted atomically in descending order,
each increased by one.

**Rationale:** The stable internal key will be separate from the human facing
number, which allows the display numbering scheme to be reorganized without
breaking foreign references, ingestion mappings, or historical records. The
atomic shift will keep the numbering contiguous and consistent under
concurrent access.

## ADR-009: Port and adapter ingestion with event_time idempotency

**Decision:** External data sources will integrate through ports (interfaces)
with adapter implementations. Ingested events will be deduplicated by an
`event_time` key so replays do not create duplicate records.

**Rationale:** The port and adapter pattern will keep core domain logic
independent of source specific formats, so new integrations will be additive
rather than invasive. Idempotency on `event_time` will make retries and
replays safe by design.

## ADR-010: Mid day replay marks records as needs_recheck

**Decision:** When an ingestion replay occurs in the middle of a day, affected
records will be flagged as `needs_recheck` rather than silently updated or
skipped.

**Rationale:** Replayed events may reflect corrections or late arriving data.
Records will be flagged for recheck, which surfaces these cases to a human
reviewer instead of letting potentially stale or conflicting data pass
unnoticed.

## ADR-011: needs_recheck blocks outbound dispatch until approval and send

**Decision:** Records flagged as `needs_recheck` will block dispatch of any
related outbound communication. The flag must be resolved by a reviewer, and
the message must then complete the human approval queue and be sent, before
dispatch proceeds.

**Rationale:** A record under recheck may contain uncertain or conflicting
data. Dispatch will be blocked to prevent members from receiving
communications based on data still under verification, which preserves trust
in outbound messages.

## ADR-012: Human email approval queue with subject and body editing

**Decision:** Outbound email will never be sent automatically. All messages
will enter a human approval queue where a reviewer can edit the subject and
body before release.

**Rationale:** Associations will communicate with members under their own
name; erroneous or inappropriate automated sends carry reputational and legal
risk. Mandatory human review will keep communication accurate and accountable.

## ADR-013: Swagger restricted to local and development environments

**Decision:** API documentation (Swagger/OpenAPI) will be exposed only in
local and development environments, never in production.

**Rationale:** Publicly exposed API schemas reveal internal structure and
attack surface. Restricting Swagger to non production environments will
preserve developer convenience without compromising production security
posture.

## ADR-014: Angular frontend and .NET backend in a monorepo

**Decision:** The frontend will be built with Angular as a responsive
progressive web app, and the backend will be built with .NET (ASP.NET Core).
Both will live inside a single monorepo.

**Rationale:** Angular provides a component based framework with strong tooling
for responsive, installable PWAs across the target platforms. ASP.NET Core
provides a mature, strongly typed backend that pairs well with structured
domain logic such as dues allocation and ingestion pipelines. A monorepo keeps
the frontend, backend, and shared contracts versioned together, which suits a
project of this size. API documentation will remain restricted to local and
development environments as decided in ADR-013.
