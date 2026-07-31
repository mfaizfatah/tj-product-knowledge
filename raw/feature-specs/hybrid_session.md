# Hybrid Session — User Memilih Online/Offline saat Booking

## Tujuan

Memungkinkan satu session mendukung kehadiran **offline** (slot terbatas) dan **online** (unlimited) sekaligus. Peserta memilih moda saat booking tiket.

---

## Session Type

Tambah nilai enum `HYBRID` pada `session_type`:

| Tipe | capacity | wa_group_url | registered_count |
|------|----------|--------------|------------------|
| `OFFLINE` | Required (≥ 1) | Optional | Semua booking |
| `ONLINE` | Null (unlimited) | Required | Tidak dihitung |
| `HYBRID` | Required (slot offline) | Required (link online) | Hanya offline |

### Aturan Bisnis HYBRID

- `capacity` = jumlah slot offline yang tersedia
- `wa_group_url` = link untuk peserta online (wajib)
- `location` = tempat pertemuan offline (opsional tapi dianjurkan)
- Slot online tidak terbatas — tidak ada cap

---

## Kolom Baru di `tickets`

```sql
attendance_type VARCHAR(10) NULL CHECK (attendance_type IN ('ONLINE', 'OFFLINE'))
```

- OFFLINE session → `attendance_type = 'OFFLINE'` (otomatis)
- ONLINE session → `attendance_type = 'ONLINE'` (otomatis)
- HYBRID session → **user memilih** saat booking

---

## Alur Booking

### OFFLINE / ONLINE session (tidak berubah)

```
POST /tickets
{ "session_id": 123 }
```

`attendance_type` diisi otomatis berdasar tipe sesi.

### HYBRID session

```
POST /tickets
{ "session_id": 123, "attendance_type": "OFFLINE" }
// atau
{ "session_id": 123, "attendance_type": "ONLINE" }
```

`attendance_type` wajib diisi. Jika tidak ada → 400 Bad Request.

---

## Kapasitas & Counter

- `registered_count` di tabel `sessions` = **hanya offline bookings**
- Booking online (ONLINE session atau HYBRID+ONLINE): tidak increment `registered_count`
- Booking offline (OFFLINE session atau HYBRID+OFFLINE): increment + capacity check atomik
- Cancel offline ticket: decrement `registered_count`
- Cancel online ticket: tidak ada perubahan counter

---

## Respons Tiket

```json
{
  "id": 1,
  "ticket_code": "...",
  "session_type": "HYBRID",
  "attendance_type": "ONLINE",
  "session_title": "Sesi 1",
  "session_starts_at": "2026-06-01T09:00:00Z",
  "wa_group_url": "https://...",    // tampil jika attendance_type=ONLINE
  "location": null,                  // tampil jika attendance_type=OFFLINE
  "status": "CONFIRMED"
}
```

- `wa_group_url` diungkap hanya jika `attendance_type = ONLINE`
- `location` diungkap hanya jika `attendance_type = OFFLINE`

---

## Ganti Moda (Cancel + Rebook)

Tidak ada endpoint khusus. User:
1. Cancel tiket yang ada: `DELETE /tickets/:id`
2. Booking ulang dengan moda berbeda: `POST /tickets { ..., "attendance_type": "ONLINE" }`

Constraint unik `(user_id, session_id)` per tiket aktif tetap berlaku — setelah cancel baru bisa rebook.

---

## Error Cases

| Kondisi | HTTP Status | Error |
|---------|-------------|-------|
| HYBRID tanpa `attendance_type` | 400 | `attendance_type is required for HYBRID sessions` |
| Slot offline HYBRID habis | 409 | `session_full` |
| Sudah punya tiket aktif di sesi yang sama | 409 | `already_registered` |

---

## Perubahan Schema

### Migration `20260518000013`

```sql
-- Tambah enum
ALTER TYPE session_type ADD VALUE 'HYBRID';

-- Update constraints sessions
ALTER TABLE sessions DROP CONSTRAINT chk_offline_needs_quota;
ALTER TABLE sessions DROP CONSTRAINT chk_online_no_quota;
ALTER TABLE sessions ADD CONSTRAINT chk_offline_needs_quota
    CHECK (session_type != 'OFFLINE' OR capacity IS NOT NULL);
ALTER TABLE sessions ADD CONSTRAINT chk_online_no_quota
    CHECK (session_type != 'ONLINE' OR capacity IS NULL);
ALTER TABLE sessions ADD CONSTRAINT chk_hybrid_needs_quota
    CHECK (session_type != 'HYBRID' OR capacity IS NOT NULL);

-- Kolom baru di tickets
ALTER TABLE tickets
    ADD COLUMN attendance_type VARCHAR(10) NULL
    CONSTRAINT chk_attendance_type CHECK (attendance_type IN ('ONLINE', 'OFFLINE'));

-- Backfill tiket lama
UPDATE tickets t
SET attendance_type = (
    SELECT CASE WHEN s.session_type = 'ONLINE' THEN 'ONLINE' ELSE 'OFFLINE' END
    FROM sessions s WHERE s.id = t.session_id
);
```

---

## Files yang Diubah

| Layer | File |
|-------|------|
| Migration | `migrations/20260518000013_add_hybrid_session_type.{up,down}.sql` |
| SQL | `internal/db/queries/tickets.sql`, `internal/db/queries/sessions.sql` |
| Domain | `internal/domain/session/entity.go`, `internal/domain/ticket/entity.go` |
| Usecase | `internal/usecase/session/validate.go`, `internal/usecase/session/update.go`, `internal/usecase/ticket/register.go`, `internal/usecase/ticket/cancel.go` |
| Repository | `internal/repository/ticket/repository.go`, `internal/repository/ticket/mapper.go` |
| Handler | `internal/delivery/http/ticket/handler.go`, `internal/delivery/http/session/handler.go` |
