# Final Gap Lock & Dev-Ready Notes

## 1. Purpose

Dokumen ini mengunci keputusan final sebelum development dimulai agar tim tidak bolak-balik mengubah scope besar dan tidak salah memahami TQC.

## 2. Final Business Decisions

| ID | Decision | Status |
| --- | --- | --- |
| DEC-001 | Year 1 fokus event platform | Locked |
| DEC-002 | TQC/Tahsin tidak digabung penuh ke platform utama | Locked |
| DEC-003 | TQC hanya entry point / embedded access pada platform utama | Locked |
| DEC-004 | Kajian TQC yang formatnya event tetap boleh memakai event module | Locked |
| DEC-005 | Business process flow wajib end-to-end dan memiliki aktor | Locked |
| DEC-006 | Schedule publish event masuk MVP | Locked |
| DEC-007 | Event lifecycle wajib aman sampai archived | Locked |
| DEC-008 | Roadmap resmi memakai horizon 3 tahun: 2026, 2027, 2028 | Locked |
| DEC-009 | Role-based dashboard wajib untuk admin, panitia, finance, support, content, MC/speaker, participant | Locked |
| DEC-010 | Bahasa owner deck memakai nilai manfaat/arah dukungan, bukan hard investment pitch | Locked |


## 3. Dev-Ready Scope

### Must Build First
- Event setup
- Event status lifecycle
- Schedule publish
- Public landing page
- Registration form
- Duplicate check
- Quota and waitinglist
- QR ticket
- WA/email ticket notification
- Notification log
- Scanner check-in
- Manual override
- Admin dashboard
- Panitia/scanner dashboard
- Support resend ticket
- Event archive
- Audit log

### Conditional Build
- Payment/infaq/HTM monitoring
- Finance dashboard
- Refund/cancel notes
- Online attendance
- Event day reminder automation

### Build Later
- Notes experience
- Speaker/MC directory
- Partner collaboration management
- Advanced community highlights
- PWA/mobile enhancement
- Community intelligence
- Subscription/monetization

### Do Not Build in Year 1 Main Platform
- Full tahsin app
- Tahsin level placement
- Tahsin teacher assignment
- Tahsin student progress tracking
- Recurring class attendance for tahsin
- Full LMS course management
- Complex CRM automation

## 4. Gap Register

| Gap ID | Gap | Impact | Decision |
| --- | --- | --- | --- |
| G-001 | Flow besar aktor belum ada di diagram package lama | Owner sulit memahami alur proses | Add diagram 17. |
| G-002 | Slide flow aktor perlu ditempatkan sebagai process flow utama | PPT owner kurang menjawab proses A-Z | Update slide 6. |
| G-003 | TQC boundary berisiko disalahpahami sebagai LMS penuh | Scope dev melebar | Lock TQC as entry point only. |
| G-004 | Schedule publish belum eksplisit di acceptance criteria lama | Dev bisa tidak membangun scheduler/status | Add feature F-002. |
| G-005 | Event lifecycle perlu status aman | Event bisa langsung ongoing/publish tanpa kontrol | Add full lifecycle. |
| G-006 | Roadmap Year 2/3 perlu jelas | Owner kurang melihat arah panjang | Update roadmap 3 tahun. |
| G-007 | Role dashboard belum cukup operasional | Akses panitia/finance/support bisa bercampur | Define role dashboard. |
| G-008 | Quality gate publish belum terkunci | Event bisa publish dengan data belum lengkap | Add governance quality gate. |
| G-009 | Traceability belum mencatat keputusan baru | Dev sulit melacak sumber keputusan | Update traceability matrix. |


## 5. Open Questions and Recommended Defaults

| Question | Recommended Default | Notes |
| --- | --- | --- |
| Apakah semua event wajib punya payment? | No | Payment conditional; event bisa free/infaq. |
| Apakah online attendance wajib Year 1? | Recommended, not blocking | Mulai dari attendance code/magic link. |
| Apakah event bisa punya multiple sessions? | Later | Year 1 cukup event/sesi. |
| Apakah semua peserta harus login? | No for MVP | Magic link/ticket code lebih ringan. |
| Apakah peserta punya profil? | Basic only | Profil jangan terlalu berat di awal. |
| Apakah TQC masuk menu utama? | Yes as entry point | Bukan full tahsin module. |
| Apakah notes publik? | Configurable later | Year 1 bisa materials/recap dulu. |
| Apakah WA wajib? | Strongly recommended | Email sebagai backup. |


## 6. Pre-Development Checklist

### Product Checklist
- Owner deck final
- Business process flow final
- Roadmap 3 tahun final
- TQC boundary final
- Feature baseline locked
- Status lifecycle locked
- Quality gate clear
- Traceability matrix updated

### Design Checklist
- Landing page state draft/published/full/waitinglist/cancelled/post-event
- Registration form sesuai brand
- Ticket page sesuai brand
- Scanner mobile-first
- Admin dashboard tidak terlalu rumit
- WA/email copy disetujui

### Backend Checklist
- DB schema siap
- Event lifecycle field siap
- publish_at field siap
- Scheduler plan siap
- Duplicate rule siap
- Ticket ID/QR payload design siap
- Notification log siap
- Audit log siap
- Role access model siap

## 7. Risk Register

| Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- |
| Scope melebar ke LMS/tahsin penuh | High | High | Lock TQC boundary. |
| Design cantik tapi flow tidak lengkap | Medium | High | Business flow jadi acuan dev. |
| WA/email gagal tanpa monitoring | Medium | High | Notification log and resend flow. |
| Check-in lambat hari-H | Medium | High | Scanner test and manual override SOP. |
| Duplicate registration | High | Medium | WA-based duplicate check. |
| Waitinglist kacau | Medium | Medium | Queue number and status. |
| Payment manual membingungkan | Medium | Medium | Finance dashboard and notes. |
| Event publish tidak siap | Medium | High | Publish quality gate. |
| Panitia pakai akses admin penuh | Medium | Medium | Role-based access. |
| Data peserta terlalu terbuka ke MC/speaker/partner | Medium | High | Aggregate-only view, curated Q&A, no unnecessary PII. |
| Schedule publish gagal / event tidak muncul tepat waktu | Medium | High | Manual publish fallback and scheduler monitoring. |
| Backup/restore belum pernah dites | Low-Med | High | Daily backup and monthly restore test recommended. |
| Provider WA/email bermasalah saat reminder | Medium | High | Notification log, retry/resend, email/manual support fallback. |
| Biaya infra membesar sebelum value terbukti | Medium | Medium | Trigger-based scaling; no Redis/worker/microservices before trigger. |
| Slide owner terlalu teknis dan padat | Medium | Medium | Use owner narrative; keep detailed process as controlled flow/appendix. |


## 8. Risk Register Source

Detail risk register yang lebih operasional berada di `docs/master/16-risk-mitigation-register.md`.

## 9. Final Lock Statement

Scope MVP Year 1 adalah event platform yang rapi dan siap dipakai nyata. Semua fitur harus mendukung:

```text
Create Event → Schedule Publish → Register → Ticket → Reminder → Check-in → Recap → Feedback → Archive
```

TQC/Tahsin full system tidak masuk Year 1 platform utama.
