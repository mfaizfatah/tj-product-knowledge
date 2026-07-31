# Product & Business Architecture

## 1. Executive Summary

Terang Jakarta Digital Platform adalah fondasi digital untuk merapikan operasional event, memperpanjang pengalaman peserta, dan menyiapkan pertumbuhan komunitas melalui learning experience dan community engagement. Strategi pengembangan adalah **event-first**: Year 1 fokus pada kebutuhan paling nyata seperti event setup, landing page, registrasi, ticketing QR, waitinglist, reminder, check-in, dashboard, recap, feedback, dan archive.

## 2. Product Positioning

Platform ini bukan sekadar website informasi. Platform ini adalah **operating system komunitas** untuk mengelola perjalanan peserta dari sebelum acara sampai sesudah acara.

### What It Is
- Platform event dan community operations
- Sistem pendaftaran dan ticketing
- Sistem check-in dan attendance
- Dashboard operasional berbasis role
- Fondasi untuk learning experience dan community growth

### What It Is Not in Year 1
- Bukan LMS penuh
- Bukan aplikasi tahsin lengkap
- Bukan CRM marketing kompleks
- Bukan subscription platform besar
- Bukan sistem enterprise yang over-engineered

## 3. Product Principles

| Principle | Meaning | Implementation Impact |
| --- | --- | --- |
| Event-first | Mulai dari kebutuhan event nyata | Prioritas event, registration, ticket, check-in |
| Simple hierarchy | Struktur mudah dipahami owner/panitia | Unit/Program → Kegiatan/Series → Event/Sesi |
| Role-based operation | Tiap aktor punya akses sesuai kebutuhan | Dashboard dan permission per role |
| Data as amanah | Data peserta dan event dijaga | Audit log, access control, minimal data collection |
| Modular growth | Fitur bertambah tanpa bongkar ulang | API dan DB modular |
| No over-engineering | Fokus MVP yang dipakai nyata | Hindari fitur berat sebelum validasi usage |


## 4. Platform Scope

### Year 1 — Foundation & Event Excellence
- Event platform MVP
- Event setup + schedule publish
- Registration, duplicate check, quota, waitinglist
- QR ticket + WA/email notification
- Scanner check-in + manual override
- Admin, panitia, finance, support dashboard
- Basic recap, feedback, archive
- TQC as entry point / embedded access only

### Year 2 — Learning Experience & Collaboration
- Official recap enhancement
- Materials and notes
- Community highlights
- Speaker & MC directory
- Partner/community collaboration events
- Participant history
- TQC modules bertahap sesuai boundary; tahsin tetap aplikasi khusus

### Year 3 — Ecosystem & Scale
- PWA/mobile enhancement
- Community intelligence and retention
- Advanced dashboard
- Deeper partner network
- Multi-program scale
- Optional monetization/subscription if aligned with mission

## 5. Platform Hierarchy

```text
Unit / Program → Kegiatan / Series → Event / Sesi
```

| Level | Definition | Example |
| --- | --- | --- |
| Unit / Program | Entitas besar atau domain kegiatan | Terang Jakarta, TerangKids, Terang Learning, TQC |
| Kegiatan / Series | Nama program/kegiatan berulang atau tematik | WedClass, Elevaton, Daily Dose, Camp, Matra Perubahan |
| Event / Sesi | Acara spesifik yang punya tanggal, kuota, lokasi, peserta | WedClass 12 Juli 2026, Elevaton Session 1 |


## 6. Business Domains

| Domain | Description | Year 1 Priority |
| --- | --- | --- |
| Event Management | Membuat, mengatur, publish, close, archive event | High |
| Registration & Ticketing | Registrasi, duplicate check, QR ticket, waitinglist | High |
| Operations & Attendance | Scanner, manual check-in, issue handling, attendance dashboard | High |
| Notification | WA/email ticket, reminder, resend, log | High |
| Finance Support | Payment/infaq/HTM, unpaid queue, verification, refund notes | Medium-High |
| Content & Recap | Materials, official recap, community highlights | Medium |
| Learning Experience | Notes, materials, entry point learning | Medium |
| Community Growth | Speaker/MC, partner collaboration, participant history | Year 2-3 |
| Governance | Role access, audit log, quality gate | High |


