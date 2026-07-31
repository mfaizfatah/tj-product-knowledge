# Waiting List Feature

## Overview

Ketika kursi session penuh (`registered_count >= capacity`), user melihat halaman "Seat Offline Sudah Penuh" dan dapat memilih untuk bergabung ke daftar tunggu dengan menekan tombol **"Gabung Waiting List"**. Jika ada peserta yang membatalkan tiketnya, sistem secara otomatis mengambil user pertama di antrian (FIFO), mengirimkan notifikasi, dan memberi jendela **10 menit** untuk konfirmasi. Jika tidak dikonfirmasi, slot diteruskan ke antrian berikutnya dan user yang melewatkan waktu dikembalikan ke posisi paling bawah antrian.

---

## Data Model

```sql
CREATE TYPE waitlist_status AS ENUM (
    'PENDING',    -- dalam antrian, belum dinotifikasi
    'NOTIFIED',   -- sudah dinotifikasi, menunggu konfirmasi (window 10 menit)
    'CONFIRMED',  -- user konfirmasi → tiket dibuat, ini row final
    'EXPIRED',    -- window habis sebelum konfirmasi
    'CANCELLED'   -- user sendiri keluar dari antrian
);

CREATE TABLE waiting_list (
    id            BIGSERIAL PRIMARY KEY,
    session_id    BIGINT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    user_id       BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status        waitlist_status NOT NULL DEFAULT 'PENDING',
    notified_at   TIMESTAMPTZ NULL,
    expires_at    TIMESTAMPTZ NULL,       -- notified_at + 10 menit
    confirmed_at  TIMESTAMPTZ NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Mencegah user memiliki lebih dari satu entry aktif (PENDING/NOTIFIED) per session
CREATE UNIQUE INDEX uix_waitlist_active
    ON waiting_list (session_id, user_id)
    WHERE status IN ('PENDING', 'NOTIFIED');
```

### Status State Machine

```
[user daftar, session penuh]
        ↓
    PENDING
        ↓  (ada tiket yang dibatalkan, user adalah urutan pertama)
    NOTIFIED ──── window 10 menit habis ──── EXPIRED ── (re-queue sebagai PENDING baru di bawah)
        ↓
    [user konfirmasi dalam 10 menit]
        ↓
   CONFIRMED  (tiket dibuat)

   PENDING atau NOTIFIED ──── user cancel ──── CANCELLED
```

---

## Flows

### Registrasi ke Sesi Penuh → Join Waiting List

1. User `POST /api/v1/tickets` pada session yang `registered_count >= capacity` → return **409 `session_full`**.
2. Frontend tampilkan halaman **"Seat Offline Sudah Penuh"** dengan tombol **"Gabung Waiting List"**.
3. User klik tombol → frontend call **`POST /api/v1/waitlist`** dengan `session_id`.
4. Sistem cek apakah user sudah punya entry aktif — jika ya, return 409 `already_in_waitlist`.
5. Sistem buat row `waiting_list` dengan status `PENDING`.
6. Kirim notifikasi WA + email "Kamu masuk daftar tunggu" (posisi ke-N).
7. Response HTTP **201** dengan object waiting list entry.

### Pembatalan Tiket Memicu Promosi Antrian

Dipicu oleh: user cancel (`DELETE /tickets/:id`) atau admin cancel (`PUT /admin/tickets/:id/cancel`).

1. `registered_count` session dikurangi (existing logic).
2. Sistem panggil `AdvanceWaitlist(session_id)`:
   a. Ambil entry `PENDING` tertua untuk session tersebut (`ORDER BY created_at ASC LIMIT 1`).
   b. Jika tidak ada entry PENDING → selesai.
   c. Update entry ke status `NOTIFIED`, set `notified_at = NOW()`, `expires_at = NOW() + 10 menit`.
   d. Kirim notifikasi WA + email "Kursi tersedia! Konfirmasi dalam 10 menit."
3. Proses ini sinkron dengan pembatalan (dalam goroutine fire-and-forget yang sama dengan notifikasi).

### Konfirmasi oleh User

