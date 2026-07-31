# Roadmap & Release Plan

## 1. Purpose

Dokumen ini menjelaskan roadmap pengembangan Terang Jakarta Digital Platform selama 3 tahun dan breakdown release plan yang realistis.

## 2. Roadmap Philosophy

```text
Build the event foundation first,
then extend the participant experience,
then scale the community ecosystem.
```

## 3. 3-Year Roadmap Summary

| Year | Theme | Main Outcome |
| --- | --- | --- |
| 2026 | Foundation & Event Excellence | Proses event rapi dan scalable. |
| 2027 | Learning Experience & Collaboration | Pengalaman peserta lebih panjang. |
| 2028 | Ecosystem & Scale | Platform menjadi ekosistem digital komunitas. |


## 2026 — Foundation & Event Excellence

- Event platform MVP
- Event setup + schedule publish
- Registration, duplicate check, quota, waitinglist
- QR ticket + WA/email notification
- Scanner check-in + manual override
- Admin, panitia, finance, support dashboard
- Basic recap, feedback, archive
- TQC as entry point / embedded access only
## 2027 — Learning Experience & Collaboration

- Official recap enhancement
- Materials and notes
- Community highlights
- Speaker & MC directory
- Partner/community collaboration events
- Participant history
- TQC modules bertahap sesuai boundary; tahsin tetap aplikasi khusus
## 2028 — Ecosystem & Scale

- PWA/mobile enhancement
- Community intelligence and retention
- Advanced dashboard
- Deeper partner network
- Multi-program scale
- Optional monetization/subscription if aligned with mission


## 6. Phase Plan

| Phase | Timeline | Focus | Deliverables |
| --- | --- | --- | --- |
| Phase 1 | Q3 2026 | Foundation setup | Repo, DB schema, auth baseline, event CRUD, status lifecycle. |
| Phase 2 | Q3–Q4 2026 | Registration & ticketing | Landing, form, duplicate, quota, waitinglist, QR ticket. |
| Phase 3 | Q4 2026 | Notification & check-in | WA/email, notification log, reminder, scanner, manual override. |
| Phase 4 | Q4 2026 | Dashboard & post-event | Admin/panitia/support/finance dashboard, recap, feedback, archive. |
| Phase 5 | 2027 | Learning & collaboration | Recap, materials, notes, speaker/MC, partner event. |
| Phase 6 | 2028 | Ecosystem & scale | PWA/mobile, community intelligence, partner network. |


## 7. Release Plan Detail

| Release | Name | Core Features | Dependency |
| --- | --- | --- | --- |
| R0 | Foundation Setup | Repo, DB, auth, roles, logging | None |
| R1 | Event Management | Event CRUD, status, schedule publish, publish guard | R0 |
| R2 | Registration | Landing, form, duplicate, quota, waitinglist | R1 |
| R3 | Ticketing & Notification | QR ticket, WA/email, resend, notification log | R2 |
| R4 | Check-in Operations | Scanner, manual override, attendance dashboard | R3 |
| R5 | Finance & Support | Payment monitoring, unpaid queue, support dashboard | R2/R3 |
| R6 | Post-Event | Recap, materials, feedback, archive | R4 |
| R7 | Learning/Community | Notes, speaker/MC, partner event, TQC entry enhancement | R6 |


## 8. Roadmap Dependencies

| Dependency | Affected Area | Mitigation |
| --- | --- | --- |
| WA provider reliability | Ticket/reminder/support | Notification log and resend fallback. |
| Email provider reliability | Ticket backup and recap | Stable provider and template. |
| Domain/DNS/CDN | Public landing access | Cloudflare setup and monitoring. |
| Database stability | All modules | PostgreSQL with backup plan. |
| Scanner device/network | Event day check-in | Manual override fallback. |
| TQC app readiness | TQC entry point | Link/embedded access until TQC app ready. |


## 9. Owner Roadmap Narrative

Tahun pertama kita membangun fondasi event platform yang rapi dan dipakai nyata. Setelah proses event, ticketing, check-in, dan recap stabil, tahun kedua kita memperpanjang pengalaman peserta lewat materi, notes, official recap, speaker/MC directory, dan kolaborasi komunitas. Tahun ketiga baru kita dorong ke scale yang lebih besar melalui PWA/mobile enhancement, community intelligence, partner network, dan model keberlanjutan yang tetap sesuai misi komunitas.

## 10. Final Lock

Roadmap resmi: 2026 Foundation & Event Excellence, 2027 Learning Experience & Collaboration, 2028 Ecosystem & Scale.
