# Feature Baseline & Acceptance Criteria

## 1. Purpose

Dokumen ini mendefinisikan fitur baseline MVP Terang Jakarta Digital Platform beserta acceptance criteria agar dev, owner, dan operasional memiliki definisi selesai yang sama.

## 2. MVP Scope Decision

### In Scope MVP Year 1
- F-001 — Event Setup
- F-002 — Schedule Publish
- F-003 — Event Landing Page
- F-004 — Registration Form
- F-005 — Duplicate Registration Check
- F-006 — Quota Management
- F-007 — Waitinglist
- F-008 — QR Ticket Generation
- F-009 — WA/Email Ticket Delivery
- F-010 — Reminder H-1/Hari-H
- F-011 — QR Scanner Check-in
- F-012 — Manual Check-in Override
- F-013 — Online Attendance
- F-014 — Payment/Infaq/HTM Monitoring
- F-015 — Resend Ticket
- F-016 — Notification Log
- F-017 — Admin Dashboard
- F-018 — Panitia/Scanner Dashboard
- F-019 — Finance Dashboard
- F-020 — Support Dashboard
- F-021 — Materials / Recap
- F-023 — Feedback Form
- F-024 — Event Archive
- F-025 — Audit Log
- F-026 — TQC Entry Point

### Out of Scope MVP Year 1
- Full LMS
- Full tahsin app
- Teacher/class/progress tahsin management
- Subscription engine penuh
- Complex marketing automation
- Advanced recommendation engine
- Multi-tenant enterprise admin

## 3. Feature Baseline Table

| Code | Feature | Priority | Owner | Description |
| --- | --- | --- | --- | --- |
| F-001 | Event Setup | Must Have | Admin | Create/edit event, unit/program, series, title, date, mode, quota, speaker, location/link. |
| F-002 | Schedule Publish | Must Have | Admin/System | Admin set publish_at; system auto publish; publish guard blocks incomplete event. |
| F-003 | Event Landing Page | Must Have | Participant | Public page with detail, CTA, quota, event mode, state full/cancelled/post-event. |
| F-004 | Registration Form | Must Have | Participant/System | Form validation, WA/email, mode selection, clear submit result. |
| F-005 | Duplicate Registration Check | Must Have | System | 1 WA = 1 active ticket per event; duplicate attempt gets existing status. |
| F-006 | Quota Management | Must Have | Admin/System | Offline quota, confirmed count, available seat, safe quota reduction warning. |
| F-007 | Waitinglist | Must Have | System/Support | Waitinglist number, queue dashboard, offer seat flow. |
| F-008 | QR Ticket Generation | Must Have | System | Unique ticket ID, QR payload, ticket active/cancelled validation. |
| F-009 | WA/Email Ticket Delivery | Must Have | System/Support | Ticket and notification delivery with status log and resend. |
| F-010 | Reminder H-1/Hari-H | Should Have | System/Admin | Reminder job/manual trigger with notification log. |
| F-011 | QR Scanner Check-in | Must Have | Panitia | Scan QR, validate ticket, prevent duplicate check-in. |
| F-012 | Manual Check-in Override | Must Have | Panitia/Admin | Manual lookup/check-in with reason and audit log. |
| F-013 | Online Attendance | Should Have | Participant/System | Magic link or attendance code for online attendance. |
| F-014 | Payment/Infaq/HTM Monitoring | Conditional | Finance | Unpaid list, verification, payment notes, refund/cancel notes. |
| F-015 | Resend Ticket | Must Have | Support | Search participant and resend ticket with reason/log. |
| F-016 | Notification Log | Must Have | System/Support | Channel, recipient, template, status, timestamp, error message. |
| F-017 | Admin Dashboard | Must Have | Owner/Admin | Event status, quota, registration, waitinglist, attendance, archive. |
| F-018 | Panitia/Scanner Dashboard | Must Have | Panitia | Check-in queue, participant lookup, scanner, issue queue. |
| F-019 | Finance Dashboard | Conditional | Finance | Payment status, unpaid list, verification, refund/cancel notes. |
| F-020 | Support Dashboard | Should Have | Support | Participant lookup, failed WA/email, resend ticket, escalation notes. |
| F-021 | Materials / Recap | Should Have | Content | Material link/upload reference and official recap. |
| F-022 | Community Highlights | Could Have | Content | Highlights linked to event. |
| F-023 | Feedback Form | Should Have | Participant/Admin | Rating, comment, anonymous option, dashboard summary. |
| F-024 | Event Archive | Must Have | Admin/System | Completed event archived with history retained. |
| F-025 | Audit Log | Must Have | System | Actor, action, object, before/after, reason, timestamp. |
| F-026 | TQC Entry Point | Must Have | Admin/Participant | TQC menu/link/embed; kajian TQC event; no full tahsin system in Year 1. |


## 4. Acceptance Criteria by Feature

