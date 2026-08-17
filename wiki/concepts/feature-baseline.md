---
title: Feature Baseline (F-001 to F-026)
type: concept
tags: [features, mvp, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Feature Baseline (F-001 to F-026)

The 26-feature MVP baseline for [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) Year 1, with priorities and acceptance criteria (see [source](../sources/2026-07-31-master-business-architecture.md)).

## In-scope MVP Year 1

| Code | Feature | Priority | Owner |
|---|---|---|---|
| F-001 | Event Setup | Must Have | Admin |
| F-002 | Schedule Publish | Must Have | Admin/System |
| F-003 | Event Landing Page | Must Have | Participant |
| F-004 | Registration Form | Must Have | Participant/System |
| F-005 | Duplicate Registration Check | Must Have | System |
| F-006 | Quota Management | Must Have | Admin/System |
| F-007 | Waitinglist | Must Have | System/Support |
| F-008 | QR Ticket Generation | Must Have | System |
| F-009 | WA/Email Ticket Delivery | Must Have | System/Support |
| F-010 | Reminder H-1/Hari-H | Should Have | System/Admin |
| F-011 | QR Scanner Check-in | Must Have | Panitia |
| F-012 | Manual Check-in Override | Must Have | Panitia/Admin |
| F-013 | Online Attendance | Should Have | Participant/System |
| F-014 | Payment/Infaq/HTM Monitoring | Conditional | Finance |
| F-015 | Resend Ticket | Must Have | Support |
| F-016 | Notification Log | Must Have | System/Support |
| F-017 | Admin Dashboard | Must Have | Owner/Admin |
| F-018 | Panitia/Scanner Dashboard | Must Have | Panitia |
| F-019 | Finance Dashboard | Conditional | Finance |
| F-020 | Support Dashboard | Should Have | Support |
| F-021 | Materials / Recap | Should Have | Content |
| F-022 | Community Highlights | Could Have | Content |
| F-023 | Feedback Form | Should Have | Participant/Admin |
| F-024 | Event Archive | Must Have | Admin/System |
| F-025 | Audit Log | Must Have | System |
| F-026 | TQC Entry Point | Must Have | Admin/Participant |

## Out of scope MVP Year 1

Full LMS, full tahsin app, teacher/class/progress tahsin management, full subscription engine, complex marketing automation, advanced recommendation engine, multi-tenant enterprise admin.

## Detailed acceptance criteria for the trickiest features

**F-002 Schedule Publish:** admin sets/changes `publish_at` before publish; system blocks publish if required fields incomplete; event hidden before publish time; system auto-changes status at `publish_at`; manual publish restricted to authorized roles; all schedule changes audit-logged; publish job failure surfaces as a dashboard warning; cancelled events never appear publicly.

**F-005 Duplicate Registration Check:** checks existing registration by event + WhatsApp; duplicate attempt does not create a new active ticket; participant instead receives their existing registration status; support can look up the existing registration; duplicate attempts can be logged.

**F-007 Waitinglist:** participant enters waitinglist when quota is full; system assigns a queue number; participant is notified; admin/support can view the queue; support can offer a seat when one opens (audit-logged); waitinglist participants cannot check in as confirmed unless converted first.

**F-011/F-012 Check-in & Manual Override:** scanner validates ticket status; invalid/cancelled/waitinglist tickets are rejected; attendance is marked exactly once; duplicate scans are handled gracefully; manual override requires a reason and is audit-logged; dashboard distinguishes scanned vs. manual attendance.

**F-026 TQC Entry Point:** TQC appears as a program/unit/menu; platform can show a link/embedded access to the separate TQC tahsin app; kajian TQC can be created as an ordinary event; tahsin progress/class/teacher features are explicitly not built into the main platform in Year 1 — see [TQC boundary](../entities/terang-jakarta-digital-platform.md#tqc-boundary).

## Definition of done (applies to every feature)

1. Works end-to-end
2. Required validation implemented
3. Error state handled
4. Access control applied
5. Audit/notification log implemented where required
6. UI mobile-friendly
7. Owner/admin can verify the result
8. SOP impact documented
9. Traceability matrix updated
10. No critical bug remains for the agreed flow

## Release priority mapping

| Release | Focus | Features |
|---|---|---|
| R1 | Core Event Setup | F-001–F-006 |
| R2 | Ticketing & Notification | F-008, F-009, F-015, F-016, F-010 |
| R3 | Event Day Operations | F-011, F-012, attendance dashboard, issue queue |
| R4 | Finance & Support | F-014, F-019, unpaid queue, verification, refund notes |
| R5 | Post-Event | F-021, F-023, F-024 |
| R6 | Learning/Community Extension | Notes, speaker/MC directory, partner collaboration, TQC entry enhancement |

This maps onto the R0–R7 delivery releases in [Technical Architecture](technical-architecture.md) and the phase plan in [Roadmap & Release Plan](roadmap-release-plan.md) — the naming differs slightly between docs (feature-baseline R1–R6 vs. delivery-plan R0–R7); no reconciliation was done in the source material, flagging as a minor inconsistency.

The 2026-08-17 baseline update adds a third, priority-based framing (P0/P1/P2) alongside these release numberings — not a replacement, a different axis (implementation priority vs. delivery sequencing). P0: domain lock (Unit/Class/Run/Session + enrollment policy), guest-first public API, secure auth handoff, scoped RBAC, atomic inventory/idempotency, high-traffic waiting room, ticket/payment state consistency, secure online join, durable notification outbox, non-blocking scanner/exception tracker, secure export, sensitive-data redaction. P1: full Class-enrollment participant UX, mode switch, session-change impact, feedback/debrief, online-attendance reconciliation, hybrid readiness, activity center, consented recommendations. P2: deeper meeting-provider integration, partner/speaker portals, advanced recommendation, cross-unit insight, richer community portfolio.

## Open questions & recommended defaults (not yet locked)

Unlike DEC-001–010 (locked decisions), these started open with only a recommended default. **Resolved on 2026-07-31** after checking actual implementation state in `terangjakarta-web-backend` (`tj-api`) — see [Backend Implementation Status](backend-implementation-status.md) for the audit this was based on.

| Question | Original default | Resolved answer (2026-07-31) | Notes |
|---|---|---|---|
| Must every event have payment? | No | **Optional** (confirmed) | Matches `tj-api`: `sessions.price_min = 0` → free ticket, no payment step |
| Is online attendance mandatory Year 1? | Recommended, not blocking | **Yes** (confirmed) | Matches `tj-api`: `session_type = ONLINE` already implemented, unlimited capacity |
| Can an event have multiple sessions? | Later | **Yes** (confirmed) | Matches `tj-api`: `classes` (≈ Kegiatan/Series) has 1:N `sessions` (≈ Event/Sesi) already — this was already built, not deferred |
| Must all participants log in? | No for MVP | **Yes** (confirmed) | Matches `tj-api`: JWT + email/Google SSO required to book a ticket |
| Do participants have a profile? | Basic only | **Yes, basic** (confirmed) | `tj-api`'s `user_profiles` is actually richer than "basic" already (gender, DOB, occupation, full province/regency/district/village address) — flagged as a possible scope-creep-vs-intent mismatch, see [Backend Implementation Status](backend-implementation-status.md) |
| Does TQC appear in the main menu? | Yes, as entry point | **Unchanged — stays entry point only, TQC NOT merged into platform structurally** | Re-confirmed 2026-07-31 after a proposal to make TQC a full platform Unit was raised and explicitly rejected; DEC-002/DEC-003 and risk R-001 remain as originally locked — see [TQC boundary](../entities/terang-jakarta-digital-platform.md#tqc-boundary) |
| Are notes public? | Configurable, later | **Still undecided** | Not yet built in `tj-api`; remains open — see [Notes Experience](notes-experience.md) |
| Is WhatsApp mandatory? | Strongly recommended | **Yes** (confirmed) | Matches `tj-api`: WhatsApp (Fonnte gateway) + email dual notification, WA treated as primary channel |

Only one item remains genuinely open: whether notes can be public. Everything else is now a confirmed product decision, and — notably — most of them were already built into `tj-api` before this discussion happened, meaning the backend had implicitly already answered these questions in the same direction the product decision landed.

## Related

- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
- [Event Lifecycle](event-lifecycle.md)
- [Quality Gate](quality-gate.md)
- [Technical Architecture](technical-architecture.md)
