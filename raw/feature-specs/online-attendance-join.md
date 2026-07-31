# Feature: Online Attendance via Join Link

## 1. Overview

Peserta ONLINE melihat tombol **"Gabung Sesi"** di halaman tiket mereka saat `zoom_url` sudah diisi oleh admin. Satu klik: kehadiran tercatat → browser membuka Zoom di tab baru.

Fitur ini menggantikan alur manual admin untuk sesi ONLINE dan melengkapi alur QR Scan untuk sesi OFFLINE. Lihat [attendance.md](attendance.md) untuk gambaran lengkap sistem kehadiran.

| Session/Ticket Type | Mekanisme Kehadiran |
|---|---|
| `OFFLINE` | Admin scan QR peserta → `method = QR_SCAN` |
| `ONLINE` | Peserta klik tombol Join → `method = LINK_CLICK` |
| `HYBRID`, ticket `OFFLINE` | Admin scan QR peserta |
| `HYBRID`, ticket `ONLINE` | Peserta klik tombol Join |

**Multi-device:** Tombol tetap aktif meskipun sudah pernah join. Backend idempotent — klik dari device kedua tidak membuat record ganda, tapi Zoom tetap terbuka.

---

## 2. Data Model Changes

### Enum Alteration

```sql
-- 20260606000001_add_link_click_attendance_method.up.sql
ALTER TYPE attendance_method ADD VALUE 'LINK_CLICK';

-- 20260606000001_add_link_click_attendance_method.down.sql
-- Postgres tidak mendukung DROP ENUM VALUE; no-op.
```

Tidak ada perubahan kolom. Field `recorded_by` pada record `LINK_CLICK` diisi dengan user ID peserta (bukan admin).

| `method` | Siapa yang mencatat | `recorded_by` |
|---|---|---|
| `QR_SCAN` | Admin | Admin user ID |
| `MANUAL` | Admin | Admin user ID |
| `LINK_CLICK` | Peserta sendiri | User ID peserta |

---

## 3. Flow: Peserta Join Sesi Online

### End-to-End Flow

```
1. Admin mengisi zoom_url pada sesi via halaman admin
   → sessions.zoom_url terisi

2. Peserta buka halaman tiket mereka di web terangjakarta
   → GET /api/v1/tickets/:id sudah mengembalikan zoom_url untuk tiket ONLINE
   → Frontend render tombol "Gabung Sesi" karena zoom_url tersedia

3. Peserta klik tombol "Gabung Sesi"
   → Browser langsung membuka zoom_url di tab baru
   → Frontend POST /api/v1/tickets/:id/join (Bearer token dari cookie)

4. Backend memvalidasi:
   a. ticket.user_id == user dari JWT                          → 403 jika bukan pemilik
   b. ticket.status == CONFIRMED                               → 422 jika CANCELLED/WAITING_PAYMENT
   c. ticket.attendance_type == ONLINE                         → 422 jika OFFLINE
   d. session.status ∉ {CANCELLED, COMPLETED}                 → 422 jika sesi sudah selesai
   e. now >= session.starts_at − JOIN_WINDOW_DURATION          → 422 jika terlalu awal
   f. now <= session.ends_at                                   → 422 jika sesi sudah berakhir

5. Insert kehadiran (idempotent):
   → Jika belum ada record: INSERT attendances (method=LINK_CLICK, attended_at=NOW())
   → Jika sudah ada: no-op, return 200 (tidak 409)

6. Response 200 — frontend tidak perlu melakukan apa-apa lagi
   (Zoom sudah terbuka di step 3 sebelum menunggu response API)
```

### Catatan Urutan `window.open` vs API Call

Zoom dibuka **sebelum** menunggu response API untuk menghindari browser memblokir
popup karena tidak dipicu langsung dari event user. API call bersifat fire-and-forget.
Jika API gagal, Zoom tetap terbuka — kehadiran bisa dicatat manual oleh admin jika diperlukan.

---

## 4. Endpoint

### Join Sesi Online (User)
**`POST /api/v1/tickets/:id/join`** — Auth: Bearer (USER)

```json
// Request: no body

// Response 200
{
  "message": "Selamat bergabung!",
  "data": {}
}
```

---

## 5. Business Rules

