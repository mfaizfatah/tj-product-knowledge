---
title: Known Bugs (tj-api / Frontend)
type: concept
tags: [tj-api, bugs, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# Known Bugs (tj-api / Frontend)

Bug entries embedded in the feature specs under `terangjakarta-apps/features/`, consolidated here (see [source](../sources/2026-07-31-feature-specs.md)). These specs double as living documents — bugs get filed directly under the feature they affect, with GitHub issue links. This page is a snapshot as of 2026-07-31; check the linked GitHub issues for current status before relying on "OPEN" here.

## Open

| Feature | Bug | Severity | Issues |
|---|---|---|---|
| [Session](tj-api-ticketing-lifecycle.md) | Datepicker accepts year overflow (e.g. `202262`) on session create/edit — no digit/max constraint | Medium | apps#15, fe#71 |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | "Join Waitlist" CTA missing on event detail page when seat is full — feature works, just not discoverable | Medium | apps#7, fe#54 |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | Same CTA also missing on home/landing page session cards | Medium | apps#8, fe#56 |
| [Attendance](tj-api-attendance.md) | Deprecated `terangjakarta-scanner` app install popup still shows in admin web (dead UI, RN scanner replaced by in-browser scan) | Low | apps#9, fe#59 |
| [Auth](tj-api-auth-profile.md) | Logout redirects to `http://0.0.0.0:3000` instead of home — staging only, FE base-URL misconfiguration | Medium | apps#16, fe#72 |
| [Payment](tj-api-payment.md) | "Lihat Bukti" (view proof) link missing from the Attended tab on session detail — present in Registered/Online tabs; API already returns the data, FE component just isn't wired there | Medium | apps#22, fe#96 |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) / [Payment](tj-api-payment.md) | Orphaned `PENDING` payment on a race for the last paid seat during registration — `register.go` creates the payment before the capacity-checked atomic ticket insert, two non-transactional writes; if the ticket insert loses the race (`session_full`), the payment is never expired, unlike the equivalent path in `waitinglist/confirm.go` which does clean it up | High | Found 2026-07-31 via code review, filed as BUG-6 in `terangjakarta-apps/features/waiting-list.md` — no GitHub issue yet |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | Over-notification when multiple tickets expire at H-2 (attendance confirmation deadline) in the same cron run — `attendance_expiry.go` calls `Advance()` once per expired ticket with no per-session dedup, unlike `ticket_expire.go` which explicitly dedupes; can notify more waitlisted users than there are actually free seats | Medium | Found 2026-07-31 via code review, filed as BUG-7 in `terangjakarta-apps/features/waiting-list.md` — no GitHub issue yet |

## Fixed

| Feature | Bug | Severity | Fix |
|---|---|---|---|
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | HYBRID sessions were incorrectly rejected from joining the waitlist (guard only allowed `OFFLINE`) | High | BE PR#33 — guard extended to accept `OFFLINE` and `HYBRID` |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | Users whose 10-minute confirmation window expired vanished from the queue entirely instead of being re-queued | High | BE PR#33 — `ExpireAndAdvance` now inserts a fresh `PENDING` row |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | Race-condition requeue (seat filled again during confirm) put the user back at their **old** queue position instead of the bottom | Medium | BE PR#33 — requeue now expires the old row and inserts a new one with fresh `id`/`created_at` |

## Pattern worth remembering

Two of the three fixed bugs share the same root cause: **updating a queue-position row in place instead of re-inserting it** silently breaks FIFO ordering, because position is derived from `id`/`created_at ASC`. Any future queue-like feature (this codebase or elsewhere in the platform) should default to "expire + insert new row" rather than "update status back to pending in place" when an item needs to move to the back of a queue.

A second pattern from the two 2026-07-31 findings: **multi-step writes that aren't in one transaction need explicit compensating cleanup on partial failure** (BUG-6 — payment created, then a separate atomic ticket insert that can fail), and **any code path that does something "once per session" needs to actually dedupe across a batch, not just per item** (BUG-7 — the exact fix already exists elsewhere in the codebase for a parallel cron, just wasn't reused).

## Related

- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md)
- [tj-api Attendance](tj-api-attendance.md)
- [tj-api Payment](tj-api-payment.md)
- [tj-api Auth & Profile](tj-api-auth-profile.md)
