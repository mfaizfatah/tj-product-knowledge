# App Development Delivery Plan

## 1. Purpose

Dokumen ini menerjemahkan business architecture ke delivery plan development yang jelas, realistis, dan tidak melebar.

## 2. Development Principles

| Principle | Implementation Meaning |
| --- | --- |
| Event-first | Build event platform before learning/community expansion. |
| API-first enough | Backend API jelas untuk frontend, admin, scanner, future PWA. |
| Role-based | Permission dan dashboard berdasarkan role. |
| Audit-aware | Aksi penting harus tercatat. |
| Notification-ready | WA/email punya log dan fallback. |
| Scheduler-ready | Schedule publish dan reminder butuh worker/job. |
| No over-engineering | Jangan membangun LMS/tahsin penuh di Year 1. |


## 3. Technical Scope Impact

- Event module
- Event lifecycle/status engine
- Schedule publish job
- Registration module
- Duplicate check
- Quota/waitinglist module
- Ticket QR module
- Notification module
- Scanner/check-in module
- Payment/infaq/HTM support module
- Recap/material/feedback module
- Role dashboard
- Audit log
- TQC entry point

## 4. Recommended Release Plan

| Release | Goal | Features | Exit Criteria |
| --- | --- | --- | --- |
| R0 — Project Setup | Foundation dev ready | Repo, config, DB migration, API routing, auth baseline, role model, logging, staging | Healthcheck works; migration runs; auth/session baseline ready. |
| R1 — Event Management | Admin can create event and control publish readiness | Event CRUD, program/series mapping, status, publish_at, preview, publish guard, audit | Draft/schedule/publish flow works. |
| R2 — Registration & Ticketing | Participant can register and receive valid status/ticket | Landing, form, duplicate, quota, waitinglist, ticket QR, resend endpoint | Duplicate prevented; full quota goes waitinglist; ticket generated. |
| R3 — Notification & Reminder | WA/email delivery tracked | WA/email, template, notification log, failed list, H-1/day reminder | Delivery status visible; resend/retry manageable. |
| R4 — Event Day Operations | Panitia can check in reliably | Scanner, QR validation, attendance, manual override, lookup, issue queue | Valid QR works; invalid rejected; override requires reason. |
| R5 — Finance & Support | Paid/infaq event monitored manually | Payment flag/status, unpaid list, verification, notes, support dashboard | Pending visible; verification changes status; notes tracked. |
| R6 — Post-Event Content & Archive | Experience continues after event | Materials, recap, highlights, feedback, archive | Recap visible; feedback stored; event archived. |
| R7 — Learning/Community Extension | Extend after event stable | Notes, speaker/MC, partner metadata, participant history, TQC entry enhancement | No impact to core event flow. |


## 5. Suggested Backend Data Model

```text
t_programs(id, name, slug, description, status, created_at, updated_at)
t_series(id, program_id, name, slug, description, status, created_at, updated_at)
t_events(id, program_id, series_id, title, slug, description, event_mode, location_name, location_address, online_url, starts_at, ends_at, publish_at, registration_opens_at, registration_closes_at, status, offline_quota, online_quota, payment_required, payment_instruction, support_contact, is_archived, created_by, created_at, updated_at)
t_participants(id, full_name, whatsapp, email, city_optional, created_at, updated_at)
t_registrations(id, event_id, participant_id, selected_mode, registration_status, payment_status, waitinglist_number, ticket_id, source, notes, created_at, updated_at)
t_tickets(id, event_id, registration_id, ticket_code, qr_payload, status, generated_at, cancelled_at)
t_attendances(id, event_id, registration_id, attendance_mode, checkin_method, checked_in_by, checked_in_at, override_reason)
t_notifications(id, event_id, registration_id, channel, template_code, recipient, status, error_message, sent_at, created_at)
t_payments(id, event_id, registration_id, amount, payment_status, verified_by, verified_at, notes, created_at, updated_at)
t_event_materials(id, event_id, title, material_type, url_or_storage_key, visibility, created_by, created_at)
t_event_recaps(id, event_id, title, body, visibility, status, published_at, created_by, created_at)
t_feedback(id, event_id, registration_id, rating, comment, is_anonymous, created_at)
t_audit_logs(id, actor_id, actor_role, action, object_type, object_id, before_value_json, after_value_json, reason, created_at)
```

## 6. API Endpoint Baseline

```text
POST   /api/admin/events
GET    /api/admin/events
GET    /api/admin/events/:id
PUT    /api/admin/events/:id
POST   /api/admin/events/:id/schedule-publish
POST   /api/admin/events/:id/publish
POST   /api/admin/events/:id/cancel
POST   /api/admin/events/:id/reschedule
POST   /api/admin/events/:id/archive
GET    /api/public/events
GET    /api/public/events/:slug
POST   /api/public/events/:slug/register
GET    /api/public/registrations/status
GET    /api/admin/events/:id/registrations
POST   /api/admin/registrations/:id/convert-waitinglist
GET    /api/tickets/:ticket_code
POST   /api/admin/tickets/:id/resend
POST   /api/checkin/scan
POST   /api/checkin/manual
GET    /api/admin/events/:id/attendance
GET    /api/admin/events/:id/payments
POST   /api/admin/payments/:id/verify
POST   /api/admin/events/:id/materials
POST   /api/admin/events/:id/recap
POST   /api/public/events/:slug/feedback
```

## 7. Worker / Scheduler Requirements

| Job | Purpose | Frequency |
| --- | --- | --- |
| publish_event_job | Publish event when publish_at <= now | Every 1–5 minutes. |
| reminder_h1_job | Send H-1 reminders | Daily / scheduled. |
| reminder_event_day_job | Send event-day reminders | Hourly / scheduled. |
| close_registration_job | Close registration when registration_closes_at <= now | Every 5–15 minutes. |
| archive_event_job | Archive old completed events if configured | Daily. |
| notification_retry_job | Retry failed notifications if allowed | Configurable. |


## 8. Frontend Pages Baseline

### Public
- Home/Event Collection
- Event Detail Landing Page
- Registration Form
- Registration Status Page
- Ticket Page
- Online Attendance Page
- Recap/Materials Page
- Feedback Page

### Admin
- Admin Dashboard
- Event List
- Event Create/Edit
- Event Publish Checklist
- Participant List
- Waitinglist Queue
- Ticket Resend
- Attendance Dashboard
- Payment Dashboard
- Notification Log
- Recap/Materials Manager
- Feedback Summary
- Archive

### Panitia/Scanner
- Scanner Access
- QR Scanner
- Participant Lookup
- Manual Check-in
- Issue Queue

### Finance
- Payment/Unpaid List
- Payment Verification
- Refund/Cancel Notes

### Support
- Participant Lookup
- Resend Ticket
- Failed WA/Email List
- Support Notes

## 9. Final Lock

Development should follow the agreed flow:

```text
Planning → Event Setup → Schedule Publish → Registration → Ticket → Reminder → Check-in → Recap → Feedback → Archive
```

TQC full tahsin system remains outside Year 1 main platform scope.
