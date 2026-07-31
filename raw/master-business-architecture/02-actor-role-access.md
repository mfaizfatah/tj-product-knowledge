# Actor, Role & Access Baseline — Terang Jakarta Digital Platform

**Version:** v1.6 Master Baseline
**Status:** Master Baseline  
**Purpose:** Menetapkan semua aktor, kebutuhan mereka, dan batas akses agar produk aman, berguna, dan tidak membuka data yang tidak perlu.

---

## 1. Prinsip Akses

1. Setiap role hanya melihat data yang dibutuhkan untuk tugasnya.
2. Data peserta tidak boleh dibuka luas ke MC, speaker, volunteer, atau partner community.
3. MC dan speaker boleh melihat historical/event context, tetapi hanya dalam bentuk ringkasan/portfolio/aggregate.
4. Catatan peserta default private dan tidak bisa dibaca owner/admin kecuali peserta memilih share.
5. Aksi sensitif wajib audit log.

---

## 2. Actor Catalog

| Actor | Fokus Utama | Scope Awal |
|---|---|---|
| Super Admin | Recovery, system config, emergency access | Semua sistem; break-glass only untuk operasi harian |
| Owner / Program Owner | Keputusan event, dashboard, growth, speaker/MC review | Program/event miliknya |
| Admin Event | Membuat dan mengelola event | Event operational dashboard |
| PIC Event / Panitia | Operasional event, scanner, waitinglist, issue handling | Event assigned |
| Volunteer Scanner | Scan QR dan input kode manual | Scanner only |
| MC / Host | Rundown, cue, audience snapshot, Q&A terkurasi, historical event context | MC dashboard terbatas |
| Speaker / Pembicara | Event brief, audience aggregate, pertanyaan, material, feedback | Speaker portal/magic link |
| Participant / Peserta | Daftar, tiket, hadir, notes, material, history | Profile/OTP sendiri |
| Finance / Bendahara | Infaq/payment/refund/export | Finance data, tidak semua PII |
| Content / Media Admin | Materi, recap, documentation, public notes moderation | Content module |
| Community Support / WA Admin | Bantu peserta, tiket gagal, FAQ, komunikasi manual | Support dashboard terbatas |
| Partner Community Admin | Co-host/partner event future | Terbatas pada event kolaborasi |
| DevOps Admin | Deployment, monitoring, backup, incident | Teknis, tidak memakai data untuk bisnis |

---


## 3. Actor Operational Scenarios & Edge Cases

Bagian ini menjadi baseline untuk memastikan permission tidak hanya aman di atas kertas, tetapi juga sesuai kerja lapangan.

### 3.1 Super Admin

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Emergency recovery data/event | Full access, restore, edit, delete/anonymize | Wajib reason dan audit log |
| Salah konfigurasi event/payment | Override configuration | Tidak untuk daily ops |
| Role user salah/terkunci | Manage role & access | Audit log |
| Data perlu dianonimkan | Anonymize/delete data | Approval owner jika bukan emergency |
| Investigasi bug/security | View audit/system log | Tidak membaca private notes sebagai workflow normal |

### 3.2 Owner / Program Owner

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Event perlu cancel/reschedule | Cancel/reschedule event, publish notice | Audit + reason |
| Kuota perlu diubah | Manage quota/waitinglist | Tidak merusak fairness peserta |
| Butuh evaluasi event | Dashboard, attendance, recap, finance summary | Aggregate untuk data sensitif |
| Speaker/MC perlu dinilai | Internal review | Tidak tampil publik |
| Partner minta laporan | Share public/aggregate recap | Tidak beri raw participant data |

### 3.3 Admin Event

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Peserta salah input nama/WA/email | Edit participant data assigned event | Audit log |
| Ticket tidak masuk | Resend ticket | Rate limit / audit |
| Duplicate registration | Merge/mark duplicate | Tidak delete sembarangan |
| Waitinglist naik ke confirmed | Promote waitinglist | Berdasarkan rule/event policy |
| Link event/live berubah | Update operational info | Sensitive change perlu approval jika berdampak besar |
| Ada peserta VIP/guest/speaker team | Add internal guest ticket | Harus ditandai kategori guest |

### 3.4 Panitia / PIC Event

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Peserta datang tetapi QR tidak terbuka | Search participant by name/ticket/WA masked | Assigned event only |
| QR duplicate/invalid | View scan result, escalate | Tidak boleh edit payment |
| Walk-in participant | Add walk-in if event policy allows | Approval admin/owner |
| Manual check-in | Manual check-in with reason | Audit log |
| Waitinglist hadir di lokasi | Check waitinglist status | Tidak promote tanpa rule |
| Rundown berubah hari-H | Edit rundown internal | Public info tetap approval admin/owner |

