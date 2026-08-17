---
title: tj-api Attendance
type: concept
tags: [tj-api, attendance, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Attendance

How presence is recorded in `tj-api`, from `attendance.md` and `online-attendance-join.md` (see [source](../sources/2026-07-31-feature-specs.md)). Complements the seat-lock/attendance-confirmation expiry gates in [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md), which is about *keeping* a ticket valid — this page is about recording that someone *showed up*.

## Three recording methods

| Method | Who records it | Trigger |
|---|---|---|
| `QR_SCAN` | Admin | Admin scans participant's QR at OFFLINE venue via admin website (in-browser camera scanner — the old React Native `terangjakarta-scanner` app is deprecated) |
| `MANUAL` | Admin | Admin marks attendance directly, e.g. as an ONLINE fallback or override |
| `LINK_CLICK` | Participant themselves | Participant clicks "Gabung Sesi" (Join Session) button on their ticket page for an ONLINE session |

One `attendances` row per ticket (`UNIQUE` on `ticket_id`) — duplicate attendance attempts return 409, except `LINK_CLICK` which is deliberately idempotent (repeated clicks, multiple devices — no error, no duplicate row, `ON CONFLICT (ticket_id) DO NOTHING`).

## QR code content

The QR encodes only the raw `ticket_code` UUID string — no URL, no extra encoding.

## Join Session (LINK_CLICK) flow

Replaces the old manual-admin flow for ONLINE attendance. On the ticket page, once `zoom_url` is set, a "Gabung Sesi" button opens: clicking it opens Zoom in a new tab **and** fires `POST /tickets/:id/join` in the background (fire-and-forget — Zoom opens before waiting for the API response, to avoid the browser blocking the popup).

Validated: ticket ownership, `status = CONFIRMED`, `attendance_type = ONLINE`, session not `CANCELLED`/`COMPLETED`, and a join window — only allowed from `session.starts_at - JOIN_WINDOW_DURATION` (env var, default 1h) through `session.ends_at`. Attempting after `ends_at` fails even if the session's status cron hasn't flipped it to `COMPLETED` yet.

Because participants now join via their ticket page, the registration notification (WA/email v2 templates) **no longer sends the raw Zoom link directly** — it instead links to the ticket page with a "Buka tiket & gabung sesi" CTA, and the Zoom link itself is revealed only inside the ticket page's Join button once the window opens.

## Endpoints

- `POST /admin/attendance/scan` — QR scan, admin only
- `POST /admin/tickets/:id/attend` — manual record, admin only
- `POST /tickets/:id/join` — participant self-service join (ONLINE only), idempotent
- `GET /admin/sessions/:session_id/attendance` — full session attendance list + `total_registered`/`total_attended`/`attendance_rate`
- `GET /tickets/:id/attendance` — participant checks their own attendance status

## Related

- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md) — attendance confirmation gate (H-6/H-2), separate from this
- [tj-api Notifications](tj-api-notifications.md) — v2 templates changed because of the join-link flow
- [Known Bugs](known-bugs.md) — deprecated scanner-app popup still showing (BUG, low severity)
- [tj-api Error Code Glossary](tj-api-error-codes.md) — every attendance/join endpoint error code
- [Event Lifecycle § Attendance, scanner, and exception desk](event-lifecycle.md#attendance-scanner-and-exception-desk) — the Product-level target spec (ALLOW/ALLOW_WITH_WARNING/REVIEW_REQUIRED/DENY) this simpler QR_SCAN/MANUAL/LINK_CLICK model is a slice of
