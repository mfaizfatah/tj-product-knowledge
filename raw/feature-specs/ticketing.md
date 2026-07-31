# Feature: Ticketing

## 1. Overview

A **Ticket** represents a user's registration for a specific Session. It is the core entity of the system — everything else (classes, sessions, profiles) exists to support ticket registration.

Tickets are **immediately confirmed** on registration for free sessions. Paid sessions create the ticket with status `WAITING_PAYMENT` — it becomes `CONFIRMED` only after admin approves the payment. If payment is not confirmed within the seat lock window (default 30 minutes), the ticket expires automatically. See [seat-lock.md](seat-lock.md) for the full expiry flow.

The ticket response varies by session type:
- **OFFLINE session:** ticket includes `ticket_code` (UUID) which the client renders as a QR code for venue check-in
- **ONLINE session:** ticket includes `wa_group_url` (WhatsApp group invite link) revealed only to the registered participant. The Zoom link is sent separately by admin on the day of the event.

---

## 2. Data Model

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGSERIAL | Primary key |
| `user_id` | BIGINT | FK → users.id |
| `session_id` | BIGINT | FK → sessions.id |
| `ticket_code` | UUID | Auto-generated; human-shareable reference (`DEFAULT gen_random_uuid()`) |
| `status` | ENUM | `CONFIRMED`, `WAITING_PAYMENT`, `CANCELLED` |
| `payment_id` | BIGINT | FK → payments.id; `NULL` untuk sesi gratis |
| `confirmed_at` | TIMESTAMPTZ | Set on ticket creation (auto-confirmed for free sessions) |
| `cancelled_at` | TIMESTAMPTZ | Set when ticket is cancelled |
| `expires_at` | TIMESTAMPTZ | nullable — seat lock deadline untuk `WAITING_PAYMENT`; `NULL` jika sudah `CONFIRMED` |
| `created_at` | TIMESTAMPTZ | Auto-set |
| `created_by` | VARCHAR(100) | User ID from JWT context |
| `updated_at` | TIMESTAMPTZ | Auto-updated |
| `updated_by` | VARCHAR(100) | User ID from JWT context |
| `deleted_at` | TIMESTAMPTZ | NULL = active; soft delete |

**Partial unique index** prevents duplicate active registrations while allowing re-registration after cancellation:
```sql
CREATE UNIQUE INDEX uq_active_ticket
    ON tickets(user_id, session_id)
    WHERE deleted_at IS NULL AND status != 'CANCELLED';
```

---

## 3. Ticket Status Machine

```
                         (user submit proof → auto-confirm)
                    ┌──────────────────────────────→ CONFIRMED ──┐
(register paid)     │                                             │  (user or admin)
WAITING_PAYMENT ────┤ (cron: expires_at habis)                   ↓
                    └──────────────────────────────→ CANCELLED ←─┘
                                                         ↑
(register free)                                          │
CONFIRMED ───────────────────────────────────────────────┘
```

- **Sesi gratis:** tiket langsung `CONFIRMED`, `confirmed_at = NOW()`
- **Sesi berbayar:** tiket dibuat dengan status `WAITING_PAYMENT`, `expires_at = NOW() + seat_lock_duration`
  - Jika user upload bukti transfer sebelum `expires_at` → payment auto-confirm → tiket menjadi `CONFIRMED`, `expires_at` di-clear ke `NULL`
  - Jika `expires_at` terlewat → cron otomatis cancel tiket, seat dilepas. Lihat [seat-lock.md](seat-lock.md)
- Users can cancel their own tickets **through event day (hari H)** in `Asia/Jakarta`; blocked from the day after
- Admins can cancel any ticket at any time (no date restriction)
- There is no "re-activate" transition — a cancelled ticket stays cancelled

---

## 4. Endpoints (User)

### Register for a Session
**`POST /api/v1/tickets`** — Auth: Bearer (USER)

