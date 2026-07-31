# Feature: Attendance Tracking

## 1. Overview

Attendance is recorded differently depending on whether a session is **OFFLINE** or **ONLINE**:

| Session Type | How Attendance is Recorded |
|-------------|--------------------------|
| `OFFLINE` | Admin scans participant's QR code at the venue using the admin website |
| `ONLINE` | Peserta klik tombol "Gabung Sesi" di web → kehadiran tercatat otomatis (lihat [online-attendance-join.md](online-attendance-join.md)); admin juga bisa catat manual sebagai fallback |

Both flows produce an `attendances` record. The distinction is captured in the `method` field.

---

## 2. Data Model

### Table: `attendances`

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGSERIAL | Primary key |
| `ticket_id` | BIGINT | FK → tickets.id (UNIQUE — one attendance record per ticket) |
| `session_id` | BIGINT | FK → sessions.id (denormalized for query convenience) |
| `user_id` | BIGINT | FK → users.id (denormalized for query convenience) |
| `method` | ENUM | `QR_SCAN` (offline) or `MANUAL` (admin-entered) |
| `attended_at` | TIMESTAMPTZ | When attendance was recorded; default NOW() |
| `recorded_by` | VARCHAR(100) | Admin user_id from JWT context |
| `created_at` | TIMESTAMPTZ | Auto-set |

```sql
CREATE TYPE attendance_method AS ENUM ('QR_SCAN', 'MANUAL');

CREATE TABLE attendances (
    id          BIGSERIAL          PRIMARY KEY,
    ticket_id   BIGINT             NOT NULL UNIQUE REFERENCES tickets(id),
    session_id  BIGINT             NOT NULL REFERENCES sessions(id),
    user_id     BIGINT             NOT NULL REFERENCES users(id),
    method      attendance_method  NOT NULL,
    attended_at TIMESTAMPTZ        NOT NULL DEFAULT NOW(),
    recorded_by VARCHAR(100)       NOT NULL,
    created_at  TIMESTAMPTZ        NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_attendances_session_id ON attendances(session_id);
CREATE INDEX idx_attendances_user_id    ON attendances(user_id);
```

The `UNIQUE` constraint on `ticket_id` ensures a participant cannot be marked present twice.

---

## 3. Flow 1: Offline — QR Scan

### End-to-End Flow

```
1. User registers for OFFLINE session
   → ticket created with ticket_code (UUID)
   → ticket_code is the QR payload

2. Client app displays QR code generated from ticket_code
   (frontend renders QR image from the UUID string)

3. On session day:
   → Admin opens admin website, navigates to the session
   → Admin uses device camera to scan participant's QR
   → QR decodes to: ticket_code UUID

4. Admin website calls:
   POST /api/v1/admin/attendance/scan
   { "ticket_code": "550e8400-e29b-41d4-a716-446655440000" }

5. API validates:
   - ticket_code exists and is not soft-deleted
   - ticket.session_id matches the session being scanned (optional check if session_id passed)
   - ticket.status is CONFIRMED
   - no existing attendance record for this ticket

6. API inserts attendances record (method = QR_SCAN)
   → 201 { attendance + participant details }
```

### QR Code Content

The QR code contains **only the `ticket_code` UUID** string. No URLs, no encoding — just the raw UUID. The admin website's scanner reads this UUID and passes it to the scan endpoint.

---

## 4. Flow 2: Online — Manual Attendance

### End-to-End Flow

```
1. User registers for ONLINE session
   → ticket created
   → wa_group_url (WhatsApp group invite) sent via WhatsApp + Email at registration; zoom_url sent by admin on the day

2. Session occurs (Zoom call, WhatsApp group, etc.)

3. After session, admin reviews participant list:
   GET /api/v1/admin/sessions/:session_id/tickets
   → sees list of registered participants

4. Admin marks a participant as attended:
   POST /api/v1/admin/tickets/:id/attend
   { "attended_at": "2026-06-22T10:00:00+07:00" }  // optional, defaults to now

5. API inserts attendances record (method = MANUAL)
   → 201 { attendance }
```

---

## 5. Endpoints

### Scan QR Code (Offline Attendance)
**`POST /api/v1/admin/attendance/scan`** — Auth: Bearer (ADMIN)

```json
// Request
{
  "ticket_code": "550e8400-e29b-41d4-a716-446655440000"
}

// Response 201
{
  "message": "Attendance recorded",
  "data": {
    "id": 1,
    "ticket_id": 42,
    "ticket_code": "550e8400-...",
    "user_id": 7,
    "full_name": "Faiz Fatah",
    "phone_number": "+6281234567890",
    "session_id": 5,
    "session_title": "Session 1 – Pengantar Kepemimpinan",
    "method": "QR_SCAN",
    "attended_at": "2026-06-15T09:15:00Z"
  }
}
```

### Manually Record Attendance (Online / Admin Override)
**`POST /api/v1/admin/tickets/:id/attend`** — Auth: Bearer (ADMIN)