1. User `POST /api/v1/waitlist/:id/confirm` dalam window 10 menit.
2. Validasi: entry harus milik user, status harus `NOTIFIED`, `NOW() < expires_at`.
3. Buat tiket secara atomik (gunakan `CreateAtomic` yang sudah ada — increment registered_count dengan pengecekan kapasitas).
4. Jika kapasitas sudah terisi lagi (race condition): return 409 `session_full`, entry kembali ke `PENDING` (re-queue di bawah).
5. Jika sukses: update entry ke `CONFIRMED`, set `confirmed_at`, return ticket object.
6. Kirim notifikasi WA + email konfirmasi tiket (sama dengan flow registrasi normal).

### Expiry oleh Cron Job

Cron job berjalan setiap menit (atau setiap `N` menit, dikonfigurasi).

1. `SELECT * FROM waiting_list WHERE status = 'NOTIFIED' AND expires_at < NOW()`.
2. Untuk setiap entry expired:
   a. Update status → `EXPIRED`.
   b. Insert row baru `PENDING` untuk `(session_id, user_id)` yang sama dengan `created_at = NOW()` (user kembali ke bawah antrian).
   c. Panggil `AdvanceWaitlist(session_id)` untuk memberi tahu orang berikutnya.
3. Log jumlah entry yang diproses.

---

## Endpoints

### POST /api/v1/tickets (tidak berubah)

Jika session penuh tetap return **409 `session_full`**. Tidak ada perubahan behavior di endpoint ini.

---

### POST /api/v1/waitlist

**Auth:** Bearer JWT

User secara eksplisit bergabung ke waiting list setelah melihat halaman "Seat Offline Sudah Penuh".

Request:
```json
{ "session_id": 5, "attendance_type": "OFFLINE" }
```

> `attendance_type` opsional untuk sesi OFFLINE (auto-set ke `OFFLINE`). Untuk sesi HYBRID, field ini diabaikan juga — backend selalu auto-set ke `OFFLINE` karena waiting list HYBRID hanya berlaku untuk slot OFFLINE. Mengirim `attendance_type: "ONLINE"` untuk sesi HYBRID akan menghasilkan 400 `waitlist_only_for_offline_sessions`.

**Response 201:**
```json
{
  "message": "Kamu telah masuk daftar tunggu.",
  "data": {
    "id": 12,
    "session_id": 5,
    "status": "PENDING",
    "position": 3,
    "created_at": "2026-06-02T10:00:00Z"
  }
}
```

---

### GET /api/v1/waitlist

**Auth:** Bearer JWT

Daftar waiting list aktif milik user yang sedang login.

**Response 200:**
```json
{
  "message": "ok",
  "data": [
    {
      "id": 12,
      "session_id": 5,
      "session_title": "Kelas A Sesi 1",
      "class_title": "Kelas Alkitab A",
      "status": "NOTIFIED",
      "position": 1,
      "expires_at": "2026-06-02T10:10:00Z",
      "created_at": "2026-06-02T10:00:00Z"
    }
  ]
}
```

---

### GET /api/v1/waitlist/:id

**Auth:** Bearer JWT (hanya milik user sendiri)

Detail satu entry waiting list.

---

### POST /api/v1/waitlist/:id/confirm

**Auth:** Bearer JWT

Konfirmasi slot dalam window 10 menit.

**Response 200 — Sukses:**
```json
{
  "message": "Tiket berhasil dikonfirmasi.",
  "data": { /* ticket object (sama dengan POST /tickets) */ }
}
```

---

### DELETE /api/v1/waitlist/:id

**Auth:** Bearer JWT (hanya entry milik user sendiri)

User membatalkan posisi antrian (PENDING atau NOTIFIED).

**Response 200:**
```json
{ "message": "Berhasil keluar dari daftar tunggu." }
```

---

### GET /api/v1/admin/sessions/:session_id/waitlist

**Auth:** Bearer JWT + Admin role

Query params:

| Param | Type | Default | Keterangan |
|-------|------|---------|------------|
| `page` | int | 1 | Halaman |
| `limit` | int | 20 | Items per halaman |
| `status` | string | - | Filter: PENDING, NOTIFIED, CONFIRMED, EXPIRED, CANCELLED |

**Response 200:**
```json
{
  "message": "ok",
  "data": {
    "items": [
      {
        "id": 12,
        "user_id": 7,
        "full_name": "Budi Santoso",
        "phone_number": "+6281234567890",
        "status": "PENDING",
        "position": 1,
        "notified_at": null,
        "expires_at": null,
        "created_at": "2026-06-02T10:00:00Z"
      }
    ],
    "total": 5,
    "page": 1,
    "limit": 20
  }
}
```

---

## Business Rules

