# Feature: Telegram Error Alerting

## Overview

Error dan business warning penting dikirim ke Telegram group via bot secara otomatis. Tidak ada perubahan pada alur logging normal — Telegram hanya menerima copy dari event yang sudah di-log.

## Dua Titik Alert

### 1. HTTP Middleware — `status >= 409`

Semua HTTP request dengan status `>= 409` memicu alert:
- `409 Conflict` — session_full, already_registered, has_active_sessions
- `422 Unprocessable` — invalid_status_transition
- `5xx` — semua system errors (DB timeout, API gagal, dll)

Tidak di-alert: `400`, `401`, `403`, `404` (user errors biasa, terlalu noisy).

### 2. `logger.HandleWarn` — Business warnings

Semua panggilan `logger.HandleWarn(ctx, ...)` di usecase/repository dikirim ke Telegram. Saat ini mencakup:
- `cancel.go` — decrement `registered_count` gagal setelah cancel tiket
- `admin_cancel.go` — decrement `registered_count` gagal setelah admin cancel
- `upload.go` — R2 cleanup gagal setelah DB error

## Message Format

**System/Business Error (dari middleware):**
```
🔴 SYSTEM ERROR
internal_error

Route: POST /api/v1/tickets
Status: 500 | 234ms
RequestID: abc-123-def
IP: 1.2.3.4
User: #42 (user@example.com)

Error: database connection timeout
```

```
⚠️ BUSINESS ERROR
session_full

Route: POST /api/v1/tickets
Status: 409 | 45ms
RequestID: abc-123-def
User: #42 (user@example.com)
```

**Warn (dari HandleWarn):**
```
⚠️ WARN
failed to decrement registered_count after cancel

RequestID: abc-123-def
User: #42 (user@example.com)
session_id: 10 | ticket_id: 99 | error: connection refused
```

## Konfigurasi

Tambah ke `config.json`:
```json
{
  "telegram": {
    "bot_token": "123456:ABC-DEF...",
    "chat_id": "-1001234567890"
  }
}
```

Jika `bot_token` kosong, alerting dinonaktifkan dan server tetap berjalan normal.

## Code Layout

| Path | Keterangan |
|------|------------|
| `pkg/telegram/client.go` | HTTP wrapper Telegram Bot API (`sendMessage`) |
| `pkg/telegram/alerter.go` | `Alerter` — `AlertRequest()` + implementasi `logger.Alerter` |
| `pkg/logger/logger.go` | `Alerter` interface + `SetAlerter()` + call di `HandleWarn` |
| `internal/delivery/http/middleware/logger.go` | `WithTelegramAlerter` option + trigger pada `status >= 409` |
| `internal/delivery/http/router_builder.go` | `WithTelegramAlerter` method |
| `internal/app/builder.go` | Init alerter dari config, wire ke router + logger |
| `config/config.go` | `Telegram.BotToken`, `Telegram.ChatID` |

## Cara Setup Bot Telegram

1. Chat `@BotFather` di Telegram → `/newbot` → dapat `bot_token`
2. Tambahkan bot ke group notifikasi → jadikan admin (untuk bisa kirim pesan)
3. Dapatkan `chat_id` group: forward pesan dari group ke `@userinfobot` atau gunakan `getUpdates` API
4. Set config dan restart server
