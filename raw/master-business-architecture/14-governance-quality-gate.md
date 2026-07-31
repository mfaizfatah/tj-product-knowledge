#  Governance & Quality Gate

## 1. Purpose

Dokumen ini mendefinisikan governance dan quality gate agar setiap event, fitur, dan release berjalan terkontrol.

## 2. Governance Principles

| Principle | Meaning |
| --- | --- |
| Clear owner | Setiap event dan fitur punya PIC. |
| Role-based access | Akses tidak boleh campur tanpa kebutuhan. |
| Publish readiness | Event tidak boleh publish jika data wajib belum lengkap. |
| Operational fallback | Event day harus punya fallback jika QR/WA/jaringan bermasalah. |
| Auditability | Aksi penting harus tercatat. |
| Data minimization | Data peserta dikumpulkan secukupnya. |
| Scope discipline | Jangan menambah LMS/tahsin penuh ke MVP Year 1. |


## 3. Role Governance

| Role | Permission Summary | Governance Notes |
| --- | --- | --- |
| Super Admin | Full platform access | Hanya untuk owner/technical lead terbatas. |
| Owner/Admin | Manage event, publish, dashboard, archive | Bertanggung jawab atas readiness event. |
| Program Admin | Manage event within program | Tidak otomatis akses semua program. |
| Panitia/Scanner | Check-in and participant lookup | Tidak boleh edit event content. |
| Finance | Payment/infaq/HTM verification | Tidak boleh edit event flow jika bukan admin. |
| Support/WA Admin | Resend ticket and participant support | Tidak boleh ubah payment tanpa finance. |
| Content | Recap/materials/highlights | Tidak boleh ubah quota/payment. |
| MC/Speaker | Brief, rundown, material, Q&A | Limited collaboration access. |
| Participant | Ticket, event info, recap, feedback | Personal access only. |


## 4. Event Publish Quality Gate

| Check | Required | Owner |
| --- | --- | --- |
| Event title complete | Yes | Admin |
| Event description public-ready | Yes | Admin/Content |
| Program/unit selected | Yes | Admin |
| Series/kegiatan selected | Yes | Admin |
| Date/time valid | Yes | Admin |
| Event mode selected | Yes | Admin |
| Location or online link complete | Conditional | Admin |
| Offline quota defined | Conditional | Admin |
| Registration rule set | Yes | Admin |
| Publish schedule set | Yes if scheduled | Admin |
| Speaker/MC info ready | Recommended | Admin/Content |
| Payment/infaq/HTM rule clear | Conditional | Finance/Admin |
| Support contact available | Recommended | Support |
| Notification template ready | Recommended | Support/Admin |
| Landing preview checked | Yes | Admin |
| Audit log active | Yes | System |


## 5. Publish Blockers

- Title empty
- Date/time invalid
- Event mode not selected
- Offline event has no location
- Online event has no online instruction/link placeholder
- Quota missing for offline/hybrid
- Payment required but payment instruction empty
- Registration rule missing
- Event cancelled/postponed
- publish_at invalid

## 6. Registration Quality Gate

| Check | Required |
| --- | --- |
| Registration form tested | Yes |
| Duplicate check tested | Yes |
| Quota logic tested | Yes |
| Waitinglist logic tested | Yes |
| Ticket generation tested | Yes |
| WA/email notification tested | Recommended |
| Support lookup tested | Yes |


## 7. Event Day Quality Gate

| Check | Required | Owner |
| --- | --- | --- |
| Scanner device ready | Yes | Panitia |
| Scanner login/access works | Yes | Panitia |
| Backup device ready | Recommended | Panitia |
| Manual override SOP understood | Yes | Panitia/Admin |
| Participant lookup works | Yes | Support/Panitia |
| Failed WA/email list checked | Recommended | Support |
| Payment pending list checked | Conditional | Finance |
| MC/speaker brief sent | Recommended | Admin/MC |
| Rundown available | Recommended | Admin/MC |
| Online attendance rule ready | Conditional | Admin |


## 8. Post-Event Quality Gate

| Check | Required | Owner |
| --- | --- | --- |
| Attendance final reviewed | Yes | Admin/Panitia |
| Manual override reviewed | Recommended | Admin |
| Feedback form sent/published | Recommended | Admin/Content |
| Materials uploaded/linked | Recommended | Content |
| Official recap drafted | Recommended | Content |
| Event marked completed | Yes | Admin |
| Event archived | Yes after completion | Admin/System |
| Report exported/reviewed | Recommended | Owner/Admin |


## 9. Release Quality Gate

1. Acceptance criteria passed
2. Role access tested
3. Error state tested
4. Mobile view tested
5. Audit log works for required actions
6. Notification log works if notification involved
7. SOP updated if operation changes
8. Traceability matrix updated
9. Owner/admin has reviewed flow
10. Rollback or manual fallback exists

## 10. Change Governance

| Change Level | Examples | Approval |
| --- | --- | --- |
| Minor | Copy text update, visual adjustment, dashboard wording, notification wording | Admin/Product Owner |
| Medium | New dashboard filter, registration field addition, new payment note field | Product Owner + relevant role owner |
| Major | TQC full tahsin, LMS, subscription/payment automation, role model change, event lifecycle change | Owner + Product + Tech Lead + docs update |


## 11. TQC Governance

Allowed in Year 1 main platform: TQC menu/entry point, embedded access/link, kajian TQC as event.

Not allowed in Year 1 main platform: tahsin placement, tahsin progress tracking, teacher/class management, recurring tahsin attendance, full LMS tahsin.

## 12. Risk & Mitigation Gate

| Check | Required | Owner |
| --- | --- | --- |
| Risk register reviewed for major feature/change | Yes | Product Owner |
| TQC boundary reviewed for any TQC-related change | Yes | Owner/Product |
| Fallback defined for WA/email/scanner/payment issue | Yes | Admin/Support/Finance |
| Privacy/PII exposure reviewed for every role | Yes | Product/Tech |
| Incident owner and escalation path clear | Yes | Owner/Admin/Tech |
| Cost/scaling trigger checked before adding infra | Yes | Owner/Tech |
| Owner deck risk narrative prepared if needed | Recommended | Product/Owner |

## 13. Final Lock

Quality gate wajib: Publish Gate, Registration Gate, Event Day Gate, Post-Event Gate, Release Gate.