| Rule | Detail |
|------|--------|
| Hanya pemilik tiket | `user_id` dari JWT harus match `ticket.user_id` → 403 |
| Hanya tiket CONFIRMED | CANCELLED / WAITING_PAYMENT → 422 |
| Hanya `attendance_type` ONLINE | ticket OFFLINE → 422 |
| Sesi tidak CANCELLED/COMPLETED | session harus UPCOMING atau ONGOING → 422 |
| Window join | Hanya bisa join jika `now >= session.starts_at − JOIN_WINDOW_DURATION`; jika terlalu awal → 422 |
| Batas akhir join | `now <= session.ends_at`; jika sesi sudah berakhir → 422 `session_ended` (berlaku meski status masih ONGOING karena cron belum jalan) |
| `JOIN_WINDOW_DURATION` | Env var, default `1h`. Dibaca saat startup dan di-inject ke usecase via builder. |
| Idempotent | Klik berulang tetap 200; tidak insert record ganda. Berlaku juga jika attendance sudah ada dengan method lain (MANUAL/QR_SCAN) — skip insert, return 200. Query pakai `ON CONFLICT (ticket_id) DO NOTHING`. |
| Unique constraint | `attendances` table wajib punya unique constraint pada `ticket_id`. |
| `recorded_by` | String dari user ID si peserta, bukan admin |
| Zoom dibuka di sisi client | Backend tidak mengembalikan zoom_url; sudah ada di ticket response |

---

## 6. Frontend Changes

### `src/app/(member)/my/tickets/[ticketId]/page.tsx`

Ganti blok render ONLINE saat ini (yang menampilkan pesan statis "link zoom akan dikirimkan via WhatsApp") dengan logika tiga-state:

```
Jika ticket.zoom_url belum tersedia:
  → Tampilkan pesan lama "Link zoom akan dikirimkan melalui WhatsApp dari Mintje"

Jika ticket.zoom_url tersedia DAN now < session.starts_at − JOIN_WINDOW_DURATION:
  → Tampilkan tombol "Gabung Sesi" tapi disabled
  → Tooltip / teks kecil: "Tersedia 1 jam sebelum sesi dimulai"
  → onClick tidak melakukan apa-apa

Jika ticket.zoom_url tersedia DAN now >= session.starts_at − JOIN_WINDOW_DURATION:
  → Tampilkan tombol "Gabung Sesi" aktif
  → onClick: window.open(zoom_url, "_blank") → POST /tickets/:id/join (fire-and-forget)
  → Tombol tidak berubah state permanent setelah join
```

**Data yang dipakai:** `session_starts_at` sudah ada di ticket response — frontend tinggal pakai field itu untuk menghitung apakah window sudah terbuka. Tidak ada field baru yang diperlukan.

**Catatan:** Durasi window (`1h`) di-hardcode di frontend sebagai display hint saja — ground truth tetap backend. Jika API mengembalikan `join_window_not_open`, tidak perlu error toast (silent fail), karena kondisi ini hanya mungkin terjadi jika clock client meleset jauh.

### `src/lib/tj-api/tickets.ts`

```typescript
export async function joinSession(ticketId: number): Promise<ApiResult<object>> {
  return post<object>(`/tickets/${ticketId}/join`);
}
```

---

## 7. Perubahan Notifikasi (Template v2 Only)

Karena peserta kini join melalui halaman tiket, notifikasi registrasi **tidak lagi mengirim Zoom link secara langsung**. Perubahan ini hanya berlaku untuk `templateVersion = "v2"`.

### WhatsApp (`pkg/whatsapp/sender.go` — `onlineRegisteredMsg`)

| Kondisi | Sebelum | Sesudah |
|---------|---------|---------|
| `zoom_url` sudah diisi | Kirim raw Zoom link | Dihapus |
| `zoom_url` belum diisi | "Link Zoom akan dikirimkan H-1 acara." | Dihapus |
| Ticket page link | "🎟 Lihat tiket digital Anda: ..." | "🎟 Buka tiket & gabung sesi: ..." |

### Email (`pkg/email/template_v2.go` — `buildV2Online` / `buildCTAButtons`)

| Sebelum | Sesudah |
|---------|---------|
| CTA button kanan: "Bergabung via Zoom" → `zoom_url` | CTA button kanan: "Lihat Tiket" → `ticket_page_url` |
| Reminder text: "Link Zoom aktif 15 menit sebelum acara dimulai." | "Bergabunglah melalui tombol Gabung Sesi di halaman tiket Anda." |
| Icon 3: "💡 Cek Koneksi" | Tetap |

### File yang Perlu Diubah