### 3.5 Volunteer Scanner

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Scan QR valid | Check-in | Data minimal |
| QR gagal dibaca | Input ticket code | No WA/email |
| Internet lambat | Retry/queue scan if supported | Sync log |
| Peserta minta bantuan detail | Escalate ke panitia/support | Tidak membuka data lain |

### 3.6 MC / Host

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Butuh opening dan cue | MC brief, rundown, cue notes | No participant PII |
| Butuh pertanyaan peserta | Curated Q&A only | Tidak lihat raw/private note |
| Butuh baca audience | Audience aggregate | Tidak lihat nama/WA/email |
| Ada perubahan rundown | View latest rundown | Read/comment only jika tidak diberi akses edit |
| Butuh momen/recap | Curated moments | Tidak ambil konten private |

### 3.7 Speaker / Pembicara

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Menyiapkan materi | Event brief, audience aggregate | No raw participant |
| Menjawab pertanyaan | Curated/top-voted Q&A | No PII |
| Upload materi | Upload/manage own material | Consent/publish control |
| Quote dipakai untuk recap | Approve quote/material if needed | Content team publish |
| Lihat feedback | Aggregate feedback | No personal respondent data |

### 3.8 Finance / Bendahara

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Cek siapa yang belum bayar | Payment follow-up queue | Finance view only |
| Japri peserta belum bayar | WA need-based + template + mark follow-up | Audit log |
| Cek bukti bayar masuk | Payment proof/reference | No private notes |
| Nominal/nama transfer tidak cocok | Need manual check queue | Follow-up note |
| Refund | Refund handling | Approval/policy |
| Event gratis dengan infaq opsional | Finance summary/infaq tracking | Tidak mengubah registration unless needed |

### 3.9 Payment Support / WA Admin

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Peserta belum menerima ticket | Search ticket, resend | Support case only |
| Peserta salah nomor/email | Edit typo if delegated | Audit |
| Peserta belum bayar | Manual reminder if assigned | Tidak verify payment |
| Peserta kirim bukti via WA | Forward/escalate to Finance | Tidak approve sendiri |
| Peserta minta batal | Mark request/escalate | Tidak refund sendiri |

### 3.10 Content / Media Team

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Buat Official Recap | Draft/publish recap | Approval owner/admin jika perlu |
| Ambil tag sosial media | Manage Community Highlights | Consent/takedown |
| Upload dokumentasi | Upload official media | Kompresi dan storage rule |
| Hide konten tidak pantas | Hide/unpublish highlight | Audit/moderation note |
| Buat quote card | Content kit/template | Tidak pakai private notes |

### 3.11 Participant

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Daftar event | Registration | Duplicate check |
| Belum bayar | Lihat payment status, reminder | Own data only |
| Mau cancel | Cancel request if policy allows | Seat release rule |
| Ticket hilang | Reopen/resend own ticket | OTP/session validation |
| Tulis catatan | Private notes | Private by default |
| Submit link/moments | Submit to review | Tidak auto publish |
| Minta konten dihapus | Takedown request | Admin/content action |

### 3.12 Partner Community

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Lihat hasil kolaborasi | Public/aggregate recap | No raw participant |
| Promosi event bersama | Co-host profile/event page | Approval owner/admin |
| Usul speaker/MC | Submit recommendation | No internal review access |
| Minta data peserta | Tidak diberikan | Hanya aggregate/report yang disepakati |

### 3.13 DevOps / Developer

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Debug error ticket/WA/email | Technical logs, correlation id | Mask PII where possible |
| Cek job notification gagal | Delivery log | No private notes |
| Deploy/rollback | CI/CD, server access | Separation from app business role |
| Query database untuk incident | Emergency only | Approval/audit if accessing production data |

### 3.14 Auditor / Read-Only Management

| Kemungkinan Operasional | Akses / Action yang Dibutuhkan | Guardrail |
|---|---|---|
| Audit event/payment/action | Read audit log, report | Read-only |
| Cek perubahan sensitif | View change history | No private notes |
| Review access abuse | Audit log + access log | No operational edit |

---


## 3. Kebutuhan Aktor agar Mau Memakai Aplikasi

### 3.1 Peserta

