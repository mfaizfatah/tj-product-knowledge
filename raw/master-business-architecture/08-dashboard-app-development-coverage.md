# Dashboard & App Development Coverage Baseline — Terang Jakarta Digital Platform

**Version:** v1.6 Master Baseline  
**Status:** Product, Role Dashboard & App Development Baseline  
**Purpose:** Memastikan seluruh aktor memiliki dashboard/layar kerja yang jelas, dan pengembangan aplikasi tidak berhenti di fitur event saja.

---

## 1. Prinsip Dashboard

Dashboard tidak boleh dibuat satu model untuk semua role. Setiap aktor harus punya tampilan sesuai tugasnya.

Prinsip baseline:

```text
1 role = 1 kebutuhan kerja utama
1 dashboard = 1 action utama
Data sensitif hanya muncul sesuai kebutuhan role
Dashboard peserta harus ringan dan experience-oriented
Dashboard operasional harus task/queue-oriented
Dashboard owner harus decision-oriented
Dashboard teknis harus incident-oriented
```

---

## 2. Dashboard Coverage by Actor

### 2.1 Participant Dashboard

Target: peserta mudah daftar, lihat ticket, ikut event, simpan catatan, dan lihat moments.

| Area | Isi |
|---|---|
| Home | Event aktif, CTA daftar, event terdekat, reminder. |
| Event | List event, filter online/offline, waitinglist, post-event. |
| Ticket | Ticket aktif, QR, status registration/payment/check-in. |
| Moments | Official Recap, Community Highlights, Q&A terpilih, dokumentasi. |
| Profile | Riwayat Event, Catatan, Materi, Reflection, Link Catatan, Moments Terkirim, Pengaturan. |

Action penting:

```text
- daftar event;
- lihat ticket;
- resend/open ticket;
- submit Q&A;
- submit moments link;
- buat catatan;
- lihat materi;
- isi feedback;
- cancel request jika policy mengizinkan.
```

---

### 2.2 Owner / Executive Dashboard

Target: owner bisa melihat kesehatan event, pertumbuhan komunitas, dan kualitas program.

| Widget | Fungsi |
|---|---|
| Event Overview | Upcoming, active, completed, cancelled. |
| Registration Funnel | Visitor/register/confirmed/check-in/drop-off. |
| Attendance Rate | Hadir vs registered vs confirmed. |
| Waitinglist Demand | Event yang demand-nya tinggi. |
| Community Growth | New participant, returning participant, retention. |
| Finance Summary | Paid/unpaid/infaq/refund summary. |
| Speaker/MC Performance | Event history, feedback, reuse recommendation. |
| Content Performance | Highlights, recap, share/like. |
| Risk & Issue | Payment issue, ticket issue, scan issue, notification failed. |

Action penting:

```text
- approve event;
- approve cancel/reschedule;
- approve collaboration;
- review speaker/MC;
- lihat report;
- decide scale up event.
```

---

### 2.3 Admin Event Dashboard

Target: admin memastikan event siap dan operasional berjalan.

| Widget / Queue | Fungsi |
|---|---|
| Event Setup Checklist | Landing, quota, speaker, MC, rundown, notification, ticket. |
| Registration Monitor | Confirmed, waitinglist, duplicate, cancelled. |
| Ticket Delivery | Sent, failed, resend needed. |
| Waitinglist Manager | Promote, release slot, manual review. |
| Rundown Manager | Agenda, PIC, cue MC, cue speaker. |
| Check-in Monitor | Checked-in, duplicate scan, manual check-in, rejected. |
| Q&A Moderation | Pending, approved, rejected, curated. |
| Issue Queue | Ticket problem, typo data, failed notification, onsite issue. |

Action penting:

```text
- create/edit event;
- publish event;
- manage quota;
- manage waitinglist;
- resend ticket;
- update rundown;
- monitor check-in;
- resolve participant issue.
```

---

### 2.4 Panitia / PIC Dashboard

