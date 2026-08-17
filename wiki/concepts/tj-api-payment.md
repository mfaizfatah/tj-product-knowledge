---
title: tj-api Payment
type: concept
tags: [tj-api, payment, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Payment

Payment handling in `tj-api`, from `payment.md`, `payment-proof-cleanup.md`, `admin-payment-filter.md`, `admin-payment-status-session-detail.md`, `admin-view-payment-proof.md` (see [source](../sources/2026-07-31-feature-specs.md)). This corrects the earlier assumption in [Backend Implementation Status](backend-implementation-status.md) that all payments need admin verification — that's only true for non-ticket payment types.

## Core rule: TICKET payments auto-confirm, DONATION/INFAQ don't

| Type | Created by | Tied to session? | Confirmation |
|---|---|---|---|
| `TICKET` | System, automatically at registration | Yes | **Auto-confirmed** when user submits proof — no admin review |
| `DONATION` | User, voluntary | Optional | Stays `PENDING` after proof submit — admin must `confirm`/`reject` |
| `INFAQ` | User, voluntary | Optional | Same as `DONATION` |

Provider today is `MANUAL` (QRIS + user-submitted proof). Columns `provider`, `external_id`, `payment_url` already exist for a planned Xendit integration (webhook-driven auto-confirm) — not yet built.

`sessions.price_min = 0` → free ticket, no payment row at all. `price_min > 0` → a `payments` row is created `PENDING` at registration time, `amount = price_min` initially (user can report a different actual transferred amount via proof submission, validated `amount >= price_min`).

## Payment status machine

```
PENDING → CONFIRMED   (TICKET: auto on proof submit | DONATION/INFAQ: admin confirm)
PENDING → REJECTED    (admin only, DONATION/INFAQ)
PENDING → EXPIRED     (cron only, when seat lock's expires_at passes — see tj-api-ticketing-lifecycle.md)
```

`EXPIRED` payments can never be confirmed or rejected afterward. `REJECTED` payments are a real state but deliberately excluded from the admin payment status filter's dedicated options (see below) — they still show up under "All".

## Storage cleanup

Payment proof images live in R2 under `payments/`. A daily cron (`payment_proof_cleanup`, default disabled — must be explicitly turned on in production) deletes proof images for payments that are `CONFIRMED` or `REJECTED` and older than **2 months**: deletes the R2 file, soft-deletes the `images` row, clears `payments.proof_image_id`. `PENDING` payments are never touched. Per-item failures are skipped and logged, not fatal to the job.

## Admin visibility into payments

- **Filter (`GET /admin/payments?status=`):** four UI options — All / Belum Bayar (`PENDING`) / Lunas (`CONFIRMED`) / Kadaluwarsa (`EXPIRED`). No backend whitelist needed — `EXPIRED` was already a valid enum value, filtering just worked once the UI added the option.
- **Session detail page payment badges:** `WAITING_PAYMENT` → amber "Belum Bayar" badge + `expires_at` countdown; `CONFIRMED` with a `payment_id` → green "Lunas" badge; `CONFIRMED` with no `payment_id` (free session) → no badge. `WAITING_PAYMENT` tickets **do** count toward "Registered" in the admin UI (they hold a locked seat) — this was a gap that got fixed; previously only `CONFIRMED` tickets were shown, hiding people mid-payment.
- **Proof image audit view:** because TICKET payments auto-confirm without ever being reviewed, there was previously no way for an admin to see the uploaded proof at all except via a separate `/admin/payments` call and manual matching. Now `proof_image_url` (a 1-hour presigned R2 URL) and `payment_id` are included directly in `GET /admin/sessions/:session_id/tickets` — audit-only, no approve/reject action available from this view since auto-confirm already happened.

## Related

- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md) — seat lock is what triggers `EXPIRED`
- [Backend Implementation Status](backend-implementation-status.md) — earlier, less accurate read on payment verification
- [Known Bugs](known-bugs.md) — proof link missing from Attended tab (fixed area of the same UI)
- [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md) — the Product-level target spec (methods, reconciliation cases, refund lifecycle, settlement); see its "Gap vs. current tj-api implementation" section for how far this diverges from what's actually built, including one direct contradiction over whether proof upload counts as verification
- [tj-api Error Code Glossary](tj-api-error-codes.md) — every payment endpoint error code
- [Document vs. Implementation — Structural Gaps](../comparisons/document-vs-implementation-structural-gaps.md) — full cross-domain gap table this page's payment row feeds into
