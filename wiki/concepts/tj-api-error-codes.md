---
title: tj-api Error Code Glossary
type: concept
tags: [tj-api, error-codes, reference, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Error Code Glossary

Every machine-readable error code (`error` field in the JSON response, paired with its HTTP status) found across the 30 `terangjakarta-apps/features/` dev-ready specs (see [source](../sources/2026-07-31-feature-specs.md)). 13 of the 30 spec files define their own error table; the rest (admin-UI tweaks, cron jobs, internal notification plumbing) reuse the errors of the endpoints they extend, so they aren't repeated here.

## Generic / shared across almost every endpoint

These four appear in nearly every domain below — listed once here rather than repeated per table.

| Status | Code | Meaning |
|---|---|---|
| 400 | `validation_error` | Missing/invalid required fields |
| 401 | `unauthorized` | No/invalid Bearer token |
| 403 | `forbidden` | Caller doesn't own the resource, or a non-admin hit an admin-only endpoint |
| 404 | `not_found` | Resource (by ID) doesn't exist |

## Auth & profile

From `auth.md`, `google-sso.md`, `invite-user.md`, `profile.md` — see [tj-api Auth & Profile](tj-api-auth-profile.md).

| Status | Code | Meaning |
|---|---|---|
| 401 | `invalid_credentials` | Wrong email or password |
| 401 | `invalid_token` | Expired, malformed, or wrong token type |
| 403 | `account_inactive` | User is deactivated |
| 409 | `email_already_exists` | Registration with a duplicate email |
| 400 | `invalid_state` | Google SSO `state` param doesn't match the cookie (CSRF check) |
| 400 | `missing_code` | Google SSO `code` param absent from callback |
| 502 | `google_exchange_failed` | Google token exchange failed |
| 502 | `google_userinfo_failed` | Couldn't fetch userinfo from Google |
| 404 | `not_found` | (profile) `province_id`/`regency_id`/`district_id`/`village_id` not found in `master_data` |

Note: `profile.md`'s address-hierarchy validation errors (e.g. `district_id` sent without `regency_id`) all collapse into the generic `validation_error` code rather than getting their own specific codes.

## Class & session

From `class.md`, `session.md` — see [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md).

| Status | Code | Meaning |
|---|---|---|
| 409 | `has_active_sessions` | Delete attempted on a `PUBLISHED` class that still has active sessions |
| 422 | `invalid_status_transition` | Invalid status change (e.g. `ARCHIVED → DRAFT`, or an invalid Session status change) |
| 400 | `wa_group_url_required` | `ONLINE` session created without `wa_group_url` |
| 400 | `wa_group_url_required_for_online` | Switching a session to `ONLINE` without providing `wa_group_url` (and none previously set) |
| 400 | `starts_at_must_be_future` | `starts_at` is in the past on create |
| 400 | `ends_at_before_starts_at` | `ends_at ≤ starts_at` |
| 400 | `zoom_url_not_set` | Admin calls notify-zoom but the session has no `zoom_url` |
| 400 | `capacity_required_for_offline` | Switching a session to `OFFLINE` without providing `capacity` |
| 409 | `capacity_below_registered` | Capacity update would drop below `registered_count` |
| 409 | `has_confirmed_tickets` | Delete attempted on a session that already has confirmed tickets |

## Ticketing & registration

From `ticketing.md`, `hybrid_session.md` — see [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md).

| Status | Code | Meaning |
|---|---|---|
| 400 | `session_not_registrable` | Session status is `COMPLETED` or `CANCELLED` |
| 422 | `cancel_not_allowed_after_event_day` | User tries to cancel their own ticket after event day (`Asia/Jakarta` calendar date) |
| 409 | `session_full` | Atomic capacity increment returned 0 rows (session actually full — race-safe) |
| 409 | `already_registered` | Partial unique index violation — user already has an active ticket for this session |

## Waitlist

From `waiting-list.md` — see [Waitinglist Lifecycle](waitinglist-lifecycle.md), [tj-api Ticketing & Session Lifecycle § Waitlist](tj-api-ticketing-lifecycle.md#waitlist).

| Status | Code | Meaning |
|---|---|---|
| 409 | `already_in_waitlist` | User already has an active waitlist entry for this session |
| 400 | `waitlist_only_for_offline_sessions` | Tried to join waitlist on an `ONLINE` session, or a `HYBRID` session with `attendance_type: ONLINE` (waitlist only covers the offline side) |
| 400 | `confirmation_window_expired` | Trying to confirm a `NOTIFIED` offer after the 10-minute window closed |
| 400 | `entry_not_notified` | Trying to confirm an entry that isn't currently `NOTIFIED` |
| 409 | `session_full_requeued` | Race condition — session filled again between offer and confirm; user requeued |
| 400 | `entry_not_cancellable` | Trying to cancel/delete an entry that's already `CONFIRMED`/`EXPIRED`/`CANCELLED` (terminal states) |

## Payment

From `payment.md` — see [tj-api Payment](tj-api-payment.md), [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md).

Payment errors are notably less specific than other domains — most invalid-state cases collapse to the generic `bad_request`/`not_found` rather than getting their own code:

| Status | Code | Meaning |
|---|---|---|
| 401 | `unauthorized` | No JWT |
| 404 | `not_found` | Payment doesn't exist / doesn't belong to the caller |
| 400 | `bad_request` | Payment already `CONFIRMED`/`REJECTED` (submitting proof again), payment not `PENDING` (confirm/reject attempt), or payment already `EXPIRED` (confirm/reject attempt) |
| 403 | `forbidden` | Admin endpoint hit by a non-admin |

## Attendance

From `attendance.md`, `attendance-confirmation.md`, `online-attendance-join.md` — see [tj-api Attendance](tj-api-attendance.md).

| Status | Code | Meaning |
|---|---|---|
| 404 | `ticket_not_found` | `ticket_code` (scanner) or ticket ID (online join) doesn't match any active ticket |
| 409 | `already_attended` | Attendance record already exists for this ticket (duplicate scan) |
| 422 | `ticket_cancelled` | Attempt to mark attendance / online-join for a `CANCELLED` ticket |
| 400 | `bad_request` | Ticket isn't `CONFIRMED` (attendance-confirmation attempt) |
| 422 | `confirmation_not_open_yet` | Trying to confirm attendance more than H-6 before `session.starts_at` |
| 422 | `confirmation_deadline_passed` | Trying to confirm attendance after the H-2 deadline |
| 422 | `ticket_not_confirmed` | Online join attempted while `ticket.status = WAITING_PAYMENT` |
| 422 | `invalid_attendance_type` | Online join attempted on a ticket with `attendance_type = OFFLINE` |
| 422 | `session_not_joinable` | Session status is `CANCELLED` or `COMPLETED` |
| 422 | `join_window_not_open` | Too early — before `starts_at − JOIN_WINDOW_DURATION` |
| 422 | `session_ended` | `now > session.ends_at` even though status hasn't flipped to `COMPLETED` yet |

## Status-code pattern worth noting

`tj-api` distinguishes three tiers of "this request is bad" pretty consistently:

- **400** — malformed/incomplete input, or an action attempted in a state it's fundamentally never valid in (e.g. `waitlist_only_for_offline_sessions`).
- **409** — a genuine concurrency/uniqueness conflict (`session_full`, `already_registered`, `already_in_waitlist`, `session_full_requeued`, `has_active_sessions`, `has_confirmed_tickets`, `capacity_below_registered`).
- **422** — the request is well-formed and the resource exists, but the current *lifecycle state* of that specific resource makes the action invalid right now (`ticket_cancelled`, `confirmation_not_open_yet`, `invalid_status_transition`, `cancel_not_allowed_after_event_day`, `session_ended`, etc.) — this is where most of the ticket/session/attendance timing rules live.

Operationally: per [tj-api Notifications](tj-api-notifications.md)'s Telegram alerting, `400`/`401`/`403`/`404` are **not** alerted to Telegram (treated as normal user errors, too noisy) — only unexpected/internal failures page the team.

## Related

- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md)
- [tj-api Payment](tj-api-payment.md)
- [tj-api Attendance](tj-api-attendance.md)
- [tj-api Auth & Profile](tj-api-auth-profile.md)
- [Waitinglist Lifecycle](waitinglist-lifecycle.md)
- [Known Bugs](known-bugs.md)
- [Technical Architecture](technical-architecture.md) — the document's own Global UI State Model / semantic error taxonomy, which this concrete error set is a much smaller subset of
