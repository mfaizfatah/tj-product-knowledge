---
title: tj-api Ticketing & Session Lifecycle
type: concept
tags: [tj-api, ticketing, sessions, seat-lock, waitlist, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Ticketing & Session Lifecycle

The full mechanics of Class → Session → Ticket in `tj-api`, synthesized from `session.md`, `class.md`, `ticketing.md`, `hybrid_session.md`, `seat-lock.md`, `waiting-list.md`, `attendance-confirmation.md`, and `session-location-label.md` (see [source](../sources/2026-07-31-feature-specs.md)). This is the actual implemented behavior, more detailed than [Backend Implementation Status](backend-implementation-status.md).

## Hierarchy

**Class** (top-level container, e.g. "Leadership Development Program 2025") → **Session** (a specific dated meeting, e.g. Session 1/2/3). Users register for Sessions, not Classes. Class status: `DRAFT → PUBLISHED → ARCHIVED` (one-way, `PUBLISHED → DRAFT` rejected). A `PUBLISHED` class with active sessions cannot be deleted.

## Session types (three, not two)

| Type | Capacity | `wa_group_url` | `location_name`/`location_url` | `registered_count` counts |
|---|---|---|---|---|
| `OFFLINE` | Required (≥1) | Optional | Typically required | All bookings |
| `ONLINE` | NULL (unlimited) | Required | Optional | Not counted (no cap) |
| `HYBRID` | Required (offline slots only) | Required | Optional | Only offline bookings |

For `HYBRID`, the participant chooses `attendance_type: ONLINE | OFFLINE` at booking time (required field, 400 if missing). Online slots under HYBRID are uncapped; only the offline side has a quota. Switching a ticket's mode requires cancel + rebook (no dedicated "change mode" endpoint).

Session status: `UPCOMING → ONGOING → COMPLETED` (auto via hourly cron `session_complete` when `ends_at < NOW()`) or `→ CANCELLED` (admin only, blocks registration).

`location` was renamed to `location_name` + new `location_url` (Google Maps link) — rendered as a clickable "Buka di Maps" link when `location_url` is present, plain text otherwise. Applies everywhere location shows: session pages, tickets, waitlist confirm, notifications.

## Ticket status machine

```
Free session:      → CONFIRMED (immediately, confirmed_at = NOW())
Paid session:       → WAITING_PAYMENT (expires_at = NOW() + seat_lock.duration_minutes)
                        ├─ proof uploaded before expiry → auto-CONFIRMED (no admin review for TICKET type)
                        └─ expiry hits, cron cancels → CANCELLED (seat released, waitlist advances)
```

One active ticket per user per session (partial unique index excludes `CANCELLED`) — cancelling and re-registering is allowed. Users can cancel through event day (`Asia/Jakarta` calendar date); admins can cancel any ticket any time, no date limit. Capacity increment is atomic (`UPDATE ... WHERE capacity IS NULL OR registered_count < capacity`) — no `SELECT FOR UPDATE` needed, prevents overbooking races.

## Seat lock (WAITING_PAYMENT expiry)

Default lock duration: **30 minutes**, configurable (`seat_lock.duration_minutes`), applies only to new tickets (existing tickets keep their stored `expires_at`). Cron `ticket_expire` runs on `seat_lock.cron_schedule` (default every minute): cancels expired `WAITING_PAYMENT` tickets, marks the linked payment `EXPIRED`, releases the offline seat, and advances the waitlist (deduplicated per session within one cron run — multiple simultaneous expiries for the same session only trigger one `Advance()` call).

## Attendance confirmation gate (OFFLINE only)

A second, separate expiry mechanism layered on top of confirmed tickets — not to be confused with seat lock:

```
H-6h: blast notification sent (WA + email) + confirmation window opens
H-2h: ticket auto-cancels if not confirmed (cron, every 5 min)
H-0:  event starts
```

Configurable via `attendance_confirmation.opens_before`/`deadline_before`. Applies only to `attendance_type = OFFLINE` tickets — ONLINE tickets are exempt (`confirmation_not_required_for_online`). A ticket that lapses at H-2 decrements `registered_count` and triggers waitlist advancement exactly like a normal cancellation. Frontend must read `confirm_opens_at`/`confirm_deadline_at` from the ticket API response rather than hardcoding the H-6/H-2 durations, so UI stays in sync with backend config changes.

## Waitlist

FIFO queue with a **10-minute** confirmation window per offer. State machine: `PENDING → NOTIFIED → CONFIRMED`, with `NOTIFIED → EXPIRED → (re-queued as new PENDING at the bottom)` on timeout, or `→ CANCELLED` on user exit. Triggered to advance after: user cancel, admin cancel, seat-lock cron expiry, attendance-confirmation cron expiry, or a notified user's own waitlist cancel.

Only applies to the offline side of capacity — `ONLINE` sessions never fill (no waitlist), and `HYBRID` waitlist entries are always `attendance_type = OFFLINE` regardless of what a user requests (a `HYBRID` + `ONLINE` waitlist join attempt returns 400). Race condition on confirm (seat filled again) requeues the user as a **new** row at the bottom of the queue, not back in their old spot — this was a bug (BUG-4, fixed) worth remembering as a pattern: always re-insert with a fresh `created_at`/`id` rather than updating in place, or ordering breaks.

## Business rule cross-reference

This entire mechanism is a far more detailed, already-shipped version of what [Feature Baseline](feature-baseline.md) describes abstractly as F-006/F-007 (Quota Management, Waitinglist) and [Event Lifecycle](event-lifecycle.md)'s status machine — the master baseline's `t_events`/`t_registrations` conceptual model maps roughly onto `sessions`/`tickets` here, but the real implementation is considerably richer (seat lock + attendance confirmation as two distinct expiry gates, HYBRID mode, atomic capacity guards).

## Related

- [tj-api Attendance](tj-api-attendance.md)
- [tj-api Payment](tj-api-payment.md)
- [tj-api Notifications](tj-api-notifications.md)
- [Known Bugs](known-bugs.md)
- [Backend Implementation Status](backend-implementation-status.md)
- [tj-api Error Code Glossary](tj-api-error-codes.md) — every error code for the class/session/ticketing/waitlist endpoints described here
- [Waitinglist Lifecycle](waitinglist-lifecycle.md), [Registration, Queue & Capacity](registration-queue-and-capacity.md) — the Product-level target spec this implementation is a simplified slice of
