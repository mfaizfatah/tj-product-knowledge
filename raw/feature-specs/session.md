# Feature: Session Management

## 1. Overview

A **Session** is an individual meeting or event within a Class (e.g., Class A → Session 1, Session 2, Session 3). Sessions have a specific date, time, location/link, and participant capacity. Users register for Sessions, not Classes.

Sessions can be either **OFFLINE** (physical venue, QR-based attendance) or **ONLINE** (WhatsApp group link at registration + Zoom link on the day). A single Class may mix offline and online sessions.

Sessions are managed exclusively by admins and are nested under their parent Class in the API routes.

---

## 2. Session Types

| Type | Attendance Method | Key Fields |
|------|------------------|-----------|
| `OFFLINE` | Admin scans participant's QR code at venue | `location`, `directions_image_url` |
| `ONLINE` | Participant receives `wa_group_url` at registration; `zoom_url` sent by admin day-of | `wa_group_url`, `zoom_url` |

Both types go through the same ticketing flow. The difference lies in what's delivered on registration and how attendance is recorded.

---

## 3. Data Model

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGSERIAL | Primary key |
| `class_id` | BIGINT | FK → classes.id |
| `session_type` | ENUM | `OFFLINE`, `ONLINE` — required |
| `title` | VARCHAR(200) | Required |
| `description` | TEXT | Optional |
| `location` | VARCHAR(255) | For OFFLINE sessions; optional for ONLINE |
| `directions_image_url` | TEXT | nullable — URL gambar petunjuk arah ke lokasi (dari R2); OFFLINE only |
| `wa_group_url` | TEXT | WhatsApp group invite link; ONLINE only; revealed in ticket response + registration notification |
| `zoom_url` | TEXT | Zoom meeting link; ONLINE only; NOT in ticket response — sent via admin day-of broadcast |
| `starts_at` | TIMESTAMPTZ | Required; must be future on create |
| `ends_at` | TIMESTAMPTZ | Required; must be after starts_at |
| `capacity` | INT | Required for OFFLINE (≥ 1); **NULL for ONLINE** (unlimited) |
| `registered_count` | INT | Managed by system; default 0; tracked for both types |
| `status` | ENUM | `UPCOMING`, `ONGOING`, `COMPLETED`, `CANCELLED` |
| `created_at` | TIMESTAMPTZ | Auto-set |
| `created_by` | VARCHAR(100) | From JWT context |
| `updated_at` | TIMESTAMPTZ | Auto-updated |
| `updated_by` | VARCHAR(100) | From JWT context |
| `deleted_at` | TIMESTAMPTZ | NULL = active; soft delete |

---

## 4. Status Machine

```
UPCOMING ──────→ ONGOING ──────→ COMPLETED  ← also set automatically by cron
    └─────────────────────────→ CANCELLED
    └──────────────────────────────────────→ CANCELLED
```

- Sessions are created as `UPCOMING` by default
- Status transitions to `ONGOING` and `CANCELLED` are set by admins
- `COMPLETED` is set automatically by a background cron job when `ends_at < NOW()` — admins can also set it manually
- `CANCELLED` sessions are not open for registration

### Automated Completion (Cron)

A scheduled job (`session_complete`) runs periodically and marks all non-cancelled sessions whose `ends_at` has passed as `COMPLETED`:

```sql
UPDATE sessions
SET status = 'COMPLETED', updated_at = NOW(), updated_by = 'system'
WHERE ends_at < NOW()
  AND status NOT IN ('COMPLETED', 'CANCELLED')
  AND deleted_at IS NULL;
```

The job is configured in `config.json` under `crons.session_complete`:

```json
"crons": {
  "session_complete": {
    "enabled": true,
    "schedule": "0 * * * *"
  }
}
```

Recommended schedule: `0 * * * *` (every hour, on the hour). Each run logs a JSON line to stdout with `job`, `duration_ms`, and `affected` (rows updated).

---

## 5. Capacity Management

**OFFLINE sessions** have a `capacity` quota (required, ≥ 1). **ONLINE sessions** have `capacity = NULL` (unlimited — no quota enforced).

`registered_count` is tracked for **both** types (useful for analytics), but the capacity guard only fires when `capacity IS NOT NULL`.

```sql
-- On ticket register (IncrementRegisteredCount):
UPDATE sessions
SET registered_count = registered_count + 1, updated_at = NOW()
WHERE id = $1
  AND (capacity IS NULL OR registered_count < capacity)   -- NULL = unlimited (ONLINE)
  AND deleted_at IS NULL
RETURNING id;
-- 0 rows affected → OFFLINE quota full → 409
-- ONLINE sessions always pass this check

-- On ticket cancel (DecrementRegisteredCount):
UPDATE sessions
SET registered_count = registered_count - 1, updated_at = NOW()
WHERE id = $1 AND registered_count > 0 AND deleted_at IS NULL;
```

