# Master Business Architecture & System Design Document
## Terang Jakarta Digital Platform — Critical-Consistency Full-Parity Architecture Reference

**Status:** Non-Canonical Executive + Detailed Architecture Reference — Derived from ALL-IN  
**Owner:** Product/PM  
**Audience:** Product, UI/UX, Backend, Frontend, QA, Content, Operations, Finance, Support, Security, DevOps, Auditor  
**Derived compilation source:** `TERANG-JAKARTA-ALL-IN.md`  — critical consistency baseline  
**Synchronization mode:** FULL PARITY — seluruh numbered section ALL-IN `1–33` dimuat tanpa penghilangan Product/UX/System/Operations behavior.

> **Authority:** Master ini dan ALL-IN tetap non-canonical compilation. Jika ada konflik, `DEVELOPMENT-SOURCE-OF-TRUTH.md` menentukan routing dan conflict rule. Untuk behavior-changing development gunakan `README.md` → `DEVELOPMENT-SOURCE-OF-TRUTH.md` → Contract registry + acceptance registry → exact affected `CTR-*` version + registered primary `features/*.md` → relevant canonical `docs/master/` → applicable catalogs/supplements → accepted technical source/evidence. Canonical `docs/master/` tetap pemilik Product outcome/meaning; urutan tersebut adalah coding-authority routing, bukan pemindahan semantic ownership.

> **Parent/derived rule:** `TERANG-JAKARTA-ALL-IN.md` adalah parent compilation. Master ini merupakan derived full-parity architecture reference. Master tidak boleh menciptakan business semantics yang bertentangan dengan ALL-IN.

---

## A. Architecture Reading Model

```text
PUBLIC DISCOVERY / TRUST
        ↓
Unit → Class → optional Class Run/Batch → Session
        ↓
PROTECTED ACTION
        ↓
AUTH + SAFE RETURN INTENT
        ↓
REGISTRATION / QUEUE / WAITINGLIST
        ↓
INVENTORY / OFFER / CAPACITY
        ↓
ASSIGNED SEAT (only if enabled)
        ↓
PAYMENT / VERIFICATION / RECONCILIATION
        ↓
REFUND / ADJUSTMENT (orthogonal lifecycle)
        ↓
TICKET / CONFIRMATION
        ↓
OFFLINE / ONLINE / HYBRID ATTENDANCE
        ↓
RECAP / MATERIAL / FEEDBACK / HISTORY
```

### A.1 Non-negotiable invariants

- Actor/menu coverage ≠ workspace/full portal/public directory activation.
- Private Notes tetap participant `OWN`; routine staff access dilarang dan publication requires explicit share/submission + consent + moderation when activated.

- Guest-first discovery tetap berguna tanpa login.
- `Session` adalah canonical event occurrence; `Event` adalah UI/marketing terminology.
- `FULL_SERIES` tidak menawarkan individual Session choice pada normal flow.
- Required-Session capacity/payment semantics untuk `FULL_SERIES`/`MIXED` eksplisit.
- Paid guarantee package memakai one logical package deadline dan all-required outcome; tidak ada half-confirmed package.
- Generic allocation menggunakan inventory; physical seat hold hanya jika `ASSIGNED_SEAT` aktif.
- Assigned seat menggunakan atomic server hold; no oversell dan no-double-seat.
- Waitinglist mempunyai lifecycle sendiri; `WAITINGLIST` outcome dan `WAITLISTED` lifecycle tidak dicampur.
- Payment dan refund/adjustment adalah orthogonal state dimensions.
- Payment proof/redirect bukan verification.
- Late callback/review tidak boleh mencuri entitlement/seat.
- Session change/cancellation impact-aware.
- Hybrid source entitlement dipertahankan sampai target commit.
- Join window dan attendance-confirmation timestamps server-authoritative.
- `JOIN_CLICKED` bukan `VERIFIED_ONLINE`.
- Ticket QR/code bukan authorization token untuk mutation account/payment.
- Scanner non-blocking dan bukan Finance desk.
- Retry adalah recovery action, bukan orphan business state.
- Durable notification intent sebelum async provider delivery.
- `OUTCOME_UNKNOWN` mencegah unsafe duplicate mutation.
- TQC Tahsin/Ramadan `IN_DEVELOPMENT`; external dedicated-app integration `FUTURE_GATED`.
- TQC subscription CTA hanya bila capability tersedia.
- Application role dan infrastructure privilege adalah control plane berbeda.
- Group booking, transfer, resale, cash-on-site, dan walk-in disabled sampai capability diaktifkan eksplisit.
- Provider plan limit/fee/capacity bukan Product constant dan harus diverifikasi saat readiness.

### A.2 Provider-neutral terminology

Capability online tetap **Hybrid / Mode Switch / Secure Online Access**. Zoom atau provider lain adalah implementation/provider choice. BRI/BNI/BCA/e-wallet juga channel examples, bukan Product hardcode.

---

## 1. Ringkasan Produk

Terang Jakarta Digital Platform adalah **community and event operating platform** yang membantu orang:

1. mengenal Terang Jakarta tanpa dipaksa membuat akun;
2. menemukan Unit, Program/Kelas, dan Event/Sesi yang relevan;
3. mendaftar dan memperoleh tiket;
4. mengikuti event offline, online, atau hybrid;
5. menyelesaikan payment, waitinglist, perubahan mode, dan kendala operasional;
6. mengakses recap, materi, feedback, dan histori partisipasi;
7. membantu tim internal menjalankan event secara terukur, aman, dan tidak bergantung pada spreadsheet/chat pribadi.

Prinsip pengalaman utamanya:

```text
Kenal tanpa login
→ percaya melalui informasi dan bukti kegiatan
→ eksplorasi Unit/Class/optional Run context/Session
→ login hanya ketika melakukan transaksi/personal action
→ registrasi dan memperoleh status yang jelas
→ mengikuti event
→ mendapatkan manfaat setelah event
→ memberi feedback
→ melihat perbaikan nyata dari feedback tersebut
```

---

## 2. Keputusan Domain Resmi

Struktur produk:

```text
Unit
└── Class
    ├── Class Run / Batch / Edition [OPTIONAL]
    │   └── Session
    └── Session [direct when Run is unnecessary]

Session
├── Enrollment / Registration
├── Ticket
├── Payment
├── Waitinglist
├── Attendance
├── Notification
├── Exception Case
├── Feedback
└── Report
```

### 2.1 Unit

Unit adalah divisi, kelompok program, atau domain layanan, misalnya:

- Terang Jakarta;
- Terang Learning;
- TerangKids;
- Terang Quranic Center;
- unit lain yang dibentuk kemudian.

Satu Unit mempunyai banyak Class. Akses admin harus dapat dibatasi pada Unit tertentu.

### 2.2 Class

Class adalah **durable program identity** atau rangkaian kegiatan yang dapat bertahan melewati beberapa pelaksanaan. Contoh:

- WedClass;
- Leadership Camp;
- Parenting Class;
- Elevathon.

Satu Class mempunyai banyak Session dan dapat mempunyai **optional Class Run / Batch / Edition** bila satu pelaksanaan perlu enrollment/cohort/composition/package/capacity/lifecycle yang independen. Direct `Class → Session` tetap valid bila tidak ada lifecycle Run terpisah.

### 2.2.1 Optional Class Run / Batch / Edition

`Class Run` adalah execution/cohort/offering identity untuk satu pelaksanaan Class. Contoh: `WedClass Batch 7` dan `WedClass Batch 8` tetap berada di bawah durable Class `WedClass`. Gunakan Run bila perlu membedakan enrollment window, participant cohort, required/elective Session set, package/payment, capacity, lifecycle, atau concurrent execution. Jangan membuat Run hanya karena ada label marketing “Batch”.

Run adalah Product semantic, bukan kewajiban tabel/API/route dan bukan authorization scope baru secara otomatis. New Run tidak boleh memutasi enrollment/payment/attendance/history Run sebelumnya.

### 2.3 Session

Session adalah **canonical domain entity** untuk satu pertemuan/event operasional. Session mempunyai business capability seperti:

- tanggal, waktu, dan timezone;
- mode OFFLINE, ONLINE, atau HYBRID;
- kapasitas/inventory sesuai mode;
- offline location bila relevan;
- restricted online-join/provider configuration untuk ONLINE/HYBRID;
- harga/payment rule;
- speaker/MC/PIC;
- registration window;
- ticket entitlement dan attendance.

Raw provider meeting credential atau raw meeting URL **bukan** generic/public Session field dan tidak boleh diekspos melalui public/session payload biasa.

### 2.4 Kebijakan pendaftaran Class

| Policy | Arti |
|---|---|
| `PER_SESSION` | Participant memilih dan mendaftar Session satu per satu. Class enrollment tidak otomatis memberi entitlement ke Session lain. |
| `FULL_SERIES` | Satu enrollment pada Class memberi entitlement ke seluruh Session yang termasuk dalam paket Class. Tidak ada pilihan Session individual pada normal registration flow. |
| `MIXED` | Class mempunyai Session wajib yang otomatis termasuk dan Session optional/elective yang dipilih participant secara terpisah. |

Kebijakan Class menentukan **bagaimana entitlement diperoleh** sebagai default; bila Run digunakan, enrollment terikat ke **effective Class/Run offering policy + composition snapshot**. Ticket/attendance tetap dapat dikelola pada level Session agar kapasitas, jadwal, QR/check-in, online join, perubahan mode, dan histori kehadiran tetap akurat.

Product tidak memaksa cara penyimpanan teknis. Backend dapat membuat Session ticket/entitlement secara upfront, lazy/materialized, atau representasi ekuivalen selama behavior, auditability, capacity, dan acceptance criteria tetap sama.

### 2.4.1 Capacity dan Payment Lintas-Session untuk `FULL_SERIES` / `MIXED`

Class yang memakai `FULL_SERIES` atau `MIXED` **wajib** mendefinisikan bagaimana capacity entitlement pada Session required diamankan. Current baseline menggunakan policy berikut:

```text
REQUIRED_SESSION_CAPACITY_POLICY
├── GUARANTEE_REQUIRED_SESSIONS
└── ALLOW_REQUIRED_SESSION_WAITLIST
```

#### `GUARANTEE_REQUIRED_SESSIONS` — baseline default

Enrollment Class hanya dapat `CONFIRMED` jika seluruh Session required yang capacity-bearing dapat dialokasikan secara konsisten.

```text
Class enrollment
→ tentukan required Sessions
→ validate seluruh required capacity
→ atomic/all-or-nothing required allocation
→ create/materialize entitlement
→ payment requirement bila ada
→ Class enrollment confirmed
```

Rules:

- pada `FULL_SERIES`, seluruh packaged Session dianggap required kecuali Product menandai Session tertentu non-capacity-bearing;
- pada `MIXED`, seluruh required Session + elective yang dipilih participant ikut dalam allocation set;
- jika satu required Session tidak dapat dialokasikan, enrollment tidak boleh terlihat confirmed seolah seluruh paket terjamin;
- Backend boleh memakai transaction, reservation orchestration, saga/compensation, atau mekanisme ekuivalen selama tidak menghasilkan oversell atau entitlement semu.

#### `ALLOW_REQUIRED_SESSION_WAITLIST` — hanya jika Product mengaktifkan eksplisit

Class enrollment dapat terbentuk walaupun satu atau lebih required Session belum memperoleh capacity, **hanya jika kondisi tersebut dijelaskan sebelum participant mengonfirmasi enrollment**.

Per-Session entitlement harus dapat membedakan minimal:

```text
CONFIRMED
WAITLISTED
CANCELLED
NOT_APPLICABLE
```

Rules:

- participant harus melihat Session mana yang confirmed dan mana yang waitinglist;
- tidak boleh menyebut seluruh series “confirmed” jika required Session masih waitinglist;
- promotion dari waitinglist mengikuti lifecycle waitinglist Section 12.6;
- jika required Session akhirnya tidak tersedia, remediation/refund/credit mengikuti policy Class yang eksplisit.

#### Package payment

Payment dapat berada pada:

```text
CLASS_PACKAGE
SESSION_LEVEL
MIXED_PACKAGE_AND_SESSION_ADJUSTMENT
```

Policy harus eksplisit per Class.

Jika satu payment membayar beberapa Session:

- Backend harus mempertahankan allocation/breakdown yang cukup untuk refund/credit/adjustment;
- participant tidak boleh ditagih dua kali ketika Session ticket dimaterialisasi;
- partial cancellation/reschedule satu Session mengikuti package refund/credit policy;
- payment confirmation tidak boleh membuat capacity yang gagal dialokasikan menjadi seolah-olah tersedia.

#### Package reservation, expiry, dan payment race

Untuk `GUARANTEE_REQUIRED_SESSIONS`, seluruh required capacity yang sedang menunggu payment diperlakukan sebagai **satu logical package reservation**.

Conceptual semantics:

```text
required allocation set
→ reserve all required capacity consistently
→ package_hold_expires_at + server_time
→ payment requirement
   ├── verified before deadline → commit all required entitlements
   ├── cancelled/expired        → release/compensate all required reservations exactly once
   └── outcome ambiguous        → RECONCILIATION_REQUIRED
```

Rules:

1. Satu package tidak boleh terlihat `CONFIRMED` jika hanya sebagian required Session yang berhasil di-commit.
2. Jika payment diperlukan, seluruh required reservation harus mempunyai satu logical deadline yang konsisten; exact storage/transaction mechanism tetap Backend-owned.
3. Expiry/cancel harus melepaskan seluruh required reservation exactly once atau mencapai outcome ekuivalen melalui compensation yang idempotent.
4. Jika payment callback/inquiry beradu dengan expiry, trusted provider transaction time/evidence + authoritative server state menentukan reconciliation; Frontend tidak memutuskan hasil dari countdown lokal.
5. Late payment setelah required reservation sudah legitimately released **tidak boleh merebut capacity** participant lain. Gunakan re-allocation bila masih tersedia, waitinglist bila policy mengizinkan, atau refund/credit/reconciliation.
6. Partial technical failure saat reserve/commit/release tidak boleh menghasilkan “half-confirmed series”; gunakan recovery/compensation dan `RECONCILIATION_REQUIRED`.
7. Set Session yang termasuk package/required-set untuk suatu enrollment harus dapat diaudit/versioned atau mempunyai immutable equivalent. Penambahan/pengurangan required Session setelah enrollment aktif adalah **impact-aware Class/Run offering change**, bukan perubahan retroaktif diam-diam terhadap entitlement, harga, atau capacity.

### 2.5 Terminologi `Event` dan `Session`

- `Session` = canonical domain entity.
- `Event` = istilah public/UI/marketing yang boleh digunakan untuk bahasa pengguna.
- Route seperti `/events/...` atau label “Event” tidak berarti Backend wajib mempunyai entity/table `Event` yang terpisah dari `Session`.
- Jika dokumen teknis membutuhkan identifier domain, gunakan semantic `session_id` atau mapping ekuivalen yang disepakati pada contract/OpenAPI.

