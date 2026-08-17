---
title: Terang Jakarta Digital Platform
type: entity
tags: [product, platform, event-management]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Terang Jakarta Digital Platform

The core product: a digital platform for Terang Jakarta to run event/community operations. Positioned as an "operating system for the community" — managing the participant journey from before an event to after it, not just an informational website (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Architecture reading model

The platform's end-to-end shape, from the 2026-08-17 baseline update:

```
PUBLIC DISCOVERY / TRUST
  ↓
Unit → Class → optional Class Run/Batch → Session
  ↓
PROTECTED ACTION
  ↓
AUTH + SAFE RETURN INTENT
  ↓
REGISTRATION / QUEUE / WAITINGLIST
  ↓
INVENTORY / OFFER / CAPACITY
  ↓
ASSIGNED SEAT (only if enabled)
  ↓
PAYMENT / VERIFICATION / RECONCILIATION
  ↓
REFUND / ADJUSTMENT (orthogonal lifecycle)
  ↓
TICKET / CONFIRMATION
  ↓
OFFLINE / ONLINE / HYBRID ATTENDANCE
  ↓
RECAP / MATERIAL / FEEDBACK / HISTORY
```

Non-negotiable invariants worth knowing product-wide (not exhaustive — see [source](../sources/2026-07-31-master-business-architecture.md) for the full list):

- Guest-first discovery works without login; login only appears at the point of a protected/transactional action, and login itself is never treated as a seat hold.
- `Session` is the canonical domain entity; `Event` is UI/marketing language for the same thing — a route like `/events/...` doesn't imply a separate `Event` table.
- Payment and refund/adjustment are **orthogonal** state dimensions — a refund never overwrites the fact that a payment was once confirmed (see [Event Lifecycle](../concepts/event-lifecycle.md)).
- Payment proof/redirect is not verification; only trusted server-side/provider evidence is.
- `OUTCOME_UNKNOWN` (timeout/connection-loss on an important mutation) prevents unsafe duplicate submission until the client reconciles canonical state.
- Group booking, ticket transfer, ticket resale, cash-on-site, and walk-in registration are all `DISABLED` by default until a capability is explicitly activated through the governed change process (see [Registration, Queue & Capacity](../concepts/registration-queue-and-capacity.md)).
- Provider names (Zoom, BRI/BNI/BCA, specific e-wallets) are implementation/provider choices, never Product-hardcoded constants — the capability names are provider-neutral ("Hybrid / Mode Switch / Secure Online Access", "Manual Bank Transfer", etc.).

## What it is / is not (Year 1)

**Is:** event and community operations platform, registration/ticketing system, check-in/attendance system, role-based operational dashboards, foundation for future learning/community growth.

**Is not (Year 1):** a full LMS, a full tahsin app (see [TQC boundary](#tqc-boundary)), a complex marketing CRM, a large subscription platform, an over-engineered enterprise system.

## Product principles

| Principle | Meaning |
|---|---|
| Event-first | Start from real event needs, not hypothetical future scope |
| Simple hierarchy | Unit/Program → Kegiatan/Series → Event/Sesi |
| Role-based operation | Each actor gets access/dashboard matched to their job — see [Actors & Roles](actors-roles.md) |
| Data as amanah (trust) | Participant/event data protected — audit log, access control, minimal collection |
| Modular growth | Features added without rebuilding — modular API/DB |
| No over-engineering | MVP focus, avoid heavy features before usage is validated |

## Platform hierarchy

```
Unit (e.g. Terang Jakarta, TerangKids, Terang Learning, Terang Quranic Center)
  → Class — durable program identity (e.g. WedClass, Leadership Camp, Parenting Class, Elevathon)
    → optional Class Run / Batch / Edition — one execution/cohort (e.g. "WedClass Batch 7")
      → Session — canonical domain entity for one occurrence; "Event" is the UI/marketing term for the same thing
```

"Class" is the same durable-program concept previously called Kegiatan/Series; "Session" is what the UI calls "Event/Sesi". A Class Run is only used when one execution genuinely needs its own enrollment window, cohort, required/elective Session set, package/pricing, or capacity — not just because there's a marketing label like "Batch". Direct `Class → Session` (no Run) stays valid when that separation isn't needed. A new Run never mutates a prior Run's enrollment/payment/attendance/history.

Class enrollment uses one of three policies, which determine how entitlement to Sessions is acquired:

| Policy | Meaning |
|---|---|
| `PER_SESSION` | Participant registers Session by Session; Class enrollment doesn't auto-grant entitlement to other Sessions |
| `FULL_SERIES` | One enrollment grants entitlement to the whole packaged set of Sessions; no individual Session picking in the normal flow |
| `MIXED` | Class has required Sessions (auto-included) plus optional/elective Sessions the participant picks separately |

Full mechanics of `FULL_SERIES`/`MIXED` capacity guarantees, package payment, and package-reservation race handling: [Registration, Queue & Capacity](../concepts/registration-queue-and-capacity.md).

## Scope by year

- **2026 — Foundation & Event Excellence:** event platform MVP, setup + schedule publish, registration/duplicate-check/quota/waitinglist, QR ticket + WA/email notification, scanner check-in + manual override, admin/panitia/finance/support dashboards, basic recap/feedback/archive, TQC as entry point only.
- **2027 — Learning Experience & Collaboration:** official recap enhancement, materials/notes, community highlights, speaker & MC directory, partner/community collaboration events, participant history, TQC modules expand within boundary (tahsin itself stays a separate app).
- **2028 — Ecosystem & Scale:** PWA/mobile, community intelligence & retention, advanced dashboards, deeper partner network, multi-program scale, optional monetization if mission-aligned.

Full detail: [Roadmap & Release Plan](../concepts/roadmap-release-plan.md).

## TQC boundary

TQC (tahsin/Quran recitation program) is explicitly **not** built as a full app inside the main platform in Year 1. The main platform only provides an entry point, embedded access/link, and lets TQC "kajian" (study sessions) use the ordinary event module if they're event-shaped. Tahsin placement, progress tracking, and recurring class scheduling stay in a dedicated TQC app.

| Area | Main platform | Dedicated TQC app |
|---|---|---|
| Kajian TQC as event | Yes | Optional |
| Tahsin placement | No | Yes |
| Tahsin learning progress | No | Yes |
| Recurring tahsin class schedule | No (Year 1) | Yes |
| General kajian materials | Yes | Optional |
| QR event check-in for kajian | Yes | Optional |

This boundary is treated as high-risk for scope creep — see [Risk Register](../concepts/risk-register.md) (R-001).

**Current-state lock (2026-08-17 update):** TQC is an official part of the ecosystem via a **TQC Hub** (intro, beginner-friendly programs, TQC kajian/events through the normal durable Class + optional Run + Session flow, product preview for TQC Tahsin and TQC Ramadan). Tahsin and Ramadan are explicitly `IN_DEVELOPMENT` — the current baseline has **no direct link, open-app, store CTA, deep-link, or universal-link** to those dedicated apps. Subscription CTA ("Ingatkan Saya" / "Dapatkan Kabar") only appears if the subscription capability is actually available — it's not assumed. Dedicated-app integration is `FUTURE_GATED`: it requires its own versioned contract/acceptance flow before it's treated as a current capability, not just a document that says it will happen.

**Beginner-first audience:** the platform is primarily designed for young adults new to Islam or unfamiliar with the community — no assumed prior religious knowledge, beginner-friendly event labeling, plain-language explanation of terms, clear "what you'll learn / what will happen" framing, and explicitly no religiosity score or guilt-based engagement mechanics.

## Business process flow (end-to-end)

```
Planning → Event Setup → Schedule Publish → Registration Open → Participant Registration
→ Quota/Payment/Waitinglist Validation → Ticket & Reminder → Event Day Check-in/Online Attendance
→ Session/Q&A/Interaction → Materials/Recap/Highlights → Feedback → Completed → Archived
```

This flow underlies [Event Lifecycle](../concepts/event-lifecycle.md), the [Feature Baseline](../concepts/feature-baseline.md), and dashboard design in [Actors & Roles](actors-roles.md).

## Key business rules

| ID | Rule |
|---|---|
| BR-001 | 1 WhatsApp number = 1 active ticket per event |
| BR-002 | Event cannot publish if required fields are incomplete |
| BR-003 | Offline quota controls seat availability; full quota → waitinglist |
| BR-004 | Online capacity can have its own separate rule |
| BR-005 | If payment is required, ticket only activates after valid payment |
| BR-006 | Manual check-in override restricted to specific roles |
| BR-007 | All notifications (WA/email) must be logged |
| BR-008 | Archive keeps history — past events are archived, not deleted |
| BR-009 | Full tahsin system is out of Year 1 scope |
| BR-010 | Role-based access is mandatory across all dashboards |

## Locked decisions

See [source](../sources/2026-07-31-master-business-architecture.md) for the full DEC-001–DEC-010 list. Core: Year 1 = event platform only; TQC stays boundary-limited; schedule publish and full event lifecycle (through archive) are MVP; role-based dashboards required for all operational actors; 3-year roadmap (2026/2027/2028); owner communication uses value language, not hard investment pitch.

## Current safety defaults (2026-08-17)

These are the platform's default-off/default-on switches — they only change through the governed contract-change process (see [Quality Gate](../concepts/quality-gate.md)), not by silently shipping a UI that assumes otherwise:

```
REQUIRED_SESSION_CAPACITY_POLICY = GUARANTEE_REQUIRED_SESSIONS
WAITLIST_PRIORITY_POLICY         = FIFO_ELIGIBLE_JOIN_TIME
WAITLIST_REENTRY_POLICY          = REENTRY_AT_END
GROUP_BOOKING                    = DISABLED
TICKET_TRANSFER                  = DISABLED
TICKET_RESALE                    = DISABLED
CASH_ON_SITE                     = DISABLED
WALK_IN_REGISTRATION             = DISABLED
```

If cash-on-site or walk-in registration is enabled later, it must still go through the same scoped inventory, identity, payment/reconciliation, receipt/audit, and event-day exception controls as any other registration path — not bypass the ledger.

## Business/entitlement, transaction, and control planes

Three ways the domain model is sliced, useful for orienting new work:

```
Business/entitlement plane:        Unit → Class (+ optional Run) → Session → inventory/offer/waitinglist → seat (if enabled) → payment → refund/adjustment → ticket → attendance
Transaction correctness plane:     Queue/Registration → Inventory Allocation → Optional Seat Hold → Payment Requirement/Attempt → Verification/Reconciliation → Ticket/Seat/Mode Entitlement → orthogonal Refund/Credit/Adjustment
Session-change plane:              Impact Review → Approval → Safe Migration/Compensation → Capacity/Seat/Waitinglist → Payment/Refund/Credit → Notification/Acknowledgement → Audit/Close
```

There's also a hard split between the **application control plane** (actor/role/scope/business action) and the **infrastructure control plane** (env/DB/server/secrets/deploy/backup/provider config) — neither automatically grants privilege in the other. A Super Admin application role doesn't imply infrastructure/DB/secrets access; DevOps infrastructure access doesn't imply Finance or participant-data mutation rights. See [Actors & Roles](actors-roles.md) and [RBAC & Privacy Rules](../concepts/rbac-privacy.md).

## Related

- [Actors & Roles](actors-roles.md)
- [Feature Baseline](../concepts/feature-baseline.md)
- [Event Lifecycle](../concepts/event-lifecycle.md)
- [Technical Architecture](../concepts/technical-architecture.md)
- [Roadmap & Release Plan](../concepts/roadmap-release-plan.md)
- [Quality Gate](../concepts/quality-gate.md)
- [Risk Register](../concepts/risk-register.md)
- [Registration, Queue & Capacity](../concepts/registration-queue-and-capacity.md)
- [Waitinglist Lifecycle](../concepts/waitinglist-lifecycle.md)
- [Assigned Seat & Venue](../concepts/assigned-seat-and-venue.md)
- [Payment Domain & Reconciliation](../concepts/payment-domain-and-reconciliation.md)