| Code | Feature | Priority | Owner | Acceptance Criteria |
| --- | --- | --- | --- | --- |
| F-001 | Event Setup | Must Have | Admin | Create/edit event, unit/program, series, title, date, mode, quota, speaker, location/link. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-002 | Schedule Publish | Must Have | Admin/System | Admin set publish_at; system auto publish; publish guard blocks incomplete event. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-003 | Event Landing Page | Must Have | Participant | Public page with detail, CTA, quota, event mode, state full/cancelled/post-event. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-004 | Registration Form | Must Have | Participant/System | Form validation, WA/email, mode selection, clear submit result. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-005 | Duplicate Registration Check | Must Have | System | 1 WA = 1 active ticket per event; duplicate attempt gets existing status. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-006 | Quota Management | Must Have | Admin/System | Offline quota, confirmed count, available seat, safe quota reduction warning. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-007 | Waitinglist | Must Have | System/Support | Waitinglist number, queue dashboard, offer seat flow. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-008 | QR Ticket Generation | Must Have | System | Unique ticket ID, QR payload, ticket active/cancelled validation. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-009 | WA/Email Ticket Delivery | Must Have | System/Support | Ticket and notification delivery with status log and resend. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-010 | Reminder H-1/Hari-H | Should Have | System/Admin | Reminder job/manual trigger with notification log. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-011 | QR Scanner Check-in | Must Have | Panitia | Scan QR, validate ticket, prevent duplicate check-in. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-012 | Manual Check-in Override | Must Have | Panitia/Admin | Manual lookup/check-in with reason and audit log. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-013 | Online Attendance | Should Have | Participant/System | Magic link or attendance code for online attendance. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-014 | Payment/Infaq/HTM Monitoring | Conditional | Finance | Unpaid list, verification, payment notes, refund/cancel notes. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-015 | Resend Ticket | Must Have | Support | Search participant and resend ticket with reason/log. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-016 | Notification Log | Must Have | System/Support | Channel, recipient, template, status, timestamp, error message. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-017 | Admin Dashboard | Must Have | Owner/Admin | Event status, quota, registration, waitinglist, attendance, archive. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-018 | Panitia/Scanner Dashboard | Must Have | Panitia | Check-in queue, participant lookup, scanner, issue queue. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-019 | Finance Dashboard | Conditional | Finance | Payment status, unpaid list, verification, refund/cancel notes. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-020 | Support Dashboard | Should Have | Support | Participant lookup, failed WA/email, resend ticket, escalation notes. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-021 | Materials / Recap | Should Have | Content | Material link/upload reference and official recap. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-022 | Community Highlights | Could Have | Content | Highlights linked to event. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-023 | Feedback Form | Should Have | Participant/Admin | Rating, comment, anonymous option, dashboard summary. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-024 | Event Archive | Must Have | Admin/System | Completed event archived with history retained. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-025 | Audit Log | Must Have | System | Actor, action, object, before/after, reason, timestamp. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |
| F-026 | TQC Entry Point | Must Have | Admin/Participant | TQC menu/link/embed; kajian TQC event; no full tahsin system in Year 1. | Works end-to-end; validation handled; role access applied; logs recorded where relevant; mobile-friendly; documented in traceability matrix. |


## 5. Detailed Critical Acceptance Criteria

### F-002 — Schedule Publish
- Admin can set publish_at date/time
- Admin can change publish_at before event published
- System blocks publish if required fields incomplete
- Event hidden before publish time
- System auto-changes status at publish_at
- Manual publish only for authorized roles
- All publish schedule changes recorded in audit log
- Publish job failure appears in dashboard warning
- Cancelled event cannot appear publicly

### F-005 — Duplicate Registration Check
- System checks existing registration by event and WhatsApp
- Duplicate does not create new active ticket
- Participant receives existing registration status
- Support can lookup existing registration
- Duplicate attempt can be logged

### F-007 — Waitinglist
- Participant enters waitinglist when quota full
- System assigns queue number
- Participant receives waitinglist notification
- Admin/support can view queue
- Support can offer seat when available
- Offer seat action recorded in audit log
- Waitinglist participant cannot check-in as confirmed unless converted

### F-011/F-012 — Check-in and Manual Override
- Scanner validates ticket status
- Invalid/cancelled/waitinglist ticket rejected
- Attendance marked once only
- Duplicate scan handled gracefully
- Manual override requires reason
- Manual override recorded in audit log
- Dashboard separates scanned vs manual attendance

### F-026 — TQC Entry Point
- TQC appears as program/unit/menu
- Platform can show link/embedded access to TQC tahsin app
- Kajian TQC can be created as event
- Tahsin progress/class/teacher features are not built in main platform Year 1

## 6. Definition of Done

1. Feature works end-to-end
2. Required validation is implemented
3. Error state is handled
4. Access control is applied
5. Audit/notification log is implemented where required
6. UI is mobile-friendly
7. Owner/admin can verify result
8. SOP impact is documented
9. Traceability matrix is updated
10. No critical bug remains for agreed flow

## 7. Release Priority

| Release | Focus | Features |
| --- | --- | --- |
| R1 | Core Event Setup | Event setup, schedule publish, landing, registration, duplicate, quota |
| R2 | Ticketing & Notification | QR ticket, WA/email, resend, notification log, reminder |
| R3 | Event Day Operations | Scanner, manual check-in, attendance dashboard, issue queue |
| R4 | Finance & Support | Payment/infaq monitoring, unpaid queue, verification, refund/cancel notes |
| R5 | Post-Event | Recap, materials, feedback, archive |
| R6 | Learning/Community Extension | Notes, speaker/MC directory, partner collaboration, TQC entry point enhancement |


## 8. Final Lock

MVP Year 1 fokus event platform. TQC/Tahsin full system tidak masuk baseline ini. Semua perubahan yang menambah scope harus melewati quality gate dan traceability matrix.
