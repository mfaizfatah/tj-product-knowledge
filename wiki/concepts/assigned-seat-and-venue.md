---
title: Assigned Seat & Venue
type: concept
tags: [seat, venue, capacity, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Assigned Seat & Venue

Seat map, seat hold, venue visibility, and ticket-offer/zone mechanics — added to the wiki as part of the 2026-08-17 update to the [Master Business Architecture document](../sources/2026-07-31-master-business-architecture.md). Assigned-seat selection is a genuinely more complex capability than generic inventory allocation and is **not assumed available** just because a venue has a floor plan graphic — it only applies when `ASSIGNED_SEAT` is explicitly enabled for a Session.

## Venue detail and floor plan

For `OFFLINE`/`HYBRID` Sessions, venue detail can include venue name, full address, coordinates/map link, directions from a nearby landmark, public transit options, nearest station/stop, parking, drop-off/pick-up point, entry gate, floor/room, check-in point, accessibility notes, security/access notes, and a floor plan if needed. A floor plan can be:

- **`INFORMATIONAL`** — shows doors, stage, restrooms, prayer room, check-in area, seating zones, emergency exits.
- **`ZONE_BASED`** — shows ticket category/zone (REGULAR, PREMIUM, VIP, BALCONY, or other Product-approved categories).
- **`ASSIGNED_SEAT`** — participant picks/gets a specific seat. The more complex capability; not automatically available just because a floor-plan image exists.

Venue visibility itself can be scoped `PUBLIC` / `REGISTERED_ONLY` / `CONFIRMED_ONLY` / `STAFF_ONLY` — for private/invite-only events, exact address, gate instructions, or a sensitive floor plan can be withheld until the participant meets eligibility.

## Seat allocation state machine

```
Session → Ticket Offer / Venue Zone → Seat Map → Seat → Seat Hold → Confirmed Seat Assignment
```

Canonical per-seat states: `AVAILABLE` (can be attempted for hold), `HELD` (temporarily locked to one participant/registration until `hold_expires_at`), `ASSIGNED` (a confirmed/valid seat-assignment ticket), `BLOCKED` (not publicly selectable for operational/accessibility/reserved reasons).

**The seat map is a view, not the allocator** — it can be slightly stale. A participant only actually has a temporary claim on a seat once the Backend returns a successful atomic hold. Example race:

```
User A sees A12 AVAILABLE, User B sees A12 AVAILABLE
Both click A12 nearly simultaneously → Backend atomic hold
  → A gets HOLD_CREATED, B gets SEAT_UNAVAILABLE
```

Invariant: for one Session + seat identity, at most one active hold/assignment exists — two participants never simultaneously hold or are assigned the same seat.

A seat hold minimally carries: seat identity, hold owner/registration identity, an opaque hold reference, `hold_expires_at`, and `server_time` (exact field names are Backend's call).

Multi-seat selection defaults to **all-or-nothing**: either every requested seat holds successfully, or none of them do — unless Product explicitly approves partial allocation.

### Multi-seat selection is not group booking

Picking multiple seats for one participant/account does not imply the app supports booking for multiple named participants. Current defaults: `GROUP_BOOKING = DISABLED`, `TICKET_TRANSFER = DISABLED`, `TICKET_RESALE = DISABLED`. If group booking is enabled later, Product has to pick `LEAD_BOOKER` or `NAMED_PARTICIPANTS` and lock owner/payment, per-seat participant identity before cutoff, duplicate-identity rule, transferability, partial-attendee cancellation, group refund/credit, one-payer-vs-split-payment, check-in identity matching, and the privacy boundary between lead booker and group members. Until that's activated via contract, multi-seat selection is never treated as group booking, transfer, or resale.

### Paid seat rules

Seat price/eligibility comes from the server-side ticket offer/zone mapping — an SVG/static seat map is never the source of truth for price. For paid tickets: the seat must hold successfully before the participant enters payment; payment/proof follows [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md); expiry/release is idempotent; manual proof submitted before deadline is `PROOF_SUBMITTED`/review only, never treated as verified just because a file was uploaded; trusted provider evidence showing the transaction happened before the deadline can still follow verification/reconciliation even if the callback is late; if a hold was legitimately released and the seat given to someone else, a late payment can never reclaim it — use alternate-seat + consent, refund/credit, or support/reconciliation instead.

Seat selection must be accessible: status isn't distinguished by color alone, row/seat labels are screen-reader readable, and accessible/companion/restricted seats follow server-side eligibility, not client-side assumptions.

## Seat change after selection

A separate policy from mode switch (see [Event Lifecycle](event-lifecycle.md)): `DISABLED` / `SUPPORT_ONLY` / `SELF_SERVICE_BEFORE_CUTOFF`. If self-service is enabled:

```
current seat stays ASSIGNED → participant picks target seat
  → Backend atomic-holds target → calculate price difference if moving offer/zone
  → resolve top-up/refund/adjustment if needed → commit target assignment
  → release current seat exactly once
```

The current seat is never released before the target seat and payment condition can actually commit — if the target fails, the hold expires, or payment fails, the participant keeps their current seat. Moving to a pricier zone follows a top-up deadline; moving to a cheaper zone follows refund/credit/adjustment policy — value is never silently lost.

## Ticket offer, pricing zones, and capacity visibility

A Session can have multiple ticket offer/inventory buckets (e.g. `OFFLINE • REGULAR`, `OFFLINE • PREMIUM`, `OFFLINE • VIP`, `ONLINE`, `STUDENT`, `EARLY_BIRD`, `SPONSOR/INTERNAL`), each with its own label, attendance mode, venue zone, price, sales window, eligibility, capacity, allocated/held/available counts, waitinglist rule, refund/top-up rule, and visibility.

Public capacity display policy, chosen per Session or per offer/zone:

| Policy | Behavior |
|---|---|
| `EXACT` | Shows a safe, server-authoritative number ("27 seats left") |
| `LIMITED_ONLY` | No number — a label like "Kursi Terbatas" |
| `STATUS_ONLY` | Only `AVAILABLE` / `LIMITED` / `SESSION_FULL` / `WAITINGLIST_AVAILABLE` |
| `HIDDEN` | No number shown at all; CTA still follows the server's decision |

Backend/Ops always sees accurate inventory numbers regardless of what's shown publicly. Capacity can't be lowered below `allocated + active held/reserved` without an impact-aware migration/override, and the change must be auditable. Price/eligibility/sales-window changes never retroactively alter a ticket/payment attempt that already exists, except through explicit migration/adjustment policy — historical snapshot/audit stays available. The Frontend never computes "seats left" itself from stale/cached data; `EXACT` is only used when the value is genuinely server-authoritative with adequate freshness. Hiding/showing the number never changes the underlying allocation, waitinglist, or oversell-protection rules. Total quota is never treated as a security boundary — a public endpoint only returns what policy actually allows.

## Related

- [Registration, Queue & Capacity](registration-queue-and-capacity.md)
- [Waitinglist Lifecycle](waitinglist-lifecycle.md)
- [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md)
- [Event Lifecycle](event-lifecycle.md)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — current safety defaults (group booking/transfer/resale disabled)