## 7. Business Process Flow

```text
Planning → Event Setup → Schedule Publish → Registration Open → Participant Registration
→ Quota / Payment / Waitinglist Validation → Ticket & Reminder → Event Day Check-in / Online Attendance
→ Session / Q&A / Interaction → Materials / Recap / Highlights → Feedback → Completed → Archived
```

## 8. Actors

| Actor | Main Responsibility |
| --- | --- |
| Owner / Admin | Perencanaan event, membuat event, set kuota/mode/jadwal, schedule publish, monitoring, evaluasi, archive. |
| Sistem Platform | Validasi data event, duplicate check, seat validation, generate QR ticket, kirim WA/email, reminder, attendance, audit log. |
| Peserta | Melihat event, daftar, memilih offline/online, menerima status/tiket, hadir/check-in, ikut sesi, akses recap, isi feedback. |
| Panitia / Volunteer | Check-in QR, lookup peserta, manual override, issue queue, validasi attendance hari-H. |
| Finance | Monitor payment/infaq/HTM, unpaid queue, verifikasi pembayaran, catatan refund/cancel. |
| Support / WA Admin | Resend ticket, bantu peserta, monitor WA/email failed, eskalasi ke admin/finance. |
| Content Team | Official recap, community highlights, materials, notes, feedback summary. |
| MC / Pembicara | Brief, rundown, materi, curated Q&A, audience aggregate, interaksi sesi. |


## 9. TQC Boundary

Pada Year 1, platform utama **tidak membangun aplikasi tahsin penuh**. Tahsin TQC dikelola oleh aplikasi khusus. Platform utama hanya menyediakan entry point, embedded access/link, dan event module untuk kajian TQC jika formatnya event.

| Area | Platform Utama | Aplikasi TQC Khusus |
| --- | --- | --- |
| Kajian TQC format event | Yes | Optional |
| Tahsin placement | No | Yes |
| Progress belajar tahsin | No | Yes |
| Jadwal kelas tahsin berulang | No in Year 1 | Yes |
| Materi kajian umum | Yes | Optional |
| QR event check-in kajian | Yes | Optional |
| Embedded access | Yes | N/A |


## 10. Business Capabilities