- **Session ONLINE** (`capacity = NULL`) tidak pernah penuh → waiting list tidak berlaku.
- **Session HYBRID** — waiting list hanya berlaku untuk slot OFFLINE-nya. Slot ONLINE tidak punya kuota, jadi tidak perlu antrian. Backend selalu menyimpan `attendance_type = OFFLINE` untuk entry waiting list sesi HYBRID.
- User hanya bisa punya satu entry aktif (PENDING atau NOTIFIED) per session pada satu waktu.
- Jika user sudah punya tiket aktif untuk session, `POST /tickets` tetap return 409 `already_registered`.
- Window konfirmasi: **10 menit** (hardcoded; dapat dijadikan konfigurasi per-job di config.json).
- `AdvanceWaitlist` dipanggil setelah: (1) user cancel ticket, (2) admin cancel ticket, (3) cron expiry, (4) user NOTIFIED cancel waitlist.
- Posisi (`position`) dalam response adalah rank antrian aktif: `COUNT(*) WHERE session_id = X AND status IN ('PENDING','NOTIFIED') AND id <= :id`.
- Jika ada race condition saat konfirmasi (kapasitas terisi lebih dulu): entry lama di-EXPIRE, row PENDING baru diinsert di bawah antrian (berdasarkan `id` baru); tidak ada tiket yang dibuat; response 409 `session_full_requeued`.
- Jika window konfirmasi habis (cron): entry lama di-EXPIRE, row PENDING baru diinsert di bawah antrian; `AdvanceWaitlist` dipanggil untuk orang berikutnya.

---

## Claim Seat — Frontend Redirect Flow

Notifikasi WA/email menyertakan link langsung ke halaman konfirmasi di frontend:

```
https://terangjakarta.co.id/waitlist/{waitlist_id}/confirm
```

### Flow lengkap setelah user klik link:

1. **Cek auth state** — jika belum login, frontend redirect ke halaman login dengan query param:
   ```
   /login?redirect=/waitlist/12/confirm
   ```
2. **Setelah login berhasil** — frontend redirect kembali ke `/waitlist/12/confirm`.
3. **Halaman konfirmasi** — frontend call `GET /api/v1/waitlist/:id` untuk menampilkan:
   - Detail session (nama class, tanggal, lokasi)
   - Countdown timer berbasis `expires_at`
   - Tombol **"Klaim Tiket"**
4. **User klik "Klaim Tiket"** — frontend call `POST /api/v1/waitlist/:id/confirm` dengan Bearer token.
5. **Sukses** → redirect ke halaman tiket (`/tiket/:ticket_id`).
6. **Jika `expires_at` sudah lewat saat halaman dibuka** — frontend menampilkan pesan "Waktu konfirmasi sudah habis. Kamu telah masuk kembali ke antrian." tanpa menampilkan tombol klaim (cukup bandingkan `expires_at` dengan waktu sekarang di client).

> **Catatan backend:** Tidak ada endpoint redirect di API. Seluruh redirect logic ada di frontend. `GET /api/v1/waitlist/:id` harus mengembalikan `expires_at` agar frontend bisa menghitung sisa waktu.

---

## Notifikasi

| Trigger | Channel | Template | Gambar? |
|---------|---------|----------|---------|
| User klik "Gabung Waiting List" | WA + Email | `WaitlistJoined` | WA: ❌ teks saja / Email: ✅ cover image |
| User dipromosikan ke NOTIFIED | WA + Email | `WaitlistNotified` | WA: ❌ teks saja / Email: ✅ cover image |
| Konfirmasi berhasil | WA + Email | Template tiket normal | WA: ❌ teks saja / Email: ✅ cover image |
| Window expired, re-queue | Email saja | `WaitlistExpired` | ✅ cover image |

### WaitlistNotified — WhatsApp (text-only, tanpa gambar)

```
✨ *KESEMPATAN HADIR TELAH TERSEDIA*

Selamat [malam/pagi/sore], [Nama Lengkap].

Seat [Session Title] berhasil dialokasikan khusus untuk kamu. Lakukan konfirmasi tiket sebelum batas waktu berakhir agar kursi tidak dialihkan ke peserta berikutnya.

⏰ *Batas Konfirmasi: 10 menit*
_(Sebelum [tanggal expires_at, format: DD Mmm YYYY, HH:MM WIB])_

👉 Konfirmasi tiket kamu di sini:
[https://terangjakarta.co.id/waitlist/{id}/confirm]

──────────────
👤 [Nama Lengkap]
```

