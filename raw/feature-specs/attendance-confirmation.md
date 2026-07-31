# Feature: Konfirmasi Kehadiran

## 1. Overview

Sebelum acara berlangsung, peserta wajib mengkonfirmasi kehadiran mereka melalui halaman konfirmasi di web. Jika tidak dikonfirmasi sampai H-2 jam, tiket otomatis hangus.

**Timeline:**
```
H-6 jam: blast notifikasi dikirim + tombol konfirmasi aktif
   │
   │  ← window konfirmasi (4 jam) →
   │
H-2 jam: tiket hangus jika belum konfirmasi (cron berjalan)
   │
H-0: acara dimulai
```

---

## 2. Data Model

### Kolom baru di `tickets`

| Kolom | Type | Notes |
|-------|------|-------|
| `attendance_confirmed_at` | TIMESTAMPTZ | nullable — diisi saat user klik konfirmasi; `NULL` jika belum konfirmasi |

Tidak ada status baru — tiket yang tidak dikonfirmasi pada H-2 berubah menjadi `CANCELLED`.

### Catatan registered_count

Tiket yang hangus di H-2 karena tidak konfirmasi **mendekrement** `sessions.registered_count` dan **memicu** waiting list advancement — kursi dilepas dan ditawarkan ke antrian berikutnya dengan window **10 menit** (mengikuti mekanisme waiting list yang sudah ada).

---

## 3. Config

```json
"attendance_confirmation": {
  "opens_before": "6h",
  "deadline_before": "2h"
},
"crons": {
  "attendance_blast": {
    "enabled": false,
    "schedule": "*/5 * * * *"
  },
  "attendance_expiry": {
    "enabled": false,
    "schedule": "*/5 * * * *"
  }
}
```

| Key | Default | Keterangan |
|-----|---------|------------|
| `attendance_confirmation.opens_before` | `"6h"` | Durasi sebelum acara mulai: window terbuka + blast notif dikirim (Go duration string) |
| `attendance_confirmation.deadline_before` | `"2h"` | Durasi sebelum acara mulai: tiket hangus jika belum konfirmasi (Go duration string) |
| `crons.attendance_blast.enabled` | `false` | Aktifkan cron blast notifikasi H-6 |
| `crons.attendance_blast.schedule` | `"*/5 * * * *"` | Cron schedule untuk blast |
| `crons.attendance_expiry.enabled` | `false` | Aktifkan cron expiry tiket tidak terkonfirmasi H-2 |
| `crons.attendance_expiry.schedule` | `"*/5 * * * *"` | Cron schedule untuk expiry |

Nilai `opens_before` dan `deadline_before` juga menentukan nilai `confirm_opens_at` dan `confirm_deadline_at` yang dikembalikan di response tiket — sehingga frontend tidak perlu hardcode durasi ini.

---

## 4. Endpoint Konfirmasi

### POST /api/v1/tickets/:id/confirm-attendance
**Auth:** Bearer JWT (USER — pemilik tiket)

Mencatat konfirmasi kehadiran. Hanya bisa dipanggil dalam window H-6 sampai H-2.

**Error cases:**

| Kondisi | HTTP | Code |
|---------|------|------|
| Tiket bukan milik user | 403 | `forbidden` |
| Tiket bukan status `CONFIRMED` | 400 | `bad_request` |
| Terlalu awal (> H-6 dari `session.starts_at`) | 422 | `confirmation_not_open_yet` |
| Terlalu terlambat (< H-2 dari `session.starts_at`) | 422 | `confirmation_deadline_passed` |
| Sudah pernah konfirmasi | 200 | (idempotent, return data tiket) |

**Response 200:**
```json
{
  "message": "Kehadiran dikonfirmasi",
  "data": {}
}
```

### GET /api/v1/tickets/:id — field tambahan untuk tiket OFFLINE

Response tiket sekarang menyertakan tiga field tambahan yang hanya muncul untuk tiket dengan `attendance_type = OFFLINE`:

| Field | Type | Keterangan |
|-------|------|------------|
| `attendance_confirmed_at` | string (ISO 8601) \| null | Waktu user mengkonfirmasi kehadiran; `null` jika belum |
| `confirm_opens_at` | string (ISO 8601) | Waktu window konfirmasi dibuka (`starts_at - opens_before`) |
| `confirm_deadline_at` | string (ISO 8601) | Waktu window konfirmasi ditutup (`starts_at - deadline_before`) |

