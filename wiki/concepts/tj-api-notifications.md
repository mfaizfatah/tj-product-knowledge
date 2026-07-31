---
title: tj-api Notifications
type: concept
tags: [tj-api, notifications, whatsapp, email, telegram, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Notifications

Outbound notification channels in `tj-api`: WhatsApp (Watzap), Email (Resend), and Telegram (internal ops alerting) — from `email-notification.md`, `whatsapp-notification.md`, `notification-registration-update.md`, `telegram-alerting.md`, `session-report-notification.md` (see [source](../sources/2026-07-31-feature-specs.md)).

## Participant-facing: WhatsApp + Email

Email is the **primary** confirmation channel; WhatsApp is secondary. Both are dispatched as fire-and-forget goroutines after the DB write commits — never block the HTTP response, no retry in v1, failures logged at WARN only. If `phone_number` is NULL, WA is silently skipped (email still sends).

Trigger events: user registered (welcome email), ticket registered (OFFLINE/ONLINE variants), ticket cancelled, Zoom day-of broadcast, waitlist joined/notified/expired (see [tj-api Ticketing & Session Lifecycle § Waitlist](tj-api-ticketing-lifecycle.md#waitlist)).

**v2 template redesign ("Luxury Digital Passport" branding):** registration templates were reworked to a premium passport-card aesthetic (dark card, QR embed, CTA buttons) matching a Stitch design reference. Notably, this redesign **removed the raw Zoom link from registration notifications** — participants now get a "Buka tiket & gabung sesi" link to their ticket page instead, and the actual Zoom link only appears via the in-page Join button once the join window opens (see [tj-api Attendance § Join Session](tj-api-attendance.md#join-session-link_click-flow)). This was a deliberate security/UX tradeoff: don't let the Zoom link leak through a forwarded WA message before the join window is even open.

Location rendering also changed: `location_name` + optional `location_url` (Maps link) are shown separately rather than one raw location string that often ended up being a bare URL (see [tj-api Ticketing & Session Lifecycle § Location](tj-api-ticketing-lifecycle.md#session-types-three-not-two)).

## Internal ops: Telegram alerting

Two triggers post to a Telegram group via bot:
1. **HTTP middleware, any response `>= 409`** — conflicts, unprocessable entities, and all 5xx errors. Deliberately excludes 400/401/403/404 (too noisy, normal user-facing errors).
2. **`logger.HandleWarn` calls** anywhere in usecase/repository code — currently covers failed `registered_count` decrements after cancel, and failed R2 cleanup after a DB error.

If `telegram.bot_token` is unset, alerting silently disables — server runs normally without it.

### Session Report (hourly ops digest)

A separate, scheduled (not event-triggered) Telegram report: every hour, for every currently `ONGOING` session, posts a participant/payment summary (online vs. offline counts, paid vs. unpaid, a list of pending-payment participants with phone numbers). Free sessions count as "sudah bayar" automatically (no payment row to check). Skips gracefully if no session is `ONGOING` or Telegram isn't configured. This exists so admins can monitor payment status without opening the dashboard during a live event — directly serves the same need as the master baseline's Finance follow-up queue concept ([RBAC & Privacy Rules § Payment follow-up](rbac-privacy.md#payment-follow-up--manual-reminder-flow)), but implemented as a push digest rather than a pull dashboard.

## Confirmed gap: no persisted notification log

Despite [Feature Baseline](feature-baseline.md) (F-016) specifying a notification log with channel/status/timestamp/error tracking, `tj-api`'s actual notification dispatch is pure fire-and-forget with no database table recording what was sent, to whom, or whether it succeeded — only WARN-level log lines (and, for 409+/warn events, a Telegram alert) exist as the audit trail. If a specific participant's delivery history needs to be reconstructed later, there's currently no way to query it — only to search logs/Telegram history around the relevant timestamp.

## Related

- [tj-api Attendance](tj-api-attendance.md)
- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md)
- [Backend Implementation Status](backend-implementation-status.md) — F-016 gap noted there, now explained here
- [RBAC & Privacy Rules](rbac-privacy.md) — master baseline's payment follow-up concept