The same query handles both types — no branching needed in the usecase layer.

---

## 6. Endpoints

### Create Session
**`POST /api/v1/classes/:class_id/sessions`** — Auth: Bearer (ADMIN)

```json
// OFFLINE example
{
  "session_type": "OFFLINE",
  "title": "Session 1 – Pengantar Kepemimpinan",
  "description": "Sesi pertama membahas dasar-dasar kepemimpinan...",
  "location": "Gedung A, Lantai 3, Jakarta",
  "directions_image_url": "https://r2.example.com/directions/session-1.jpg",
  "starts_at": "2026-06-15T19:00",
  "ends_at": "2026-06-15T21:00",
  "capacity": 50
}

// ONLINE example — no capacity (unlimited); wa_group_url required; zoom_url optional
{
  "session_type": "ONLINE",
  "title": "Session 2 – Zoom Discussion",
  "wa_group_url": "https://chat.whatsapp.com/abc123",
  "zoom_url": "https://zoom.us/j/123456789",
  "starts_at": "2026-06-22T09:00:00+07:00",
  "ends_at": "2026-06-22T11:00:00+07:00"
}

// starts_at / ends_at accepted formats:
// - RFC3339 with timezone:    "2026-06-15T19:00:00+07:00"
// - Without timezone:         "2026-06-15T19:00:00"
// - Without seconds:          "2026-06-15T19:00"

// Response 201
{
  "message": "Session created",
  "data": {
    "id": 1,
    "class_id": 1,
    "session_type": "OFFLINE",
    "title": "...",
    "location": "Gedung A...",
    "wa_group_url": null,
    "zoom_url": null,
    "status": "UPCOMING",
    "capacity": 50,
    "registered_count": 0
  }
}
```

### List Sessions
**`GET /api/v1/classes/:class_id/sessions`** — Auth: None (public)

Query params: `status`, `session_type`, `page`, `limit`

Response includes `session_type` and `spots_remaining`. For ONLINE sessions, `wa_group_url` and `zoom_url` are **omitted** (only revealed to registered participants).

### Get Session
**`GET /api/v1/classes/:class_id/sessions/:id`** — Auth: None (public)

Returns session detail. `wa_group_url` and `zoom_url` are omitted for unauthenticated requests; `wa_group_url` is included in the ticket response after registration.

### Update Session
**`PUT /api/v1/classes/:class_id/sessions/:id`** — Auth: Bearer (ADMIN)

Allowed updates: `session_type`, `title`, `description`, `location`, `directions_image_url`, `wa_group_url`, `zoom_url`, `starts_at`, `ends_at`, `capacity`, `status`.

`session_type` **can be changed** (e.g., OFFLINE → ONLINE). When switching types:
- OFFLINE → ONLINE: `wa_group_url` must be provided in the same request (or already set). `location` is kept but no longer required. `directions_image_url` di-clear ke NULL.
- ONLINE → OFFLINE: `wa_group_url` dan `zoom_url` di-clear ke NULL. `location` should be provided.

### Delete Session
**`DELETE /api/v1/classes/:class_id/sessions/:id`** — Auth: Bearer (ADMIN)

Soft delete. Returns 409 if session has `CONFIRMED` tickets.

### Notify Zoom (Admin)
**`POST /api/v1/admin/sessions/:session_id/notify-zoom`** — Auth: Bearer (ADMIN)

Sends the `zoom_url` to all confirmed ticket holders for this session via WhatsApp and Email (fire-and-forget goroutines). Returns 400 if session has no `zoom_url` set.

```json
// Response 200
{ "message": "Zoom link broadcast queued", "data": { "recipients": 42 } }
```

---

## 7. Validation Rules

| Field | Rule |
|-------|------|
| `session_type` | Required on create; `OFFLINE` or `ONLINE`; **mutable** — can be changed on update |
| `title` | Required on create; max 200 chars |
| `wa_group_url` | Required if `session_type = ONLINE` (on create or when switching to ONLINE); cleared automatically when switching to OFFLINE |
| `zoom_url` | Optional for ONLINE; cleared automatically when switching to OFFLINE |
| `location` | Optional for ONLINE; typically required for OFFLINE (validated by convention) |
| `directions_image_url` | Optional; valid URL jika diisi; hanya relevan untuk OFFLINE — di-clear ke NULL saat switching ke ONLINE |
| `starts_at` | Required; must be in the future on create |
| `ends_at` | Required; must be after `starts_at` |
| `capacity` | Required for OFFLINE (integer ≥ 1); must be omitted or NULL for ONLINE |
| `registered_count` | Read-only; rejected if present in request body |
| `capacity` on update (OFFLINE) | Cannot be reduced below current `registered_count` |
| Switching OFFLINE → ONLINE | `capacity` auto-set to NULL; `registered_count` retained |
| Switching ONLINE → OFFLINE | `capacity` must be provided in the same update request |