---

## 3. Surface Aplikasi

Platform dibagi menjadi empat **logical surface** utama. Surface adalah experience/security boundary dan **bukan** kewajiban membuat empat aplikasi, empat deployment, empat domain, atau empat repository terpisah. Exact technical topology ditentukan oleh arsitektur Backend/Frontend selama boundary akses dan behavior berikut tetap terpenuhi.

> **Capability activation guard for these surfaces:** sebuah actor family, menu concept, public profile concept, atau collaboration concept yang disebut di root compilation **tidak membuktikan capability tersebut current/implemented**. Surface conditional/growth/future hanya boleh dirender setelah canonical Product + registry/Contract + release gate yang applicable mengaktifkannya. Private Notes tetap participant `OWN` dan tidak menjadi staff Content data.

### 3.1 Public/Guest Experience

Dapat dibuka tanpa login:

- Beranda;
- Tentang Terang Jakarta;
- daftar Unit;
- detail Unit;
- Program/Kelas;
- detail/canonical Class Landing;
- optional Class Run/Batch detail/context bila berlaku;
- daftar Event/Sesi;
- detail Event/Sesi;
- Recap & Highlights yang disetujui;
- profil speaker/MC yang disetujui **only when the public-profile capability is activated**;
- kolaborasi/partner yang disetujui untuk public-safe context; **protected Partner workspace/self-service is separately gated**;
- FAQ, bantuan, privacy, dan terms.

### 3.2 Participant Application

Membutuhkan login untuk data personal dan transaksi:

- registrasi;
- queue/waiting room;
- waitinglist;
- payment;
- Tiket Saya;
- QR;
- online join;
- perubahan mode;
- personal case;
- feedback;
- histori;
- profil dan keamanan akun.

### 3.3 Operations/Admin Application

Digunakan oleh role internal sesuai scope:

- dashboard Unit/Class/Session;
- participant dan registration;
- payment review;
- attendance/scanner;
- exception desk;
- waitinglist;
- notification;
- rundown;
- content/recap;
- feedback;
- export/report;
- access dan audit.

### 3.4 Public Content & Campaign Surface

Untuk promosi dan discovery:

- SEO landing page;
- campaign URL dan UTM;
- social preview;
- poster QR;
- public recap;
- speaker/partner sharing;
- upcoming event collection.

Public surface tidak boleh mengandung participant data, ticket, payment proof, raw meeting URL, atau catatan internal.

---

## 4. Tampilan Shell Aplikasi User

### 4.1 Prinsip desain

Tampilan harus terasa:

- modern, bersih, hangat, dan kredibel;
- mudah dipakai pengguna baru;
- tidak terlihat seperti dashboard administrasi;
- jelas membedakan informasi, status, dan tindakan;
- tetap ringan pada koneksi seluler;
- dapat diakses dengan keyboard dan screen reader;
- mempunyai contrast, text size, dan touch target yang memadai.

### 4.2 Struktur layar mobile

```text
┌──────────────────────────────────┐
│ Top App Bar                      │
│ Logo / Page title     Search Bell│
├──────────────────────────────────┤
│                                  │
│ Main scrollable content          │
│                                  │
├──────────────────────────────────┤
│ Bottom Navigation (maks. 5 item) │
└──────────────────────────────────┘
```

Top App Bar bersifat kontekstual:

- Beranda: logo, search, notification/login;
- detail Event: back, share, optional bookmark;
- Ticket: back, help, overflow action;
- payment: back, help;
- profile: page title dan security shortcut.

Bottom navigation tidak berubah-ubah selama user berada dalam mode Guest atau Participant.

---

## 5. Toolbar dan Navigasi Guest

Guest belum mempunyai data personal. Karena itu toolbar guest berfokus pada discovery dan trust.

### 5.1 Top App Bar Guest

| Elemen | Fungsi |
|---|---|
| Logo Terang Jakarta | Kembali ke Beranda. |
| Search | Mencari Unit, Class, optional Run/Batch, Session, speaker, atau topik publik. |
| Tombol `Masuk` | Membuka login tanpa menutup akses eksplorasi. |
| Share pada detail | Membagikan canonical public URL. |

### 5.2 Bottom Navigation Guest

```text
Beranda | Jelajah | Event | Recap | Tentang
```

#### Beranda

Isi utama:

- hero Terang Jakarta;
- narasi singkat siapa dan untuk siapa;
- event terdekat;
- Unit pilihan;
- program unggulan;
- recap/highlight;
- manfaat bergabung;
- social proof yang sudah memperoleh consent;
- CTA eksplorasi event;
- official contact.

#### Jelajah

Isi utama:

- global search;
- kategori/topik;
- Unit;
- Class;
- speaker;
- filter mode, tanggal, kota, gratis/berbayar;
- rekomendasi editorial tanpa personal profiling.

#### Event

Isi utama:

- Semua;
- Terdekat;
- Dibuka;
- Hampir penuh;
- Online;
- Offline;
- Hybrid;
- Waitinglist;
- Selesai/Recap.

#### Recap

Isi utama:

- official recap;
- highlight;
- galeri yang sudah disetujui;
- materi publik;
- hasil kegiatan;
- “You said, we improved”.

#### Tentang

Isi utama:

- profil Terang Jakarta;
- nilai dan cara kerja;
- daftar Unit;
- cara bergabung;
- kolaborasi;
- volunteer;
- FAQ;
- privacy;
- terms;
- kontak resmi.

`Masuk` tetap berada pada Top App Bar dan CTA transaksi. Login tidak perlu menjadi bottom-navigation item karena aplikasi tetap berguna tanpa akun.

---

## 6. Toolbar dan Navigasi Participant

Setelah login, public discovery tetap tersedia, tetapi navigasi utama berubah ke personal journey.

### 6.1 Top App Bar Participant

| Elemen | Fungsi |
|---|---|
| Logo atau page title | Konteks halaman. |
| Search | Mencari Event/Class/Unit. |
| Notification bell | Perubahan event, payment, waitinglist, ticket, feedback. |
| Avatar | Shortcut profil dan account switch. |

Jika user juga mempunyai role admin, akses admin **tidak ditempatkan pada toolbar participant**. Gunakan:

```text
Profil
→ Ganti Ruang Kerja
→ Participant / Admin Unit / Finance / role lain
```

Setiap ruang kerja mempunyai permission dan navigation shell terpisah.

### 6.2 Bottom Navigation Participant

```text
Beranda | Jelajah | Tiket Saya | Aktivitas | Profil
```

#### Beranda

Widget:

- next action;
- event mendatang;
- payment/waitinglist yang membutuhkan tindakan;
- Class/Session participation progress or history where applicable;
- recap terbaru;
- rekomendasi relevan;
- announcement penting.

Prioritas Beranda adalah **apa yang perlu dilakukan user berikutnya**, bukan banner promosi sebanyak mungkin.

#### Jelajah

Fungsi sama seperti guest, dengan tambahan:

- state “sudah terdaftar”;
- rekomendasi berdasarkan Unit/Class yang pernah diikuti jika user menyetujui personalisasi;
- bookmark/follow bila fitur diaktifkan;
- filter “belum saya ikuti”.

#### Tiket Saya

Tiket Saya menjadi pusat akses event personal.

Tab:

```text
Aktif | Perlu Tindakan | Waitinglist | Riwayat
```

Isi card ticket:

- judul Session;
- Unit dan Class;
- tanggal;
- mode;
- status;
- countdown/action;
- QR atau join state;
- payment state;
- perubahan jadwal;
- support case.

#### Aktivitas

Menggabungkan seluruh proses yang belum selesai atau sudah terjadi:

- registration history;
- payment timeline;
- waitinglist offer;
- mode-switch request;
- event change acknowledgement;
- notification history;
- exception/support case;
- feedback pending/submitted;
- material/recap release.

#### Profil

Bagian:

- data dasar;
- kontak;
- data tambahan berdasarkan kebutuhan event;
- preferensi komunikasi;
- privacy dan consent;
- security;
- device/session;
- data export/delete request;
- bantuan;
- ganti ruang kerja;
- logout.

---

## 7. Detail Tampilan Beranda

### 7.1 Guest Home

Urutan layar yang direkomendasikan:

1. **Hero** — satu kalimat positioning dan CTA `Jelajahi Event`.
2. **Upcoming Events** — maksimal 4–6 card utama.
3. **Kenali Unit Kami** — horizontal cards atau grid.
4. **Program/Kelas** — menjelaskan kegiatan berulang.
5. **Mengapa ikut Terang Jakarta** — manfaat konkret.
6. **Recap & Impact** — bukti kegiatan, bukan klaim kosong.
7. **Cara Ikut** — Jelajah → Daftar → Tiket → Hadir.
8. **Kolaborasi/Volunteer**.
9. **FAQ singkat**.
10. **Footer resmi**.

Guest home tidak menampilkan modal login otomatis.

### 7.2 Participant Home

Urutan layar:

1. salam ringkas dan next action;
2. ticket/event terdekat;
3. action center;
4. Class/Session participation progress or history where applicable;
5. rekomendasi;
6. recap/material;
7. community update.

Contoh action center:

```text
Selesaikan pembayaran — 01:24:12
Konfirmasi kehadiran sebelum 20:00
Kursi offline tersedia sampai 19:15
Isi feedback WedClass
```

---

## 7A. Canonical Class Landing / Program Detail

Setiap `PUBLIC` + published Class mempunyai canonical public Class Landing sebagai durable discovery destination. Minimum: Unit breadcrumb, Class identity/purpose/audience, beginner explanation where relevant, effective enrollment policy, current/next Run when applicable, upcoming Sessions, required/elective composition, public package/payment summary, server-authoritative action state, approved recap/history, FAQ/support, safe share/SEO metadata, and protected CTA with safe auth return.

Class Landing menjawab “apa program ini dan bagaimana saya ikut”; Event/Session detail tetap menjawab satu operational occurrence. New Run tidak mengganti durable Class identity atau menghapus old Run history. Exact route/component tetap Frontend-owned.

---

## 8. Tampilan Kartu Event

Setiap card Event minimum menampilkan:

- poster/cover teroptimasi;
- Unit;
- judul Session;
- tanggal dan waktu;
- mode;
- lokasi singkat atau Online;
- gratis/berbayar;
- public availability state;
- CTA.

Badge yang diperbolehkan:

```text
Offline
Online
Hybrid
Gratis
Berbayar
Pendaftaran Dibuka
Hampir Penuh
Waitinglist
Selesai
```

Jangan menampilkan angka kursi presisi apabila backend tidak dapat menjamin freshness. Gunakan:

- `Tersedia`;
- `Kursi Terbatas`;
- `Penuh — Online Tersedia`;
- `Waitinglist`.

Frontend tidak menentukan `Hampir Penuh`, `Penuh`, atau waitinglist dari counter cache/local. Public availability harus berasal dari **server-authoritative semantic state** atau read model yang memenuhi contract, misalnya `AVAILABLE`, `LIMITED`, `SESSION_FULL`, atau `WAITINGLIST_AVAILABLE`/mapping ekuivalen yang disepakati.

---

## 9. Detail Event/Sesi

### 9.1 Struktur halaman

1. cover dan breadcrumb Unit → Class;
2. judul Session;
3. date/time/timezone;
4. mode dan location summary;
5. availability;
6. primary CTA;
7. ringkasan manfaat;
8. untuk siapa;
9. agenda/rundown publik;
10. speaker/MC;
11. pilihan mode;
12. fasilitas/yang didapat;
13. harga dan payment policy;
14. mode-switch policy;
15. cancellation/refund/reschedule policy;
16. aksesibilitas dan kebutuhan teknis;
17. FAQ;
18. support;
19. related sessions;
20. sticky CTA mobile.

### 9.2 Venue, Arah, Transportasi, dan Denah

Untuk Session OFFLINE/HYBRID, detail venue dapat mempunyai informasi berikut bila relevan:

- nama venue;
- alamat lengkap;
- titik koordinat / link peta;
- petunjuk arah dari landmark terdekat;
- opsi transportasi umum;
- stasiun/halte terdekat;
- area parkir;
- drop-off/pick-up point;
- pintu/gate masuk;
- lantai/ruangan;
- titik registrasi/check-in;
- aksesibilitas untuk participant berkebutuhan khusus;
- catatan keamanan/akses venue;
- **denah venue/floor plan** bila diperlukan.

Denah venue dapat bersifat:

```text
INFORMATIONAL
→ hanya menunjukkan pintu, panggung, toilet, musholla, area check-in, zona duduk, emergency exit, dll.

ZONE_BASED
→ menunjukkan kategori/zona ticket seperti REGULAR, PREMIUM, VIP, BALCONY, atau kategori Product-approved lain.

ASSIGNED_SEAT
→ participant memilih/memperoleh seat tertentu.
```

`ASSIGNED_SEAT` adalah capability yang lebih kompleks dan tidak boleh dianggap otomatis tersedia hanya karena ada gambar denah.

Jika participant dapat memilih kursi tertentu:

```text
Session
→ Ticket Offer / Venue Zone
→ Seat Map
→ Seat
→ Seat Hold
→ Confirmed Seat Assignment
```

Canonical seat allocation semantics:

```text
AVAILABLE
HELD
ASSIGNED
BLOCKED
```

- `AVAILABLE`: boleh dicoba untuk di-hold.
- `HELD`: sementara dikunci untuk participant/registration tertentu sampai `hold_expires_at`.
- `ASSIGNED`: sudah menjadi seat assignment ticket yang confirmed/valid.
- `BLOCKED`: tidak dapat dipilih publik karena operational/accessibility/reserved policy.

Seat map/read model hanyalah tampilan dan dapat sedikit stale; **seat map bukan allocator**. Hak sementara atas seat baru ada setelah Backend mengembalikan successful atomic hold.

Contoh race:

```text
User A melihat A12 AVAILABLE
User B melihat A12 AVAILABLE

A dan B klik A12 hampir bersamaan
        ↓
Backend atomic hold
        ↓
A → HOLD_CREATED
B → SEAT_UNAVAILABLE
```

Invariant:

```text
untuk satu Session + seat identity:
active hold/assignment maksimal satu
```

Jadi dua participant tidak pernah boleh mempunyai active hold/assignment pada seat yang sama.

Seat hold minimum mempunyai semantics:

```text
seat identity
hold owner / registration identity
opaque hold reference
hold_expires_at
server_time
```

Nama field exact tetap Backend-owned.

Untuk multi-seat selection, default adalah **all-or-nothing**: semua seat berhasil di-hold atau tidak ada seat baru yang diambil oleh request tersebut, kecuali Product secara eksplisit menyetujui partial allocation.

#### Multi-seat vs Group Booking

Memilih beberapa seat untuk **satu participant/account** tidak otomatis berarti aplikasi mendukung booking untuk banyak participant.

