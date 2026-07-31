---
title: Technical Architecture, Data Model & Scaling Triggers
type: concept
tags: [architecture, backend, scaling, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Technical Architecture, Data Model & Scaling Triggers

Year 1 stack, delivery plan, and trigger-based scaling policy for the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — deliberately low-budget and explicitly resistant to over-engineering (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Year 1 architecture

```
User Browser
  → Cloudflare DNS/CDN/WAF
    → Nginx Reverse Proxy
      → Single VM with Docker
        ├── React frontend
        ├── Golang API
        ├── PostgreSQL
        └── In-process scheduled jobs

External: Cloudflare R2 (storage), WAtZap (WhatsApp), Resend/Mailgun (email),
          New Relic (logs), Telegram (alerts), GitHub Actions + Container Registry (CI/CD)
```

## Explicit non-goals Year 1

No Kubernetes, Kafka, RabbitMQ, Redis (by default), microservices, service mesh, multi-region, read replica, separate worker service (unless triggered), full social-media API integration, or full marketplace architecture. Reason: not cost-effective at this stage.

## Data & storage rules

PostgreSQL: participant profiles, event/ticket/attendance, notes (title/summary/content/link — external link content itself is not guaranteed to persist), highlight metadata, highlight likes. Cloudflare R2: banners/flyers, compressed speaker/MC photos, material PDFs, exported CSVs (limited retention), compressed highlight thumbnails/snapshots (admin/content upload only). New Relic: logs. Notes file uploads: not MVP (see [Notes Experience](notes-experience.md)).

## Security baseline

Participant auth: OTP via WA/email. Speaker auth: magic link with expiry. Admin auth V1: simple key/session (individual accounts on roadmap). Super Admin: break-glass, audited, rotating key. OTP: 6 digits, 10-minute expiry, one-time use, failed attempts tracked. Ticket QR: contains ticket/registration code, validated server-side. Private notes: never visible to admin/owner. Future payment webhooks: server-side verification only. File upload: type/size restricted. Audit log: append-only for sensitive actions.

## Performance baseline

Check-in response < 1s normal condition; booking response < 2s; dashboard summary < 5s (Year 1); web ticket always available even if notification delivery fails; daily PostgreSQL backup; monthly restore test recommended.

## Suggested backend data model (key tables)

```
t_programs, t_series, t_events (mode, quota, publish_at, registration windows, status),
t_participants, t_registrations (status, payment_status, waitinglist_number, ticket_id),
t_tickets (ticket_code, qr_payload, status), t_attendances (checkin_method, override_reason),
t_notifications (channel, template_code, status, error_message), t_payments (status, verified_by),
t_event_materials, t_event_recaps, t_feedback, t_audit_logs
```

## Delivery release plan (R0–R7)

| Release | Goal | Exit criteria |
|---|---|---|
| R0 — Project Setup | Repo, DB migration, API routing, auth baseline, role model, staging | Healthcheck works; migration runs; auth/session ready |
| R1 — Event Management | Event CRUD, program/series mapping, publish_at, publish guard | Draft/schedule/publish flow works |
| R2 — Registration & Ticketing | Landing, form, duplicate check, quota, waitinglist, QR ticket | Duplicate prevented; full quota → waitinglist; ticket generated |
| R3 — Notification & Reminder | WA/email, notification log, failed list, H-1/day reminder | Delivery status visible; resend/retry works |
| R4 — Event Day Operations | Scanner, QR validation, attendance, manual override, issue queue | Valid QR works; invalid rejected; override requires reason |
| R5 — Finance & Support | Payment status, unpaid list, verification, notes, support dashboard | Pending visible; verification changes status; notes tracked |
| R6 — Post-Event Content & Archive | Materials, recap, highlights, feedback, archive | Recap visible; feedback stored; event archived |
| R7 — Learning/Community Extension | Notes, speaker/MC, partner metadata, participant history, TQC entry enhancement | No impact to core event flow |

Note: this R0–R7 numbering differs from the R1–R6 grouping used in [Feature Baseline](feature-baseline.md) — same rough order, different document, not reconciled in source.

## Worker/scheduler jobs

`publish_event_job` (every 1–5 min), `reminder_h1_job` (daily), `reminder_event_day_job` (hourly), `close_registration_job` (every 5–15 min), `archive_event_job` (daily), `notification_retry_job` (configurable).

## Scaling trigger matrix

Year 1 safe operating range: ≤8 events/month, ≤500 avg participants/event, ≤10,000 visits/day, ≤5,000 notifications/day, ≤20 concurrent admins, ≤10GB database.

| Escalation | Trigger |
|---|---|
| Split app/DB | >10,000 cumulative participants; >500 participants/event × 3 events; DB CPU >60% for 30min during event; DB >10GB |
| Add Redis cache | API P95 >500ms × 3 events; dashboard load >5s; event page views >10,000/day; OTP requests >1,000/day |
| Split worker service | Notifications >5,000/day; pending notification queue >500 for 15min; reminder delay >10min |
| Load balancer / multi-app | >100,000 visits/month; >300 concurrent registration surge; app CPU >70% sustained; >3 same-day events |
| Full Xendit/payment integration | >2 paid events/month; >100 payment transactions/month; manual reconciliation >2h/event; routine refunds |

No infrastructure is added ahead of its documented trigger — this is a hard technical quality-gate rule (see [Quality Gate](quality-gate.md)).

## Monitoring & alerting thresholds

API error >1% for 5min → critical/Telegram alert. API P95 >500ms for 10min → warning. CPU/memory >80% for 15min → warning. WA failed >5% → warning; >10% → critical (pause non-critical blast). Seat <10 → info alert to owner. Waitinglist >30 → warning (consider quota/session change).

## Related

- [Feature Baseline](feature-baseline.md)
- [Quality Gate](quality-gate.md)
- [Risk Register](risk-register.md) — R-015 through R-018 (technical/cost risk)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