| Kebutuhan | Fitur |
|---|---|
| Daftar cepat dan tidak ribet | Form singkat, mobile-first, OTP bila perlu |
| Status jelas | Confirmed, waitinglist, online only, cancelled |
| Ticket terlihat premium | Digital Ticket / Event Pass dengan QR unik |
| Check-in cepat | QR check-in |
| Bisa mencatat | Private Notes + external note link |
| Bisa share tanpa ribet | Reflection card 9:16 atau link manual |
| Bisa lihat riwayat | Riwayat Event di menu Profile |
| Bisa lihat recap dan momen | Moments: Official Recap, Community Highlights, Q&A terpilih |
| Bisa akses materi | Post-event material jika speaker consent |

### 3.2 Panitia / Scanner

| Kebutuhan | Fitur |
|---|---|
| Scan cepat | QR scanner ringan |
| Status jelas | Valid, duplicate, wrong event, cancelled, incomplete profile |
| Bisa cari manual | Search by name/WA/ticket code with masking |
| Bisa handle masalah | Manual check-in, override by authorized panitia only |
| Tidak kebanyakan dashboard | Scanner screen sederhana |

### 3.3 MC / Host

MC tidak butuh data pribadi peserta. MC butuh konteks acara agar membawakan acara lebih rapi.

| Kebutuhan MC | Fitur |
|---|---|
| Tahu konsep acara | Event brief |
| Tahu rundown | Rundown view |
| Tahu profil pembicara | Speaker profile |
| Tahu audiens secara umum | Audience snapshot aggregate |
| Tahu pertanyaan terkurasi | Moderated Q&A |
| Tahu event sebelumnya | Event history summary |
| Tahu cue acara | Opening, transition, closing notes |
| Tahu catatan panitia | MC Notes internal |

**MC boleh melihat:**

- event history;
- tema event sebelumnya;
- jumlah peserta/hadir;
- pertanyaan terkurasi;
- rundown;
- speaker profile;
- audience aggregate;
- catatan panitia untuk MC.

**MC tidak boleh melihat:**

- nomor HP peserta lengkap;
- email peserta lengkap;
- catatan pribadi peserta;
- data finance;
- detail payment/refund;
- raw participant export.

### 3.4 Speaker / Pembicara

| Kebutuhan Speaker | Fitur |
|---|---|
| Tahu tema dan ekspektasi | Event brief |
| Tahu audiens secara umum | Audience aggregate, no PII |
| Tahu pertanyaan peserta | Curated/top-voted questions |
| Upload materi | Material upload + consent |
| Lihat feedback | Rating/feedback summary after event |
| Punya portfolio | Speaker public profile + event history with consent |

### 3.5 Owner / Program Owner

| Kebutuhan Owner | Fitur |
|---|---|
| Tahu event berjalan baik | Event dashboard |
| Tahu demand | Seat, waitinglist, attendance rate |
| Tahu growth komunitas | Participant growth, returning participant |
| Tahu kualitas event | Feedback/rating/reflection summary |
| Tahu MC/speaker cocok tidak | Speaker & MC internal review |
| Tahu peluang kolaborasi | Partner/community history |

### 3.6 Finance / Bendahara

| Kebutuhan Finance | Fitur |
|---|---|
| Tahu infaq/HTM masuk | Payment summary |
| Validasi manual | Manual verification if needed |
| Laporan | Export CSV |
| Refund future | Refund status/workflow |
| Kontrol akses | Tidak perlu lihat private notes/Q&A detail |

### 3.7 Content / Media Team

| Kebutuhan Content | Fitur |
|---|---|
| Ambil quote/event recap | Content Kit / Quote Bank future |
| Kelola materi | Material publishing |
| Kelola notes public | Moderation for shared/public notes |
| Promosi event | Shareable cards, speaker/MC portfolio, event recap |

### 3.8 Partner Community

| Kebutuhan Partner | Fitur Future |
|---|---|
| Kolaborasi event | Partner/co-host event profile |
| Tahu pembicara/MC | Public speaker/MC directory |
| Lihat hasil kolaborasi | Event recap summary |
| Tidak lihat data internal | Access scope per event only |

---

## 4. Role Permission & Action Baseline

Permission matrix di bawah menggunakan prinsip:

1. **Super Admin bisa melakukan semua aksi** secara teknis, termasuk create, edit, delete, export, konfigurasi, dan recovery.
2. Super Admin tetap **tidak disarankan untuk operasi harian**, tetapi bila digunakan, semua action wajib masuk audit log.
3. Role lain diberi akses berdasarkan kebutuhan kerja, bukan sekadar jabatan.
4. Finance boleh melihat daftar peserta untuk kebutuhan rekonsiliasi pembayaran, tetapi view-nya berbeda dari Owner/Admin.
5. MC, Speaker, Volunteer, dan Partner tidak boleh melihat data pribadi peserta secara mentah.