Current Product baseline:

```text
GROUP_BOOKING = DISABLED
TICKET_TRANSFER = DISABLED
TICKET_RESALE = DISABLED
```

Jika di masa depan group booking diaktifkan, Product harus memilih model:

```text
LEAD_BOOKER
NAMED_PARTICIPANTS
```

dan mengunci minimal:

- owner registration/payment;
- participant identity per seat sebelum cutoff;
- duplicate identity rule;
- transferability policy;
- partial attendee cancellation;
- group refund/credit;
- one-payer vs split-payment;
- check-in identity matching;
- privacy boundary antara lead booker dan anggota group.

Sampai capability tersebut diaktifkan melalui contract, Frontend/Backend **tidak boleh mengasumsikan multi-seat selection sebagai group booking**, transfer, atau resale.

Harga dan eligibility berasal dari server-side ticket offer/zone mapping. SVG/static seat map tidak boleh menjadi source of truth harga.

Jika paid ticket:
- seat harus berhasil di-hold sebelum participant masuk payment;
- payment/proof mengikuti `CTR-PAY-001`;
- expiry/release idempotent;
- **manual proof** yang di-submit sebelum deadline hanya masuk `PROOF_SUBMITTED`/review dan **bukan** payment verification;
- **trusted provider payment evidence** yang menunjukkan transaksi terjadi sebelum deadline dapat mengikuti verification/reconciliation policy walaupun callback datang terlambat;
- jika hold sudah sah dilepas lalu seat sudah diberikan ke participant lain, late payment **tidak boleh merebut seat tersebut**. Gunakan alternate-seat + consent, refund/credit, atau support/reconciliation outcome sesuai policy.

Polling/SSE/WebSocket dapat dipakai untuk membuat seat map terasa real-time, tetapi correctness tetap berasal dari atomic server hold.

Seat selection harus accessible: status tidak dibedakan hanya dengan warna; row/seat label dapat dibaca screen reader; accessible/companion/restricted seat mengikuti server-side eligibility.

Visibility venue juga dapat dibatasi. Contoh:

```text
PUBLIC
REGISTERED_ONLY
CONFIRMED_ONLY
STAFF_ONLY
```

Untuk event private/invite-only, alamat detail, gate instruction, atau denah sensitif dapat baru ditampilkan setelah participant memenuhi eligibility yang ditentukan.

### 9.3 Perubahan Seat Setelah Dipilih

Seat change adalah policy terpisah dari mode switch.

Possible policy:

```text
DISABLED
SUPPORT_ONLY
SELF_SERVICE_BEFORE_CUTOFF
```

Jika self-service seat change diaktifkan:

```text
current seat tetap ASSIGNED
→ participant memilih target seat
→ Backend atomic hold target
→ hitung price difference bila pindah offer/zone
→ selesaikan top-up/refund/adjustment bila diperlukan
→ commit target assignment
→ release current seat exactly once
```

Jangan release current seat sebelum target seat dan payment condition dapat di-commit. Jika target gagal, hold expired, atau payment gagal, participant tetap memiliki current seat.

Perpindahan ke zona lebih mahal mengikuti top-up deadline. Perpindahan ke zona lebih murah mengikuti refund/credit/adjustment policy; nilai participant tidak boleh hilang diam-diam.

### 9.4 Ticket Offer, Zona Harga, dan Kapasitas

Satu Session dapat mempunyai satu atau lebih **ticket offer/inventory bucket** berdasarkan kebutuhan Product, misalnya:

```text
OFFLINE • REGULAR
OFFLINE • PREMIUM
OFFLINE • VIP
ONLINE
STUDENT
EARLY_BIRD
SPONSOR / INTERNAL ALLOCATION
```

Setiap offer/bucket dapat mempunyai semantics:

- label publik;
- attendance mode;
- venue zone bila relevan;
- harga;
- sales/registration window;
- eligibility;
- kapasitas;
- allocated/held/available;
- waitinglist rule;
- refund/top-up rule;
- visibility.

Nama tabel/field exact tetap milik Backend; Product mengunci makna dan behavior.

Untuk public capacity display, panitia/admin berwenang dapat memilih policy:

```text
EXACT
→ tampilkan angka yang aman dan server-authoritative, mis. “Sisa 27 kursi”.

LIMITED_ONLY
→ tidak tampilkan angka; gunakan label seperti “Kursi Terbatas”.

STATUS_ONLY
→ hanya AVAILABLE / LIMITED / SESSION_FULL / WAITINGLIST_AVAILABLE.

HIDDEN
→ angka kapasitas dan sisa tidak ditampilkan ke publik; CTA tetap mengikuti keputusan server.
```

Prinsip wajib:

- Backend/Ops tetap menyimpan dan melihat angka inventory yang akurat walaupun public nominal disembunyikan.
- Capacity tidak boleh diturunkan di bawah `allocated + active held/reserved` tanpa impact-aware migration/override; perubahan harus auditable.
- Perubahan price/eligibility/sales-window tidak boleh retroaktif mengubah ticket/payment attempt yang sudah terbentuk kecuali melalui explicit migration/adjustment policy; historical snapshot/audit tetap tersedia.
- Frontend tidak menghitung “sisa kursi” sendiri dari data stale/cache.
- `EXACT` hanya boleh digunakan jika nilai berasal dari server-authoritative read model dengan freshness yang memadai.
- Hide/show angka **tidak mengubah** allocation rule, waitinglist, atau oversell protection.
- Capacity visibility dapat berbeda per Session atau per ticket offer/zone.
- Total quota tidak boleh dijadikan security boundary; endpoint public hanya mengembalikan representation yang memang diizinkan policy.

### 9.5 CTA berdasarkan state

| State | CTA |
|---|---|
| Belum dibuka | Tampilkan tanggal buka atau `Ingatkan Saya`. |
| Open | `Daftar / Ikuti Event`. |
| Hampir penuh | `Daftar — Kursi Terbatas`. |
| Offline penuh, online tersedia | `Ikuti Secara Online`. |
| Waitinglist | `Masuk Daftar Tunggu`. |
| Registered | `Lihat Tiket Saya`. |
| Waiting payment | `Lanjutkan Pembayaran`. |
| Ditutup | Disabled + related event. |
| Berlangsung | Status berlangsung; personal join hanya setelah login. |
| Selesai | `Lihat Recap`. |
| Ditunda | `Lihat Jadwal Terbaru`. |
| Dibatalkan | Penjelasan dan refund/follow-up. |

Label pada tabel adalah **UX rendering**. Machine-readable reason/state harus berasal dari semantic catalog/accepted OpenAPI; Frontend tidak membuat business decision sendiri dari cached capacity, clock lokal, atau asumsi client.

---

## 10. Login dan Pembuatan Akun

### 10.1 Kapan login muncul

Login muncul ketika user:

- menekan Daftar;
- memperoleh queue token;
- masuk waitinglist;
- membuka Tiket Saya;
- melakukan payment;
- join online;
- mengirim feedback;
- menyimpan personal preference;
- membuka event private/invite-only.

Login **tidak muncul** hanya karena user membuka home, search, Unit, Class, Event, atau recap publik.

### 10.2 Bentuk tampilan login

Gunakan full-screen auth page atau secure web view, bukan pop-up kecil yang mudah hilang.

```text
← Kembali ke Event

Logo Terang Jakarta
Masuk untuk melanjutkan
Informasi event tetap dapat dilihat tanpa akun.

[ Lanjutkan dengan Google ]

──────── atau ────────

Email
Password
[Lupa password]

[Masuk]

Belum punya akun? Daftar
Privacy • Terms
```

Di atas form tampilkan context card kecil:

```text
Anda akan melanjutkan pendaftaran:
WedClass — 12 Agustus 2026
Hybrid
```

### 10.3 Metode autentikasi

UX dapat mendukung:

- Google SSO;
- email dan password;
- email/phone OTP atau magic link jika kemudian disetujui.

Metode yang ditampilkan harus sesuai implementasi backend resmi. Jangan menampilkan opsi yang belum siap.

### 10.4 Login handoff

```text
Guest membuka Event A
→ klik Daftar
→ sistem membuat safe registration intent
→ user login/daftar
→ backend memvalidasi intent
→ user kembali ke Event A
→ kuota dan status dibaca ulang
→ user melanjutkan registrasi
```

Registration intent hanya berisi identifier aman dan internal return path. Tidak boleh berisi token autentikasi, password, PII, payment proof, atau meeting URL.

### 10.5 Login bukan seat hold

Login dapat memerlukan waktu dan tidak boleh mengunci kursi. Setelah login:

- kuota diperiksa ulang;
- jika habis, tawarkan online/waitinglist/related Session;
- jelaskan perubahan state secara manusiawi;
- jangan menyalahkan user dengan error teknis.

### 10.6 Error dan security state

| Kondisi | UX |
|---|---|
| Password salah | Pesan generik; jangan membocorkan detail akun. |
| Email belum verified | Tawarkan kirim ulang verification. |
| Rate limited | Countdown dan guidance. |
| Auth provider lambat | Retry tanpa kehilangan registration intent. |
| Session expired | Re-login dan kembali ke context sebelumnya. |
| Return path tidak valid | Arahkan ke safe default; cegah open redirect. |
| Banyak percobaan | Bot protection/risk check. |
| Account locked | Support/recovery yang jelas. |
| SSO cancelled | Kembali ke auth page, intent tetap ada. |

### 10.7 Target keamanan auth

- token tidak ditempatkan pada URL;
- session cookie `HttpOnly`, `Secure`, dan SameSite sesuai arsitektur;
- CSRF protection untuk cookie-authenticated mutation;
- rate limiting login/register/recovery;
- generic account-discovery response;
- password hashing yang kuat;
- email verification;
- device/session list dan logout-all;
- audit untuk perubahan credential;
- registration intent mempunyai expiry dan one-time/controlled use;
- internal return-path allowlist.

---

## 11. Onboarding Setelah Daftar

Onboarding tidak meminta seluruh data sekaligus.

Tahapan:

1. verifikasi kontak;
2. nama yang digunakan pada tiket;
3. nomor WhatsApp bila diperlukan untuk operasional;
4. privacy notice;
5. kembali ke registrasi.

Data tambahan seperti pekerjaan, domisili, usia, atau kebutuhan khusus diminta secara progressive ketika relevan dengan Session.

Jangan menggunakan profil lengkap sebagai blocker untuk sekadar eksplorasi.

---

## 12. Registrasi dan War Tiket

### 12.1 Flow normal

```text
Login
→ profile minimum
→ pilih effective Class/Run offering atau Session enrollment sesuai policy
→ pilih Session/mode/ticket offer yang memang selectable
→ validasi requirement
→ atomic inventory allocation/hold
→ jika `ASSIGNED_SEAT` aktif: atomic seat hold
→ payment jika perlu
→ ticket/status
```

### 12.2 Flow high traffic 3.000 peserta

Sebelum registrasi dibuka, halaman Event tetap publik dan dapat di-cache.

UX yang disarankan:

```text
H-24 / H-1
→ user dapat login lebih awal
→ cek profil minimum
→ lihat countdown

Saat dibuka
→ authenticated user meminta queue token
→ waiting room menampilkan posisi/status
→ sistem mengizinkan user masuk bertahap
→ user submit registration idempotently
→ inventory dialokasikan atomik
→ jika `ASSIGNED_SEAT` aktif: seat di-hold/dialokasikan atomik
```

### 12.3 Toolbar pada waiting room

Waiting room menggunakan focused mode:

- back dibatasi dengan warning;
- help tersedia;
- bottom navigation disembunyikan agar user tidak kehilangan state;
- queue token disimpan aman;
- heartbeat dan server time digunakan;
- refresh manual tidak memberikan keuntungan;
- satu akun tidak memperoleh banyak posisi dari banyak tab/device.

### 12.4 State waiting room

State berikut adalah **UI orchestration states**, bukan kewajiban satu enum Backend:

```text
NOT_OPEN
AUTH_REQUIRED
PROFILE_REQUIRED
QUEUE_JOINING
QUEUED
ADMITTED
REGISTERING
CONFIRMED
WAITING_PAYMENT
WAITINGLIST
SESSION_FULL
PAUSED
RECOVERING
EXPIRED
OUTCOME_UNKNOWN
```

`QUEUED`, `ADMITTED`, `PAUSED`, dan `EXPIRED` menggambarkan queue/admission lifecycle. `CONFIRMED`, `WAITING_PAYMENT`, `WAITINGLIST`, dan `SESSION_FULL` adalah downstream registration outcome/semantic result. Exact wire values harus dipetakan melalui accepted contract/OpenAPI.

Mapping antar-dimension:

```text
registration_admission = WAITINGLIST
↔ waitinglist_lifecycle = WAITLISTED / OFFERED

waitinglist_lifecycle = OFFER_CLAIMED
+ payment required
→ registration_admission = WAITING_PAYMENT

waitinglist_lifecycle = PROMOTED
→ registration_admission = CONFIRMED
```

`WAITINGLIST` adalah **registration/admission outcome**, sedangkan `WAITLISTED` adalah state awal pada **waitinglist lifecycle**. Keduanya bukan typo/alias yang boleh dipakai bergantian tanpa context.

`OUTCOME_UNKNOWN` digunakan ketika request penting timeout/connection-loss dan client belum dapat membuktikan apakah server sudah commit atau belum. Pada state ini Frontend tidak boleh mendorong duplicate submit sebelum status direkonsiliasi.

### 12.5 Fairness dan reliability

- satu identity mengikuti canonical duplicate/active-registration rule;
- idempotency key pada mutation penting;
- atomic inventory allocation decision; jika `ASSIGNED_SEAT` aktif, seat hold/allocation juga wajib atomic;
- duplicate retry mengembalikan hasil canonical sebelumnya;
- frontend counter bukan source of truth;
- queue pause tidak menghapus posisi;
- re-authentication mempunyai grace period yang terikat pada account dan queue token;
- load test wajib membuktikan zero oversell pada concurrency target yang disepakati;
- registration/ticket state dan **required durable notification intent** harus dicatat secara atomic atau melalui reliability mechanism yang memberikan jaminan ekuivalen;
- kegagalan downstream provider delivery setelah durable notification intent tersimpan **tidak** membatalkan registration;
- kegagalan mencatat durable intent bukan sekadar “email/WhatsApp gagal” dan harus masuk transaction/recovery policy.

### 12.6 Waitinglist Lifecycle

Waitinglist adalah lifecycle terpisah dari ticket/payment dan dapat scoped ke:

```text
Session
Ticket Offer
Attendance Mode
Venue Zone
Seat Category
```

Canonical waitinglist meanings:

```text
WAITLISTED
OFFERED
OFFER_CLAIMED
PROMOTED
DECLINED
OFFER_EXPIRED
REMOVED
```