```json
// Request (all fields optional)
{
  "attended_at": "2026-06-22T10:00:00+07:00"
}

// Response 201
{
  "message": "Attendance recorded",
  "data": { "id": 2, "ticket_id": 43, "method": "MANUAL", ... }
}
```

### List Session Attendance
**`GET /api/v1/admin/sessions/:session_id/attendance`** — Auth: Bearer (ADMIN)

Returns all attendance records for a session with participant details. Filterable by `method`.

```json
// Response 200
{
  "message": "OK",
  "data": {
    "session_id": 5,
    "session_type": "OFFLINE",
    "total_registered": 45,
    "total_attended": 38,
    "attendance_rate": "84.4%",
    "items": [
      {
        "attendance_id": 1,
        "ticket_code": "550e8400-...",
        "user_id": 7,
        "full_name": "Faiz Fatah",
        "method": "QR_SCAN",
        "attended_at": "2026-06-15T09:15:00Z"
      }
    ]
  }
}
```

### Get Own Attendance (User)
**`GET /api/v1/tickets/:id/attendance`** — Auth: Bearer (USER)

Allows a user to check if their own attendance was recorded for a specific ticket.

```json
// Response 200 (attended)
{
  "message": "OK",
  "data": { "attended": true, "attended_at": "2026-06-15T09:15:00Z", "method": "QR_SCAN" }
}

// Response 200 (not attended)
{
  "message": "OK",
  "data": { "attended": false }
}
```

---

## 6. Business Rules

| Rule | Detail |
|------|--------|
| One attendance per ticket | `UNIQUE` constraint on `attendances.ticket_id` — 409 on duplicate |
| Ticket must exist and not be soft-deleted | 404 if not found |
| Ticket status for QR scan | Must be `CONFIRMED` (all tickets are auto-confirmed on registration) |
| QR scan ties to session | Optionally validate `ticket.session_id` matches the session the admin is currently managing |
| Online sessions use MANUAL method | No QR scan expected for ONLINE sessions, but endpoint remains available as override |
| `attended_at` default | Server timestamp at time of request; admin can optionally provide a past time for MANUAL records |

---

## 7. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `validation_error` | Missing `ticket_code` |
| 401 | `unauthorized` | No Bearer token |
| 403 | `forbidden` | Non-admin calls admin endpoints |
| 404 | `ticket_not_found` | `ticket_code` does not match any active ticket |
| 409 | `already_attended` | Attendance record already exists for this ticket |
| 422 | `ticket_cancelled` | Attempt to mark attendance for a CANCELLED ticket |

---

## 8. Acceptance Criteria

**Offline flow:**
- [ ] Registered offline ticket has a `ticket_code` UUID in the response
- [ ] `POST /admin/attendance/scan` with valid `ticket_code` creates an attendance record (method = QR_SCAN)
- [ ] Scanning the same `ticket_code` twice returns 409
- [ ] Scanning an unknown `ticket_code` returns 404
- [ ] Scanning a CANCELLED ticket returns 422

**Online flow:**
- [ ] `POST /admin/tickets/:id/attend` creates an attendance record (method = MANUAL)
- [ ] Marking the same ticket twice returns 409

**Both flows:**
- [ ] `GET /admin/sessions/:session_id/attendance` returns all attendance records with participant name
- [ ] Response includes `total_registered`, `total_attended`, `attendance_rate`
- [ ] `GET /tickets/:id/attendance` (user) returns whether their attendance was recorded

---

## Bugs

| ID | Ringkasan | Severity | Status | Issues |
|----|-----------|----------|--------|--------|
| BUG-1 | Popup "install terangjakarta-scanner app" (RN scanner deprecated) masih muncul di admin web | low | OPEN | apps#9, fe#59 |

### BUG-1: Popup install terangjakarta-scanner app — `OPEN`

- **Severity:** low
- **Reported:** 2026-06-09
- **Resolved:** —
- **Issues:** [apps#9](https://github.com/TQCDEV/terangjakarta-apps/issues/9), [fe#59](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/59)

**Summary:** Admin web frontend masih menampilkan popup yang meminta user meng-install aplikasi `terangjakarta-scanner` (scanner QR berbasis React Native). Aplikasi tersebut sudah deprecated dan tidak dipakai lagi — scan kehadiran sekarang dilakukan lewat scanner kamera in-browser di admin website. Popup ini dead UI dan harus dihapus seluruhnya.

**Steps to Reproduce:**
1. Buka admin web frontend.
2. Masuk ke halaman yang memicu popup.
3. Muncul popup/modal yang meminta install aplikasi `terangjakarta-scanner`.

**Expected:** Tidak ada popup. Prompt install scanner app yang deprecated sudah hilang.
**Actual:** Muncul popup yang meminta install aplikasi React Native scanner yang sudah deprecated.

**Root Cause / Scope:**
- BE: tidak ada — frontend-only.
- FE: cari komponen/hook/effect yang me-render popup "install terangjakarta-scanner app" dan hapus, termasuk asset/link/feature flag yang sudah tidak terpakai.

**Progress:**
- 2026-06-09: Issue dibuat (parent apps#9, child fe#59).