---

### 4.1 Legend

| Simbol | Makna |
|---|---|
| ✅ | Boleh / full sesuai scope role |
| ⚠️ | Boleh terbatas, by assignment, atau harus ada reason/audit |
| 👁️ | View only |
| ❌ | Tidak boleh |

---

### 4.2 Permission Matrix by Action

| Action / Data | Super Admin | Owner | Admin Event | Panitia/PIC | Volunteer | MC | Speaker | Finance | Content | Support/WA Admin | Participant | Partner |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| System config, keys, env setting | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage role & access | ✅ | ⚠️ assigned program | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Create program/unit | ✅ | ⚠️ if owner scope | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Create event | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Publish/unpublish event | ✅ | ✅ | ✅ | ⚠️ request only | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Edit event basic info | ✅ | ✅ | ✅ | ⚠️ limited | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cancel event | ✅ | ✅ | ⚠️ request/if delegated | ⚠️ request only | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage quota / waitinglist rule | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| View participant list | ✅ | ✅ | ✅ | ✅ assigned event | 👁️ scanner result only | ❌ | ❌ | ✅ finance view | ⚠️ submitter/public only | ✅ support view | own only | ❌ |
| View participant contact WA/email | ✅ | ✅ need-based | ✅ need-based | ⚠️ masked/search/operational | ❌ | ❌ | ❌ | ⚠️ masked / payment follow-up | ❌ | ⚠️ support need-based | own only | ❌ |
| Export participant list | ✅ | ✅ | ✅ if delegated | ⚠️ event only if delegated | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage registration status | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ❌ | ❌ | ⚠️ payment-related only | ❌ | ⚠️ support case only | own cancel if allowed | ❌ |
| Handle duplicate registration | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ❌ | ❌ | ⚠️ payment duplicate only | ❌ | ⚠️ support case | own clarification | ❌ |
| Add walk-in participant | ✅ | ✅ | ✅ if policy allows | ⚠️ assigned event with approval | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ support case if delegated | ❌ | ❌ |
| Add guest/VIP ticket | ✅ | ✅ | ✅ if delegated | ⚠️ request/input only | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Process cancellation request | ✅ | ✅ | ✅ | ⚠️ assigned event/request only | ❌ | ❌ | ❌ | ⚠️ if payment/refund related | ❌ | ✅ support case | own request | ❌ |
| Resend ticket | ✅ | ✅ | ✅ | ✅ assigned event | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ support case | own ticket access | ❌ |
| Scan QR check-in | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Override check-in | ✅ | ✅ | ✅ | ✅ with reason | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ if delegated | ❌ | ❌ |
| View attendance aggregate | ✅ | ✅ | ✅ | ✅ | 👁️ scanner summary | ✅ aggregate | ✅ aggregate | ❌ | ✅ aggregate | ✅ support summary | own status | ✅ public/aggregate |
| Manage rundown | ✅ | ✅ | ✅ | ✅ assigned event | ❌ | 👁️/comment if allowed | 👁️ own session | ❌ | ⚠️ content cue only | ❌ | ❌ | ❌ |
| View MC brief | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ⚠️ if content-related | ❌ | ❌ | ❌ |
| View speaker brief | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ if needed | ✅ | ❌ | ⚠️ if content-related | ❌ | ❌ | ❌ |
| Manage Q&A moderation | ✅ | ✅ | ✅ | ✅ | ❌ | 👁️ curated only | 👁️ curated/top-voted | ❌ | ⚠️ content moderation | ❌ | submit/vote only | ❌ |
| Upload/publish material | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ❌ | ✅ own material | ❌ | ✅ | ❌ | ❌ | ❌ |
| Create Official Recap | ✅ | ✅ | ✅ | ⚠️ draft/input | ❌ | ⚠️ input/cue | ⚠️ input/quote approval | ❌ | ✅ | ❌ | ❌ | ❌ |
| Manage Community Highlights | ✅ | ✅ | ✅ | ⚠️ submit/review | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | submit link / like | ❌ |
| Handle content takedown request | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ❌ | ❌ | ❌ | ✅ | ⚠️ support case | own request | ❌ |
| Manage consent for material/quote/media | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ⚠️ own cue only | ⚠️ own material/quote | ❌ | ✅ | ❌ | own submission | ❌ |
| View private notes | ❌ by default* | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | own only | ❌ |
| Moderate shared/public notes | ✅ | ✅ | ✅ | ⚠️ assigned event | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | own note | ❌ |
| View payment summary | ✅ | ✅ | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | own payment | ❌ |
| View payment detail / proof | ✅ | ✅ | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | own proof | ❌ |
| Verify manual payment | ✅ | ✅ if delegated | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Refund handling | ✅ | ✅ | ❌ unless delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | own request if policy allows | ❌ |
| View unpaid participant list | ✅ | ✅ | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ payment support | own status | ❌ |
| Manual payment reminder / japri | ✅ | ✅ if needed | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ if assigned | ❌ | ✅ payment support | ❌ | ❌ |
| Mark reminder sent / follow-up result | ✅ | ✅ if needed | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ if assigned | ❌ | ✅ payment support | ❌ | ❌ |
| View follow-up history | ✅ | ✅ | ⚠️ if delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ payment support | own reminder status | ❌ |
| Export finance report | ✅ | ✅ | ❌ unless delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage Speaker/MC profile | ✅ | ✅ | ✅ | ⚠️ input only | ❌ | own public data | own public data | ❌ | ⚠️ public content | ❌ | ❌ | public only |
| View internal Speaker/MC review | ✅ | ✅ | ✅ | ⚠️ input/limited | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| View audit log | ✅ | ✅ program scope | ⚠️ limited | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Delete/anonymize data | ✅ | ⚠️ approve/request | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ request support flow | request own data | ❌ |