`REVIEW_REQUIRED` **bukan** waitinglist lifecycle state pada baseline ini. Jika eligibility/payment/identity membutuhkan review manusia, waitinglist state tetap konsisten dan review dijalankan melalui Exception Case/Finance Case yang mempunyai lifecycle sendiri.

Flow normal:

```text
SESSION_FULL / target capacity unavailable
→ participant joins waitinglist
→ WAITLISTED
→ capacity released
→ server selects next eligible participant by authoritative priority
→ atomic target inventory hold/reservation
→ OFFERED + offer_expires_at + server_time
→ participant claims
   ├── free/no-payment → PROMOTED
   └── payment required → OFFER_CLAIMED / WAITING_PAYMENT
                           → verified payment
                           → PROMOTED
```

Alternative outcomes:

```text
OFFERED
├── participant declines → DECLINED → release target hold
├── deadline expires     → OFFER_EXPIRED → release target hold
└── eligibility changed  → REMOVED; bila perlu staff review, buat/handoff Exception Case terpisah
```

Rules:

1. Priority adalah server-authoritative. Current default: `WAITLIST_PRIORITY_POLICY = FIFO_ELIGIBLE_JOIN_TIME`; refresh, multi-tab, atau reconnect tidak boleh menaikkan posisi. Product-approved priority class/reserved allocation harus berupa explicit separate rule/bucket dan auditable, bukan manipulasi urutan diam-diam.
2. Satu participant tidak boleh mempunyai duplicate active waitinglist entry untuk scope yang sama.
3. Offer mempunyai `offer_expires_at` dan `server_time`; Frontend countdown hanya representasi.
4. Inventory yang ditawarkan di-hold/reserve atomically selama offer window agar tidak oversell.
5. Notification provider failure tidak otomatis memperpanjang offer; extension hanya melalui explicit policy/authorized override.
6. Paid promotion memakai payment deadline yang terikat pada offer/target hold.
7. Payment valid sebelum deadline tetapi callback terlambat mengikuti reconciliation; target yang sudah legitimately reassigned tidak boleh direbut oleh late payment.
8. Re-entry setelah `DECLINED`, `OFFER_EXPIRED`, atau `REMOVED` mengikuti explicit policy. Current default: `WAITLIST_REENTRY_POLICY = REENTRY_AT_END`. Alternative `REENTRY_DISABLED` atau `REENTRY_PRESERVE_PRIORITY` hanya bila Product menyetujui alasan khusus dan audit.
9. Participant dapat leave waitinglist sendiri sebelum `OFFERED` jika policy mengizinkan.
10. Mode-switch waitinglist tidak melepaskan source mode/ticket sampai target promotion commit.
11. Untuk `FULL_SERIES`/`MIXED`, required-Session waitinglist mengikuti Section 2.4.1 dan tidak boleh disembunyikan di balik label Class “confirmed”.

---

## 13. Tiket Saya

### 13.1 Detail ticket

```text
Status utama
Event/Session
Unit dan Class
Tanggal dan waktu
Mode
QR atau Online Join
Payment status
Confirmation status
Change notice
Timeline
Support
```

### 13.2 State Ticket harus dipisahkan per dimension

Jangan membuat satu enum `ticket_status` yang mencampur registration, waitinglist, payment, refund, confirmation, mode switch, reschedule, dan attendance. UI boleh menampilkan satu **status utama/ringkasan**, tetapi sumber datanya berasal dari state dimension yang berbeda.

Conceptual dimensions:

```text
ticket_lifecycle
registration_admission
waitinglist_lifecycle
payment_status
refund_adjustment_status
attendance_confirmation_status
mode_change_status
schedule_ack_status
attendance_status
```

Minimum semantic yang perlu dibedakan:

```text
Ticket lifecycle:
ACTIVE
CANCELLED
EXPIRED
COMPLETED

Registration/admission:
PENDING
WAITING_PAYMENT
CONFIRMED
WAITINGLIST

Waitinglist lifecycle:
NOT_APPLICABLE
WAITLISTED
OFFERED
OFFER_CLAIMED
PROMOTED
DECLINED
OFFER_EXPIRED
REMOVED

Payment:
PENDING
PROOF_SUBMITTED
UNDER_REVIEW
REQUIRES_ACTION
PARTIAL
CONFIRMED
REJECTED
EXPIRED
CANCELLED
RECONCILIATION_REQUIRED
WAIVED

Refund / credit / adjustment:
NOT_REQUIRED
REFUND_REQUESTED
REFUND_REVIEW
REFUND_PROCESSING
PARTIAL_REFUND
REFUNDED
REFUND_FAILED
CREDIT_ISSUED
ADJUSTED

Attendance confirmation:
NOT_REQUIRED
PENDING
CONFIRMED
DECLINED
EXPIRED

Mode change:
NONE
PENDING
APPROVED
REJECTED
EXPIRED

Schedule acknowledgement:
NOT_REQUIRED
REQUIRED
ACKNOWLEDGED

Attendance:
NOT_STARTED
PRESENT
PROVISIONAL
NO_SHOW
VERIFICATION_REQUIRED
```

Rules:

- `payment_status=CONFIRMED` tetap mencatat bahwa uang pernah berhasil dibayar walaupun kemudian ada partial/full refund.
- Refund/credit/adjustment **tidak menimpa payment history**; lifecycle-nya berjalan pada `refund_adjustment_status`.
- `REFUND_PENDING` tidak digunakan sebagai canonical state baru. Gunakan state yang lebih presisi: `REFUND_REQUESTED`, `REFUND_REVIEW`, atau `REFUND_PROCESSING`.
- `WAITINGLIST` (registration outcome) dipetakan ke lifecycle waitinglist Section 12.6; `WAITLISTED` bukan alias bebas.
- Assigned seat tetap capability/assignment terpisah dan tidak dimasukkan ke core ticket-state dimension.
- Exact enum/wire naming dapat dinormalisasi oleh accepted Backend design, tetapi **orthogonality dan makna di atas tidak boleh hilang**.

Frontend menerjemahkan semantic state menjadi bahasa sederhana tanpa menjadikan UI label sebagai authorization/business logic.

### 13.3 Offline ticket

Menampilkan:

- QR;
- ticket code fallback;
- lokasi;
- maps;
- waktu check-in;
- gate/instruction;
- contact/help;
- mode-switch action bila masih dibuka.

QR/ticket-code security boundary:

- QR/code tidak boleh mengandung raw PII, password, provider secret, atau reusable privileged credential;
- possession/screenshot atas QR tidak memberi hak untuk mengubah profile/payment/ticket;
- scanner/check-in decision tetap server-authorized atau memakai accepted scoped offline-verification mechanism bila offline scanning benar-benar didukung;
- duplicate/replay scan menghasilkan safe decision/case, bukan silent second attendance;
- log/analytics tidak menyimpan raw reusable ticket credential bila tidak diperlukan.

### 13.4 Online ticket

Menampilkan:

- countdown;
- device checklist;
- join state;
- support;
- perubahan meeting;
- recap setelah selesai.

Raw provider meeting URL/credential (termasuk Zoom bila provider tersebut digunakan) tidak muncul pada generic ticket payload. Tombol `Gabung Sesi` memanggil secure join gateway.

---

## 14. Hybrid dan Perubahan Mode

### 14.1 Participant mode switch

```text
Offline → Online
Online → Offline
```

Gunakan ticket yang sama. Jangan cancel dan rebook untuk normal mode switch.

**Participant self-service hanya boleh melakukan maksimum satu successful mode switch per ticket/Session.** Perubahan kedua dan seterusnya membutuhkan Support/Admin override dengan reason/case dan audit trail. Attempt yang gagal sebelum commit tidak dihitung sebagai successful switch.

Validasi wajib:

- Session `HYBRID`;
- self-service switch count belum mencapai 1;
- cutoff belum lewat;
- participant belum check-in / belum masuk state yang melarang switch sesuai policy;
- kapasitas target;
- target ticket offer/zone eligibility;
- payment difference;
- waitinglist;
- current ticket/payment state;
- audit dan notification.

#### Offline → Online

```text
validate target ONLINE
→ reserve/accept target allocation
→ calculate price difference
→ commit mode switch
→ release OFFLINE allocation exactly once
→ advance OFFLINE waitinglist bila relevan
```

Jika ONLINE lebih murah daripada OFFLINE, value tidak boleh hilang diam-diam. Gunakan refund/credit/adjustment policy atau explicit participant consent yang sudah Product-approved.

#### Online → Offline

```text
check OFFLINE availability
→ atomic target-seat/zone hold
→ calculate top-up bila harga lebih tinggi
→ jika top-up diperlukan: beri payment deadline
→ confirm target only after payment requirement satisfied
→ release ONLINE allocation
```

Jika top-up tidak selesai sebelum deadline, target OFFLINE hold dilepas dan participant **tetap mempertahankan mode ONLINE** bila ticket asal masih valid. Jangan membuat participant kehilangan kedua mode.

Jika harga OFFLINE lebih rendah, refund/credit/adjustment mengikuti policy dan harus auditable.

Mode-switch operation harus idempotent dan transactional; oversell tidak boleh terjadi pada target bucket.

### 14.2 Session-wide Change, Reschedule, dan Cancellation

Perubahan material Session tidak boleh berupa simple dropdown edit. Change types minimal:

```text
MODE_CHANGE
RESCHEDULE
VENUE_CHANGE
SEAT_MAP_OR_ZONE_CHANGE
CANCELLATION
```

Impact-aware lifecycle:

```text
DRAFT
→ IMPACT_REVIEW
→ APPROVED
→ APPLYING
→ APPLIED
→ NOTIFICATION_PENDING / NOTIFIED
→ ACK_REQUIRED / ACKNOWLEDGED (jika policy memerlukan)
→ CLOSED
```

Jika apply/reconciliation belum pasti: `RECONCILIATION_REQUIRED`.

Flow minimum:

```text
preview impact
→ reason/approval
→ transactional migration / safe compensation
→ capacity / seat / waitinglist adjustment
→ payment / refund / credit adjustment
→ ticket validity update
→ notification
→ acknowledgement bila diperlukan
→ audit
```

#### Cancellation sebelum payment confirmed

- cancel active payment attempt bila provider memungkinkan;
- release inventory/seat hold exactly once;
- close related waitinglist offer;
- refund tidak dibuat bila belum ada confirmed/captured payment, kecuali duplicate/captured evidence membutuhkan reconciliation.

#### Cancellation setelah payment confirmed

- entitlement/ticket menjadi cancelled sesuai accepted lifecycle;
- refund/credit/adjustment policy eksplisit;
- provider/manual refund mengikuti Section 15;
- payment/audit history tetap dipertahankan.

#### Reschedule

Product memilih salah satu policy:

```text
AUTO_CONTINUE
ACK_REQUIRED
RECONFIRM_REQUIRED
```

- ticket tetap terkait Session yang sama kecuali accepted domain change menentukan lain;
- new timestamps server-authoritative;
- join/confirmation/payment deadlines dihitung ulang sesuai policy;
- participant yang tidak dapat hadir mempunyai cancellation/refund/credit path yang jelas.

#### Venue / Seat-map / Zone change

- current seat dipertahankan jika identity/mapping masih valid;
- jika tidak valid, lakukan controlled reassignment/target-hold flow;
- tidak boleh silent downgrade paid zone;
- new gate/seat/zone harus terlihat dan acknowledgement digunakan bila material;
- accessibility requirement ikut direconcile.

#### Partial Class change

Untuk `FULL_SERIES`/`MIXED` ketika satu Session dibatalkan/diubah:

- Class enrollment lain tetap berlaku;
- affected Session entitlement ditangani terpisah;
- package payment memakai explicit prorated refund/credit/adjustment atau approved package policy;
- required-Session waitinglist/capacity ikut diperbarui.

#### Waitinglist cleanup

Session cancellation:

- tidak mempromosikan waitinglist baru;
- active offers ditutup deterministically;
- reserved target inventory dilepas;
- participant mendapat status/notification yang jelas.

### 14.3 Online Join Window

Default product policy dapat menggunakan contoh satu jam sebelum acara, tetapi nilainya harus configurable dan provider-neutral:

```text
join_opens_before_minutes = 60
join_closes_after_minutes = 30
```

Backend read model harus menyediakan **semantics ekuivalen** untuk:

- kapan join dibuka;
- kapan join ditutup;
- server-authoritative time;
- provider/session readiness;
- eligibility/can-join;
- alasan join diblokir.

Field seperti `join_opens_at`, `join_closes_at`, `server_time`, `meeting_ready`, `can_join`, atau `join_block_reason` adalah **illustrative**, bukan nama field wajib sebelum accepted OpenAPI.

Frontend tidak hardcode jam dan tidak menentukan eligibility dari clock lokal saja.

### 14.4 Join state

Canonical read semantics:

```text
NOT_ELIGIBLE
NOT_OPEN
OPEN
CLOSED
SESSION_CANCELLED
AUTH_REQUIRED
```

Contoh rendering:

| Semantic state/kondisi | Tampilan |
|---|---|
| `NOT_OPEN` | Countdown atau informasi waktu buka. |
| Provider/session belum ready | “Akses sedang dipersiapkan”. |
| `OPEN` | `Gabung Sesi`. |
| Host/provider belum mulai | “Menunggu host” jika provider semantics mendukung. |
| Payment/eligibility belum valid | CTA menuju payment/review atau penjelasan eligibility. |
| Mode OFFLINE | Informasi bahwa ticket tidak eligible untuk online join. |
| Incident | Safe backup instruction/support tanpa membocorkan reusable provider credential. |
| `CLOSED` / selesai | Recap/material jika tersedia. |
| `SESSION_CANCELLED` | Penjelasan pembatalan dan follow-up. |
| `AUTH_REQUIRED` | Login/re-auth dengan safe return intent. |

Pada attempted action, machine decision/error menggunakan semantic seperti `JOIN_NOT_ELIGIBLE`, `JOIN_NOT_OPEN`, `JOIN_CLOSED`, `TICKET_CANCELLED`, atau `AUTH_REQUIRED` sesuai accepted contract.

`JOIN_CLICKED` tidak sama dengan `VERIFIED_ONLINE`. Raw meeting URL/provider credential tidak menjadi generic ticket/session payload.

### 14.5 Online Check-in / Attendance via Web

Participant ONLINE/HYBRID dapat mempunyai **web attendance/check-in action** pada ticket page.

Conceptual flow:

```text
participant login
→ ticket ownership + eligibility check
→ attendance window check
→ [Check-in Online / Gabung Sesi]
→ server records attendance intent/evidence
→ secure join gateway
→ provider handoff
```

Evidence harus dibedakan:

```text
ONLINE_CHECKIN_RECORDED
JOIN_CLICKED
PROVIDER_JOIN_DETECTED
VERIFIED_ONLINE
RECONCILIATION_REQUIRED
NO_SHOW
```

