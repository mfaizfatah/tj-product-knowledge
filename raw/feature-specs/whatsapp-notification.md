# Feature: WhatsApp Notifications (Watzap)

## 1. Overview

Outbound WhatsApp messages are sent to participants at key lifecycle events. The gateway is **Watzap** (`api.watzap.id`), an Indonesian third-party WhatsApp gateway.

WhatsApp is a secondary confirmation channel. Email is the primary. Failure to send a WhatsApp message does not affect the HTTP response to the user.

---

## 2. Integration Details

| Property | Value |
|----------|-------|
| Provider | Watzap |
| Endpoint | `https://api.watzap.id/v1/send_message` |
| Method | `POST` |
| Auth | `api_key` in request body |
| Format | `application/json` |

### Request Fields
| Field | Description |
|-------|-------------|
| `api_key` | Watzap API key |
| `number_key` | Registered sender number key |
| `phone_no` | Recipient phone number (E.164, e.g., `+6281234567890`) |
| `message` | Message body (plain text; WhatsApp `*bold*` supported) |

---

## 3. Trigger Events

| Event | Triggered By | Method |
|-------|-------------|--------|
| Ticket registered (OFFLINE) | User registers for offline session | `TicketRegistered` |
| Ticket registered (ONLINE) | User registers for online session | `TicketOnlineRegistered` |
| Ticket cancelled | User or admin cancels | `TicketCancelled` |
| Zoom broadcast | Admin triggers day-of notification | `ZoomLinkBroadcast` |

---

## 4. Message Templates (Indonesian)

### 4.1 Ticket Registered (OFFLINE)

```
✨ {className} — TERANG JAKARTA ✨

Assalamu'alaikum warahmatullahi wabarakatuh.

Di tengah hidup yang terus berjalan cepat, jangan sampai sibuknya dunia bikin hati dan jiwamu ikut lelah.
Yuk berhenti sebentar, tenangkan kepala, dan kita recharge bareng

Alhamdulillah, kamu berhasil terdaftar di {className} Terang Jakarta ✨

{sessionTitle}
🕖 {sessionTime}
[location block — omitted entirely when location is empty]
📍 {location}
🔗 Google Maps Lokasi Acara: {mapsURL}   ← omitted when mapsURL is empty

🎟️ Gunakan barcode yang telah diberikan untuk registrasi saat tiba di venue.

See you tonight ✨

Don't let hustle culture take your soul away.
```

> The entire location block (`📍 {location}` line and optional Maps URL line) is omitted from the message when `sessions.location` is empty or NULL. Only the Maps URL line is conditionally omitted within the block when `sessions.maps_url` is empty.

### 4.2 Ticket Registered (ONLINE)

```
✨ {className} — TERANG JAKARTA ✨

Assalamu'alaikum warahmatullahi wabarakatuh.

Di tengah hidup yang terus berjalan cepat, jangan sampai sibuknya dunia bikin hati dan jiwamu ikut lelah.
Yuk berhenti sebentar, tenangkan kepala, dan kita recharge bareng

Alhamdulillah, kamu berhasil terdaftar di {className} Terang Jakarta ✨

{sessionTitle}
🕖 {sessionTime}
💬 Grup WA: {waGroupURL}

Bergabunglah ke grup untuk info lebih lanjut!

See you tonight ✨

Don't let hustle culture take your soul away.
```

### 4.3 Zoom Broadcast (Day-of)

```
✨ {sessionTitle} — TERANG JAKARTA ✨

Assalamu'alaikum warahmatullahi wabarakatuh.

Halo! Sesi kamu hari ini sudah dimulai 🎉

🕖 {sessionDate}
🔗 Link Zoom: {zoomURL}

Bergabunglah tepat waktu ya!

See you tonight ✨

Don't let hustle culture take your soul away.
```

### 4.4 Ticket Cancelled

```
Assalamu'alaikum warahmatullahi wabarakatuh.

Mohon maaf, pendaftaran kamu untuk *{sessionTitle}* telah dibatalkan ❌

Jika ada pertanyaan, silakan hubungi panitia.

Semoga bisa bergabung di kesempatan berikutnya 🙏
```

### Template Variables

| Variable | Source |
|----------|--------|
| `{className}` | `classes.title` (parent class of the session) |
| `{sessionTitle}` | `sessions.title` |
| `{sessionTime}` | `sessions.starts_at` formatted as `"19.00 WIB"` (time only, Jakarta timezone) |
| `{sessionDate}` | `sessions.starts_at` formatted as `"Rabu, 21 Mei 2026 • 19.00 WIB"` (Zoom broadcast only) |
| `{location}` | `sessions.location` |
| `{mapsURL}` | `sessions.maps_url` (optional; omit block if empty) |
| `{waGroupURL}` | `sessions.wa_group_url` |
| `{zoomURL}` | `sessions.zoom_url` |

---

## 5. Delivery Pattern

```go
// In usecase, after DB write commits:
go func() {
    if err := s.whatsapp.TicketRegistered(phoneNo, sessionTitle, sessionDate, location, mapsURL); err != nil {
        slog.Warn("whatsapp send failed", "error", err)
    }
}()
```

- Non-blocking: HTTP response is not delayed by WhatsApp delivery
- Error handling: logged at `WARN` level; not returned to caller
- No retry in v1
- No queue or worker pool — goroutine per notification is acceptable at community scale

---

## 6. Configuration

| Config Key | Description |
|------------|-------------|
| `whatsapp.api_key` | Watzap API key |
| `whatsapp.number_key` | Registered sender number key |

---

## 7. Phone Number Handling

- `user_profiles.phone_number` stores E.164 format: `+6281234567890`
- Watzap expects E.164 with leading `+`
- If `phone_number` is NULL, skip the WhatsApp notification silently and log at `DEBUG` level

---

## 8. Error Cases

| Scenario | Behavior |
|----------|---------|
| Phone number is NULL | Skip silently; log at DEBUG |
| Watzap returns non-200 | Log at WARN with status code and response body |
| Network timeout | Log at WARN; timeout = 10 seconds |

---

## 9. Acceptance Criteria

- [x] `pkg/whatsapp/` package has `Sender` with `TicketRegistered`, `TicketOnlineRegistered`, `ZoomLinkBroadcast`, `TicketCancelled`
- [x] Ticket register/cancel triggers wired in `internal/usecase/ticket/notify.go`
- [x] If `phone_number` is NULL, notification is skipped without error
- [x] WhatsApp goroutine does not block the HTTP response
- [x] Failed send logs a WARN message with error
- [ ] All message templates render correctly with real data
- [ ] `TicketOnlineRegistered` sends `wa_group_url`, not `zoom_url`
- [ ] `ZoomLinkBroadcast` sends `zoom_url` and is triggered by admin only