```
config/config.go                              — tambah Email.TicketPageBaseURL
pkg/email/sender.go                           — tambah ticketPageBase field + ticketPageURL(); update TicketOnlineRegistered & BuildTicketEmail signature (tambah ticketID int64)
pkg/email/template_v2.go                      — buildV2Online: ganti param zoomURL → ticketPageURL; buildCTAButtons: ganti label & URL
pkg/whatsapp/sender.go                        — onlineRegisteredMsg v2: hapus zoom block, update label ticket page
internal/usecase/ticket/notify.go             — pass tw.ID ke emailSender.TicketOnlineRegistered
internal/app/builder.go                       — pass cfg.Email.TicketPageBaseURL ke semua email.NewSender
script/resend_ticket/main.go                  — update email.NewSender & BuildTicketEmail call
```

> **Catatan:** `ZoomLinkBroadcast` (broadcast H-1) tidak diubah — fitur broadcast itu akan di-deprecate terpisah setelah "Gabung Sesi" live. Untuk sementara biarkan jalan seperti biasa.

---

## 8. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 401 | `unauthorized` | Tidak ada Bearer token |
| 403 | `forbidden` | Tiket bukan milik user yang login |
| 404 | `ticket_not_found` | ID tiket tidak ada |
| 422 | `ticket_cancelled` | `ticket.status = CANCELLED` |
| 422 | `ticket_not_confirmed` | `ticket.status = WAITING_PAYMENT` |
| 422 | `invalid_attendance_type` | `ticket.attendance_type = OFFLINE` |
| 422 | `session_not_joinable` | `session.status` = CANCELLED atau COMPLETED |
| 422 | `join_window_not_open` | Terlalu awal — sebelum `starts_at − JOIN_WINDOW_DURATION` |
| 422 | `session_ended` | `now > session.ends_at` — sesi sudah berakhir meski status belum COMPLETED |

---

## 8. Acceptance Criteria

**Backend:**
- [ ] `POST /tickets/:id/join` dengan tiket ONLINE valid dalam window → 200, attendance tercatat (`method = LINK_CLICK`)
- [ ] Klik berulang (attendance sudah ada) → tetap 200, tidak ada record ganda
- [ ] Tiket CANCELLED → 422
- [ ] Tiket `attendance_type = OFFLINE` → 422
- [ ] Sesi COMPLETED atau CANCELLED → 422
- [ ] Join sebelum `starts_at − JOIN_WINDOW_DURATION` → 422 `join_window_not_open`
- [ ] Join tepat di batas window (starts_at − JOIN_WINDOW_DURATION) → 200
- [ ] Join setelah `ends_at` → 422 `session_ended` (meski status masih ONGOING)
- [ ] `JOIN_WINDOW_DURATION=2h` menggeser window sesuai — configurable via env var
- [ ] Attendance sudah ada (method MANUAL/QR_SCAN) → tetap 200, tidak insert record baru
- [ ] User lain mencoba join tiket user A → 403
- [ ] `GET /admin/sessions/:id/attendance` menampilkan record dengan `method = LINK_CLICK`
- [ ] `GET /tickets/:id/attendance` menunjukkan `attended: true` setelah join

**Notifikasi (template v2):**
- [ ] WA registrasi tidak lagi memuat raw Zoom link (baik saat zoom_url sudah diisi maupun belum)
- [ ] WA registrasi memuat link ke halaman tiket dengan label "Buka tiket & gabung sesi"
- [ ] Email registrasi CTA button kanan mengarah ke halaman tiket ("Lihat Tiket"), bukan Zoom URL
- [ ] Email registrasi reminder text tidak lagi menyebut "Link Zoom aktif 15 menit sebelum acara"

**Frontend:**
- [ ] Ketika `ticket.zoom_url` null: tampil pesan lama, tidak ada tombol
- [ ] Ketika `ticket.zoom_url` tersedia tapi masih terlalu awal: tombol "Gabung Sesi" tampil tapi disabled + hint waktu
- [ ] Ketika `ticket.zoom_url` tersedia dan dalam window: tombol aktif
- [ ] Klik tombol aktif → Zoom terbuka di tab baru + attendance endpoint terpanggil
- [ ] Klik dari device kedua → Zoom tetap terbuka tanpa error
- [ ] Tombol tetap aktif meskipun sudah pernah join
- [ ] Jika API gagal (`join_window_not_open` atau error lain) → tidak ada error toast, Zoom sudah terbuka
- [ ] Tombol tidak tampil untuk tiket `attendance_type = OFFLINE`
