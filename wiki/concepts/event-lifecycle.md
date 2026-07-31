---
title: Event Lifecycle & SOP
type: concept
tags: [lifecycle, sop, reporting, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Event Lifecycle & SOP

Status lifecycle, transition rules, completeness standards, and stage-by-stage SOPs for events on the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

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