Frontend **wajib** membaca `confirm_opens_at` dan `confirm_deadline_at` dari response ini — bukan hardcode durasi H-6/H-2 — agar otomatis mengikuti konfigurasi backend.

---

## 5. Halaman Konfirmasi (Frontend)

### URL

Dapat diakses dari halaman tiket detail: `/my/tickets/:id` → tombol/link ke halaman konfirmasi.

Atau langsung via deep link dari notifikasi: `/my/tickets/:id/confirm`.

### State tombol berdasarkan waktu

| Kondisi | Tampilan tombol |
|---------|----------------|
| > H-6 (belum waktunya) | Disabled, label: "Konfirmasi dibuka H-6 sebelum acara" |
| H-6 s/d H-2 (window aktif) | Aktif, label: "Konfirmasi Kehadiranku" |
| < H-2 (deadline lewat) | Disabled, label: "Waktu konfirmasi telah berakhir" |
| Sudah konfirmasi | Disabled/success, label: "Kehadiran Terkonfirmasi ✓" + timestamp |

### UI Detail

- Tampilkan countdown menuju pembukaan window (jika belum H-6): "Konfirmasi dibuka dalam 5j 23m"
- Tampilkan countdown menuju deadline (jika sedang dalam window): "Konfirmasi sebelum 2j 00m lagi"
- Setelah klik konfirmasi: tampilkan state sukses permanen
- Warna tombol countdown deadline: **oranye** saat > 30 menit, **merah** saat ≤ 30 menit

### Pengecekan waktu

Waktu window dihitung dari `confirm_opens_at` dan `confirm_deadline_at` yang dikembalikan API di response tiket — bukan dari jam lokal device dan bukan hardcode durasi H-6/H-2. Ini memastikan UI selalu sinkron dengan konfigurasi backend.

---

## 6. Blast Notifikasi (H-6)

Dikirim otomatis oleh cron saat `session.starts_at - 6 jam` tercapai ke semua tiket `CONFIRMED` milik session tersebut.

**Cron:** berjalan setiap 5 menit, mencari session dengan `starts_at` dalam window `[NOW(), NOW() + 5 menit]` yang belum dikirim blast konfirmasi.

### Flag pengiriman

Tambah kolom ke `sessions`:

| Kolom | Type | Notes |
|-------|------|-------|
| `confirmation_blast_sent_at` | TIMESTAMPTZ | nullable — diisi setelah blast dikirim; mencegah pengiriman duplikat |

### Template notifikasi

**WhatsApp:**
```
Hai [nama]! Acara [judul sesi] dimulai 6 jam lagi.

Konfirmasi kehadiranmu sekarang sebelum H-2 jam agar tiketmu tetap aktif:
[link konfirmasi]

Jika tidak dikonfirmasi, tiket akan otomatis hangus.
```

**Email subject:** "Konfirmasi kehadiranmu untuk [judul sesi]"

Notifikasi WA di-skip jika user tidak punya nomor HP. Email tetap terkirim.

---

## 7. Cron: Expiry Tiket Tidak Terkonfirmasi (H-2)

Berjalan setiap 5 menit. Dalam satu run:

1. Query tiket yang harus diexpire:
   ```sql
   SELECT t.id, t.user_id, t.session_id
   FROM tickets t
   JOIN sessions s ON s.id = t.session_id
   WHERE t.status = 'CONFIRMED'
     AND t.attendance_confirmed_at IS NULL
     AND s.starts_at <= NOW() + INTERVAL '2 hours'
     AND s.starts_at > NOW()           -- session belum mulai
     AND t.deleted_at IS NULL
   ```

2. Set `tickets.status = 'CANCELLED'`, `cancelled_at = NOW()` untuk setiap tiket

3. Kirim notifikasi hangus ke user (goroutine, fire-and-forget)

4. Decrement `sessions.registered_count`

5. Panggil `AdvanceWaitlist(session_id)` — jika ada antrian, user pertama di waiting list dinotifikasi dengan window 10 menit untuk klaim kursi; jika tidak ada antrian, kursi tetap kosong; mekanisme selanjutnya identik dengan pembatalan tiket biasa

### Template notifikasi hangus

