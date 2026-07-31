# Feature: Tampilkan Phone Number di Admin Participant List

## Context

Admin perlu nomor HP peserta untuk follow-up via WhatsApp (konfirmasi kehadiran, info last-minute, dll).
Backend sudah mengembalikan `user_phone` dan `phone_number` di endpoint tickets dan attendance — perubahan
hanya di frontend.

---

## Desired State

Di halaman `/admin/[seriesId]/sessions/[sessionId]`, tabel peserta menampilkan nomor HP di bawah email,
format: `+6281234567890` (atau skip jika null).

Berlaku untuk semua tab:
- Offline → Registered
- Offline → Attended
- Online → Registered

---

## API

Tidak ada perubahan API. Backend sudah lengkap.

### `GET /api/v1/admin/sessions/{session_id}/tickets`

Field yang relevan (sudah ada):
```json
{
  "user_name": "Sagita",
  "user_phone": "+6281234567890",
  "user_email": "saskiasagita66@gmail.com",
  "attendance_type": "OFFLINE",
  "created_at": "2025-06-10T20:37:00Z"
}
```

`user_phone` nullable — tidak ada jika user belum mengisi profil.

### `GET /api/v1/admin/sessions/{session_id}/attendance`

Field yang relevan (sudah ada):
```json
{
  "full_name": "Sagita",
  "phone_number": "+6281234567890",
  "attendance_type": "OFFLINE",
  "attended_at": "2025-06-10T20:45:00Z"
}
```

`phone_number` nullable.

---

## Frontend Changes

### 1. Type `TjTicket`

**File:** `src/lib/tj-api/tickets.ts`

Tambah field `user_phone?: string | null` ke type `TjTicket`.

### 2. Type attendance response

**File:** `src/lib/tj-api/attendance.ts` (atau file yang mendefinisikan attendance response type)

Pastikan field `phone_number?: string | null` ada di attendance response type.

### 3. UI — `session-live.tsx`

**File:** `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx`

Di setiap `<TableCell>` yang menampilkan user info, tambah baris nomor HP di bawah email:

```tsx
{t.user_name && <p className="text-sm font-medium">{t.user_name}</p>}
{t.user_email && (
  <p className="text-xs text-muted-foreground">{t.user_email}</p>
)}
{t.user_phone && (
  <p className="text-xs text-muted-foreground">{t.user_phone}</p>
)}
```

Berlaku di tiga tempat:
- Offline registered tab (`active.map`)
- Offline attended tab (attendance list — gunakan field `phone_number`)
- Online registered tab

---

## Business Rules

| Rule | Detail |
|------|--------|
| Phone nullable | `user_phone` / `phone_number` bisa null — skip jika null, tidak ada placeholder |
| Format | Tampilkan as-is dari API (E.164: `+628...`) — tidak perlu reformatting |
| Tidak perlu masking | Halaman admin internal, nomor ditampilkan utuh |

---

## Files to Modify

| File | Perubahan |
|------|-----------|
| `src/lib/tj-api/tickets.ts` | Tambah `user_phone?: string \| null` ke `TjTicket` |
| `src/lib/tj-api/attendance.ts` | Pastikan `phone_number?: string \| null` ada di attendance type |
| `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx` | Tampilkan phone di 3 tabel (offline registered, offline attended, online) |

Backend: tidak ada perubahan.

---

## Acceptance Criteria

- [ ] Di tab Offline → Registered: nomor HP tampil di bawah email jika tersedia
- [ ] Di tab Offline → Attended: nomor HP tampil jika tersedia
- [ ] Di tab Online → Registered: nomor HP tampil jika tersedia
- [ ] Jika `user_phone` / `phone_number` null, baris tidak muncul (tidak ada placeholder kosong)
- [ ] Format tampil as-is dari API (tidak ada reformatting)