| Feature | Priority | Description |
| --- | --- | --- |
| F-001 Event Setup | Must Have | Create/edit event, unit/program, series, title, date, mode, quota, speaker, location/link. |
| F-002 Schedule Publish | Must Have | Admin set publish_at; system auto publish; publish guard blocks incomplete event. |
| F-003 Event Landing Page | Must Have | Public page with detail, CTA, quota, event mode, state full/cancelled/post-event. |
| F-004 Registration Form | Must Have | Form validation, WA/email, mode selection, clear submit result. |
| F-005 Duplicate Registration Check | Must Have | 1 WA = 1 active ticket per event; duplicate attempt gets existing status. |
| F-006 Quota Management | Must Have | Offline quota, confirmed count, available seat, safe quota reduction warning. |
| F-007 Waitinglist | Must Have | Waitinglist number, queue dashboard, offer seat flow. |
| F-008 QR Ticket Generation | Must Have | Unique ticket ID, QR payload, ticket active/cancelled validation. |
| F-009 WA/Email Ticket Delivery | Must Have | Ticket and notification delivery with status log and resend. |
| F-010 Reminder H-1/Hari-H | Should Have | Reminder job/manual trigger with notification log. |
| F-011 QR Scanner Check-in | Must Have | Scan QR, validate ticket, prevent duplicate check-in. |
| F-012 Manual Check-in Override | Must Have | Manual lookup/check-in with reason and audit log. |
| F-013 Online Attendance | Should Have | Magic link or attendance code for online attendance. |
| F-014 Payment/Infaq/HTM Monitoring | Conditional | Unpaid list, verification, payment notes, refund/cancel notes. |
| F-015 Resend Ticket | Must Have | Search participant and resend ticket with reason/log. |
| F-016 Notification Log | Must Have | Channel, recipient, template, status, timestamp, error message. |
| F-017 Admin Dashboard | Must Have | Event status, quota, registration, waitinglist, attendance, archive. |
| F-018 Panitia/Scanner Dashboard | Must Have | Check-in queue, participant lookup, scanner, issue queue. |
| F-019 Finance Dashboard | Conditional | Payment status, unpaid list, verification, refund/cancel notes. |
| F-020 Support Dashboard | Should Have | Participant lookup, failed WA/email, resend ticket, escalation notes. |
| F-021 Materials / Recap | Should Have | Material link/upload reference and official recap. |
| F-022 Community Highlights | Could Have | Highlights linked to event. |
| F-023 Feedback Form | Should Have | Rating, comment, anonymous option, dashboard summary. |
| F-024 Event Archive | Must Have | Completed event archived with history retained. |
| F-025 Audit Log | Must Have | Actor, action, object, before/after, reason, timestamp. |
| F-026 TQC Entry Point | Must Have | TQC menu/link/embed; kajian TQC event; no full tahsin system in Year 1. |


## 11. Key Business Rules

| ID | Rule | Detail |
| --- | --- | --- |
| BR-001 | 1 WA = 1 active ticket per event | Nomor WA yang sama tidak boleh punya dua tiket aktif. |
| BR-002 | Event cannot publish if incomplete | Field wajib harus lengkap sebelum publish. |
| BR-003 | Offline quota controls seat | Jika offline quota penuh, registrasi masuk waitinglist. |
| BR-004 | Online can remain open separately | Online capacity dapat punya aturan sendiri. |
| BR-005 | Payment required controls confirmation | Jika payment required, ticket aktif setelah payment valid. |
| BR-006 | Manual override restricted | Hanya role tertentu yang bisa override check-in. |
| BR-007 | All notifications logged | WA/email harus tercatat statusnya. |
| BR-008 | Archive keeps history | Event lampau tidak dihapus, tetapi diarsipkan. |
| BR-009 | TQC tahsin outside Year 1 | Tahsin full system bukan scope Year 1. |
| BR-010 | Role access mandatory | Semua dashboard berbasis role. |


## 12. Success Measures

| Area | Measure |
| --- | --- |
| Event operation | Event bisa dibuat, dipublish, dikelola tanpa proses manual berlebihan. |
| Registration | Duplicate registration turun signifikan. |
| Check-in | QR check-in berjalan dan ada fallback manual. |
| Notification | Tiket dan reminder terkirim dengan log. |
| Waitinglist | Waitinglist punya antrian dan status jelas. |
| Finance | Unpaid/payment/infaq dapat dipantau. |
| Engagement | Recap, materi, feedback tersedia pasca-event. |
| Governance | Role access dan audit log berjalan. |


## 13. Final Product Decision

1. Year 1 fokus event platform
2. TQC/Tahsin tidak digabung penuh ke platform utama
3. TQC hanya entry point / embedded access pada platform utama
4. Kajian TQC yang formatnya event tetap boleh memakai event module
5. Business process flow wajib end-to-end dan memiliki aktor
6. Schedule publish event masuk MVP
7. Event lifecycle wajib aman sampai archived
8. Roadmap resmi memakai horizon 3 tahun: 2026, 2027, 2028
9. Role-based dashboard wajib untuk admin, panitia, finance, support, content, MC/speaker, participant
10. Bahasa owner deck memakai nilai manfaat/arah dukungan, bukan hard investment pitch