```json
// Request
{ "session_id": 5 }

// Response 201 — OFFLINE session
{
  "message": "Ticket registered successfully",
  "data": {
    "id": 42,
    "ticket_code": "550e8400-e29b-41d4-a716-446655440000",
    "session_id": 5,
    "session_type": "OFFLINE",
    "session_title": "Session 1 – Pengantar Kepemimpinan",
    "session_starts_at": "2026-06-15T09:00:00+07:00",
    "session_ends_at": "2026-06-15T11:00:00+07:00",
    "session_spots_remaining": 12,
    "location": "Gedung A, Lantai 3, Jakarta",
    "zoom_url": null,
    "wa_group_url": null,
    "attendance_type": "OFFLINE",
    "status": "CONFIRMED",
    "confirmed_at": "2026-05-16T10:00:00Z",
    "created_at": "2026-05-16T10:00:00Z",
    "phone_number_missing": true   // omitted when false; frontend should redirect to profile update
  }
}

// Response 201 — ONLINE session
{
  "message": "Ticket registered successfully",
  "data": {
    "id": 43,
    "ticket_code": "661f9511-...",
    "session_id": 6,
    "session_type": "ONLINE",
    "session_title": "Session 2 – Zoom Discussion",
    "session_starts_at": "2026-06-22T09:00:00+07:00",
    "session_ends_at": "2026-06-22T11:00:00+07:00",
    "session_spots_remaining": 0,
    "location": null,
    "zoom_url": null,
    "wa_group_url": "https://chat.whatsapp.com/abc123",
    "attendance_type": "ONLINE",
    "status": "CONFIRMED",
    "confirmed_at": "2026-05-16T10:00:00Z",
    "created_at": "2026-05-16T10:00:00Z"
  }
}
```

> `wa_group_url` is only revealed in the ticket response — it is not shown in the public session list or detail endpoints. `zoom_url` is revealed in the ticket response only for ONLINE/HYBRID attendance tickets; for OFFLINE tickets it is null. `session_spots_remaining` is `GREATEST(0, capacity - registered_count)` for OFFLINE sessions; always `0` for ONLINE (unlimited). `session_ends_at` mirrors `sessions.ends_at` and may be null if not set.

**Registration process:**
1. Check if user profile has `phone_number`; if missing, set `phone_number_missing = true` in the response (registration is NOT blocked — user can still buy the ticket and update their phone later)
2. Validate session exists, not deleted, status is `UPCOMING` or `ONGOING`
3. Check user doesn't already have an active ticket for this session (409 if duplicate)
4. Atomic capacity increment:
   ```sql
   UPDATE sessions SET registered_count = registered_count + 1
   WHERE id = $1
     AND (capacity IS NULL OR registered_count < capacity)
     AND deleted_at IS NULL
   RETURNING id;
   ```
   → 0 rows affected = 409 session full
5. Jika `session.price_min = 0` (gratis):
   - `CreateTicket(status=CONFIRMED, confirmed_at=NOW())`
   - Dispatch notifikasi registrasi
   
   Jika `session.price_min > 0` (berbayar):
   - Buat `payments` row dengan `status=PENDING`, `amount=price_min`
   - `CreateTicket(status=WAITING_PAYMENT, payment_id, expires_at=NOW()+seat_lock_duration)`
   - Dispatch notifikasi "segera selesaikan pembayaran"
   - Lihat [seat-lock.md](seat-lock.md) untuk kelanjutan flow
6. Dispatch goroutines: WhatsApp + Email registration notification (fire-and-forget via `pkg/whatsapp` / `pkg/email`)

### List Own Tickets
**`GET /api/v1/tickets`** — Auth: Bearer (USER)

Query params: `session_id` (optional, filter by session), `status`, `page`, `limit`

Returns tickets for the authenticated user, newest first, with embedded session summary. Use `session_id` to check whether the user already has a ticket for a specific session (e.g., hide the register button when a ticket exists).

### Get Own Ticket
**`GET /api/v1/tickets/:id`** — Auth: Bearer (USER)

Returns full ticket detail. Returns 404 if ticket belongs to a different user.

### Cancel Own Ticket
**`DELETE /api/v1/tickets/:id`** — Auth: Bearer (USER)

Updates ticket status to `CANCELLED`, sets `cancelled_at = NOW()`, decrements `session.registered_count`.