---

## 8. Online URL Privacy

`wa_group_url` and `zoom_url` are sensitive — they should only reach registered participants.

| Context | `wa_group_url` | `zoom_url` |
|---------|---------------|-----------|
| Public session list/detail | Hidden | Hidden |
| Admin endpoints | Visible | Visible |
| Ticket response (registered user) | **Included** | Hidden |
| Registration notification (WhatsApp/Email) | **Included** | Hidden |
| Admin Zoom broadcast notification | — | **Included** |

`zoom_url` is **never** in the ticket response — it is delivered exclusively via the admin `notify-zoom` broadcast on the day of the event.

---

## 9. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `validation_error` | Missing required fields or invalid values |
| 400 | `wa_group_url_required` | ONLINE session created without wa_group_url |
| 400 | `starts_at_must_be_future` | starts_at is in the past on create |
| 400 | `ends_at_before_starts_at` | ends_at ≤ starts_at |
| 400 | `wa_group_url_required_for_online` | Switching to ONLINE without providing wa_group_url (and none previously set) |
| 400 | `zoom_url_not_set` | Admin calls notify-zoom but session has no zoom_url |
| 403 | `forbidden` | Non-admin attempts to mutate |
| 404 | `not_found` | Session or parent class not found |
| 400 | `capacity_required_for_offline` | Switching to OFFLINE without providing capacity |
| 409 | `capacity_below_registered` | Update reduces capacity below registered_count |
| 409 | `has_confirmed_tickets` | Delete attempted on session with confirmed tickets |
| 422 | `invalid_status_transition` | Invalid status change |

---

## 10. Acceptance Criteria

- [ ] Admin can create an OFFLINE session with location dan directions_image_url (optional)
- [ ] `directions_image_url` tampil di session list dan detail response untuk OFFLINE sessions
- [ ] `directions_image_url` di-clear ke NULL saat switching OFFLINE → ONLINE
- [ ] Admin can create an ONLINE session with wa_group_url (zoom_url optional)
- [ ] Creating an ONLINE session without wa_group_url returns 400
- [ ] Admin can switch session_type from OFFLINE to ONLINE (requires wa_group_url)
- [ ] Admin can switch session_type from ONLINE to OFFLINE (clears wa_group_url and zoom_url)
- [ ] `wa_group_url` and `zoom_url` are hidden from unauthenticated list/detail responses
- [ ] `wa_group_url` is included in the ticket response for registered users; `zoom_url` is not
- [ ] Admin can set/update zoom_url independently via session update
- [ ] `POST /admin/sessions/:id/notify-zoom` sends zoom_url to all confirmed ticket holders
- [ ] `POST /admin/sessions/:id/notify-zoom` returns 400 if zoom_url is not set
- [ ] `registered_count` defaults to 0 and is not settable by client
- [ ] `starts_at` in the past is rejected on create
- [ ] Capacity increment is atomic and cannot exceed `capacity`
- [ ] Session list is filterable by `session_type`

---

## Bugs

| ID | Ringkasan | Severity | Status | Issues |
|----|-----------|----------|--------|--------|
| BUG-1 | Datepicker create/edit session menerima tahun overflow (mis. 202262) | medium | OPEN | apps#15, fe#71 |

### BUG-1: Datepicker Tahun Bisa Overflow saat Create/Edit Session — `OPEN`

- **Severity:** medium
- **Reported:** 2026-06-21
- **Resolved:** —
- **Issues:** [apps#15](https://github.com/TQCDEV/terangjakarta-apps/issues/15), [fe#71](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/71)

**Summary:** Pada form Create/Edit session, field datetime "Starts at" dan "Ends at" menerima tahun di luar batas wajar (mis. `17/06/202262`). Datepicker tidak membatasi jumlah digit / nilai maksimum tahun, sehingga admin bisa tidak sengaja membuat session bertanggal puluhan ribu tahun ke depan.

**Steps to Reproduce:**
1. Buka admin → Class → Create session (atau Edit session).
2. Klik field "Ends at" (atau "Starts at").
3. Ketik tahun lebih dari 4 digit, mis. `202262`.

**Expected:** Input tahun dibatasi 4 digit / nilai maksimum wajar; nilai invalid ditolak atau di-clamp.
**Actual:** Tahun `202262` diterima form tanpa error.

**Root Cause / Scope:**
- FE: Input datetime pada form session (create & edit) tidak punya `max` constraint / pembatasan panjang digit tahun, dan tidak ada validasi client-side sebelum submit.

**Progress:**
- 2026-06-21: Issue dibuat (parent apps#15, child fe#71).
