---
title: Terang Jakarta Digital Platform
type: entity
tags: [product, platform, event-management]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Terang Jakarta Digital Platform

The core product: a digital platform for Terang Jakarta to run event/community operations. Positioned as an "operating system for the community" — managing the participant journey from before an event to after it, not just an informational website (see [source](../sources/2026-07-31-master-business-architecture.md)).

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
Unit/Program (e.g. Terang Jakarta, TerangKids, Terang Learning, TQC)
  → Kegiatan/Series (e.g. WedClass, Elevaton, Daily Dose, Camp, Matra Perubahan)
    → Event/Sesi (a specific dated instance, e.g. "WedClass 12 Juli 2026")
```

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

## Related

- [Actors & Roles](actors-roles.md)
- [Feature Baseline](../concepts/feature-baseline.md)
- [Event Lifecycle](../concepts/event-lifecycle.md)
- [Technical Architecture](../concepts/technical-architecture.md)
- [Roadmap & Release Plan](../concepts/roadmap-release-plan.md)
- [Quality Gate](../concepts/quality-gate.md)
- [Risk Register](../concepts/risk-register.md)
