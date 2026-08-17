---
title: Payment Domain & Reconciliation
type: concept
tags: [payment, reconciliation, refund, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Payment Domain & Reconciliation

The Product-level payment target specification, added to the wiki as part of the 2026-08-17 update to the [Master Business Architecture document](../sources/2026-07-31-master-business-architecture.md). **This page describes the target/business-rule spec, not what's actually built** — see "Gap vs. current `tj-api` implementation" below for how much of this exists today.

## Payment domain model

```
Payment Requirement — amount/currency, ticket/registration/top-up purpose, deadline/hold policy, canonical status
Payment Attempt     — method, provider/channel, reference, expiry/status
Reconciliation Case
Settlement
Refund/Credit/Adjustment
```

One requirement can have several attempts (e.g. participant switches payment method), but must never produce duplicate ticket confirmation or payment allocation.

## Method types (conceptual, provider-neutral)

`MANUAL_BANK_TRANSFER`, `MANUAL_QRIS`, `PROVIDER_QRIS`, `VIRTUAL_ACCOUNT`, `EWALLET`, `PROVIDER_BANK_TRANSFER`, `CARD_IF_APPROVED`, `RETAIL_OUTLET_IF_APPROVED`, `OTHER_PROVIDER_METHOD`. Which methods actually appear is decided by Backend per Session/Ticket Offer, amount/currency, policy, and provider readiness — the Frontend never hardcodes specific banks/e-wallets. `QRIS` alone doesn't mean provider-verified: a static/reusable QR without transaction-specific verification is `MANUAL_QRIS`; a dynamic/provider QR is `PROVIDER_QRIS`.

## Verification modes and canonical payment_status

```
MANUAL_RECONCILIATION
PROVIDER_VERIFIED
PROVIDER_VERIFIED_WITH_MANUAL_RECONCILIATION_FALLBACK
```

Uploading proof is **never itself** a verification event. Canonical `payment_status`: `PENDING`, `PROOF_SUBMITTED`, `UNDER_REVIEW`, `REQUIRES_ACTION`, `PARTIAL`, `CONFIRMED`, `REJECTED`, `EXPIRED`, `CANCELLED`, `RECONCILIATION_REQUIRED`, `WAIVED`. Refund/credit/adjustment is a **separate** dimension (see [Event Lifecycle](event-lifecycle.md#ticket-state-is-multi-dimensional)) — a payment that was once `CONFIRMED` stays auditable as confirmed even after a later refund. `REFUND_PENDING` is deprecated/ambiguous — must map to `REFUND_REQUESTED` / `REFUND_REVIEW` / `REFUND_PROCESSING`. Provider-specific statuses are mapped by the Backend adapter to these canonical meanings, never exposed as new Product enums.

## Method flows

- **Manual bank transfer:** show destination + amount/reference + deadline → participant transfers → upload proof/reference if required → `PROOF_SUBMITTED` → Finance `UNDER_REVIEW` → `CONFIRMED`/`REJECTED`/`REQUIRES_ACTION`/`PARTIAL`/`RECONCILIATION_REQUIRED`.
- **Manual/static QR:** no reliable transaction-specific callback → show approved QR → participant pays → submit proof/reference per policy → manual reconciliation. A QRIS payment is never assumed verified just because the instrument is QRIS.
- **Provider QRIS:** Backend creates a transaction-specific QR/reference/expiry → participant scans/pays → provider webhook/inquiry → Backend verifies authenticity + amount + reference → idempotent canonical transition. No proof upload in the normal flow; manual reconciliation is the fallback for mismatch/delay/incident.
- **Virtual Account:** participant picks an available VA/bank/channel → Backend/provider creates VA + amount + expiry → participant pays → webhook/inquiry → verified canonical transition. Which bank channels show up depends on live provider support, never hardcoded.
- **E-wallet/provider checkout:** create attempt → safe provider handoff (checkout/QR/redirect/deep-link) → participant completes/cancels → provider webhook/inquiry → verify → canonical state. A browser "success" redirect alone is **never** sufficient confirmation without trusted server-side verification.
- **Generic provider adapter** (`PROVIDER_BANK_TRANSFER`, `CARD_IF_APPROVED`, `RETAIL_OUTLET_IF_APPROVED`, `OTHER_PROVIDER_METHOD`): Backend creates attempt → provider returns instruction/token/reference/handoff → participant acts → webhook and/or inquiry → authenticity + reference + amount validation → idempotent canonical mapping → expiry/cancel handling → reconciliation when ambiguous → refund capability or documented manual fallback. Every provider adapter must define its supported channels, expiry, authenticity mechanism, inquiry capability, provider-status mapping, duplicate/out-of-order handling, refund support/fallback, settlement availability, and incident behavior. The Frontend only renders what Backend/provider sends — it never infers success from a redirect or provider UI.

## Method switching, fees, deadlines

If a participant switches method, the Payment Requirement stays the same; Attempt A may be cancelled/expired if the provider allows it, and Attempt B is created. If Attempt A is later paid anyway after Attempt B already satisfied the requirement, that's a duplicate/reconciliation outcome — never a double confirm.

Fee policy is one of `ORGANIZER_ABSORBS`, `PARTICIPANT_PAYS`, `INCLUDED_IN_DISPLAYED_PRICE`. If the participant pays the fee, the breakdown (ticket + service fee = total) is shown before the attempt is created/finalized, and refund policy states how the fee is treated.

Payment deadline / seat-hold expiry rules: countdown uses server time; expiry/release happens exactly once and is idempotent; proof submitted before deadline goes to review regardless of when Finance actually finishes reviewing it; a trusted provider transaction that happened before the deadline but whose callback is late can still reconcile using trusted evidence/timestamp; a top-up (mode/seat) has its own target hold/deadline; if a target top-up fails/expires, the source ticket/mode/seat is preserved if still valid; if a seat has already been legitimately released and reassigned, a late payment can't reclaim it — use alternate seat/refund/credit/support reconciliation.

## Provider security and settlement

Backend must: verify provider authenticity/signature (or equivalent), validate transaction/order/reference mapping and amount/currency, protect against replay/duplicates, transition idempotently, keep safe correlation/audit, support inquiry/reconciliation for delayed/missing callbacks, and never trust a browser redirect as confirmation. Provider secrets live in the infrastructure secret control plane, not a Finance UI.

`CONFIRMED` participant payment and provider settlement-to-merchant are **separate state machines**. Settlement states: `SETTLEMENT_NOT_APPLICABLE`, `SETTLEMENT_PENDING`, `SETTLEMENT_PARTIAL`, `SETTLED`, `SETTLEMENT_MISMATCH`, `SETTLEMENT_REVERSED`, `SETTLEMENT_RECONCILIATION_REQUIRED`. Async settlement never auto-cancels an already-valid ticket — entitlement only changes if the provider genuinely reverses/invalidates the transaction under an accepted contract, with reconciliation determining the correct business effect.

## Refund/credit/adjustment

States: `NOT_REQUIRED`, `REFUND_REQUESTED`, `REFUND_REVIEW`, `REFUND_PROCESSING`, `PARTIAL_REFUND`, `REFUNDED`, `REFUND_FAILED`, `CREDIT_ISSUED`, `ADJUSTED`. Refund can be manual or provider-API but must be idempotent/auditable; amount/currency/reason/fee-treatment/source-payment-reference are explicit; a partial refund doesn't erase the fact the original payment was once `CONFIRMED`; a failed refund is never reported as `REFUNDED` — it stays in a recovery/retry/reconciliation path; credit and adjustment need their own reason/audit and aren't the same as a provider cash refund.

## Reconciliation cases

`UNMATCHED_PAYMENT`, `AMOUNT_MISMATCH`, `UNDERPAYMENT`, `OVERPAYMENT`, `REFERENCE_MISMATCH`, `DUPLICATE_PAYMENT`, `GROUP_PAYMENT`, `LATE_PROVIDER_CALLBACK`, `PROVIDER_PENDING_TOO_LONG`, `PROOF_MISMATCH`, `PAYMENT_AFTER_EXPIRY`, `SETTLEMENT_MISMATCH`, `REFUND_MISMATCH` — each with an owner, reason, evidence reference, timeline, resolution, and audit. `GROUP_PAYMENT` here is a Finance reconciliation case (one payment/evidence spanning multiple obligations) — it does **not** activate the `GROUP_BOOKING` capability, which stays `DISABLED` by default (see [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md#current-safety-defaults-2026-08-17)).

## Role boundaries

Participant pays, submits proof if manual, sees own status. Finance verifies manual/reconciliation, handles refund/settlement in scope. Support explains status/handoff but **never** confirms payment. Scanner never sees or verifies proof and never confirms payment. Exception Desk sees a minimum payment summary for routing only — Finance owns reconciliation. Super Admin's application oversight doesn't imply provider-secret access. DevOps owns provider credential/webhook/config infrastructure but isn't a Finance decision-maker.

## Gap vs. current `tj-api` implementation

This spec is considerably more elaborate than what's actually built. Per [tj-api Payment](tj-api-payment.md) (based on the live codebase, 2026-07-31 audit):

| This spec | `tj-api` today |
|---|---|
| Multiple method types (VA, e-wallet, provider QRIS, generic adapter) | Only `MANUAL` (QRIS + user-submitted proof); `provider`/`external_id`/`payment_url` columns exist but unused — a Xendit integration was planned, not built |
| `payment_status` has 11 canonical values including `RECONCILIATION_REQUIRED`, `WAIVED`, `PARTIAL` | Only `PENDING` / `CONFIRMED` / `REJECTED` / `EXPIRED` |
| Refund/credit/adjustment is a full separate lifecycle (9 states) | No refund/credit/adjustment lifecycle exists at all |
| Reconciliation cases (13 types) with owner/evidence/timeline | No reconciliation-case system |
| Settlement tracked as its own state machine | No settlement tracking |
| Manual proof upload is explicitly *never* verification by itself | `TICKET` payments **auto-confirm** on proof submission — proof upload *is* the verification event today, which is a direct conflict with this spec's `15.5`/`27` rule that "manual proof submitted before deadline is only `PROOF_SUBMITTED`/review, never verified just because a file was uploaded" |

That last row is a genuine, not-yet-resolved contradiction between the target spec and the shipped behavior — worth a product decision (accept `tj-api`'s auto-confirm as the intended simplification for Year 1, or treat it as a gap to close) rather than silently reconciling it here.

## Related

- [tj-api Payment](tj-api-payment.md) — actual current implementation
- [Event Lifecycle](event-lifecycle.md) — ticket state dimensions
- [Waitinglist Lifecycle](waitinglist-lifecycle.md) — paid promotion deadline
- [Assigned Seat & Venue](assigned-seat-and-venue.md) — paid seat hold rules
- [Registration, Queue & Capacity](registration-queue-and-capacity.md) — package payment for FULL_SERIES/MIXED
- [Technical Architecture](technical-architecture.md) — provider webhook security
- [RBAC & Privacy Rules](rbac-privacy.md) — Finance/Support/Exception Desk boundaries
