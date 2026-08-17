---
title: Event Lifecycle & SOP
type: concept
tags: [lifecycle, sop, reporting, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Event Lifecycle & SOP

Status lifecycle, transition rules, completeness standards, and stage-by-stage SOPs for events on the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

**Note on scope:** the status lifecycle below is the *Session's own* publish→archive status. A single ticket/registration carries several more state dimensions of its own (payment, waitinglist, refund, attendance...) — those are documented separately in "Ticket state is multi-dimensional" below, added in the 2026-08-17 baseline update.

## Status lifecycle

```
DRAFT → READY_FOR_REVIEW → SCHEDULED_PUBLISH → PUBLISHED → REGISTRATION_OPEN
→ REGISTRATION_CLOSED → ONGOING → COMPLETED → ARCHIVED
```

Exception states (can branch off from an active status): `CANCELLED`, `RESCHEDULED`, `POSTPONED`, `FULL_OFFLINE`, `ONLINE_ONLY`, `WAITINGLIST_ONLY`.

## Key transition rules

| From | To | Rule |
|---|---|---|
| DRAFT | READY_FOR_REVIEW | Required fields complete |
| READY_FOR_REVIEW | SCHEDULED_PUBLISH | `publish_at` is set |
| SCHEDULED_PUBLISH | PUBLISHED | System auto-publishes at `publish_at` |
| REGISTRATION_OPEN | FULL_OFFLINE | Offline quota reaches limit |
| FULL_OFFLINE | WAITINGLIST_ONLY | Waitinglist remains available |
| COMPLETED | ARCHIVED | Recap/reporting finished or archive date reached |
| Any active status | CANCELLED/RESCHEDULED/POSTPONED | Requires admin reason + notification |

## Completeness standard before publish

Required: event title, program/unit, series/kegiatan, event date/time (with timezone), event mode, registration rule, publish schedule (if scheduled). Conditional: location/online link (per mode), offline quota (for offline/hybrid), payment/infaq/HTM rule (for paid events). Recommended: speaker/MC info, description, poster, support contact.

This feeds directly into the [Quality Gate](quality-gate.md) publish blockers.

## SOP by stage

- **Planning:** confirm concept → program/unit → format → date/time/location → speaker/MC → quota → registration/payment rule → support PIC → create draft → submit for review/schedule.
- **Publish:** completeness check → set `publish_at` → preview landing → confirm CTA/status behavior → confirm notification template → move to SCHEDULED_PUBLISH → system validates and auto-publishes → publish action logged.
- **Registration:** accept only if status allows → validate mandatory fields → duplicate check → quota check → assign confirmed/waitinglist/pending payment → generate ticket → notify → support monitors/resends failed notifications.
- **Payment/Infaq:** finance monitors unpaid list → verifies manually → adds notes → verification triggers ticket/confirmation → refund/cancel notes handled on event changes.
- **Event Day:** panitia opens scanner dashboard → tests scanner before doors open → QR scan performed → manual override only when needed (reason recorded) → issues escalated → attendance dashboard reviewed.
- **Post-Event:** content uploads materials → drafts official recap → curates community highlights → admin reviews attendance/feedback → event marked completed → archived.

## Ticket state is multi-dimensional

A ticket is never one `ticket_status` enum mixing registration, waitinglist, payment, refund, confirmation, mode-switch, reschedule, and attendance together. The UI can show one summary status, but the underlying data is 9 orthogonal dimensions:

| Dimension | Canonical values |
|---|---|
| `ticket_lifecycle` | ACTIVE, CANCELLED, EXPIRED, COMPLETED |
| `registration_admission` | PENDING, WAITING_PAYMENT, CONFIRMED, WAITINGLIST |
| `waitinglist_lifecycle` | NOT_APPLICABLE, WAITLISTED, OFFERED, OFFER_CLAIMED, PROMOTED, DECLINED, OFFER_EXPIRED, REMOVED — full mechanics in [Waitinglist Lifecycle](waitinglist-lifecycle.md) |
| `payment_status` | PENDING, PROOF_SUBMITTED, UNDER_REVIEW, REQUIRES_ACTION, PARTIAL, CONFIRMED, REJECTED, EXPIRED, CANCELLED, RECONCILIATION_REQUIRED, WAIVED — full mechanics in [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md) |
| `refund_adjustment_status` | NOT_REQUIRED, REFUND_REQUESTED, REFUND_REVIEW, REFUND_PROCESSING, PARTIAL_REFUND, REFUNDED, REFUND_FAILED, CREDIT_ISSUED, ADJUSTED |
| `attendance_confirmation_status` | NOT_REQUIRED, PENDING, CONFIRMED, DECLINED, EXPIRED |
| `mode_change_status` | NONE, PENDING, APPROVED, REJECTED, EXPIRED |
| `schedule_ack_status` | NOT_REQUIRED, REQUIRED, ACKNOWLEDGED |
| `attendance_status` | NOT_STARTED, PRESENT, PROVISIONAL, NO_SHOW, VERIFICATION_REQUIRED |

Key rules:

- `payment_status = CONFIRMED` stays true historically even after a later partial/full refund — refund doesn't overwrite payment history, it's a separate dimension.
- `REFUND_PENDING` is a deprecated/ambiguous alias — must map to `REFUND_REQUESTED`, `REFUND_REVIEW`, or `REFUND_PROCESSING`.
- `WAITINGLIST` (a `registration_admission` outcome) and `WAITLISTED` (a `waitinglist_lifecycle` state) are related via explicit mapping, not interchangeable aliases.

## Session-wide change, reschedule, and cancellation

Material Session changes (`MODE_CHANGE`, `RESCHEDULE`, `VENUE_CHANGE`, `SEAT_MAP_OR_ZONE_CHANGE`, `CANCELLATION`) are never a simple dropdown edit — they follow an impact-aware lifecycle:

```
DRAFT → IMPACT_REVIEW → APPROVED → APPLYING → APPLIED
  → NOTIFICATION_PENDING / NOTIFIED
  → ACK_REQUIRED / ACKNOWLEDGED (if policy requires it)
  → CLOSED
```

`RECONCILIATION_REQUIRED` is the escape hatch when apply/reconciliation isn't certain yet. The flow: preview impact → reason/approval → transactional migration/compensation → capacity/seat/waitinglist adjustment → payment/refund/credit adjustment → ticket validity update → notification → acknowledgement (if needed) → audit.

Rules by scenario:

- **Cancellation before payment confirmed:** cancel the active payment attempt if the provider allows it, release inventory/seat hold exactly once, close any related waitinglist offer; no refund is created since there was no confirmed/captured payment (unless duplicate/captured evidence needs reconciliation).
- **Cancellation after payment confirmed:** ticket/entitlement becomes cancelled per the accepted lifecycle, refund/credit/adjustment policy applies explicitly, payment/audit history is preserved.
- **Reschedule:** one of `AUTO_CONTINUE`, `ACK_REQUIRED`, or `RECONFIRM_REQUIRED` — ticket stays tied to the same Session, deadlines recompute server-side, participants who can't make the new time get a clear cancellation/refund/credit path.
- **Venue/seat-map/zone change:** current seat kept if identity/mapping still valid, otherwise a controlled reassignment/target-hold flow; never a silent downgrade of a paid zone.
- **Partial Class change (`FULL_SERIES`/`MIXED`):** cancelling/changing one Session doesn't touch the rest of the Class enrollment; affected-Session entitlement is handled separately with explicit prorated refund/credit; required-Session waitinglist/capacity updates accordingly.
- **Waitinglist cleanup on cancellation:** no new waitinglist promotions happen, active offers close deterministically, reserved target inventory releases, participants get a clear status/notification.

## Attendance, scanner, and exception desk

Scanner/business check-in decisions are a small, closed set: `ALLOW`, `ALLOW_WITH_WARNING`, `REVIEW_REQUIRED`, `DENY`. `SYSTEM_ERROR`, `DEGRADED_SERVICE`, `SYNC_PENDING`, and `OFFLINE` are operational/recovery states, not authorization decisions equivalent to ALLOW/DENY — and "Retry" is a recovery action, not its own business state. Non-blocking principle: scan → decision → check-in or provisional status → case if needed → scanner moves to the next participant immediately. Scanner UI is deliberately narrow — it cannot open payment proof, confirm payment, edit participant data, export, or change capacity.

Exception Desk cases (payment mismatch, wrong upload, ticket not found, duplicate account, mode mismatch, provisional approval, escalation) follow: `OPEN → ASSIGNED → INVESTIGATING → WAITING_PARTICIPANT → RESOLVED → CLOSED`, with `REOPENED` available.

**Pre-event attendance confirmation:** default `confirmation_opens_at = starts_at - 6 hours` (configurable per Session, always a server timestamp — Frontend never hardcodes it). Participant confirms HADIR/CONFIRM or declines TIDAK_HADIR/DECLINE. No-response does **not** auto-cancel unless policy explicitly allows it; a paid ticket can never auto-cancel/release its seat without a refund/reconciliation policy behind it. `REQUIRED_AUTO_CANCEL` is only usable on free/zero-cost tickets if admin policy turns it on.

## Feedback and post-event experience

```
Attendance finalization → recap/material → participant feedback → internal debrief → improvement action → recommendation for next Session
```

Feedback covers benefit, content, speaker, operations, mode experience, technical issues, suggestions, next-topic interest, with an anonymous option. Speakers/partners receive aggregated or moderated feedback, never raw participant responses. The "You said, we improved" pattern is the explicit follow-up mechanism so participants see their feedback actually changed something.

## Reporting minimum

| Report | Owner | Minimum fields |
|---|---|---|
| Event summary | Owner/Admin | Name, date, status, quota, registration count |
| Registration report | Admin | Registered, confirmed, waitinglist, pending payment |
| Attendance report | Panitia/Admin | Checked-in, no-show, online attendance, manual override |
| Payment report | Finance | Paid, unpaid, verified, refund/cancel notes |
| Notification report | Support/Admin | Sent, failed, resent, channel, timestamp |
| Feedback report | Owner/Admin | Rating, comment, NPS-style question |
| Recap report | Content | Materials published, recap status, highlights status |

## Audit log requirement

Required for: create/edit/delete event, status changes, publish schedule changes, manual publish, cancel/reschedule/postpone, quota changes, payment verification, refund/cancel notes, manual check-in, resend ticket, role/access changes, archive action.

Fields: `actor_id`, `actor_role`, `action`, `object_type`, `object_id`, `before_value`, `after_value`, `reason`, `timestamp`.

## Related

- [Feature Baseline](feature-baseline.md)
- [Quality Gate](quality-gate.md)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — business process flow
- [Risk Register](risk-register.md) — R-002 (publish before data complete), R-003 (schedule publish failure)
- [Waitinglist Lifecycle](waitinglist-lifecycle.md)
- [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md)
- [Registration, Queue & Capacity](registration-queue-and-capacity.md)
