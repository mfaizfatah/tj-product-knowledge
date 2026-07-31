# Feature: Email Notifications (Resend)

## 1. Overview

Transactional emails are sent to participants at key lifecycle events. The provider is **Resend** (`api.resend.com`), a developer-first email API. Email is the **primary** confirmation channel; WhatsApp is secondary.

Like WhatsApp notifications, emails are dispatched in goroutines after the primary DB write commits — they do not block the API response.

---

## 2. Integration Details

| Property | Value |
|----------|-------|
| Provider | Resend |
| Endpoint | `https://api.resend.com/emails` |
| Method | `POST` |
| Auth | `Authorization: Bearer <RESEND_API_KEY>` |
| Content-Type | `application/json` |

### Request Body
```json
{
  "from": "Komunitas Terang Jakarta <noreply@terangjakarta.org>",
  "to": ["user@example.com"],
  "subject": "...",
  "html": "..."
}
```

---

## 3. Trigger Events

| Event | Triggered By | Method |
|-------|-------------|--------|
| User registered | New user registration | Welcome email |
| Ticket registered (OFFLINE) | User registers for offline session | `TicketRegistered` |
| Ticket registered (ONLINE) | User registers for online session | `TicketOnlineRegistered` |
| Ticket cancelled | User or admin cancels | `TicketCancelled` |
| Zoom broadcast | Admin triggers day-of notification | `ZoomLinkBroadcast` |

---

## 4. Email Templates (Indonesian)

All templates use simple HTML with inline CSS.

### 4.1 Welcome Email
**Subject:** `Selamat datang di Komunitas Terang Jakarta! 🌟`

```html
<h2>Assalamu'alaikum!</h2>
<p>Alhamdulillah, akun kamu di <strong>Komunitas Terang Jakarta</strong> berhasil dibuat ✨</p>
<p>Kamu sekarang bisa menjelajahi program-program kami dan mendaftar untuk sesi yang tersedia.</p>
<p>See you there ✨<br><em>Don't let hustle culture take your soul away.</em></p>
```

### 4.2 Ticket Registered (OFFLINE)
**Subject:** `Pendaftaran Berhasil — {className}`

Body includes: class name as heading, session title in bold, date (`Rabu, 21 Mei 2026 • 19.00 WIB`), location (with Maps link if available), barcode reminder. "See you tonight ✨" closing.

### 4.3 Ticket Registered (ONLINE)
**Subject:** `Pendaftaran Berhasil — {className}`

Body includes: class name as heading, session title in bold, date, WhatsApp group link (`wa_group_url`). No Zoom link — that is sent day-of. "See you tonight ✨" closing.

### 4.4 Zoom Broadcast (Day-of)
**Subject:** `Link Zoom Hari Ini — {sessionTitle}`

Body includes: session title, date, Zoom link (`zoom_url`).

### 4.5 Ticket Cancelled
**Subject:** `Pendaftaran Dibatalkan — {sessionTitle}`

Body includes: session title, cancellation notice, contact admin prompt.

### Template Variables

| Variable | Source |
|----------|--------|
| `{className}` | `classes.title` (parent class of the session) |
| `{sessionTitle}` | `sessions.title` |
| `{sessionDate}` | `sessions.starts_at` formatted as `"Rabu, 21 Mei 2026 • 19.00 WIB"` |
| `{location}` | `sessions.location` |
| `{mapsURL}` | `sessions.maps_url` (optional) |
| `{waGroupURL}` | `sessions.wa_group_url` |
| `{zoomURL}` | `sessions.zoom_url` |

---

## 5. Delivery Pattern

```go
// In usecase, after DB write commits:
go func() {
    s.email.TicketRegistered(user.Email, sessionTitle, sessionDate, location, mapsURL)
}()
```

- Non-blocking goroutine; same pattern as WhatsApp
- Error logged at `WARN`; not surfaced to caller
- No retry in v1

---

## 6. Configuration

| Config Key | Description |
|------------|-------------|
| `email.api_key` | Resend API key (starts with `re_...`) |
| `email.from_address` | From address (e.g., `noreply@terangjakarta.org`) |
| `email.from_name` | From display name (e.g., `Komunitas Terang Jakarta`) |

---

## 7. Error Cases

| Scenario | Behavior |
|----------|---------|
| Resend returns non-200 | Log at WARN with status code |
| Network timeout | Log at WARN; timeout = 10 seconds |

---

## 8. Acceptance Criteria

- [ ] Welcome email is sent on successful user registration
- [x] OFFLINE registration email sent on `POST /tickets` (OFFLINE session)
- [x] ONLINE registration email sent on `POST /tickets` (ONLINE session); includes `wa_group_url`, no Zoom link
- [ ] Zoom broadcast email sent when admin calls `POST /admin/sessions/:id/notify-zoom`
- [x] Cancellation email sent for both user and admin cancel paths
- [x] Email goroutine does not block the HTTP response
- [x] Failed send logs WARN with error
- [ ] HTML templates render correctly with all variables substituted