Target: panitia hari-H dapat bekerja cepat tanpa melihat data yang tidak perlu.

| Widget / Queue | Fungsi |
|---|---|
| Today Event | Event yang sedang ditangani. |
| Participant Search | Cari nama/ticket/WA masked. |
| Manual Check-in Request | Peserta QR gagal/tidak bawa ticket. |
| Waitinglist Onsite | Peserta waitinglist yang datang. |
| Rundown Hari-H | Jam, PIC, cue, perubahan internal. |
| Check-in Summary | Valid, duplicate, rejected, manual. |
| Q&A Pending | Pertanyaan yang perlu dikurasi. |
| Issue Notes | Catatan operasional event. |

Action penting:

```text
- cari peserta;
- bantu ticket issue;
- manual check-in dengan reason;
- update issue;
- cek rundown;
- kurasi Q&A;
- eskalasi ke Admin/Owner.
```

---

### 2.5 Volunteer Scanner Dashboard

Target: volunteer hanya scan cepat.

| Widget | Fungsi |
|---|---|
| Scan QR | Scan utama. |
| Manual Code Input | Input ticket code jika QR gagal. |
| Scan Result | Valid / already used / invalid / wrong event. |
| Sync Status | Online/offline/sync pending. |
| Help/Escalate | Hubungi panitia jika error. |

Tidak boleh ada:

```text
- full participant list;
- WA/email;
- payment detail;
- export;
- notes;
- finance.
```

---

### 2.6 MC / Host Dashboard

Target: MC punya konteks acara tanpa akses data mentah.

| Widget | Fungsi |
|---|---|
| Event Brief | Tema, tujuan, tone, audience snapshot. |
| Rundown | Agenda, timing, cue, transition. |
| MC Script Notes | Opening, transition, closing cue. |
| Curated Q&A | Pertanyaan terpilih. |
| Speaker Info | Bio singkat, topic, pronunciation note jika ada. |
| Moments/Recap Cue | Highlight yang boleh disebut. |

Tidak boleh ada:

```text
- participant raw list;
- WA/email;
- payment;
- private notes;
- export.
```

---

### 2.7 Speaker Dashboard

Target: speaker siap membawakan materi dan follow-up.

| Widget | Fungsi |
|---|---|
| Event Brief | Tema, format, target audience. |
| Audience Aggregate | Usia/segment/minat jika tersedia. |
| Curated Q&A | Pertanyaan terpilih/top voted. |
| Material Upload | Upload materi dengan consent publish. |
| Quote Approval | Approve quote untuk recap/card. |
| Feedback Summary | Rating/feedback aggregate. |
| Speaker Profile Preview | Preview public profile. |

---

### 2.8 Finance / Bendahara Dashboard

Target: finance bisa rekonsiliasi, tahu siapa belum bayar, dan follow-up manual.

| Widget / Queue | Fungsi |
|---|---|
| Payment Summary | Paid, unpaid, pending, rejected, refunded. |
| Belum Bayar | Peserta daftar tetapi belum bayar/upload proof. |
| Pending Verification | Bukti bayar masuk belum dicek. |
| Rejected Proof | Bukti bayar ditolak. |
| Need Manual Check | Nama/nominal/reference tidak cocok. |
| Expiring Seat Lock | Slot hampir lepas. |
| Paid After Reminder | Sudah bayar setelah japri. |
| No Response | Sudah diingatkan tapi belum respon. |
| Refund Pending | Refund perlu diproses. |
| Finance Export | Export finance report, bukan raw participant umum. |

Action penting:

```text
- verify payment;
- reject proof;
- mark paid/refunded;
- japri manual;
- copy WA template;
- mark reminder result;
- export finance report;
- reconcile payment.
```

---

### 2.9 Payment Support / WA Admin Dashboard

Target: support menyelesaikan masalah peserta tanpa akses finance penuh.

