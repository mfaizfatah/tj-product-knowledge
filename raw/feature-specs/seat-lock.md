# Feature: Seat Lock (WAITING_PAYMENT Expiry)

## 1. Overview

Ketika user mendaftar ke session berbayar, kursinya **dikunci** selama 30 menit (configurable). Untuk tiket TICKET type, **konfirmasi terjadi otomatis** saat user upload bukti transfer — tidak ada review admin. Jika bukti tidak di-upload dalam window tersebut, tiket otomatis hangus, kursi dilepas, dan waiting list di-advance jika ada.

Referensi terkait:
- [ticketing.md](ticketing.md) — status `WAITING_PAYMENT`, kolom `expires_at`
- [payment.md](payment.md) — status `EXPIRED` pada payment

---

## 2. Data Model

### Kolom baru di `tickets`

| Kolom | Type | Notes |
|-------|------|-------|
| `expires_at` | TIMESTAMPTZ | nullable — diisi saat tiket dibuat dengan status `WAITING_PAYMENT`; `NULL` untuk tiket `CONFIRMED` atau `CANCELLED` |

`expires_at = created_at + seat_lock.duration_minutes` dari config.

### Payment status baru

Tambah nilai `EXPIRED` ke enum `payment_status`:

```sql
ALTER TYPE payment_status ADD VALUE 'EXPIRED';
```

---

## 3. Config

```json
"seat_lock": {
  "duration_minutes": 30,
  "cron_schedule": "* * * * *"
}
```

| Key | Default | Keterangan |
|-----|---------|------------|
| `duration_minutes` | `30` | Berapa menit kursi dikunci sejak tiket WAITING_PAYMENT dibuat |
| `cron_schedule` | `"* * * * *"` | Jadwal cron expiry (format cron expression) |

Perubahan `duration_minutes` hanya berlaku untuk tiket baru. Tiket yang sudah ada menggunakan `expires_at` yang tersimpan di DB.

---

## 4. Flow Lengkap

```
User register sesi berbayar
  → ticket.status = WAITING_PAYMENT
  → ticket.expires_at = NOW() + duration_minutes
  → payment.status = PENDING

━━━━ Skenario A — Upload bukti dalam window ━━━━ (happy path)
  User PATCH /payments/:id/proof (sebelum expires_at)
  → payment.status = CONFIRMED  ← auto-confirm, tanpa review admin
  → ticket.status = CONFIRMED
  → ticket.expires_at = NULL (cleared)
  → Notifikasi konfirmasi ke user

━━━━ Skenario B — Tidak upload, cron berjalan ━━━━
  Cron menemukan WAITING_PAYMENT dengan expires_at < NOW()
  → ticket.status = CANCELLED, cancelled_at = NOW()
  → payment.status = EXPIRED
  → sessions.registered_count -= 1 (kursi dilepas, OFFLINE only)
  → Notifikasi hangus ke user (email)
  → AdvanceWaitlist(session_id) sekali per session jika ada antrian (deduplicated)
```

---

## 5. Cron Job: `ticket_expire`

Berjalan sesuai `seat_lock.cron_schedule`. Dalam satu run:

1. Query semua tiket yang harus diexpire:
   ```sql
   SELECT id, session_id, payment_id, user_id
   FROM tickets
   WHERE status = 'WAITING_PAYMENT'
     AND expires_at < NOW()
     AND deleted_at IS NULL
   ```

2. Untuk setiap tiket — atomic DB transaction:
   - `tickets.status = CANCELLED`, `cancelled_at = NOW()`
   - `payments.status = EXPIRED` (via `payment_id`)
   - `sessions.registered_count -= 1`

3. Kirim notifikasi email ke user (goroutine, fire-and-forget, per tiket)

4. Untuk tiket OFFLINE: panggil `Advance(session_id)` dari waitinglist usecase — **deduplicated per session** dalam satu cron run. Jika tiga tiket OFFLINE session yang sama expire bersamaan, `Advance` hanya dipanggil sekali untuk session tersebut.

---

## 6. Payment Status Machine (Updated)

```
PENDING ──→ CONFIRMED  (user submit proof — auto-confirm untuk TICKET type)
PENDING ──→ EXPIRED    (cron: expires_at terlewat, tidak ada proof yang diupload)
```

- `EXPIRED` hanya terjadi via cron (bukan via admin action)
- Payment `EXPIRED` tidak bisa di-confirm atau di-reject

---

## 7. Notifikasi ke User (Saat Hangus oleh Cron)

**Email subject:** "Tiketmu untuk [nama sesi] telah hangus"

**Email body:** "Pembayaran tidak kami terima dalam [duration_minutes] menit. Tiketmu otomatis dibatalkan dan kursi sudah dilepas. Kamu bisa daftar ulang jika masih tersedia."

**WhatsApp:** Template teks ringkas dengan isi yang sama. Di-skip jika user tidak punya nomor HP.

---

## 8. Frontend — Countdown Timer

### Data dari API

`GET /api/v1/tickets/:id` dan list tiket mengembalikan `expires_at` selama status `WAITING_PAYMENT`:

```json
{
  "status": "WAITING_PAYMENT",
  "expires_at": "2026-06-04T15:30:00Z",
  ...
}
```

`expires_at = null` untuk tiket selain `WAITING_PAYMENT`.

### Halaman Ticket Detail (`/my/tickets/:id`)

Banner countdown ditampilkan di atas konten tiket:

```
┌──────────────────────────────────────────────────────┐
│ ⏱  Selesaikan pembayaran dalam  23:47               │
│    Tiket akan hangus otomatis jika melewati batas    │
│    [Lihat Detail Pembayaran]                         │
└──────────────────────────────────────────────────────┘
```

- Timer menghitung mundur real-time (`expires_at - NOW()`), update tiap detik
- Format: `MM:SS` jika < 1 jam; `HH:MM:SS` jika ≥ 1 jam
- Warna banner: **warning (kuning/oranye)** saat > 5 menit; **merah** saat ≤ 5 menit
- Tombol "Lihat Detail Pembayaran" → scroll ke section pembayaran

**Saat timer mencapai 0 (client-side):**
- Ganti banner: "Tiketmu telah hangus. Silakan daftar ulang jika kursi masih tersedia."
- Disable tombol/action pembayaran
- Re-fetch status tiket dari server untuk konfirmasi

**Saat halaman dibuka dan tiket sudah CANCELLED (server):**
- Tampilkan status `CANCELLED` seperti biasa — tidak ada state khusus

### Halaman Ticket List (`/my/tickets`)

Tiket `WAITING_PAYMENT` menampilkan:
- Badge: `Menunggu Pembayaran`
- Sub-teks: `Sisa 23 menit` (update tiap menit — tidak per detik, untuk performa)

### Countdown Timer Rules

| Kondisi | Perilaku |
|---------|---------|
| `expires_at` belum terlewat saat halaman dibuka | Mulai countdown dari `expires_at - NOW()` |
| `expires_at` sudah terlewat saat halaman dibuka | Langsung tampil state hangus + re-fetch status |
| Re-fetch gagal saat countdown habis | Tampilkan loading + retry; jika tetap gagal → "Periksa koneksimu" (jangan ubah status lokal) |
| User buka ulang tab setelah lama | Hitung ulang dari `expires_at` (server) — akurat meski ada clock drift |

Countdown dihitung dari `expires_at` server, **bukan** dari durasi lokal (`duration_minutes`).

---

## 9. Edge Cases

| Kasus | Penanganan |
|-------|-----------|
| User submit proof tepat saat cron berjalan | DB transaction — salah satu menang; status check (`WAITING_PAYMENT`) memastikan hanya satu yang berhasil |
| User daftar ulang setelah tiket hangus | Diperbolehkan — `uq_active_ticket` hanya blokir non-CANCELLED; bisa register ulang jika ada kursi |
| Session penuh saat seat dilepas | Seat dilepas saja; waiting list yang handle promosi |
| Beberapa tiket OFFLINE expire sekaligus di sesi yang sama | `Advance()` dipanggil sekali per session dalam satu cron run — map deduplication di `TicketExpireJob` |
| User tidak punya nomor WA | Notif WA di-skip, email tetap terkirim |
| Session di-cancel saat ada WAITING_PAYMENT tickets | Semua tiket WAITING_PAYMENT di sesi tersebut ikut di-cancel; seat count tidak relevan lagi |
| Config `duration_minutes` diubah | Hanya berlaku untuk tiket baru; tiket lama pakai `expires_at` yang sudah tersimpan |

---

## 10. Acceptance Criteria

**Backend:**
- [ ] Tiket `WAITING_PAYMENT` punya `expires_at = created_at + duration_minutes`
- [ ] Tiket `CONFIRMED` punya `expires_at = NULL`
- [ ] Cron `ticket_expire` berjalan sesuai `cron_schedule`
- [ ] Cron mengexpire tiket dengan `expires_at < NOW()` secara atomic
- [ ] Seat dilepas (`registered_count` turun) saat tiket hangus oleh cron
- [ ] `payment.status = EXPIRED` saat diexpire cron
- [x] Waiting list di-advance jika ada antrian (per session, deduplicated)
- [ ] User mendapat notifikasi email saat tiket hangus oleh cron
- [ ] `duration_minutes` bisa diubah dari config tanpa deploy ulang logic

**Frontend:**
- [ ] API tiket mengembalikan `expires_at` saat status `WAITING_PAYMENT`, `null` otherwise
- [ ] Banner countdown tampil di halaman tiket detail untuk `WAITING_PAYMENT`
- [ ] Timer dihitung dari `expires_at` server (bukan durasi lokal)
- [ ] Banner berubah merah saat ≤ 5 menit tersisa
- [ ] Saat timer habis → re-fetch status dari server
- [ ] Ticket list menampilkan badge + sisa waktu singkat untuk `WAITING_PAYMENT`
- [ ] Countdown resume dengan benar setelah page reload (dari `expires_at`, bukan dari awal)
- [ ] Re-fetch gagal → tampilkan loading/retry, tidak langsung ubah status lokal