**WhatsApp/Email:** "Tiketmu untuk [judul sesi] hangus karena tidak dikonfirmasi sebelum H-2 jam. Sampai jumpa di acara berikutnya!"

---

## 8. Edge Cases

| Kasus | Penanganan |
|-------|-----------|
| User konfirmasi tepat saat cron berjalan | DB transaction — `UPDATE WHERE attendance_confirmed_at IS NULL AND status = 'CONFIRMED'` memastikan hanya satu operasi yang berhasil |
| User buka halaman konfirmasi setelah deadline (H-2) | Tampilkan "Waktu konfirmasi telah berakhir"; tiket mungkin sudah hangus — re-fetch status |
| Session ditunda (starts_at diubah) | Window konfirmasi dan deadline otomatis ikut geser karena dihitung dari `starts_at` |
| Session dibatalkan admin | Tiket sudah CANCELLED — tidak ada aksi cron diperlukan |
| AdvanceWaitlist dipanggil di H-2, window 10 menit melewati jam mulai acara | Tetap 10 menit — setelah acara mulai, tidak ada registrasi atau waiting list baru yang masuk, sehingga mekanisme berhenti secara alami |
| Tiket WAITING_PAYMENT saat H-6 | Tidak termasuk blast — hanya tiket `CONFIRMED` yang dikirimi notif |
| User sudah konfirmasi lalu tiket di-cancel admin | Tetap CANCELLED; `attendance_confirmed_at` diabaikan |
| Blast sudah terkirim tapi starts_at diubah mundur | `confirmation_blast_sent_at` sudah diisi — tidak ada blast kedua |
| Session ONLINE vs OFFLINE | Hanya berlaku untuk tiket OFFLINE — tiket ONLINE tidak memerlukan konfirmasi dan endpoint menolak dengan `confirmation_not_required_for_online` |

---

## 9. Acceptance Criteria

**Notifikasi Registrasi (OFFLINE only):**
- [ ] Notifikasi WA v2 tiket OFFLINE menyertakan pengingat: wajib konfirmasi kehadiran H-6 sebelum acara, tiket hangus otomatis di H-2
- [ ] Notifikasi email v2 tiket OFFLINE menyertakan pengingat yang sama

**Backend:**
- [x] Kolom `attendance_confirmed_at` ditambah ke tabel `tickets`
- [x] Kolom `confirmation_blast_sent_at` ditambah ke tabel `sessions`
- [x] `POST /tickets/:id/confirm-attendance` berfungsi dan idempotent
- [x] Endpoint menolak konfirmasi untuk tiket ONLINE dengan `confirmation_not_required_for_online`
- [x] Endpoint menolak konfirmasi sebelum window buka dengan `confirmation_not_open_yet`
- [x] Endpoint menolak konfirmasi setelah deadline dengan `confirmation_deadline_passed`
- [x] Cron blast notif berjalan di H-6 dan set `confirmation_blast_sent_at`
- [x] Blast tidak terkirim duplikat (cek `confirmation_blast_sent_at IS NULL`)
- [x] Cron expiry berjalan dan cancel tiket yang belum konfirmasi di H-2
- [x] Tiket hangus di H-2 decrement `registered_count`
- [x] Tiket hangus di H-2 memanggil `AdvanceWaitlist(session_id)`
- [x] Notifikasi hangus terkirim ke user setelah cron expiry
- [x] Window konfirmasi (`opens_before`, `deadline_before`) dapat dikonfigurasi via `config.json`
- [x] `GET /tickets/:id` menyertakan `attendance_confirmed_at`, `confirm_opens_at`, `confirm_deadline_at` untuk tiket OFFLINE

**Frontend:**
- [x] Halaman `/my/tickets/:id/confirm` bisa diakses via link dari tiket detail
- [x] Tombol disabled sebelum window buka dengan pesan waktu pembukaan
- [x] Countdown menuju deadline ditampilkan saat dalam window
- [x] Countdown berubah warna merah saat ≤ 30 menit menuju deadline
- [x] Tombol aktif dalam window konfirmasi
- [x] Setelah klik konfirmasi: tampil state sukses permanen
- [x] Setelah deadline: tampil pesan "Waktu konfirmasi telah berakhir"
- [ ] Frontend membaca `confirm_opens_at` dan `confirm_deadline_at` dari API — bukan hardcode H-6/H-2