| Widget / Queue | Fungsi |
|---|---|
| Ticket Search | Cari ticket peserta. |
| Resend Ticket | Kirim ulang ticket. |
| Payment Reminder Queue | Daftar yang perlu di-japri jika ditugaskan. |
| Support Case | Catat issue peserta. |
| Escalation | Eskalasi payment ke Finance, event issue ke Admin. |
| Follow-up History | Reminder sent/no response/paid after reminder. |

Tidak boleh:

```text
- verify payment;
- refund;
- export data;
- lihat private notes;
- ubah event config.
```

---

### 2.10 Content / Media Dashboard

Target: content team mengelola post-event experience dan promosi.

| Widget / Queue | Fungsi |
|---|---|
| Official Recap Draft | Draft, review, publish recap. |
| Community Highlights Pending | Link/tag peserta yang perlu direview. |
| Takedown Request | Permintaan hapus konten. |
| Material Consent | Materi/quote yang perlu approval. |
| Documentation Upload | Foto/video official yang dikompres. |
| Quote Bank | Quote terkurasi dari event. |
| Template Cards | Template reflection/recap. |

Action penting:

```text
- create recap;
- publish/unpublish highlight;
- upload official media;
- hide inappropriate content;
- manage quote card;
- track consent.
```

---

### 2.11 Partner Community Dashboard

Target: partner melihat hasil kolaborasi tanpa raw data.

| Widget | Fungsi |
|---|---|
| Collaboration Event | Event yang melibatkan partner. |
| Public Recap | Recap yang sudah disetujui. |
| Aggregate Attendance | Total hadir/registered secara aggregate. |
| Public Documentation | Dokumentasi publik. |
| Speaker/MC Public Profile | Profil yang memang public. |

Tidak boleh:

```text
- raw participant list;
- WA/email;
- finance;
- private notes;
- internal review;
- export mentah.
```

---

### 2.12 Super Admin Dashboard

Target: kontrol sistem dan emergency recovery.

| Widget | Fungsi |
|---|---|
| System Config | App config, feature flags, system setting. |
| Role & Access | Role assignment, permission override. |
| Audit Log | Sensitive action, export, payment verification, role change. |
| Data Recovery | Restore/recovery/anonymize if needed. |
| Notification Health | WA/email failed jobs. |
| Storage Monitor | R2/storage usage. |
| Security Alerts | Suspicious access, failed login, abuse. |

Semua action Super Admin wajib audit log.

---

### 2.13 DevOps / Developer Dashboard

Target: menjaga aplikasi stabil.

| Widget | Fungsi |
|---|---|
| API Health | Error rate, latency, uptime. |
| Notification Jobs | WA/email delivery failed/retry. |
| Scanner Error | Check-in failure/error log. |
| Payment Callback Log | Callback success/failed. |
| Deployment Status | Release version, rollback. |
| Database Health | Connection, slow query, storage. |
| Incident Log | Bug/incident trace. |

---

### 2.14 Auditor / Read-Only Dashboard

Target: pengawasan tanpa mengubah data.

| Widget | Fungsi |
|---|---|
| Sensitive Action Log | Cancel event, refund, override check-in, role change. |
| Export Log | Siapa export apa dan kapan. |
| Payment Verification Log | Approve/reject/manual change. |
| Access Log | Akses data sensitif. |
| Change History | Perubahan event/payment/content. |
| Read-only Reports | Laporan tanpa tombol edit. |

---

## 3. Dashboard Completeness Checklist

Sebelum dashboard dianggap lengkap:

```text
- setiap actor punya dashboard/queue sendiri;
- setiap dashboard punya action utama;
- data sensitif dibatasi sesuai role;
- finance punya unpaid/follow-up dashboard;
- panitia punya today event/check-in issue dashboard;
- content punya recap/highlight dashboard;
- MC/speaker punya brief dashboard;
- participant punya ticket/profile/moments dashboard;
- owner punya executive overview dashboard;
- devops punya technical health dashboard;
- auditor punya read-only audit dashboard.
```

---

---

[← Back to Master Index](00-master-index.md)