\* Catatan: Super Admin secara teknis bisa mengakses database, tetapi aplikasi tidak boleh menyediakan fitur membaca private notes sebagai workflow normal. Jika terjadi insiden legal/security, akses harus melalui break-glass dan audit log.

---

## 5. Action Detail per Role

### 5.1 Super Admin

Super Admin adalah role tertinggi dan dapat melakukan semua aksi:

```text
- system configuration
- role/access management
- create/edit/delete data
- event management
- participant management
- finance management
- content management
- audit/recovery
- data anonymization
- emergency operation
```

Rule:

1. Super Admin boleh semua secara teknis.
2. Tidak dipakai untuk operasi harian.
3. Semua action wajib audit log.
4. Untuk action berisiko tinggi, perlu reason: `break_glass_reason`.

### 5.2 Owner / Program Owner

Owner mengelola arah bisnis program/event:

```text
- create/publish/cancel event
- lihat participant list
- lihat attendance
- lihat payment summary
- approve refund policy
- review speaker/MC
- lihat dashboard growth
- approve Official Recap
- approve collaboration
```

Owner tidak boleh membaca private notes peserta.

### 5.3 Admin Event

Admin Event menjalankan operasional event:

```text
- create/update event
- manage registration
- manage waitinglist
- resend ticket
- view participant list
- export participant list jika delegated
- manage rundown
- manage Official Recap draft
- monitor check-in
```

Admin Event tidak otomatis boleh verify payment kecuali diberi delegation.

### 5.4 Panitia / PIC Event

Panitia fokus event tertentu:

```text
- view participant list assigned event
- search participant
- scan/check-in
- manual check-in
- override with reason
- manage rundown assigned event
- moderate Q&A
- input notes untuk MC/panitia
- input draft Official Recap
```

Panitia tidak boleh:

```text
- edit payment setting
- lihat full finance report
- export semua data lintas event
- lihat private notes
- ubah speaker/MC utama tanpa approval
```

### 5.5 Volunteer Scanner

Volunteer hanya untuk hari-H:

```text
- scan QR
- input ticket code
- lihat hasil: valid / duplicate / rejected
- lihat nama peserta secukupnya untuk konfirmasi
```

Volunteer tidak boleh melihat WA/email, export, override, finance, notes, Q&A, atau dashboard penuh.

### 5.6 MC / Host

MC butuh konteks, bukan data mentah:

```text
- event brief
- rundown
- cue opening/transition/closing
- curated Q&A
- audience aggregate
- community moments curated
- speaker profile public
```

MC tidak boleh melihat participant list, WA/email, payment, private notes, atau export.

### 5.7 Speaker / Pembicara

Speaker butuh konteks materi:

```text
- event brief
- audience aggregate
- curated/top-voted questions
- upload material
- material consent
- feedback aggregate
- own public profile preview
```

Speaker tidak boleh melihat participant raw data, WA/email, finance, atau private notes.

### 5.8 Finance / Bendahara

Finance boleh melihat daftar peserta **dalam finance view** untuk rekonsiliasi.

Finance view berisi:

```text
- nama peserta
- ticket code / registration code
- status registrasi
- status pembayaran
- nominal
- metode pembayaran
- bukti pembayaran / reference
- waktu bayar
- refund status
- WA/email masked atau need-based untuk follow-up pembayaran
```

Finance boleh:

```text
- melihat daftar peserta dalam finance view
- filter peserta yang belum bayar
- filter peserta pending verification
- filter bukti bayar rejected
- verify manual payment
- reject payment proof
- mark refund pending/refunded
- export finance report
- reconcile payment
- melakukan reminder manual/japri untuk kasus pembayaran jika role digabung dengan payment follow-up
- mencatat follow-up result
```

Finance tidak boleh:

```text
- edit event content
- edit rundown
- scan check-in
- lihat private notes
- lihat Q&A detail kecuali public/curated
- export participant raw list di luar kebutuhan finance
```

### 5.9 Content / Media Admin

Content team mengelola konten publik/pasca-event:

```text
- material publishing
- Official Recap
- Community Highlights
- documentation
- public speaker/MC content
- hide/unpublish inappropriate shared content
```

Content tidak boleh melihat private notes atau raw participant export.

### 5.10 Support / WA Admin

Support membantu masalah peserta:

```text
- search ticket
- resend ticket
- bantu update typo data jika delegated
- cek status registration
- eskalasi payment ke finance
- bantu japri manual untuk unpaid/pending payment jika ditugaskan sebagai Payment Support
- mark reminder sent / no response / paid after reminder
- eskalasi bug ke dev/admin
```

Support tidak boleh export data, verify payment, refund, melihat private notes, atau melihat finance report.

### 5.11 Participant

Participant bisa:

```text
- daftar event
- lihat ticket sendiri
- check status sendiri
- submit Q&A
- tulis catatan sendiri
- submit external note link
- submit moments link untuk review
- like Community Highlights
- lihat history sendiri
```

### 5.12 Partner Community

Partner hanya melihat data yang sudah disepakati:

```text
- event collaboration page
- public recap
- aggregate attendance
- public documentation
- public speaker/MC profile
```

Partner tidak boleh melihat raw participant data, WA/email, finance, private notes, atau admin dashboard.


### 5.13 DevOps / Developer

DevOps/Developer bukan role operasional event, tetapi role teknis.

Boleh:

```text
- melihat technical logs;
- melihat error trace;
- deploy/rollback;
- cek delivery log WA/email;
- melakukan incident investigation dengan approval.
```

Tidak boleh sebagai workflow normal:

```text
- mengubah status pembayaran;
- mengubah status peserta;
- membaca private notes;
- export participant list untuk kebutuhan non-teknis;
- menggunakan akses database production tanpa alasan insiden.
```

### 5.14 Auditor / Read-Only Management

Auditor/Read-Only Management hanya untuk pengawasan.

Boleh:

```text
- view audit log;
- view change history;
- view event summary;
- view payment summary aggregate;
- view access log;
- review sensitive action.
```

Tidak boleh:

```text
- edit event;
- verify payment;
- scan check-in;
- export raw participant data tanpa approval;
- membaca private notes.
```

---

## 6. Panitia Edit Rule

Panitia hanya boleh edit:

```text
- Jam
- Deskripsi operasional
- Kuota jika didelegasikan
- Catatan operasional event tertentu
- Rundown internal
```

Panitia tidak boleh edit tanpa approval Owner:

```text
- Tanggal utama
- Lokasi utama
- Speaker/MC utama
- Payment setting
- Event type
- Link live resmi
- Public cancellation notice
```

---

## 7. Finance Cross-Check Flow

Finance cross-check tidak dilakukan dari participant raw export umum. Finance memakai **finance reconciliation view**.

```text
Peserta daftar / upload bukti bayar / payment reference
↓
Finance buka Finance Dashboard
↓
Finance filter event
↓
Finance lihat daftar peserta finance view
↓
Finance cek nama, ticket code, nominal, payment proof/reference
↓
Finance approve/reject/manual follow-up
↓
System update payment_status
↓
Jika paid event: ticket active / remains active sesuai rule
↓
Audit log tercatat
```
---

## 7.1 Payment Follow-Up & Manual Reminder Flow

Sistem tetap menyediakan notifikasi otomatis, tetapi untuk operasional komunitas, Finance/Payment Support juga perlu queue untuk follow-up manual karena:

```text
- peserta sering lupa bayar;
- bukti bayar belum diupload;
- nominal tidak sesuai;
- transfer masuk tetapi belum teridentifikasi;
- nomor WA perlu di-japri manual;
- notifikasi sistem kadang terlewat;
- panitia perlu tahu slot yang masih menggantung.
```

Flow manual reminder:

```text
Finance / Payment Support buka Finance Dashboard
↓
Pilih event
↓
Filter: Belum Bayar / Pending Verification / Rejected / Expiring Seat Lock
↓
Lihat daftar peserta finance follow-up view
↓
Klik peserta
↓
Lihat payment status + ticket code + WA/email need-based
↓
Copy template WA reminder atau buka link WhatsApp
↓
Japri manual
↓
Mark: reminded_1 / reminded_2 / no_response / paid_after_reminder / cancelled
↓
Isi catatan follow-up
↓
Audit log tercatat
```

### 7.1.1 Payment Follow-Up Queue

Finance Dashboard wajib punya filter berikut:

| Queue | Fungsi |
|---|---|
| Belum Bayar | Peserta sudah daftar tetapi belum ada pembayaran/bukti bayar. |
| Pending Verification | Bukti bayar sudah masuk tetapi belum dicek finance. |
| Rejected Proof | Bukti bayar ditolak dan butuh perbaikan. |
| Expiring Seat Lock | Slot hampir lepas karena batas waktu bayar. |
| Need Manual Check | Ada mismatch nama/nominal/reference. |
| Paid After Reminder | Sudah bayar setelah di-follow-up. |
| No Response | Sudah diingatkan tetapi belum respon. |

### 7.1.2 Data yang Tampil di Finance Follow-Up View

| Data | Keterangan |
|---|---|
| Nama peserta | Untuk memastikan orang yang di-follow-up benar. |
| Ticket/registration code | Untuk cross-check internal. |
| Nomor WA | Full hanya untuk Finance/Payment Support yang ditugaskan; akses tercatat. |
| Email | Opsional, masked by default. |
| Event | Event yang didaftarkan. |
| Status registrasi | Confirmed / waitinglist / pending payment / cancelled. |
| Payment status | unpaid / pending verification / paid / rejected / refunded. |
| Nominal | Untuk cek kecocokan transfer. |
| Payment proof/reference | Untuk validasi bukti bayar. |
| Reminder status | belum diingatkan / reminder 1 / reminder 2 / no response / paid after reminder. |
| Follow-up note | Catatan singkat hasil japri. |

### 7.1.3 Manual Reminder Rules

```text
- Reminder manual hanya untuk kebutuhan pembayaran/seat confirmation.
- Nomor WA tidak boleh diexport massal.
- Akses nomor WA full harus tercatat di audit log.
- Template WA boleh disiapkan oleh sistem, tetapi pengiriman manual tetap dicatat.
- Follow-up harus punya status akhir: paid, no response, cancelled, or still pending.
- Jika peserta minta batal, Finance/Support update status sesuai policy.
```

### 7.1.4 Template WA Reminder

Sistem boleh menyediakan tombol copy template agar Finance/Support tidak mengetik ulang.

Contoh tone:

```text
Assalamu'alaikum [Nama], kak izin mengingatkan untuk pendaftaran [Event].
Saat ini status pendaftaran kakak masih menunggu pembayaran/konfirmasi.

Jika kakak masih ingin hadir, mohon selesaikan pembayaran atau kirim bukti pembayaran sebelum [batas waktu].
Jika sudah transfer, boleh kirim bukti pembayaran ya kak.

Terima kasih 🙏
```



### 7.2 Data yang Boleh Dilihat Finance

| Data | Akses |
|---|---|
| Nama peserta | ✅ |
| Ticket/registration code | ✅ |
| Status registrasi | ✅ |
| Payment status | ✅ |
| Nominal | ✅ |
| Payment proof/reference | ✅ |
| Refund status | ✅ |
| Reminder/follow-up status | ✅ |
| Follow-up notes | ✅ untuk kasus pembayaran |
| WA/email | ⚠️ masked; full hanya jika perlu follow-up dan harus audit |
| Attendance | 👁️ summary bila dibutuhkan untuk refund/check |
| Private notes | ❌ |
| Q&A pribadi | ❌ |
| Raw participant export non-finance | ❌ |

---

## 8. Privacy Rule by Role