**Cancel window (user only):** allowed when `today ≤ session.starts_at` date in `Asia/Jakarta` (inclusive through hari H). From the day after the event, returns `422` with code `cancel_not_allowed_after_event_day`. Admin cancel has no date limit.

Dispatches goroutines: WhatsApp + Email cancellation notice.

```json
// Response 200
{ "message": "Ticket cancelled" }
```

---

## 5. Endpoints (Admin)

### List Session Tickets
**`GET /api/v1/admin/sessions/:session_id/tickets`** — Auth: Bearer (ADMIN)

Returns all tickets for a session with participant details (name, phone, email, `attendance_type`). Filterable by `status`.

### Cancel Any Ticket (Admin)
**`PUT /api/v1/admin/tickets/:id/cancel`** — Auth: Bearer (ADMIN)

Cancels any ticket regardless of status. Sets `cancelled_at = NOW()`. Decrements `session.registered_count` if ticket was not already cancelled.

Dispatches goroutines: WhatsApp + Email cancellation notice.

---

## 6. Business Rules

| Rule | Implementation |
|------|---------------|
| One active ticket per user per session | Partial unique index `uq_active_ticket` |
| Cannot register for a full session | Atomic UPDATE with `WHERE capacity IS NULL OR registered_count < capacity` |
| Cannot register for a cancelled session | Usecase checks `session.status != CANCELLED` |
| Free session: ticket auto-confirmed on registration | `CreateTicket` sets `status=CONFIRMED, confirmed_at=NOW()` |
| Paid session: ticket starts as WAITING_PAYMENT | `CreateTicket` sets `status=WAITING_PAYMENT, expires_at=NOW()+seat_lock_duration` |
| Seat lock expires → ticket auto-cancelled | Cron job `ticket_expire`; see [seat-lock.md](seat-lock.md) |
| User cancel only through hari H | `canUserCancel()` compares calendar dates in `Asia/Jakarta` |
| Admin can cancel any ticket | No date or status restriction on admin cancel path |
| Missing phone does not block registration | `phone_number_missing: true` in response; frontend redirects to profile update |
| WA notification skipped when phone is NULL | Skipped silently; email still sent if available |
| Cancellation always decrements capacity | `DecrementSessionRegisteredCount` called in cancel usecase |
| Notifications are async | WA + email sent in goroutines after DB commit; failures logged at WARN |

---

## 7. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `validation_error` | Missing session_id |
| 400 | `session_not_registrable` | Session status is COMPLETED or CANCELLED |
| 422 | `cancel_not_allowed_after_event_day` | User cancel after event day (hari H+1) |
| 401 | `unauthorized` | No Bearer token |
| 403 | `forbidden` | User accessing another user's ticket |
| 404 | `not_found` | Session or ticket not found |
| 409 | `session_full` | Capacity increment returned 0 rows |
| 409 | `already_registered` | Partial unique index violation |

---

## 8. Acceptance Criteria

- [x] User can register for a session and receives a ticket with status `CONFIRMED`
- [x] Ticket has a unique `ticket_code` and `confirmed_at` set at creation time
- [x] Registering for the same session twice returns 409
- [x] Registering when session is at capacity returns 409
- [ ] Concurrent registrations at the last slot: only one succeeds (409 for the rest)
- [x] User can cancel own ticket through hari H; blocked after event day (422)
- [x] User cancel decrements session `registered_count`
- [x] Admin can cancel any ticket (CONFIRMED)
- [x] Cancelled ticket allows re-registration (partial unique index allows new ticket)
- [x] OFFLINE ticket response includes `ticket_code`; `wa_group_url` is null; `zoom_url` is null
- [x] ONLINE ticket response includes `wa_group_url`; `zoom_url` present for ONLINE/HYBRID attendance tickets
- [x] Ticket response includes `session_ends_at`, `session_spots_remaining`, `attendance_type`
- [x] `GET /api/v1/tickets?session_id=N` filters by session (used by frontend to detect existing registration)
- [x] Admin ticket list response includes `attendance_type` per ticket
- [x] WhatsApp and Email notifications fire asynchronously on registration and cancellation