> WA tidak menyertakan gambar/attachment — hanya teks. Gunakan `watzap` send_message biasa, bukan send_image.

### WaitlistNotified — Email (HTML)

Template mengikuti desain yang sudah ada:
- Header: logo TERANG JAKARTA + cover image session
- Greeting: "Selamat malam, [Nama]."
- Body: "Kesempatan hadir untukmu telah tersedia! Seat [session] berhasil dialokasikan khusus untuk kamu."
- Card konfirmasi: label **KONFIRMASI TIKET** + countdown `expires_at` (format `MM:SS Menit`) + field Nama Lengkap + WhatsApp
- CTA button: **KONFIRMASI TIKET →** → link ke `terangjakarta.co.id/waitlist/{id}/confirm`
- Footer standard Terang Jakarta

### WaitlistJoined — WhatsApp (text-only, tanpa gambar)

```
📋 *DAFTAR TUNGGU*

Selamat [malam/pagi/sore], [Nama Lengkap].

Kursi [Session Title] saat ini penuh. Kamu telah masuk ke daftar tunggu di posisi ke-[N].

Kami akan memberitahumu segera jika ada kursi yang tersedia.

──────────────
👤 [Nama Lengkap]
```

> WA tidak menyertakan gambar/attachment — hanya teks. Gunakan `watzap` send_message biasa, bukan send_image.

### WaitlistJoined — Email (HTML)

Template mengikuti desain yang sudah ada:
- Subject: "Kamu Masuk Daftar Tunggu — [Session Title]"
- Header: logo TERANG JAKARTA + cover image session
- Greeting: "Selamat [malam/pagi/sore], [Nama]."
- Body: "Kursi [Session Title] saat ini penuh. Kamu telah berhasil masuk ke daftar tunggu."
- Card antrian: label **POSISI ANTRIAN** + nomor posisi besar (ke-**[N]**) + field Nama Lengkap + WhatsApp
- Info: "Kami akan mengirimkan notifikasi jika ada kursi yang tersedia."
- Footer standard Terang Jakarta

### WaitlistExpired — Email saja

- Subject: "Waktu Konfirmasi Habis — Kamu Masuk Kembali ke Antrian"
- Body: informasi bahwa window 10 menit habis, user sudah dikembalikan ke antrian di posisi paling bawah, dan akan dinotifikasi lagi jika kursi tersedia.

---

## Error Cases

| Kondisi | HTTP | Code |
|---------|------|------|
| User sudah punya tiket aktif untuk session | 409 | `already_registered` |
| User sudah ada di waiting list session ini | 409 | `already_in_waitlist` |
| Session ONLINE (tidak ada kapasitas) | 400 | `waitlist_only_for_offline_sessions` |
| Session HYBRID + `attendance_type: ONLINE` | 400 | `waitlist_only_for_offline_sessions` |
| Entry waiting list tidak ditemukan / bukan milik user | 404 | `not_found` |
| Konfirmasi di luar window (expired) | 400 | `confirmation_window_expired` |
| Konfirmasi pada entry bukan status NOTIFIED | 400 | `entry_not_notified` |
| Race condition saat konfirmasi — session sudah penuh kembali | 409 | `session_full_requeued` |
| Hapus entry yang sudah CONFIRMED / EXPIRED / CANCELLED | 400 | `entry_not_cancellable` |

---

## Migrations

```
migrations/20260607000004_waiting_list.up.sql          -- tabel + enum + partial unique index
migrations/20260607000004_waiting_list.down.sql
migrations/20260607000008_waitinglist_attendance_type.up.sql  -- ADD COLUMN attendance_type
migrations/20260607000008_waitinglist_attendance_type.down.sql
```

---

## Files yang Akan Dibuat / Diubah

