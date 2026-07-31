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

## Fixed

| Feature | Bug | Severity | Fix |
|---|---|---|---|
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | HYBRID sessions were incorrectly rejected from joining the waitlist (guard only allowed `OFFLINE`) | High | BE PR#33 — guard extended to accept `OFFLINE` and `HYBRID` |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | Users whose 10-minute confirmation window expired vanished from the queue entirely instead of being re-queued | High | BE PR#33 — `ExpireAndAdvance` now inserts a fresh `PENDING` row |
| [Waitlist](tj-api-ticketing-lifecycle.md#waitlist) | Race-condition requeue (seat filled again during confirm) put the user back at their **old** queue position instead of the bottom | Medium | BE PR#33 — requeue now expires the old row and inserts a new one with fresh `id`/`created_at` |

## Pattern worth remembering

Two of the three fixed bugs share the same root cause: **updating a queue-position row in place instead of re-inserting it** silently breaks FIFO ordering, because position is derived from `id`/`created_at ASC`. Any future queue-like feature (this codebase or elsewhere in the platform) should default to "expire + insert new row" rather than "update status back to pending in place" when an item needs to move to the back of a queue.

## Related

- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md)
- [tj-api Attendance](tj-api-attendance.md)
- [tj-api Payment](tj-api-payment.md)
- [tj-api Auth & Profile](tj-api-auth-profile.md)