| Data | Owner | Admin | Panitia | Volunteer | MC | Speaker | Finance | Content | Support | Partner |
|---|---|---|---|---|---|---|---|---|---|---|
| Nama peserta | ✅ | ✅ | ✅ assigned | 👁️ scan result | ❌ aggregate | ❌ aggregate | ✅ finance view | ⚠️ submitter only | ✅ support case | ❌ |
| WA/email peserta | ✅ need-based | ✅ need-based | ⚠️ masked/search | ❌ | ❌ | ❌ | ⚠️ masked/follow-up | ❌ | ⚠️ support case | ❌ |
| Ticket code | ✅ | ✅ | ✅ assigned | ✅ scan result | ❌ | ❌ | ✅ finance view | ❌ | ✅ support case | ❌ |
| Attendance aggregate | ✅ | ✅ | ✅ | 👁️ scanner summary | ✅ | ✅ | ⚠️ summary | ✅ | ✅ | ✅ aggregate |
| Payment status | ✅ | ⚠️ delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ⚠️ support status only | ❌ |
| Payment proof/reference | ✅ | ⚠️ delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Payment follow-up status | ✅ | ⚠️ delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ⚠️ support case | ❌ |
| Private note | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Shared/public note | ✅ if shared | ✅ if shared | ✅ moderate | ❌ | ❌ unless curated | ❌ unless curated | ❌ | ✅ moderate | ❌ | ✅ public only |
| Official Recap | ✅ | ✅ | ⚠️ input | ❌ | 👁️ | ⚠️ approve quote/material | ❌ | ✅ | ❌ | ✅ public |
| Community Highlights | ✅ | ✅ | ⚠️ review | ❌ | 👁️ curated | 👁️ curated | ❌ | ✅ | ❌ | ✅ public |
| Internal speaker/MC review | ✅ | ✅ | ⚠️ input | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Audit log | ✅ program | ⚠️ limited | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## 9. Access Quality Gate

Sebelum role/fitur dianggap aman:

- [ ] Super Admin bisa melakukan semua aksi secara teknis, tetapi tetap audited.
- [ ] Role punya tujuan kerja yang jelas.
- [ ] Data yang terlihat sesuai kebutuhan role.
- [ ] Finance punya finance reconciliation view, bukan participant raw export umum.
- [ ] Finance/Payment Support dapat melihat queue belum bayar, pending verification, rejected proof, dan expiring seat lock.
- [ ] Panitia punya operational participant view sesuai assigned event.
- [ ] Volunteer hanya melihat data hasil scan secukupnya.
- [ ] MC/speaker/partner tidak melihat PII peserta.
- [ ] Private notes tidak bisa dibaca admin/owner/finance/content.
- [ ] Export hanya untuk role tertentu dan sesuai kebutuhan.
- [ ] Aksi sensitif masuk audit log.
- [ ] Setiap akses full WA/email/payment proof harus punya alasan operasional.
- [ ] Manual japri payment reminder punya status follow-up dan audit log.
- [ ] Setiap role operasional punya queue/filter sesuai tugasnya.
- [ ] DevOps/Developer tidak memakai akses teknis untuk operasi bisnis harian.
- [ ] Auditor/read-only management tidak memiliki action edit.

---


## 10. Operational Queue Baseline per Actor

Agar sistem tidak hanya berbasis dashboard umum, setiap role operasional perlu queue yang sesuai pekerjaannya.

| Role | Queue / Filter yang Dibutuhkan |
|---|---|
| Owner | Event pending publish, event at risk, high waitinglist, payment issue summary, content waiting approval. |
| Admin Event | Pending registration issue, duplicate registration, waitinglist, ticket resend failed, rundown incomplete, check-in issue. |
| Panitia/PIC | Today event, check-in problem, manual check-in request, waitinglist onsite, rundown change, Q&A pending moderation. |
| Volunteer Scanner | Scan queue, failed scan, duplicate scan warning, offline/sync pending. |
| MC | Current event brief, latest rundown, curated Q&A, cue update. |
| Speaker | Upcoming event brief, Q&A curated, material upload pending, quote/material approval. |
| Finance | Belum bayar, pending verification, rejected proof, expiring seat lock, need manual check, refund pending, paid after reminder. |
| Payment Support | Need reminder, no response, ticket resend request, payment escalation to finance. |
| Content | Official Recap draft, highlight pending review, takedown request, material consent pending, documentation pending upload. |
| Participant | Upcoming ticket, pending payment, waitinglist status, submitted moments pending review, saved notes/material. |
| Partner | Collaboration event summary, public recap, agreed aggregate report. |
| DevOps | Failed notification jobs, API error spike, scanner error, payment callback error, deploy/rollback status. |
| Auditor | Sensitive action log, export log, role change log, payment verification log. |

---

---

[← Back to Master Index](00-master-index.md)