Web check-in atau `JOIN_CLICKED` saja **tidak otomatis berarti hadir terverifikasi**. Final `VERIFIED_ONLINE` dapat menggunakan provider report/webhook bila tersedia, minimum-duration policy, server-side evidence, atau authorized reconciliation.

Meeting provider dapat berupa Zoom atau provider lain. Untuk simple Zoom handoff, Backend dapat menyimpan provider join target sebagai restricted configuration dan secure join gateway melakukan redirect setelah authorization; raw Zoom join URL tidak dikirim pada public/generic DTO.

Provider plan limit, participant capacity, meeting duration, reporting/webhook capability, dan commercial entitlement **bukan Product constant**. Nilai tersebut harus diverifikasi ulang dari source/provider resmi sebagai operational readiness evidence sebelum go-live. Product/Frontend tidak boleh meng-hardcode angka limit provider yang dapat berubah.

---

## 15. Payment — Manual, QRIS, VA, E-Wallet, Provider & Reconciliation

Payment dipisahkan menjadi **Product payment domain**, **payment method**, dan **provider adapter**. Manual dan pihak ketiga mempunyai flow berbeda tetapi harus berakhir pada canonical state yang sama.

### 15.1 Payment Domain

```text
Payment Requirement
├── amount/currency
├── ticket/registration/top-up purpose
├── deadline/hold policy
└── canonical status

Payment Attempt
├── method
├── provider/channel bila ada
├── reference
└── expiry/status

Reconciliation Case
Settlement
Refund/Credit/Adjustment
```

Satu requirement boleh mempunyai beberapa attempt dari pergantian metode, tetapi tidak boleh menghasilkan duplicate ticket confirmation/payment allocation.

### 15.2 Metode Pembayaran

Conceptual method types:

```text
MANUAL_BANK_TRANSFER
MANUAL_QRIS
PROVIDER_QRIS
VIRTUAL_ACCOUNT
EWALLET
PROVIDER_BANK_TRANSFER
CARD_IF_APPROVED
RETAIL_OUTLET_IF_APPROVED
OTHER_PROVIDER_METHOD
```

Metode yang benar-benar muncul ditentukan Backend berdasarkan Session/Ticket Offer, amount/currency, policy, dan provider readiness. Frontend tidak hardcode BRI/BNI/BCA/e-wallet tertentu.

`QRIS` tidak otomatis berarti provider-verified. Static/reusable QR tanpa transaction-specific verification dapat menjadi `MANUAL_QRIS`; dynamic/provider QR dapat menjadi `PROVIDER_QRIS`.

### 15.3 Verification Mode

```text
MANUAL_RECONCILIATION
PROVIDER_VERIFIED
PROVIDER_VERIFIED_WITH_MANUAL_RECONCILIATION_FALLBACK
```

Payment proof upload sendiri **tidak pernah** menjadi verification event.

Canonical `payment_status` meanings:

```text
PENDING
PROOF_SUBMITTED
UNDER_REVIEW
REQUIRES_ACTION
PARTIAL
CONFIRMED
REJECTED
EXPIRED
CANCELLED
RECONCILIATION_REQUIRED
WAIVED
```

Refund/credit/adjustment **bukan** `payment_status`; lifecycle tersebut mengikuti Section 15.14. Dengan demikian payment yang pernah `CONFIRMED` tetap dapat diaudit sebagai confirmed payment walaupun sesudahnya terjadi partial/full refund.

`REFUND_PENDING` tidak lagi dipakai sebagai canonical status karena terlalu ambigu. Existing implementation/proposal yang memakai istilah tersebut harus dipetakan ke `REFUND_REQUESTED`, `REFUND_REVIEW`, atau `REFUND_PROCESSING` berdasarkan actual lifecycle.

Provider-specific status tidak menjadi Product enum baru; Backend adapter memetakannya ke canonical meaning.

### 15.4 Manual Bank Transfer

```text
payment requirement
→ tampilkan bank tujuan + amount/reference + deadline
→ participant transfer
→ upload proof/reference bila diwajibkan
→ PROOF_SUBMITTED
→ Finance UNDER_REVIEW
→ CONFIRMED / REJECTED / REQUIRES_ACTION / PARTIAL / RECONCILIATION_REQUIRED
```

### 15.5 Manual / Static QR

Jika QR reusable/static tidak mempunyai reliable transaction-specific provider callback:

```text
tampilkan approved QR
→ participant bayar
→ submit proof/reference sesuai policy
→ manual reconciliation
```

Jangan menganggap QR payment verified hanya karena instrumennya QRIS.

### 15.6 Provider QRIS

```text
Backend create provider attempt
→ transaction-specific QR/reference/expiry
→ participant scan/pay
→ provider webhook/inquiry
→ Backend verify authenticity + amount + reference
→ idempotent canonical transition
```

Normal provider-verified flow tidak meminta upload proof; manual reconciliation dipakai sebagai fallback bila ada mismatch/delay/incident.

### 15.7 Virtual Account

```text
participant pilih VA + bank/channel yang AVAILABLE
→ Backend/provider create VA/reference + amount + expiry
→ participant bayar
→ webhook/inquiry
→ verified canonical transition
```

Contoh channel seperti BRI hanya tampil bila Backend/provider saat itu mendukungnya. Exact bank/provider tidak menjadi hardcode Product.

### 15.8 E-Wallet / Provider Checkout

Handoff dapat berupa provider checkout, QR, redirect, atau app/deep-link sesuai provider.

```text
create attempt
→ safe provider handoff
→ participant complete/cancel
→ provider webhook/inquiry
→ verify
→ canonical payment state
```

Browser return atau redirect `success` **tidak cukup** untuk mengonfirmasi payment tanpa trusted server verification.

### 15.8.1 Generic Provider Method Adapter

Method seperti:

```text
PROVIDER_BANK_TRANSFER
CARD_IF_APPROVED
RETAIL_OUTLET_IF_APPROVED
OTHER_PROVIDER_METHOD
```

mengikuti generic provider lifecycle berikut kecuali accepted provider contract menentukan detail tambahan:

```text
Backend create Payment Attempt
→ provider returns instruction / token / reference / handoff
→ participant performs required action
→ provider webhook and/or Backend inquiry
→ authenticity + transaction/reference + amount/currency validation
→ idempotent mapping to canonical payment state
→ expiry/cancel handling
→ reconciliation when delayed/ambiguous
→ refund capability or documented manual fallback
```

Setiap provider adapter wajib mendefinisikan supported channel, expiry, authenticity mechanism, inquiry capability, provider-status mapping, duplicate/out-of-order handling, refund support/fallback, settlement availability, dan incident/fallback behavior.

Frontend hanya merender instruction/action yang dikirim Backend/provider contract dan tidak menyimpulkan payment success dari redirect/UI provider.

### 15.9 Payment Method Availability dan Pergantian Metode

Payment method dapat berbeda per Unit/Class/Session/Ticket Offer dan dapat dinonaktifkan saat provider bermasalah.

Jika participant mengganti metode:

```text
Payment Requirement tetap sama
Attempt A mungkin dibatalkan/expired bila provider memungkinkan
Attempt B dibuat
```

Jika Attempt A ternyata dibayar belakangan setelah Attempt B sudah memenuhi requirement, jangan confirm dua kali. Buat duplicate/reconciliation outcome.

### 15.10 Fee

Fee policy:

```text
ORGANIZER_ABSORBS
PARTICIPANT_PAYS
INCLUDED_IN_DISPLAYED_PRICE
```

Jika participant menanggung fee, breakdown ditampilkan **sebelum** attempt dibuat/final confirmation:

```text
Ticket          Rp100.000
Biaya layanan     Rp2.500
─────────────────────────
Total           Rp102.500
```

Refund policy harus menjelaskan treatment fee.

### 15.11 Payment Deadline dan Seat-Hold Expiry

Paid registration/mode-switch/seat-upgrade memakai server-derived deadline semantics.

Rules:

1. Countdown menggunakan server timestamp.
2. Expiry/release idempotent dan hanya terjadi sekali.
3. Proof submitted sebelum deadline masuk review; jangan expired hanya karena Finance selesai review setelah deadline.
4. Trusted provider transaction yang terjadi sebelum deadline tetapi callback terlambat dapat direconcile menggunakan trusted evidence/timestamp.
5. Top-up mode/seat mempunyai target hold/deadline sendiri.
6. Jika target top-up gagal/expired, source ticket/mode/seat tetap dipertahankan bila masih valid.
7. Jika seat sudah sah dilepas dan diberikan ke participant lain, late payment tidak boleh merebut seat; gunakan alternate seat/refund/credit/support reconciliation.

### 15.12 Provider Webhook / Inquiry Security

Backend wajib:

- verify provider authenticity/signature atau mechanism setara;
- validate transaction/order/reference mapping;
- validate amount/currency bila relevan;
- replay/duplicate protection;
- idempotent transition;
- safe correlation/audit;
- inquiry/reconciliation path untuk delayed/missing callback;
- tidak pernah percaya browser redirect sebagai payment confirmation.

Provider secret/API key berada di infrastructure secret control plane, bukan Finance UI.

### 15.13 Settlement

`CONFIRMED` participant payment dan settlement provider ke merchant adalah **state machine berbeda**.

Minimum conceptual settlement meanings:

```text
SETTLEMENT_NOT_APPLICABLE
SETTLEMENT_PENDING
SETTLEMENT_PARTIAL
SETTLED
SETTLEMENT_MISMATCH
SETTLEMENT_REVERSED
SETTLEMENT_RECONCILIATION_REQUIRED
```

Exact wire names tetap mengikuti accepted payment/provider contract.

Finance membutuhkan:

- expected vs received settlement;
- provider fee;
- settlement batch/reference;
- missing/unmatched settlement;
- reversal/adjustment jika provider mendukung;
- correlation dari provider transaction ke settlement item/batch;
- reconciliation evidence dan audit.

Async settlement tidak otomatis membatalkan ticket yang valid. Perubahan participant entitlement hanya terjadi bila provider benar-benar membalik/menginvalidasi transaction sesuai accepted contract dan reconciliation menentukan business effect yang tepat.

### 15.14 Refund / Credit / Adjustment

Minimum `refund_adjustment_status` meanings:

```text
NOT_REQUIRED
REFUND_REQUESTED
REFUND_REVIEW
REFUND_PROCESSING
PARTIAL_REFUND
REFUNDED
REFUND_FAILED
CREDIT_ISSUED
ADJUSTED
```

Rules:

- refund dapat manual atau provider API dan harus idempotent/auditable;
- full/partial amount, currency, reason, fee treatment, dan source payment reference harus eksplisit;
- partial refund tidak menghapus fakta bahwa original payment pernah `CONFIRMED`;
- failed refund tidak boleh dilaporkan `REFUNDED`; tetap tersedia recovery/retry/reconciliation path;
- `REFUND_PENDING` adalah deprecated/ambiguous alias dan tidak digunakan pada baseline baru;
- credit dan adjustment harus mempunyai reason/audit dan tidak disamakan dengan provider cash refund.


### 15.15 Reconciliation Cases

```text
UNMATCHED_PAYMENT
AMOUNT_MISMATCH
UNDERPAYMENT
OVERPAYMENT
REFERENCE_MISMATCH
DUPLICATE_PAYMENT
GROUP_PAYMENT
LATE_PROVIDER_CALLBACK
PROVIDER_PENDING_TOO_LONG
PROOF_MISMATCH
PAYMENT_AFTER_EXPIRY
SETTLEMENT_MISMATCH
REFUND_MISMATCH
```

Setiap case mempunyai owner, reason, evidence reference, timeline, resolution, dan audit.

`GROUP_PAYMENT` adalah **Finance reconciliation case** ketika satu payment/evidence berkaitan dengan beberapa obligation/order atau attribution-nya tidak satu-ke-satu. Istilah ini **tidak mengaktifkan `GROUP_BOOKING`**, yang tetap `DISABLED` pada current safety defaults.

### 15.16 Role Boundary

- Participant: membayar, submit proof bila manual, melihat status sendiri.
- Finance: verify manual/reconciliation, refund/settlement dalam scope.
- Support: menjelaskan status/handoff case; **tidak** mengonfirmasi payment.
- Scanner: tidak melihat/verify proof dan tidak mengonfirmasi payment.
- Exception Desk: melihat minimum payment summary untuk routing; Finance final owner reconciliation.
- Super Admin: application oversight tidak otomatis berarti provider-secret access.
- DevOps: provider credential/webhook/config infrastructure; tidak otomatis menjadi Finance decision maker.

### 15.17 Payment Failure/Recovery UX

Payment screen selalu menjawab:

- metode/attempt yang sedang aktif;
- amount + fee + total;
- deadline;
- canonical status;
- apakah proof/payment evidence sudah diterima;
- apakah retry/pay-again aman;
- next action;
- case/request/reference ID bila relevan;
- support path.

Jangan hanya menampilkan “Payment failed”.

Detail contract: `docs/contracts/14-payment-method-provider-settlement.md`.

---

## 16. Attendance, Scanner, dan Exception Desk

### 16.1 Decision scanner

Server/business check-in decision minimum:

```text
ALLOW
ALLOW_WITH_WARNING
REVIEW_REQUIRED
DENY
```

`SYSTEM_ERROR`, `DEGRADED_SERVICE`, `SYNC_PENDING`, `OFFLINE`, atau connectivity failure adalah **operational/UI recovery state**, bukan authorization/check-in decision yang sama dengan `ALLOW`/`DENY`.

`Retry` adalah **recovery action**, bukan canonical business/global state tersendiri. UI boleh menampilkan `Coba Lagi` hanya ketika retry aman menurut accepted semantic/state.

Jika `DENY` berkaitan dengan security, Backend dapat memberikan safe reason/category tanpa membocorkan data sensitif. Scanner tidak menjadi tempat payment review.

### 16.2 Non-blocking principle

```text
Scan
→ ticket/eligibility decision
→ check-in atau provisional status
→ case bila diperlukan
→ scanner melanjutkan peserta berikutnya
```

### 16.3 Scanner UI

Layar hanya memuat:

- kamera/input code;
- nama singkat setelah scan;
- mode;
- decision;
- case code bila ada;
- `Scan Berikutnya`.

Scanner tidak dapat:

- membuka proof;
- confirm payment;
- edit participant;
- export;
- melihat data sensitif;
- mengubah kapasitas.

### 16.4 Exception Desk

Menangani:

- payment mismatch;
- wrong upload;
- ticket not found;
- duplicate account;
- mode mismatch;
- provisional approval;
- participant correction;
- escalation.

Case mempunyai:

```text
OPEN
ASSIGNED
INVESTIGATING
WAITING_PARTICIPANT
RESOLVED
CLOSED
REOPENED
```

---

### 16.5 Konfirmasi Kehadiran Pra-Event

Untuk Session yang mengaktifkan attendance confirmation, Product default dapat menggunakan **H-6 jam sebelum `starts_at` sebagai waktu mulai konfirmasi**, tetapi Frontend tidak boleh hardcode angka tersebut.