| File | Perubahan |
|------|-----------|
| `migrations/*_create_waiting_list_table.{up,down}.sql` | Baru — tabel + enum + partial unique index |
| `internal/db/queries/waiting_list.sql` | Baru — queries sqlc |
| `internal/domain/waitinglist/entity.go` | Baru — WaitingListEntry, input/output types |
| `internal/repository/waitinglist/` | Baru — sqlc-backed impl + builder |
| `internal/usecase/waitinglist/` | Baru — Join, Confirm, Cancel, Advance, usecase.go, builder.go |
| `internal/usecase/ticket/register.go` | Tidak berubah — 409 `session_full` tetap dikembalikan |
| `internal/usecase/ticket/cancel.go` | Ubah — setelah decrement panggil `AdvanceWaitlist` |
| `internal/usecase/ticket/admin_cancel.go` | Ubah — sama seperti cancel.go |
| `internal/delivery/http/waitinglist/` | Baru — handler.go + usecase.go (consumer interface) |
| `internal/delivery/http/router.go` | Ubah — daftarkan route waitlist |
| `internal/cron/waitlist_expiry.go` | Baru — `WaitlistExpiryJob` cek NOTIFIED yang expired |
| `internal/app/builder.go` | Ubah — wire repository + usecase + handler + cron job baru |
| `config/config.go` | Ubah — tambah `WaitlistExpiry CronJobConfig` di struct `Crons` |
| `config.json.example` | Ubah — tambah contoh `waitlist_expiry` |
| `pkg/whatsapp/sender.go` | Ubah — tambah template WaitlistNotified, WaitlistExpired |
| `pkg/email/sender.go` | Ubah — tambah template WaitlistNotified, WaitlistExpired |

---

## Bugs

