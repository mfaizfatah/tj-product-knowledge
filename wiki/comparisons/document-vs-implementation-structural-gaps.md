---
title: Document vs. Implementation — Structural Gaps
type: comparison
tags: [gap-analysis, tj-api, master-baseline, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md, ../sources/2026-07-31-tj-api-backend-audit.md, ../sources/2026-07-31-feature-specs.md]
---

# Document vs. Implementation — Structural Gaps

Where the [Master Business Architecture document](../sources/2026-07-31-master-business-architecture.md)'s domain model diverges structurally from what's actually built in `tj-api` (`terangjakarta-web-backend`), as of the 2026-07-31 codebase audit. "Structural" here means schema/data-model/role-model shape — not missing UI polish or small feature gaps.

## Summary table

| Area | Document specifies | `tj-api` actually has | Wiki detail |
|---|---|---|---|
| Domain hierarchy | `Unit → Class → optional Class Run/Batch/Edition → Session` (4 levels, Run optional) | `classes 1:N sessions` — 2 levels. No `units`/`programs` table at all; no Class Run/Batch/Edition concept | [Terang Jakarta Digital Platform § Platform hierarchy](../entities/terang-jakarta-digital-platform.md#platform-hierarchy), [Backend Implementation Status § Structural gap](../concepts/backend-implementation-status.md#structural-gap-to-flag-for-planning) |
| Actor/role model | ~17 distinct scoped actors (Super Admin/Owner/Unit Admin/Class Admin/Session Admin/Panitia/Exception Desk/Finance/Support/Content/MC/Speaker/Partner/Auditor/DevOps), each `GLOBAL`/`UNIT`/`CLASS`/`SESSION`/`OWN`-scoped | Only `USER` \| `ADMIN` in the JWT role model — no role separation at all | [Actors & Roles](../entities/actors-roles.md), [Backend Implementation Status](../concepts/backend-implementation-status.md) row F-017–020 |
| Ticket/registration state | 9 orthogonal dimensions (`ticket_lifecycle`, `registration_admission`, `waitinglist_lifecycle`, `payment_status`, `refund_adjustment_status`, `attendance_confirmation_status`, `mode_change_status`, `schedule_ack_status`, `attendance_status`) | One `tickets.status` field: `CONFIRMED` \| `WAITING_PAYMENT` \| `CANCELLED` | [Event Lifecycle § Ticket state is multi-dimensional](../concepts/event-lifecycle.md#ticket-state-is-multi-dimensional), [tj-api Ticketing & Session Lifecycle](../concepts/tj-api-ticketing-lifecycle.md) |
| Payment state/methods | 11 `payment_status` values, multiple method types (manual, provider QRIS, VA, e-wallet, generic adapter), full refund/credit/adjustment lifecycle, reconciliation cases, settlement tracking | 4 `payments.status` values (`PENDING`/`CONFIRMED`/`REJECTED`/`EXPIRED`), `MANUAL` provider only, **no refund/credit/adjustment lifecycle at all**, no reconciliation-case system, no settlement tracking | [Payment Domain & Reconciliation § Gap vs. current tj-api implementation](../concepts/payment-domain-and-reconciliation.md#gap-vs-current-tj-api-implementation), [tj-api Payment](../concepts/tj-api-payment.md) |
| Payment verification model | Manual proof upload is explicitly **never** itself a verification event | `TICKET` payments **auto-confirm** on proof upload — direct contradiction, not just a missing feature | Same as above — flagged as a genuine open product decision, not silently reconciled |
| Assigned seat / venue | Full seat state machine (`AVAILABLE`/`HELD`/`ASSIGNED`/`BLOCKED`), venue zones, per-zone ticket offers/pricing | `sessions.capacity` is a single integer. No seat identity, no seat map, no zone/ticket-offer-bucket concept in the schema at all | [Assigned Seat & Venue](../concepts/assigned-seat-and-venue.md) |
| Class enrollment policy | `PER_SESSION`/`FULL_SERIES`/`MIXED`, package payment, required-session capacity guarantee (`GUARANTEE_REQUIRED_SESSIONS`) | Users register per-Session directly; no Class-level enrollment-policy field, no package payment, no required-session allocation-set concept | [Registration, Queue & Capacity](../concepts/registration-queue-and-capacity.md), [tj-api Ticketing & Session Lifecycle](../concepts/tj-api-ticketing-lifecycle.md) |
| Mode switch (Offline↔Online) | First-class self-service flow with its own `mode_change_status` (NONE/PENDING/APPROVED/REJECTED/EXPIRED), price-difference/top-up handling | No dedicated endpoint or state — switching a `HYBRID` ticket's mode is cancel + rebook | [Event Lifecycle § Ticket state is multi-dimensional](../concepts/event-lifecycle.md#ticket-state-is-multi-dimensional), [tj-api Ticketing & Session Lifecycle § Session types](../concepts/tj-api-ticketing-lifecycle.md#session-types-three-not-two) |
| Notification reliability | Durable notification intent/outbox committed atomically with the business transaction, before async provider delivery | Fire-and-forget dispatch, no persistence table, no outbox — confirmed absent by design | [Technical Architecture § High-traffic architecture outcome](../concepts/technical-architecture.md#high-traffic-architecture-outcome-3000-participants) |
| Audit log richness | `before_value`/`after_value`/`reason` fields; sensitive actions including login/register audited | Leaner schema (`actor_id`/`action`/`resource_type`/`resource_id`/`status`/`error_message`), no before/after/reason; login/register explicitly excluded (no actor context yet) | [tj-api Admin Operations & Audit Trail § Audit trail](../concepts/tj-api-admin-ops.md#audit-trail-actual-implementation) |
| Exception Desk / case tracking | Formal Exception Case entity with its own lifecycle (`OPEN`/`ASSIGNED`/`INVESTIGATING`/`WAITING_PARTICIPANT`/`RESOLVED`/`CLOSED`/`REOPENED`) | No case-tracking table found in the schema or feature specs | [Event Lifecycle § Attendance, scanner, and exception desk](../concepts/event-lifecycle.md#attendance-scanner-and-exception-desk) |

## Reading the gaps

Most of these aren't bugs — the document is a **target architecture spec**, and `tj-api` is a Year-1 MVP that deliberately implemented a simpler slice of it (see [Feature Baseline](../concepts/feature-baseline.md), P0 scope). Two rows deserve different treatment than "not built yet":

1. **Role model** is the widest gap in practice: almost the entire actor/workspace/scope model in the document assumes fine-grained roles (Owner vs. Unit Admin vs. Class Admin vs. Session Admin vs. Finance vs. Support vs. Exception Desk...) that map to *nothing* in the current JWT role model (`USER`/`ADMIN` only). Every RBAC rule in [RBAC & Privacy Rules](../concepts/rbac-privacy.md) and [Actors & Roles](../entities/actors-roles.md) is currently enforced by convention/process, not by the system.
2. **Payment verification model is a direct contradiction**, not a missing feature: the document's rule ("proof upload is never itself verification") and `tj-api`'s actual behavior (proof upload *is* the verification event for TICKET payments) can't both be true at once. This needs an explicit product decision — accept `tj-api`'s auto-confirm as the intended Year-1 simplification, or treat it as a defect to fix — see [Payment Domain & Reconciliation](../concepts/payment-domain-and-reconciliation.md).

Everything else (Unit table, Class Run, assigned seat, class enrollment policy, mode-switch as a first-class flow, durable outbox, exception case tracker) reads as intentionally deferred capability — consistent with the document's own P1/P2 priority framing — rather than contradiction.

## Related

- [Backend Implementation Status](../concepts/backend-implementation-status.md) — full feature-by-feature built/partial/not-built table
- [Payment Domain & Reconciliation](../concepts/payment-domain-and-reconciliation.md)
- [Assigned Seat & Venue](../concepts/assigned-seat-and-venue.md)
- [Registration, Queue & Capacity](../concepts/registration-queue-and-capacity.md)
- [Actors & Roles](../entities/actors-roles.md)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
