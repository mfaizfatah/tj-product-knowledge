---
title: RBAC & Privacy Rules
type: concept
tags: [rbac, privacy, security, governance, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# RBAC & Privacy Rules

Detailed permission logic for the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md), complementing the actor catalog in [Actors & Roles](../entities/actors-roles.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Legend used in permission matrices

| Symbol | Meaning |
|---|---|
| ✅ | Allowed / full, within role scope |
| ⚠️ | Limited, by assignment, or requires reason/audit |
| 👁️ | View only |
| ❌ | Not allowed |

## Notable permission boundaries

- **Super Admin** can technically do everything, but is not meant for daily operations; every action requires audit log, and high-risk actions require a `break_glass_reason`.
- **Private notes** are never readable by Owner, Admin, Finance, Content, or even Super Admin as a normal workflow — only in a legal/security incident via break-glass + audit.
- **Finance** gets a dedicated *finance reconciliation view*, not a general raw participant export. Finance view includes name, ticket/registration code, registration status, payment status, nominal, payment method, proof/reference, payment time, refund status, and WA/email only masked or need-based (audited when unmasked).
- **MC, Speaker, Volunteer, Partner** never see raw PII (full WA/email, private notes, payment/finance detail, raw participant export) — only aggregates and curated content.
- **Panitia** can search participants (masked), scan/check-in, manage rundown for assigned events — but cannot edit payment settings, view full finance reports, export across events, or view private notes.

## Payment follow-up & manual reminder flow

Automated notifications exist, but Finance/Payment Support also needs a manual follow-up queue because participants often forget to pay, upload no proof, transfer mismatched amounts, or miss automated notifications.

```
Finance/Payment Support opens Finance Dashboard
→ Select event
→ Filter: Belum Bayar / Pending Verification / Rejected / Expiring Seat Lock
→ View finance follow-up list
→ Click participant
→ See payment status + ticket code + WA/email (need-based)
→ Copy WA reminder template or open WhatsApp link
→ Manual follow-up (japri)
→ Mark: reminded_1 / reminded_2 / no_response / paid_after_reminder / cancelled
→ Add follow-up note
→ Audit log recorded
```

Payment follow-up queues required on the Finance Dashboard: Belum Bayar, Pending Verification, Rejected Proof, Expiring Seat Lock, Need Manual Check, Paid After Reminder, No Response.

Rules: reminders are only for payment/seat-confirmation needs; WA numbers are never bulk-exported; full WA number access is always audited; every follow-up ends in a final status (paid / no response / cancelled / still pending).

## Privacy rule matrix (condensed)

| Data | Owner | Admin | Panitia | Volunteer | MC | Speaker | Finance | Content | Support | Partner |
|---|---|---|---|---|---|---|---|---|---|---|
| Participant name | ✅ | ✅ | ✅ assigned | 👁️ scan result | ❌ aggregate | ❌ aggregate | ✅ finance view | ⚠️ submitter only | ✅ support case | ❌ |
| WA/email | ✅ need-based | ✅ need-based | ⚠️ masked/search | ❌ | ❌ | ❌ | ⚠️ masked/follow-up | ❌ | ⚠️ support case | ❌ |
| Payment status/proof | ✅ | ⚠️ delegated | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ⚠️ status only | ❌ |
| Private note | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Shared/public note | ✅ if shared | ✅ if shared | ✅ moderate | ❌ | ❌ unless curated | ❌ unless curated | ❌ | ✅ moderate | ❌ | ✅ public only |
| Internal speaker/MC review | ✅ | ✅ | ⚠️ input | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Audit log | ✅ program | ⚠️ limited | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Full per-action matrix (30+ actions × 12 roles) lives only in the raw source — pull `raw/master-business-architecture/02-actor-role-access.md` §4.2 if a specific action's permission needs verifying.

## Privacy principles

- Collect only necessary data; progressive profiling over asking for everything upfront.
- Account deletion/anonymization must still preserve mandatory financial/audit/anti-fraud retention — delete/anonymize what's no longer needed, but keep required records minimum-access and auditable rather than deleting them outright.
- Explain purpose; restrict access by role/scope; never expose PII publicly.
- No secrets or PII in logs, observability events, alerting channels, or incident notifications.
- Any key/identifier embedded in a public or mobile client is **not** a confidential security boundary — provider/server secrets never go to the client; the Backend still does authentication/authorization, scope/resource validation, and rate/risk control regardless of what the client holds.

## Sensitive-data boundary

| Data | Default visibility |
|---|---|
| Public content | Guest/public, after publish/visibility gate |
| Own participant profile/ticket/payment | Participant themself |
| Scoped participant PII | Support/ops roles, minimum-necessary per scope |
| Payment proof/provider transaction/refund | Finance, scoped; Support/Exception Desk get minimum summary only |
| Raw meeting credential | Restricted Backend/provider config — never generic/public |
| Audit evidence | Auditor/authorized management, read-only |
| Provider/API secrets, DB/server/CI-CD/env | Infrastructure control plane / DevOps — not an application role |

## Cross-repository ownership & development authority

Product decisions, technical implementation, and UI implementation are deliberately owned by three different repositories, each with a scope the others can't override unilaterally:

- **Docs/Product repo** owns canonical product decisions, actor journeys, business rules, the shared cross-repo feature contract (`features/*.md` — a shared contract, not a Backend implementation diary), the Contract ID/version/status registry, the Contract acceptance/sign-off registry, semantic state/error and role/scope baselines, SOPs, and risk/governance.
- **Backend repo** owns exact technical implementation — schema/migrations, endpoints/OpenAPI, ADRs, authorization implementation, transaction/concurrency handling, queue/outbox reliability, security implementation, observability, tests, load-test evidence. Docs/Product can lock invariants, outcomes, security boundaries, and acceptance criteria, but can't dictate table names, endpoints, framework layers, or source structure unless that's already an accepted technical contract.
- **Frontend repo** owns the design-system implementation, exact routes/screens/components, API client/types, state/rendering, responsive/accessibility implementation, analytics, and Frontend/E2E tests. It must consume the accepted OpenAPI and shared semantic state/error mapping — **UI visibility is never itself an authorization boundary**.

**Governed change workflow** for anything behavior-changing (this is the actual gate, not a suggestion):

```
README.md
→ DEVELOPMENT-SOURCE-OF-TRUTH.md
→ docs/contracts/contract-registry.json
→ docs/contracts/contract-acceptance-registry.json
→ exact affected CTR version + registered primary features/*.md
→ relevant canonical docs/master/
→ applicable semantic catalogs/supplements
→ Backend current-state audit + proposed technical representation
→ Frontend consumer-impact review
→ required Product + Backend + Frontend sign-off
→ acceptance/sign-off evidence registered
→ exact Contract version = ACCEPTED
→ Backend final implementation/OpenAPI/tests
→ Frontend final integration/tests
→ QA/E2E/security/load/provider evidence
→ immutable/pinned evidence
→ release gate
```

Before a Contract reaches `ACCEPTED`, Backend/Frontend may audit, propose, prototype, or test — but must not quietly pick a disputed business rule as final behavior. If the product baseline, contract, OpenAPI, and actual implementation disagree, that's a gap/change record to be filed, not something one document resolves by itself. See [Quality Gate](quality-gate.md) for the full acceptance-summary checklist this feeds into.

## Access quality gate (pre-launch checklist)

- Super Admin actions are always audited even though technically unrestricted.
- Every role has a clear, singular work purpose.
- Finance uses reconciliation view, not raw participant export.
- Panitia gets an operational participant view scoped to assigned events only.
- Volunteers see only their own scan results.
- MC/speaker/partner never see participant PII.
- Private notes are unreadable by admin/owner/finance/content.
- Export is role-restricted and purpose-bound.
- Sensitive actions are audit-logged.
- Any full WA/email/payment-proof access requires an operational reason.
- DevOps/Developer access is never used for daily business operations.
- Auditor/read-only roles have zero edit capability.

## Related

- [Actors & Roles](../entities/actors-roles.md)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
- [Quality Gate](quality-gate.md)
- [Risk Register](risk-register.md) — see R-008 (panitia overreach) and R-009 (PII exposure to MC/speaker/partner)