| ID | Ringkasan | Severity | Status | Issues |
|----|-----------|----------|--------|--------|
| BUG-1 | CTA "Join Waitlist" tidak muncul di halaman detail event saat seat penuh | medium | OPEN | [apps#7](https://github.com/TQCDEV/terangjakarta-apps/issues/7), [fe#54](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/54) |
| BUG-2 | Sesi HYBRID ditolak masuk waiting list | high | FIXED | [BE PR#33](https://github.com/TQCDEV/terangjakarta-web-backend/pull/33) |
| BUG-3 | User yang window-nya habis hilang dari antrian (tidak di-requeue) | high | FIXED | [BE PR#33](https://github.com/TQCDEV/terangjakarta-web-backend/pull/33) |
| BUG-4 | Race condition confirm merequeue di posisi lama, bukan di bawah antrian | medium | FIXED | [BE PR#33](https://github.com/TQCDEV/terangjakarta-web-backend/pull/33) |
| BUG-5 | CTA Waiting List tidak muncul di home/landing page saat kuota offline penuh | medium | OPEN | apps#8, fe#56 |

### BUG-1: CTA "Join Waitlist" tidak muncul di halaman detail event — `OPEN`

- **Severity:** medium
- **Reported:** 2026-06-07
- **Resolved:** —
- **Issues:** [apps#7](https://github.com/TQCDEV/terangjakarta-apps/issues/7), [fe#54](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/54)

**Summary:** Di halaman detail event/kelas, ketika seat sudah penuh, CTA untuk masuk ke waitlist tidak ditampilkan. User yang ingin antre tidak punya entry point dari UI — fitur waiting list jadi tidak discoverable. Endpoint waitlist sudah tersedia di backend; ini murni masalah tampilan di frontend.

**Steps to Reproduce:**
1. Buka halaman detail event/kelas yang seat-nya sudah penuh (full).
2. Perhatikan area aksi (tombol daftar/booking).

**Expected:** Muncul CTA "Gabung Waiting List" yang mengarahkan user untuk masuk ke daftar tunggu.
**Actual:** Tidak ada CTA apa pun ke waitlist — tombol daftar hilang/disabled tanpa alternatif.

**Root Cause / Scope:**
- FE: Halaman detail event tidak me-render CTA waitlist saat kondisi seat penuh. Conditional rendering tombol aksi belum menangani state "full" → seharusnya tampilkan "Gabung Waiting List" yang mengarah ke flow waitlist (lihat section [Flows](#flows)).
- BE: Tidak terdampak — endpoint `POST /api/v1/waitlist` sudah ada.

**Progress:**
- 2026-06-07: Issue dibuat (parent apps#7, child fe#54).

---

### BUG-2: Sesi HYBRID ditolak masuk waiting list — `FIXED`

- **Severity:** high
- **Reported:** 2026-06-07
- **Resolved:** 2026-06-07 — BE PR#33

**Summary:** Guard di `join.go` hanya mengizinkan `SessionType == "OFFLINE"`. Sesi HYBRID (yang memiliki slot OFFLINE dengan kuota) selalu ditolak dengan error `waitlist_only_for_offline_sessions`.

**Root Cause:** Kondisi `session.SessionType != "OFFLINE"` terlalu ketat. Sesi HYBRID menggunakan kapasitas OFFLINE-nya — waiting list seharusnya berlaku.

**Fix:** Guard diubah agar menerima `TypeOffline` dan `TypeHybrid`. Ditambahkan pula kolom `attendance_type` di tabel `waiting_list` agar saat konfirmasi tiket dibuat dengan attendance type yang benar (selalu `OFFLINE` untuk entry HYBRID).

---

### BUG-3: User yang window konfirmasinya habis hilang dari antrian — `FIXED`

- **Severity:** high
- **Reported:** 2026-06-07
- **Resolved:** 2026-06-07 — BE PR#33

**Summary:** `ExpireAndAdvance` hanya mengubah status entry ke `EXPIRED` lalu langsung memanggil `Advance`. Tidak ada row PENDING baru yang diinsert. User yang tidak sempat konfirmasi hilang selamanya dari antrian, bertentangan dengan spec.

**Root Cause:** Implementasi `ExpireAndAdvance` tidak mengikuti spec yang menyebutkan "Insert row baru PENDING ... (user kembali ke bawah antrian)".

**Fix:** Setelah expire, `ExpireAndAdvance` memanggil `wlRepo.Join` untuk menginsert row PENDING baru dengan `created_at = NOW()` — menempatkan user di posisi paling bawah antrian. Urutan: expire → requeue → notify expired → advance.

---

### BUG-4: Race condition confirm merequeue di posisi lama, bukan di bawah antrian — `FIXED`

- **Severity:** medium
- **Reported:** 2026-06-07
- **Resolved:** 2026-06-07 — BE PR#33

**Summary:** CTE `ConfirmWaitlistEntryAtomic` pada path race condition (session penuh saat konfirmasi) melakukan `UPDATE waiting_list SET status = 'PENDING'` pada row yang sama — mempertahankan `id` lama. Karena ordering antrian berdasarkan `id ASC`, user tetap di posisi lama mereka, bukan di bawah antrian.

**Root Cause:** In-place UPDATE ke PENDING tidak mengubah posisi row di antrian.

**Fix:** CTE `requeue` diganti menjadi dua langkah: (1) UPDATE row lama ke `EXPIRED` (`requeue_expire`), (2) INSERT row PENDING baru dengan `created_at = NOW()` (`requeue`) — sehingga user mendapat `id` baru dan berada di posisi paling bawah antrian.

---

### BUG-5: CTA Waiting List tidak muncul di home/landing page — `OPEN`

- **Severity:** medium
- **Reported:** 2026-06-07
- **Resolved:** —
- **Issues:** [apps#8](https://github.com/TQCDEV/terangjakarta-apps/issues/8), [fe#56](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/56)

**Summary:** Di home/landing page yang menampilkan daftar/card session, ketika kuota OFFLINE sebuah session sudah penuh (`registered_count >= capacity`), CTA/badge untuk masuk ke waiting list tidak ditampilkan pada card session tersebut. User tidak punya entry point ke fitur waiting list dari halaman utama. Berbeda dari [BUG-1](#bug-1-cta-join-waitlist-tidak-muncul-di-halaman-detail-event--open) yang terjadi di halaman detail event. Endpoint waitlist sudah tersedia di backend; ini murni masalah tampilan di frontend.

**Steps to Reproduce:**
1. Buka home/landing page yang menampilkan card session.
2. Cari session yang kuota OFFLINE-nya sudah penuh.
3. Perhatikan area aksi pada card session tersebut.

**Expected:** Card session yang penuh menampilkan CTA/badge "Gabung Waiting List" yang mengarahkan user ke flow waiting list.
**Actual:** Tidak ada CTA/badge waitlist apa pun — tombol daftar hilang/disabled tanpa alternatif.

**Root Cause / Scope:**
- FE: Card session di home/landing page tidak me-render CTA/badge waitlist saat kondisi kuota OFFLINE penuh. Conditional rendering tombol aksi pada card belum menangani state "full" untuk session OFFLINE/HYBRID. Session ONLINE (`capacity = NULL`) tidak pernah penuh → tidak perlu CTA (lihat [Business Rules](#business-rules)).
- BE: Tidak terdampak — endpoint `POST /api/v1/waitlist` sudah ada dan data session sudah tersedia di response listing.

**Progress:**
- 2026-06-07: Issue dibuat (parent apps#8, child fe#56).