Conceptual policy:

```text
confirmation_required = true/false
confirmation_opens_at
confirmation_deadline_at
confirmation_mode
no_response_action
server_time
```

Default Product bila fitur digunakan:

```text
confirmation_opens_at = starts_at - 6 hours
```

Deadline akhir tetap configurable per Session/policy. Bila dibutuhkan, contoh policy operasional dapat menggunakan deadline H-2 atau nilai lain, tetapi harus dikirim sebagai exact server timestamp.

Participant action:

```text
HADIR / CONFIRM
TIDAK_HADIR / DECLINE
```

Rules:

- confirmation hanya berlaku untuk ticket yang eligible;
- reminder dapat dikirim ketika window dibuka dan sebelum deadline;
- no-response tidak otomatis berarti cancel kecuali policy eksplisit mengizinkannya;
- paid ticket tidak boleh auto-cancel/release seat dengan cara yang menciptakan kerugian tanpa refund/reconciliation policy;
- pada free/zero-cost ticket, `REQUIRED_AUTO_CANCEL` dapat digunakan bila Product/admin policy mengaktifkannya;
- seat yang benar-benar released dapat ditawarkan ke waitinglist secara idempotent;
- exact timestamps berasal dari server.

## 17. Notifikasi

Notification Center user dapat menampilkan:

- registration confirmed;
- payment update;
- waitinglist offer;
- change of time/location/mode;
- configured reminder, misalnya H-24 bila berlaku;
- join opened;
- ticket update;
- case update;
- feedback request;
- recap/material.

Notifikasi penting tetap tersedia di aplikasi meskipun provider eksternal seperti WhatsApp/email mengalami gangguan.

Reliability target:

```text
business transaction
+ required durable notification intent/outbox
→ commit secara atomic atau guarantee ekuivalen

setelah commit
→ asynchronous provider delivery
→ SENT / RETRY / FAILED / recovery
```

Kegagalan downstream provider delivery setelah durable intent tersimpan tidak membatalkan registration/ticket. Kegagalan mencatat durable intent harus ditangani melalui transaction/recovery policy, bukan dianggap sekadar kegagalan provider.

Backend target menggunakan durable notification outbox/reliability mechanism dengan retry, idempotency, delivery status, auditability, dan redaction.

---

## 18. Feedback dan Post-event Experience

Setelah Event:

```text
Attendance finalization
→ recap/material
→ participant feedback
→ internal debrief
→ improvement action
→ recommendation next Session
```

Participant feedback mencakup:

- manfaat;
- content;
- speaker;
- operasi;
- mode experience;
- technical issue;
- saran;
- next topic;
- anonymous option.

Speaker dan partner menerima aggregate atau komentar yang dimoderasi, bukan raw participant data.

Tampilkan “You said, we improved” agar participant melihat tindak lanjut.

---

## 19. Profil, Privacy, dan Security User

Menu profil:

1. Data pribadi;
2. Kontak;
3. Preferensi notifikasi;
4. Consent dan privacy;
5. Security;
6. Device/session;
7. Data request;
8. Bantuan;
9. Ganti ruang kerja;
10. Logout.

Privacy principles:

- collect only necessary data;
- account deletion/anonymization harus mempertimbangkan retention financial/audit/anti-fraud yang masih wajib; data yang tidak lagi diperlukan dihapus/anonymized, sementara mandatory record tetap minimum-access dan auditable;
- progressive profiling;
- explain purpose;
- restrict access by role/scope;
- do not expose PII publicly;
- audit sensitive actions;
- retention and deletion policy;
- secure export;
- no secrets/PII in logs, observability events, alerting channels, atau incident notifications;
- key/identifier yang tertanam pada public/mobile client **bukan confidential security boundary**; provider/server secret tidak boleh dikirim ke client, dan Backend tetap melakukan authentication/authorization, scope/resource validation, serta rate/risk control sesuai capability.

---

## 20. Comprehensive Actor, Menu & Data Boundary

Menu tidak hanya dibedakan berdasarkan “Admin”. Setiap semantic actor family mempunyai **coverage definition** untuk capability, scope, data boundary, dan escalation. **Workspace/portal hanya ada bila capability tersebut activated**; actor existence sendiri tidak membuktikan dedicated workspace/public directory/self-service. Daftar ini adalah summary; matrix penuh berada di `docs/master/18-actor-menu-state-exception-catalog.md` dan machine registry `docs/contracts/actor-menu-state-exception-registry.json`.

### 20.1 Workspace Principle

- Participant workspace terpisah dari staff/admin workspace.
- Menu muncul berdasarkan capability + scope, tetapi Backend tetap melakukan resource authorization.
- Exact route/component boleh berbeda; semantic capability tidak boleh hilang.
- Super Admin application role tidak otomatis memiliki infrastructure secret/DB/server/CI-CD access.
- DevOps infrastructure access tidak otomatis memberi Finance/participant mutation permission.

### 20.2 Actor Workspace Summary

> **Activation note:** Coverage table berikut adalah semantic coverage, bukan deployment/current-module proof. Payment, assigned-seat, attendance-confirmation, secure-join, MC/Speaker protected surface, Partner protected surface, dan growth capabilities hanya berlaku ketika prerequisite/capability gate masing-masing aktif.


| Actor | Scope | Menu/Workspace utama |
|---|---|---|
| **Guest / Public** | `PUBLIC` | Beranda, Jelajah / Search, Detail Unit, Detail Class, Detail Event/Session, Recap & Highlights, Campaign / SEO Landing, Tentang / FAQ / Legal, TQC Hub / Preview, Masuk / Daftar |
| **Participant** | `OWN` | Beranda Saya, Jelajah, Registrasi / Enrollment, Waiting Room / War Tiket, Pilih Seat, Pembayaran, Tiket Saya, Waitinglist, Konfirmasi Kehadiran, Offline Arrival / Check-in Status, Online Check-in / Secure Join, Ubah Mode, Ubah Seat, Aktivitas & Case, Notification Center, Feedback / Material / Recap, Profil & Security, Privacy / Data Request, Bantuan / Support Case, TQC Participant |
| **Super Admin** | `GLOBAL` | Global Overview, Unit Governance, User & Access, Cross-unit Session Oversight, Finance Oversight, Application Config Non-Secret, Audit Log, Business Incident Control, Retention & Data Governance, Global Reports / Export |
| **Owner / Unit Owner** | `GLOBAL_OR_UNIT` | Unit/Program Overview, Class Portfolio, Demand & Capacity, Finance Summary, Attendance & Quality, Team & Access, Risks & Cases, Reports / Export |
| **Unit Admin / TQC Admin** | `UNIT` | Unit Setup, Class Management, Session Calendar, Unit Team, Unit Content, Participant Overview, TQC Hub Admin, Unit Report |
| **Class Admin** | `CLASS` | Class Overview, current/future Run context bila berlaku, Enrollment Policy, Session Management, Enrollment / Participant, Materials / Content, Attendance Progress, Feedback / Improvement, Class/Run Report |
| **Session Admin / Admin Event** | `SESSION` | Session Control Center, Schedule / Venue / Transport / Denah, Ticket Offer / Pricing / Capacity, Seat Map / Blocks, Registration Window / Queue, Participant / Ticket, Waitinglist, Attendance Confirmation Policy, Payment Overview, Notification, Staff / Gate / Shift, Online Provider / Join Readiness, Incident / Exception Overview, Reschedule / Cancel / Mode Change, Close / Archive / Report |
| **Panitia / PIC** | `SESSION` | Operational Dashboard, Participant Lookup Minimal, Registration / Queue Ops, Attendance Summary, Venue / Gate Readiness, Rundown, Operational Notification, Cases / Escalation |
| **Volunteer Scanner** | `SESSION` | Scanner, Recent Scans, Device / Sync Status, Exception Handoff |
| **Exception Desk** | `SESSION` | Case Queue, Participant / Ticket Lookup, Ticket / Seat / Mode Exception, Payment Summary / Handoff, Identity / Duplicate Account, Resolution History |
| **Finance / Payment Admin** | `UNIT_CLASS_SESSION` | Finance Dashboard, Manual Payment Review, Provider Payment Monitor, Settlement / Reconciliation, Refund / Credit / Adjustment, Duplicate / Overpay / Group Payment, Payment Method Business Config, Finance Report / Export, Finance Audit Trail |
| **Support / WA Admin** | `UNIT_CLASS_SESSION` | Participant Search, Ticket Support, Payment Support Read, Account / Auth Support, Notification Support, Case Queue, Mode / Seat Change Support, Refund Intake, TQC Support |
| **Content / Media** | `UNIT_CLASS_SESSION` | Public Home Content, Unit/Class/Session Content, Speaker / MC Profile, Recap / Highlights, Media Consent, Campaign / SEO / UTM, Moderation / Takedown, Content Analytics |
| **MC / Host** | `SESSION` | Session Brief, Rundown, Curated Q&A, Announcements |
| **Speaker** | `SESSION` | My Sessions, Speaker Brief, Materials, Profile / Bio, Curated Q&A, Feedback Aggregate |
| **Partner Community** | `EXPLICIT_COLLAB` | Collaboration Workspace, Approved Assets, Referral / Campaign Aggregate, Assigned Session Info |
| **Auditor / Read-only Management** | `GLOBAL_OR_SCOPED_READONLY` | Audit Log, Access Change Review, Payment Decision Audit, Registration / Ticket / Seat Audit, Notification Audit, Export Audit, Contract / Release Evidence |
| **DevOps / Developer** | `INFRASTRUCTURE` | Service Health, Queue / Worker / Outbox Health, Payment Provider Health, Online Provider Health, Deploy / Release, Secrets / Environment, DB / Backup / Restore, Incident Response |


> **Private Notes guard:** Content/Media, Owner/Admin, Support, Finance, MC, Speaker, Partner, Auditor, Super Admin, dan DevOps **tidak memperoleh routine access** ke participant Private Notes. Publication hanya dapat memakai Note/material yang masuk melalui explicit share/submission + consent + moderation bila capability tersebut diaktifkan.


### 20.3 Mandatory Menu Coverage

Setiap menu/screen/flow wajib mempunyai:

1. actor + scope;
2. purpose;
3. read/mutation actions;
4. relevant state profile;
5. semantic business/error codes;
6. data boundary;
7. recovery/idempotency rule;
8. audit requirement bila sensitif;
9. accessibility behavior;
10. analytics allowlist;
11. escalation owner;
12. acceptance/E2E test.

### 20.4 Sensitive Boundary Summary

| Data | Default visibility |
|---|---|
| Public content | Guest/public setelah publish/visibility gate |
| Own participant profile/ticket/payment | Participant sendiri |
| Scoped participant PII | Support/ops role minimum-necessary sesuai scope |
| Payment proof/provider transaction/refund | Finance scoped; Support/Exception Desk hanya minimum summary sesuai need |
| Raw meeting credential | Restricted Backend/provider configuration; tidak generic/public |
| Audit evidence | Auditor/authorized management read-only |
| Provider/API secrets, DB/server/CI-CD/env | Infrastructure control plane / DevOps, bukan application role |

---


## 21. Global UI State, Recovery, dan Error Semantics

Setiap **screen, data-driven component, dan transactional flow** wajib mendefinisikan state yang relevan dari Global UI State Model. **Tidak semua state berlaku pada setiap menu/screen.**

### 21.1 View / Data State

```text
LOADING
EMPTY
SUCCESS
PARTIAL_SUCCESS
```

- `LOADING`: data/aksi sedang dimuat.
- `EMPTY`: query valid tetapi belum ada data yang dapat ditampilkan.
- `SUCCESS`: data utama tersedia dan dapat digunakan.
- `PARTIAL_SUCCESS`: fungsi utama tersedia tetapi sebagian widget/dependency gagal atau belum tersedia.

### 21.2 Access State

```text
AUTH_REQUIRED
AUTH_EXPIRED
PERMISSION_DENIED
```

- `AUTH_REQUIRED`: user belum mempunyai authenticated identity untuk protected action.
- `AUTH_EXPIRED`: session/authentication sebelumnya sudah tidak valid.
- `PERMISSION_DENIED`: user sudah authenticated tetapi tidak mempunyai izin/scope yang diperlukan.

### 21.3 Input / Business State

```text
VALIDATION_ERROR
BUSINESS_CONFLICT
```

`VALIDATION_ERROR` digunakan untuk input yang tidak valid.

`BUSINESS_CONFLICT` adalah **kategori presentation/recovery**, bukan machine reason yang cukup sendirian. Backend harus memberikan semantic reason yang lebih spesifik sesuai accepted contract, misalnya:

```text
SESSION_FULL
DUPLICATE_ACTIVE
REGISTRATION_CLOSED
PAYMENT_REQUIRED
WAITINGLIST_AVAILABLE
```

Frontend memilih CTA berdasarkan semantic reason, bukan berdasarkan string error generik.

### 21.4 Connectivity / Availability State

```text
OFFLINE
RATE_LIMITED
STALE_DATA
DEGRADED_SERVICE
```

- `OFFLINE`: client tidak mempunyai koneksi yang dibutuhkan.
- `RATE_LIMITED`: request dibatasi; tampilkan retry guidance/retry-after bila tersedia.
- `STALE_DATA`: data yang ditampilkan mungkin bukan state server terbaru.
- `DEGRADED_SERVICE`: fungsi utama masih tersedia tetapi dependency tertentu sedang terganggu.

### 21.5 Processing / Recovery State

```text
ASYNC_PROCESSING
SYNC_PENDING
OUTCOME_UNKNOWN
```

- `ASYNC_PROCESSING`: request diterima dan job masih diproses.
- `SYNC_PENDING`: perubahan lokal/offline telah dicatat tetapi belum tersinkronisasi; hanya digunakan bila fitur benar-benar mendukung offline/local durability.
- `OUTCOME_UNKNOWN`: client belum dapat memastikan apakah mutation berhasil di-commit, misalnya karena timeout setelah submit. Jangan mendorong duplicate mutation sebelum canonical state diperiksa.

### 21.6 Lifecycle State

```text
ARCHIVED_READ_ONLY
```

Resource tetap dapat dilihat sesuai permission tetapi mutation normal tidak lagi diperbolehkan.

### 21.7 Failure State

```text
SYSTEM_ERROR
```

Digunakan ketika operasi gagal dan tidak ada semantic business/recovery state yang lebih tepat. Jangan memakai `SYSTEM_ERROR` untuk menyembunyikan `SESSION_FULL`, `PAYMENT_REQUIRED`, `AUTH_REQUIRED`, atau decision yang sebenarnya diketahui.

### 21.8 Applicability

Contoh minimum:

| Surface/Flow | Loading | Empty | Access | Validation | Business Conflict | Offline | Async/Sync | Outcome Unknown | Archived |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Public Search | ✓ | ✓ | — | ✓ | — | ✓ | — | — | — |
| Session Detail | ✓ | — | ✓ bila protected action | — | ✓ | ✓ | — | — | ✓ bila archive tersedia |
| Registration | ✓ | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Payment | ✓ | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ bila historical |
| Ticket | ✓ | ✓ | ✓ | — | ✓ | ✓ | — | ✓ pada mutation | ✓ |
| Scanner | ✓ | — | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Finance/Admin | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| FAQ/Public Content | ✓ | ✓ bila collection kosong | — | — | — | ✓ | — | — | ✓ bila content archived |

Tabel ini adalah baseline applicability; screen-specific matrix dapat memperketat state yang benar-benar relevan.

### 21.9 Failure/Recovery Screen Contract

Untuk transaction penting, failure/recovery/unknown-outcome surface wajib menjawab:

1. apa yang terjadi;
2. data/status apa yang **dipastikan** sudah tersimpan;
3. apa yang **belum dapat dipastikan**;
4. tindakan berikutnya;
5. apakah retry aman;
6. case/request/correlation ID bila diperlukan;
7. jalur bantuan.

Contoh `OUTCOME_UNKNOWN`:

```text
Kami belum dapat memastikan hasil pendaftaran Anda.

Jangan ulangi pendaftaran terlebih dahulu.
Periksa status terbaru sebelum mencoba kembali.

[ Periksa Status ]

Request ID: REG-...
```

---

## 22. Reporting dan Export

Export tersedia berdasarkan role dan scope:

- Unit/Class/optional Class Run/Session summary;
- registration;
- ticket;
- waitinglist;
- attendance;
- payment;
- notification;
- exception cases;
- feedback;
- audit.

Security controls:

- field-level permission;
- masking;
- reason for PII export;
- export audit;
- asynchronous job untuk data besar;
- time-limited authorized export delivery, misalnya signed URL atau mekanisme ekuivalen;
- expiry, revocation/cleanup sesuai risk;
- spreadsheet formula-injection protection.

---

## 23. High-Traffic Architecture Outcome

Target product behavior untuk 3.000 peserta:

- public pages tetap tersedia;
- auth service tidak menjadi satu-satunya bottleneck;
- user dapat pre-login;
- queue token diberikan setelah identity terautentikasi;
- inventory allocation atomik; jika `ASSIGNED_SEAT` aktif, seat hold/allocation juga atomik;
- zero oversell;
- duplicate retry idempotent;
- queue dapat pause/resume;
- notification delivery berjalan asynchronous setelah durable intent tercatat;
- scanner/event-day traffic terisolasi dari heavy export/job;
- dashboard menunjukkan load, queue, allocation, payment, dan error rate.

Go-live tidak boleh hanya berdasarkan perkiraan jumlah user. Harus mempunyai load-test evidence untuk concurrency yang disepakati.

---

## 24. Analytics dan Success Metrics

### Guest/Promotion

- public page views;
- search-to-detail rate;
- detail-to-login CTA;
- share rate;
- source/campaign;
- login drop-off;
- event page performance.

### Registration

- queue admission;
- registration success;
- oversell count = 0;
- duplicate prevention;
- payment conversion;
- waitinglist promotion;
- average registration time.

### Event

- attendance rate;
- provisional rate;
- scanner latency;
- case resolution time;
- online verified attendance;
- technical incident.

### Post-event

- feedback response;
- benefit rating;
- recurring participation;
- recap engagement;
- improvement actions completed.

Analytics tidak boleh mengirim payment proof, password, token, raw email/phone, ticket code, atau meeting URL.

---

## 25. Cross-repository Ownership dan Development Authority

### 25.1 Docs/Product Repository

Memiliki:

- canonical product decision;
- actor journey dan business rule;
- menu/UX behavior dan acceptance criteria;
- shared cross-repo feature contract di registered primary `features/*.md`;
- Contract ID/version/status registry;
- Contract acceptance/sign-off registry;
- semantic state/error dan role/scope baseline;
- operational SOP;
- risk/governance;
- Backend/Frontend coordination baseline;
- cross-repo implementation/release evidence index.

`features/*.md` pada repository ini adalah **shared cross-repo contract**, bukan Backend implementation diary.

### 25.2 Backend Repository

Memiliki exact technical implementation:

- schema dan migration;
- endpoint/OpenAPI;
- Backend ADR/technical design;
- authorization implementation;
- transaction/concurrency;
- queue/outbox/reliability implementation;
- security implementation;
- observability;
- Backend tests;
- load-test evidence.

Docs/Product boleh mengunci invariant, outcome, security boundary, dan acceptance criteria, tetapi tidak memaksa nama tabel, kolom, endpoint, framework layer, Redis/worker topology, atau source-code structure kecuali sudah menjadi accepted technical contract.

### 25.3 Frontend Repository

Memiliki:

- design-system implementation;
- exact route/screen/component structure;
- API client/types;
- state adapter/rendering;
- responsive/accessibility implementation;
- analytics implementation;
- Frontend/E2E tests.

Frontend harus mengonsumsi accepted OpenAPI dan shared semantic state/error mapping. UI visibility bukan authorization boundary.


### 25.4 Development gate dan conflict rule

Untuk behavior-changing work, root compilation ini mengikuti coding gate dari `DEVELOPMENT-SOURCE-OF-TRUTH.md` dan tidak membuat urutan alternatif:

```text
README.md
→ DEVELOPMENT-SOURCE-OF-TRUTH.md
→ docs/contracts/contract-registry.json
→ docs/contracts/contract-acceptance-registry.json
→ exact affected CTR version + registered primary features/*.md
→ relevant canonical docs/master/
→ applicable semantic catalogs/supplements
→ Backend current-state audit + proposed technical representation
→ Frontend consumer-impact review
→ required Product + Backend + Frontend/domain sign-off as applicable
→ acceptance/sign-off evidence registered
→ exact Contract version = ACCEPTED
→ Backend final implementation/OpenAPI/tests
→ Frontend final integration/tests
→ QA/E2E/security/load/provider evidence as applicable
→ immutable/pinned evidence
→ release gate
```

Sebelum `ACCEPTED`, Backend/Frontend boleh audit, membuat proposal, reversible spike/prototype, test, atau UI shell sesuai governance; mereka tidak boleh diam-diam memilih disputed business rule sebagai final behavior.

Jika product baseline, contract, OpenAPI, atau implementation berbeda, buat gap/change record. Jangan menyelesaikannya dengan mengubah satu dokumen secara sepihak.

---


## 26. Urutan Implementasi

### P0

1. Unit → Class → optional Class Run/Batch/Edition → Session domain lock; direct Class → Session tetap valid bila Run tidak diperlukan;
2. **Class/Run effective enrollment policy + composition semantics lock** (`PER_SESSION` / `FULL_SERIES` / `MIXED`) sebelum registration/ticket architecture dianggap final;
3. guest-first public API dan visibility;
4. secure auth handoff dan return intent;
5. scoped RBAC;
6. atomic inventory allocation/idempotency; assigned-seat atomic hold bila capability aktif;
7. high-traffic waiting room;
8. ticket/payment state dimensional consistency;
9. secure provider-neutral online join;
10. durable notification outbox/reliability;
11. scanner non-blocking dan exception tracker;
12. secure export;
13. sensitive-data log/observability/alert redaction.

### P1

1. full participant UX untuk Class enrollment policy;
2. participant mode switch;
3. session change impact;
4. feedback/debrief;
5. online attendance reconciliation;
6. hybrid readiness;
7. participant activity center;
8. personalized recommendation dengan consent.

### P2

1. deeper meeting-provider integration bila diperlukan;
2. partner/speaker portals;
3. advanced recommendation;
4. cross-unit aggregate insight;
5. richer community portfolio.

---

## 27. Acceptance Summary

Aplikasi dianggap selaras ketika:

- guest dapat memahami Terang Jakarta, canonical Class Landing, optional Run/Batch, dan Event/Session tanpa login;
- data private tidak bocor melalui public API/cache/search/share;
- login mengembalikan user ke intent semula;
- login tidak dianggap seat hold;
- toolbar guest dan participant jelas;
- admin tidak tercampur dengan participant navigation;
- registration tidak oversell pada concurrency target;
- retry/idempotent recovery tidak membuat duplicate registration/ticket/payment;
- ticket, payment, waitinglist, confirmation, mode-change, reschedule, refund, dan attendance tidak dicampur menjadi satu status monolitik;
- payment/scanner issue menjadi trackable case, bukan stopper;
- online meeting access hanya terbuka dalam configured join window dan melalui authorization/secure join gateway;
- offline/online mode switch menjaga ticket, payment, capacity, waitinglist, dan audit;
- export mengikuti role/scope dan tercatat;
- feedback mempunyai tindak lanjut;
- seluruh perubahan mempunyai traceability ke feature, issue, API, test, dan progress;
- venue detail/transport/denah mengikuti visibility policy dan tidak membocorkan lokasi restricted;
- assigned-seat selection menggunakan atomic server hold; seat yang sama tidak pernah dimiliki dua active ticket/hold;
- multi-seat hold default all-or-nothing;
- seat price/eligibility berasal dari server-side offer/zone;
- expired/cancelled seat hold dilepas exactly once;
- late payment tidak boleh menyebabkan double assignment atau merebut seat participant lain;
- seat change mempertahankan current seat sampai target assignment benar-benar dapat commit;
- ticket offer/zone yang berbeda harga mempunyai inventory/payment semantics yang deterministik;
- public exact remaining seat hanya muncul bila `capacity_visibility` mengizinkan dan nilainya server-authoritative;
- participant self-service mode switch maksimal satu successful switch per ticket/Session; override tambahan tercatat;
- Online → Offline tidak dapat oversell dan top-up failure tidak menghilangkan ticket asal;
- attendance confirmation default H-6 bila policy mengaktifkannya, tetapi exact open/deadline berasal dari server;
- payment deadline/seat-hold expiry tidak merugikan participant yang sudah submit/bertransaksi sebelum deadline tetapi provider/review terlambat;
- manual proof submitted sebelum deadline tetap `PROOF_SUBMITTED`/review dan tidak pernah dianggap verified hanya karena file sudah di-upload;
- generic registration menggunakan inventory allocation; physical assigned-seat hold hanya berlaku ketika `ASSIGNED_SEAT` aktif;
- waitinglist mempunyai authoritative priority, atomic offer hold, offer expiry, promotion, decline/expiry release, re-entry policy, dan payment reconciliation;
- `FULL_SERIES`/`MIXED` memakai declared required-Session capacity policy dan package payment/refund semantics yang deterministik;
- cancellation/reschedule/venue/mode/seat-map change memakai impact-aware lifecycle dan tidak meninggalkan orphan hold/waitinglist/payment;
- group booking, ticket transfer, dan resale tidak dianggap tersedia hanya karena multi-seat selection ada;
- retry pada scanner/system failure adalah recovery action di atas accepted error state, bukan pseudo-state retry terpisah;
- TQC subscription CTA hanya tampil jika subscription capability benar-benar tersedia;
- perubahan capacity/price/eligibility/offer setelah ticket/attempt terbentuk tidak boleh retroaktif diam-diam: historical transaction snapshot/audit semantics harus dipertahankan;
- account deletion/anonymization tidak boleh menghapus financial/audit record yang masih wajib dipertahankan oleh policy/legal basis; access harus diminimalkan dan linkage dianonimkan bila memungkinkan;
- `payment_status` dan `refund_adjustment_status` orthogonal: refund tidak menimpa history bahwa payment pernah `CONFIRMED`;
- `REFUND_PENDING` tidak dipakai sebagai ambiguous canonical state;
- paid `FULL_SERIES`/`MIXED` guarantee memakai one logical package reservation deadline; partial commit/release masuk recovery/reconciliation, bukan half-confirmed package;
- `WAITINGLIST` registration outcome dan `WAITLISTED` lifecycle state mempunyai mapping eksplisit;
- waitinglist staff review memakai Exception Case, bukan pseudo-state `REVIEW_REQUIRED` pada waitinglist lifecycle;
- ticket QR/code tidak membawa raw PII/secret dan possession atas QR tidak memberi authorization untuk mutation account/payment;
- provider plan limits tidak di-hardcode sebagai Product constant dan wajib diverifikasi ulang saat readiness.

---

## 28. Dokumen Detail Pendukung

| Topik | Dokumen |
|---|---|
| Development source-of-truth | [DEVELOPMENT-SOURCE-OF-TRUTH.md](DEVELOPMENT-SOURCE-OF-TRUTH.md) |
| Master index | [docs/master/00-master-index.md](docs/master/00-master-index.md) |
| Contract registry | [docs/contracts/contract-registry.json](docs/contracts/contract-registry.json) |
| Contract acceptance registry | [docs/contracts/contract-acceptance-registry.json](docs/contracts/contract-acceptance-registry.json) |
| Semantic state/error catalog | [docs/contracts/09-semantic-state-error-catalog.md](docs/contracts/09-semantic-state-error-catalog.md) |
| Role/scope semantic catalog | [docs/contracts/11-role-scope-semantic-catalog.md](docs/contracts/11-role-scope-semantic-catalog.md) |
| Product architecture | [docs/master/01-product-business-architecture.md](docs/master/01-product-business-architecture.md) |
| Actor/role/access | [docs/master/02-actor-role-access.md](docs/master/02-actor-role-access.md) |
| Acceptance baseline | [docs/master/03-feature-baseline-acceptance.md](docs/master/03-feature-baseline-acceptance.md) |
| Domain Unit/Class/optional Run/Session | [docs/master/17-domain-unit-class-session-enrollment.md](docs/master/17-domain-unit-class-session-enrollment.md) |
| Semua menu/state/exception | [docs/master/18-actor-menu-state-exception-catalog.md](docs/master/18-actor-menu-state-exception-catalog.md) |
| Hybrid / Mode Switch / Secure Online Access | [docs/master/19-hybrid-mode-change-online-access.md](docs/master/19-hybrid-mode-change-online-access.md) |
| Session venue/ticket tier/capacity visibility/confirmation/payment deadline | [docs/contracts/12-session-event-venue-ticket-capacity-confirmation.md](docs/contracts/12-session-event-venue-ticket-capacity-confirmation.md) |
| Assigned seat selection/seat hold/seat change | [docs/contracts/13-assigned-seat-selection-and-hold.md](docs/contracts/13-assigned-seat-selection-and-hold.md) |
| Payment method/provider/settlement/reconciliation | [docs/contracts/14-payment-method-provider-settlement.md](docs/contracts/14-payment-method-provider-settlement.md) |
| Actor/menu/state/exception coverage | [docs/contracts/15-actor-menu-state-exception-coverage.md](docs/contracts/15-actor-menu-state-exception-coverage.md) |
| Allocation/waitinglist/Class-package/session-change supplement | [docs/contracts/16-allocation-waitinglist-class-session-change.md](docs/contracts/16-allocation-waitinglist-class-session-change.md) |
| Waitinglist & Session Change runbook | [docs/operational/waitinglist-session-change-runbook.md](docs/operational/waitinglist-session-change-runbook.md) |
| Diagram package index | [docs/diagrams/00-diagram-package-index.md](docs/diagrams/00-diagram-package-index.md) |
| Allocation/Waitinglist/Session Change diagram | [docs/diagrams/28-allocation-waitinglist-session-change-flow.md](docs/diagrams/28-allocation-waitinglist-session-change-flow.md) |
| Actor/menu machine registry | [docs/contracts/actor-menu-state-exception-registry.json](docs/contracts/actor-menu-state-exception-registry.json) |
| War tiket/3.000 peserta | [docs/master/20-high-traffic-ticketing-and-capacity.md](docs/master/20-high-traffic-ticketing-and-capacity.md) |
| Scanner/exception | [docs/master/21-exception-case-tracker-and-non-blocking-operations.md](docs/master/21-exception-case-tracker-and-non-blocking-operations.md) |
| Export/feedback | [docs/master/22-reporting-export-feedback.md](docs/master/22-reporting-export-feedback.md) |
| Guest-first/login | [docs/master/23-guest-first-discovery-auth-conversion.md](docs/master/23-guest-first-discovery-auth-conversion.md) |
| User navigation diagram | [docs/diagrams/24-user-app-navigation-login-flow.md](docs/diagrams/24-user-app-navigation-login-flow.md) |
| Backend gaps | [docs/backend-coordination/01-feature-sync-gap-matrix.md](docs/backend-coordination/01-feature-sync-gap-matrix.md) |
| Guest API/auth coordination | [docs/backend-coordination/06-guest-public-api-auth-handoff.md](docs/backend-coordination/06-guest-public-api-auth-handoff.md) |

