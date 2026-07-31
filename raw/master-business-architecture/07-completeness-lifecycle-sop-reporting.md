# Completeness, Lifecycle, SOP & Reporting

## 1. Purpose

Dokumen ini menjelaskan standar kelengkapan data, lifecycle event, SOP operasional, dan reporting minimum. Event tidak boleh langsung publish/ongoing tanpa kontrol.

## 2. Event Lifecycle

```text
DRAFT → READY_FOR_REVIEW → SCHEDULED_PUBLISH → PUBLISHED → REGISTRATION_OPEN
→ REGISTRATION_CLOSED → ONGOING → COMPLETED → ARCHIVED
```

Exception status: `CANCELLED, RESCHEDULED, POSTPONED, FULL_OFFLINE, ONLINE_ONLY, WAITINGLIST_ONLY`.

## 3. Status Definition

| Status | Definition |
| --- | --- |
| DRAFT | Event sedang disusun dan belum siap publik. |
| READY_FOR_REVIEW | Data event sudah cukup lengkap dan siap dicek. |
| SCHEDULED_PUBLISH | Event siap tampil pada waktu publish yang ditentukan. |
| PUBLISHED | Event sudah tampil publik. |
| REGISTRATION_OPEN | Peserta bisa mendaftar. |
| REGISTRATION_CLOSED | Registrasi ditutup. |
| ONGOING | Event sedang berlangsung. |
| COMPLETED | Event selesai dan masuk proses recap/reporting. |
| ARCHIVED | Event lampau disimpan sebagai histori. |
| CANCELLED | Exception state for event operations. |
| RESCHEDULED | Exception state for event operations. |
| POSTPONED | Exception state for event operations. |
| FULL_OFFLINE | Exception state for event operations. |
| ONLINE_ONLY | Exception state for event operations. |
| WAITINGLIST_ONLY | Exception state for event operations. |


## 4. Status Transition Rules

| From | To | Rule |
| --- | --- | --- |
| DRAFT | READY_FOR_REVIEW | Required fields complete. |
| READY_FOR_REVIEW | SCHEDULED_PUBLISH | publish_at is set. |
| READY_FOR_REVIEW | PUBLISHED | Manual publish only if required fields complete. |
| SCHEDULED_PUBLISH | PUBLISHED | System auto-publish at publish_at. |
| PUBLISHED | REGISTRATION_OPEN | Registration settings active. |
| REGISTRATION_OPEN | REGISTRATION_CLOSED | End date reached or admin closes. |
| REGISTRATION_OPEN | FULL_OFFLINE | Offline quota reaches limit. |
| FULL_OFFLINE | WAITINGLIST_ONLY | Waitinglist remains available. |
| REGISTRATION_CLOSED | ONGOING | Event time reached or admin starts. |
| ONGOING | COMPLETED | Event ended and admin/system closes. |
| COMPLETED | ARCHIVED | Recap/reporting finished or archive date reached. |
| Any active status | CANCELLED / RESCHEDULED / POSTPONED | Admin action requires reason and notification. |


## 5. Completeness Standard Before Publish

| Field | Required | Notes |
| --- | --- | --- |
| Event title | Yes | Public-ready title. |
| Program/unit | Yes | Terang Jakarta, TQC, TerangKids, etc. |
| Series/kegiatan | Yes | WedClass, Elevaton, etc. |
| Event date/time | Yes | Include timezone. |
| Event mode | Yes | Offline, online, hybrid. |
| Location or online link | Conditional | Required according to mode. |
| Registration rule | Yes | Open/close and capacity rule. |
| Offline quota | Conditional | Required for offline/hybrid. |
| Speaker/MC info | Recommended | Required if shown publicly. |
| Event description | Yes | Public landing copy. |
| Poster/visual | Recommended | Optional for internal event. |
| Payment/infaq/HTM rule | Conditional | Required if paid/infaq event. |
| Support contact | Recommended | WA admin/contact. |
| Publish schedule | Yes if scheduled | publish_at. |


## 6. SOP by Stage

### Planning SOP
1. Confirm event concept
2. Confirm program/unit
3. Confirm offline/online/hybrid format
4. Confirm date/time/location/link
5. Confirm speaker/MC
6. Confirm quota
7. Confirm registration and payment rule
8. Confirm support PIC
9. Create event as draft
10. Submit for review or schedule publish

### Publish SOP
1. Check completeness checklist
2. Set publish_at
3. Preview landing page
4. Confirm CTA and status behavior
5. Confirm notification template
6. Move status to SCHEDULED_PUBLISH
7. System validates required fields
8. System auto-publishes at publish_at
9. System logs publish action

### Registration SOP
1. Accept registration only if status allows
2. Validate mandatory fields
3. Run duplicate check
4. Check quota
5. Assign confirmed/waitinglist/pending payment
6. Generate ticket when eligible
7. Send notification
8. Support monitors failed notification
9. Support resends ticket if needed

### Payment/Infaq SOP
1. Finance monitors unpaid list
2. Finance verifies payment/infaq if manual
3. Finance adds notes
4. Verification triggers ticket/confirmation
5. Refund/cancel notes handled if event changes

### Event Day SOP
1. Panitia opens scanner dashboard
2. Scanner tested before doors open
3. QR scan performed
4. Manual override only when needed
5. Override reason recorded
6. Issue escalated to support/admin
7. Attendance dashboard reviewed

### Post-Event SOP
1. Content uploads/links materials
2. Content drafts official recap
3. Content curates community highlights
4. Admin reviews attendance
5. Admin reviews feedback
6. Event marked completed
7. Event archived

## 7. Reporting Minimum

| Report | Owner | Minimum Fields |
| --- | --- | --- |
| Event summary | Owner/Admin | Event name, date, status, quota, registration count. |
| Registration report | Admin | Registered, confirmed, waitinglist, pending payment. |
| Attendance report | Panitia/Admin | Checked-in, no-show, online attendance, manual override. |
| Payment report | Finance | Paid, unpaid, verified, refund/cancel notes. |
| Notification report | Support/Admin | Sent, failed, resent, channel, timestamp. |
| Feedback report | Owner/Admin | Rating, comment, NPS-style question if used. |
| Recap report | Content | Materials published, recap status, highlights status. |


## 8. Audit Log Requirement

Audit log required for create/edit/delete event, status changes, publish schedule changes, manual publish, cancel/reschedule/postpone, quota changes, payment verification, refund/cancel notes, manual check-in, resend ticket, role/access changes, archive action.

| Field | Description |
| --- | --- |
| actor_id | User who performed action. |
| actor_role | Role at time of action. |
| action | Action name. |
| object_type | Event, registration, ticket, payment, etc. |
| object_id | Related object ID. |
| before_value | Previous value if applicable. |
| after_value | New value if applicable. |
| reason | Required for exception/manual override. |
| timestamp | Action timestamp. |


## 9. Final Lock

Lifecycle ini menjadi acuan untuk event status implementation, dashboard status display, quality gate, business process diagram, operational training, acceptance criteria, dan traceability matrix.