---

## 29. Final Product Position

Terang Jakarta tidak dibangun sebagai aplikasi yang memaksa login hanya untuk melihat poster. Platform dibangun sebagai **public discovery and community trust experience** yang berubah menjadi **secure personal event companion** ketika user memutuskan ikut.

Perbedaan utamanya adalah seluruh perjalanan—promosi, discovery, registration, ticket, payment, hybrid access, event-day support, feedback, dan recap—terhubung, tetapi setiap aktor hanya melihat data dan tindakan yang memang dibutuhkan.

### Beginner-First Audience and Content Baseline

Terang Jakarta terutama dirancang untuk remaja akhir dan dewasa muda yang masih awam, baru mulai mengenal Islam, atau belum terbiasa dengan komunitas keislaman.

Konsekuensi produk:

- tidak mengasumsikan pengetahuan agama sebelumnya;
- memberi label event ramah pemula;
- menjelaskan istilah;
- menyediakan informasi “yang akan dipelajari” dan “yang akan terjadi”;
- menyediakan FAQ dan safety/help;
- tidak menggunakan skor religiusitas atau engagement berbasis rasa bersalah.

Referensi: `docs/master/24-youth-beginner-muslim-positioning-content-safety.md`.

### Terang Quranic Center in the Main App

Terang Quranic Center adalah bagian resmi ekosistem Terang Jakarta dan tersedia sebagai **TQC Hub**.

Current TQC Hub mencakup:

- pengenalan TQC;
- program ramah pemula;
- event/kajian TQC melalui canonical durable Class + optional Run + Session/Event experience;
- Product Preview untuk TQC Tahsin dan TQC Ramadan;
- status `IN_DEVELOPMENT`;
- `Ingatkan Saya` / `Dapatkan Kabar` jika subscription capability tersedia;
- safe fallback, privacy explanation, dan unavailable states.

**Current baseline tidak mempunyai direct link/open-app/store/deep-link/universal-link menuju aplikasi Tahsin atau Ramadan.**

Platform utama saat ini bertindak sebagai discovery/incubation hub untuk produk tersebut dan tidak menduplikasi proses internal aplikasi yang belum melewati release gate.

Referensi current-state: `docs/master/25-tqc-product-incubation-and-future-app-integration.md`.

### TQC Current-State Lock — Tahsin dan Ramadan

TQC Tahsin dan TQC Ramadan masih `IN_DEVELOPMENT`.

Current experience:

```text
TQC Hub
→ Product Preview
→ Lihat Program/Rencana Program
→ jika subscription capability tersedia:
     Ingatkan Saya / Dapatkan Kabar
     → Login bila action tersebut protected
     → Return-to-intent
     → Consent dan subscription
→ jika subscription capability belum tersedia:
     Preview + unavailable/safe fallback
```

Tidak ada redirect aplikasi, store CTA, universal link, deep link, atau `Open App` sampai produk melewati release gate dan future integration contract diaktifkan.

Future dedicated-app integration, jika nanti disetujui, adalah **FUTURE_GATED** dan harus mengikuti exact versioned contract/acceptance flow; future state tidak boleh dibaca sebagai current capability.

Referensi kanonik current-state: `docs/master/25-tqc-product-incubation-and-future-app-integration.md`.
---

## 30. Cross-cutting Actor/Menu Completeness Standard

Satu fitur belum dianggap “lengkap” hanya karena route dan happy path ada. Setiap actor/menu harus dibaca bersama:

```text
actor + scope
→ menu/screen
→ actions
→ state profile
→ semantic errors
→ data boundary
→ audit/recovery
→ test
→ escalation
```

Full registry: `docs/contracts/actor-menu-state-exception-registry.json`.

## 31. Shared Exception & Recovery Families

Semua flow mengevaluasi kategori yang relevan, bukan memaksakan semuanya di setiap menu:

```text
AUTH / SCOPE
VALIDATION
BUSINESS CONFLICT
CAPACITY / INVENTORY / SEAT / WAITLIST
SESSION CHANGE / RESCHEDULE / CANCELLATION
PAYMENT / PROVIDER / REFUND / SETTLEMENT
NETWORK / OFFLINE / SYNC
STALE DATA / CONCURRENCY
OUTCOME UNKNOWN / IDEMPOTENCY
ASYNC JOB
PRIVACY / REDACTION
ARCHIVE / LIFECYCLE
INCIDENT / DEGRADED SERVICE
```

Untuk mutation penting, timeout tidak langsung diterjemahkan menjadi “gagal”. Gunakan `OUTCOME_UNKNOWN` lalu re-fetch/reconcile canonical state.

## 32. Payment Method & Provider Principle

Manual bank transfer, static/manual QR, dynamic/provider QRIS, Virtual Account, dan e-wallet boleh mempunyai flow berbeda. Product mengunci canonical payment meanings; Backend provider adapter mengisolasi perbedaan vendor/channel.

```text
Product Payment Requirement
→ Payment Attempt
→ Manual evidence OR Provider transaction
→ Verification/Reconciliation
→ Canonical state
→ Ticket/Seat entitlement
→ Settlement/Refund lifecycle terpisah
```

Detail: `docs/contracts/14-payment-method-provider-settlement.md`.

## 33. Coverage Rule untuk Perubahan Berikutnya

### Current Safety Defaults

Unless a governed canonical Product decision and the corresponding exact accepted Contract version explicitly change them through the governed change workflow:

```text
REQUIRED_SESSION_CAPACITY_POLICY = GUARANTEE_REQUIRED_SESSIONS
WAITLIST_PRIORITY_POLICY = FIFO_ELIGIBLE_JOIN_TIME
WAITLIST_REENTRY_POLICY = REENTRY_AT_END
GROUP_BOOKING = DISABLED
TICKET_TRANSFER = DISABLED
TICKET_RESALE = DISABLED
CASH_ON_SITE = DISABLED
WALK_IN_REGISTRATION = DISABLED
```

Untuk `GUARANTEE_REQUIRED_SESSIONS`, paid package reservation menggunakan satu logical package deadline dan all-required commit/release outcome; tidak boleh menghasilkan half-confirmed package.

Cash/on-site payment and walk-in registration are not assumed supported merely because manual payment or offline events exist. If explicitly enabled later, they must use the same scoped inventory, identity, payment/reconciliation, receipt/audit, and event-day exception controls rather than bypassing the application ledger.

Setiap menu/actor/payment method/provider, waitinglist rule, **Class Run/offering semantic**, Class enrollment-capacity policy, group-booking capability, atau Session change/cancellation rule baru wajib memperbarui minimal:

- ALL-IN summary;
- relevant `docs/master/`;
- relevant `features/`;
- exact contract supplement/registry;
- Backend coordination/OpenAPI proposal;
- Frontend screen/error/E2E mapping;
- operational SOP;
- QA/evidence gate.

Perubahan tidak dianggap complete bila hanya ditambahkan pada UI prompt atau satu feature file.
---

## 34. Master Architecture Synthesis

### 34.1 Business and entitlement plane

```text
Unit
└── Class — durable program identity/default policy
    ├── optional Class Run / Batch / Edition
    │   ├── effective enrollment/composition
    │   ├── participant cohort/lifecycle
    │   └── package/capacity context
    ├── required-Session capacity policy
    ├── package reservation/deadline
    └── package payment/refund policy
        ↓
      Session
        ├── inventory / offer / waitinglist
        ├── assigned seat if enabled
        ├── payment
        ├── refund/adjustment
        ├── ticket
        └── attendance
```

### 34.2 Transaction correctness plane

```text
Queue / Registration
→ Inventory Allocation
→ Optional Seat Hold
→ Payment Requirement / Attempt
→ Verification / Reconciliation
→ Ticket / Seat / Mode Entitlement
→ Orthogonal Refund / Credit / Adjustment
```

### 34.3 Session change plane

```text
Impact Review
→ Approval
→ Safe Migration / Compensation
→ Capacity / Seat / Waitinglist
→ Payment / Refund / Credit
→ Notification / Acknowledgement
→ Audit / Close
```

### 34.4 Control planes

```text
application control plane
= actor / role / scope / business action

infrastructure control plane
= env / DB / server / secrets / deploy / backup / provider technical config
```

Tidak otomatis saling memberi privilege.

---

## 35. Canonical Master Document Map — 00–26

| No | Document | Role |
|---:|---|---|
| 00 | [Master Index](docs/master/00-master-index.md) | canonical navigation/policy |
| 01 | [Product & Business Architecture](docs/master/01-product-business-architecture.md) | product/business architecture |
| 02 | [Actor, Role & Access](docs/master/02-actor-role-access.md) | role/scope/data boundary |
| 03 | [Feature Baseline & Acceptance](docs/master/03-feature-baseline-acceptance.md) | product acceptance |
| 04 | [Notes Experience](docs/master/04-notes-experience.md) | notes/historical value |
| 05 | [Official Recap & Community Highlights](docs/master/05-official-recap-community-highlights.md) | recap/public proof |
| 06 | [Speaker, MC & Collaboration](docs/master/06-speaker-mc-community-collaboration.md) | speaker/MC/partner |
| 07 | [Completeness, Lifecycle, SOP, Reporting](docs/master/07-completeness-lifecycle-sop-reporting.md) | lifecycle/completeness |
| 08 | [Dashboard & App Coverage](docs/master/08-dashboard-app-development-coverage.md) | actor dashboard coverage |
| 09 | [App Development Delivery Plan](docs/master/09-app-development-delivery-plan.md) | module/screen delivery |
| 10 | [Final Gap Lock](docs/master/10-final-gap-lock-dev-ready.md) | gap lock; bukan exact Backend schema authority |
| 11 | [Technical Architecture & Scaling](docs/master/11-technical-architecture-scaling.md) | technical quality/scaling outcomes |
| 12 | [Roadmap & Release Plan](docs/master/12-roadmap-release-plan.md) | phased delivery |
| 13 | [Documentation & PPT Package](docs/master/13-documentation-ppt-package.md) | documentation package |
| 14 | [Governance & Quality Gate](docs/master/14-governance-quality-gate.md) | mandatory gates |
| 15 | [Traceability Matrix](docs/master/15-traceability-matrix.md) | decision→feature traceability |
| 16 | [Risk & Mitigation](docs/master/16-risk-mitigation-register.md) | risk/evidence |
| 17 | [Unit→Class→optional Run→Session Domain](docs/master/17-domain-unit-class-session-enrollment.md) | durable Class + optional Run/offering + Session canonical domain/enrollment |
| 18 | [Actor/Menu/State/Exception](docs/master/18-actor-menu-state-exception-catalog.md) | actor/menu semantic coverage |
| 19 | [Hybrid / Mode Change / Secure Online Access](docs/master/19-hybrid-mode-change-online-access.md) | hybrid/join/mode |
| 20 | [High-Traffic Ticketing & Capacity](docs/master/20-high-traffic-ticketing-and-capacity.md) | queue/inventory/load |
| 21 | [Exception Case & Non-Blocking Operations](docs/master/21-exception-case-tracker-and-non-blocking-operations.md) | event-day recovery |
| 22 | [Reporting, Export & Feedback](docs/master/22-reporting-export-feedback.md) | reporting/post-event |
| 23 | [Guest-First & Auth Conversion](docs/master/23-guest-first-discovery-auth-conversion.md) | public/auth intent |
| 24 | [Youth/Beginner Positioning & Safety](docs/master/24-youth-beginner-muslim-positioning-content-safety.md) | audience/content safety |
| 25 | [TQC Product Incubation](docs/master/25-tqc-product-incubation-and-future-app-integration.md) | current TQC lock |
| 26 | [TQC External App Integration — Future](docs/master/26-tqc-external-app-integration-future.md) | future-gated integration |

Cross-cutting supplements:

- `docs/contracts/12-session-event-venue-ticket-capacity-confirmation.md`
- `docs/contracts/13-assigned-seat-selection-and-hold.md`
- `docs/contracts/14-payment-method-provider-settlement.md`
- `docs/contracts/15-actor-menu-state-exception-coverage.md`
- `docs/contracts/16-allocation-waitinglist-class-session-change.md`
- `docs/contracts/actor-menu-state-exception-registry.json`

---

## 36. ALL-IN → Master Full-Parity Coverage

Seluruh numbered section ALL-IN `1–33` dimuat di Master ini. Quality gate harus membuktikan 33/33 section, critical semantics, links, Markdown integrity, serta tidak menghidupkan kembali alias/state ambigu.

---

## 37. Derived Documentation Synchronization Rule

Bagian ini adalah **derived documentation governance**, bukan Product business state baru.

Setiap perubahan material mengevaluasi ALL-IN, Master, relevant `docs/master/`, registered `features/*.md`, exact contract/registry, Backend OpenAPI/ADR, Frontend screen/state/error/E2E, SOP/runbook, dan QA/evidence/release gate.

---

## 38. Final Architecture Position

Terang Jakarta adalah **public discovery and community trust experience** yang berubah menjadi **secure personal event companion** saat participant mengambil protected action, serta **scoped operations platform** bagi actor internal. Exact technical HOW tetap dimiliki Backend/Frontend melalui accepted contract dan repository evidence.

