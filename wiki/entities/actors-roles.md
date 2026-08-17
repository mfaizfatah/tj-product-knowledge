---
title: Actors & Roles
type: entity
tags: [rbac, roles, dashboards, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Actors & Roles

Catalog of every actor on the [Terang Jakarta Digital Platform](terang-jakarta-digital-platform.md), their scope, and the dashboard/queue they need to actually want to use the app. Full permission-level detail (what each role can/can't see) is in [RBAC & Privacy Rules](../concepts/rbac-privacy.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Logical surfaces

The app is organized into four logical surfaces — experience/security boundaries, not a requirement for 4 separate apps/deployments/domains/repos:

| Surface | Who | Contains |
|---|---|---|
| **Public/Guest Experience** | No login | Home, About, Unit list/detail, Class landing, Session/Event list/detail, approved Recap & Highlights, FAQ/privacy/terms |
| **Participant Application** | Logged in | Registration, queue/waiting room, waitinglist, payment, Tiket Saya, QR, online join, mode change, personal case (participant-side view of their own Exception/support case — see [Event Lifecycle § Exception Desk](../concepts/event-lifecycle.md#attendance-scanner-and-exception-desk)), feedback, history, profile/security |
| **Operations/Admin Application** | Internal roles, scoped | Unit/Class/Session dashboards, participant/registration, payment review, attendance/scanner, exception desk, waitinglist, notification, rundown, content/recap, feedback, export/report, access/audit |
| **Public Content & Campaign Surface** | Promotion/discovery | SEO landing, campaign URL/UTM, social preview, poster QR, public recap, speaker/partner sharing — never participant data, tickets, payment proof, raw meeting URLs, or internal notes |

**Capability activation guard:** a role, menu, or profile concept being described in the baseline does not prove it's currently built/live — conditional/growth/future surfaces render only once the underlying capability (registry/contract/release gate) is actually activated.

## Access principles

1. Each role sees only the data it needs for its job.
2. Participant data is never opened broadly to MC, speaker, volunteer, or partner community.
3. MC/speaker may see historical/event context only as summary/portfolio/aggregate — never raw participant data.
4. Participant notes are private by default; owner/admin cannot read them without explicit participant consent.
5. Sensitive actions require an audit log entry.

## Actor catalog

Reconciled with the fuller 2026-08-17 actor/workspace table — the platform distinguishes actors down to the Unit/Class/Session level rather than one flat "Admin Event" role; the granularity below reflects the current baseline, though a given Unit may staff several of these scopes with the same person early on.

| Actor | Main responsibility | Scope code | Notes |
|---|---|---|---|
| Super Admin | Global governance, user/access, cross-unit oversight, finance oversight, audit, incident control | `GLOBAL` | Recovery/break-glass, not daily ops; application role only — no automatic infra/secrets access |
| Owner / Unit Owner | Program/portfolio decisions, demand & capacity, finance summary, team & access, risk/cases | `GLOBAL_OR_UNIT` | Same actor family as the old "Program Owner", now explicit at Unit granularity |
| Unit Admin / TQC Admin | Unit setup, Class management, Session calendar, unit team/content, unit report | `UNIT` | New explicit layer between Owner and Class Admin |
| Class Admin | Class overview, Run context, enrollment policy, Session management, enrollment/participant, materials, Class/Run report | `CLASS` | New explicit layer — owns the durable Class, not just one Session |
| Session Admin / Admin Event | Session control center, schedule/venue/ticket offer/pricing/capacity, seat map, registration window/queue, waitinglist, payment overview, staff/gate, reschedule/cancel | `SESSION` | Same as the old "Admin Event", scope now explicitly one Session |
| Panitia / PIC | Operational dashboard, participant lookup, registration/queue ops, attendance summary, venue/gate readiness, rundown, escalation | `SESSION` | Event-day operations |
| Volunteer Scanner | Scanner, recent scans, device/sync status, exception handoff | `SESSION` | Scan only — cannot see full participant list, payment, notes, or export |
| Exception Desk | Case queue, participant/ticket lookup, ticket/seat/mode exception, payment summary/handoff, duplicate-identity resolution | `SESSION` | New dedicated actor — routes payment/eligibility disputes without itself confirming payment |
| Finance / Payment Admin | Manual payment review, provider payment monitor, settlement/reconciliation, refund/credit/adjustment, finance audit | `UNIT_CLASS_SESSION` | Not full raw participant export — reconciliation view |
| Support / WA Admin | Participant search, ticket/payment support (read), account/auth support, notification support, case queue, refund intake | `UNIT_CLASS_SESSION` | Does **not** confirm payment |
| Content / Media | Public content, Unit/Class/Session content, speaker/MC profile, recap/highlights, media consent, campaign/SEO, moderation | `UNIT_CLASS_SESSION` | |
| MC / Host | Session brief, rundown, curated Q&A, announcements | `SESSION` | |
| Speaker | My Sessions, brief, materials, profile/bio, curated Q&A, feedback aggregate | `SESSION` | |
| Participant | Register, ticket, attend, notes, material, history | `OWN` | |
| Partner Community | Collaboration workspace, approved assets, referral/campaign aggregate, assigned Session info | `EXPLICIT_COLLAB` | External, not TJ staff — self-service, gated to their explicit collaboration only; see the 5-stage rollout model in [Speaker & MC Directory § Community collaboration](../concepts/speaker-mc-directory.md#community-collaboration--staged-rollout) (currently early-stage, not the mature workspace yet) |
| Auditor / Read-only Management | Audit log, access-change review, payment-decision audit, registration/ticket/seat audit, export audit | `GLOBAL_OR_SCOPED_READONLY` | Zero edit capability |
| DevOps / Developer | Service health, queue/worker/outbox health, payment/online-provider health, deploy/release, secrets/env, DB/backup/restore, incident response | `INFRASTRUCTURE` | Infrastructure control plane — separate from the application control plane above; does not itself grant Finance/participant mutation rights |

## Workspace principle

- Participant workspace is fully separate from staff/admin workspace.
- Menus appear based on capability + scope, but the Backend still enforces resource-level authorization independently — UI visibility is never itself the authorization boundary.
- Exact routes/components are Frontend-owned; the semantic capability behind them isn't allowed to disappear.
- Super Admin (application role) does **not** automatically get infrastructure secrets/DB/server/CI-CD access, and DevOps (infrastructure role) does **not** automatically get Finance or participant-mutation permission — application and infrastructure are separate control planes (see [Terang Jakarta Digital Platform](terang-jakarta-digital-platform.md)).

**Private Notes guard:** Content/Media, Owner/Admin, Support, Finance, MC, Speaker, Partner, Auditor, Super Admin, and DevOps do **not** get routine access to participant Private Notes — publication only happens through explicit share/submission + consent + moderation, if that capability is activated. See [Notes Experience](../concepts/notes-experience.md).

**Mandatory menu coverage:** every menu/screen/flow is expected to define — actor + scope, purpose, read/mutation actions, relevant state profile, semantic business/error codes, data boundary, recovery/idempotency rule, audit requirement (if sensitive), accessibility behavior, analytics allowlist, escalation owner, and acceptance/E2E test. A fuller actor/menu/state/exception matrix is referenced in the source (`docs/master/18-actor-menu-state-exception-catalog.md`, `docs/contracts/actor-menu-state-exception-registry.json`) but wasn't included in this ingest — flagged as a follow-up source if that level of detail becomes needed.

## Dashboard design principle

```
1 role = 1 primary work need
1 dashboard = 1 primary action
Sensitive data only appears when the role needs it
Participant dashboard: light, experience-oriented
Operational dashboards: task/queue-oriented
Owner dashboard: decision-oriented
Technical dashboard: incident-oriented
```

## Dashboard summary by actor

| Actor | Dashboard focus | Cannot see |
|---|---|---|
| Participant | Home (active events, CTA), Event list, Ticket/QR, Moments (recap/highlights/curated Q&A), Profile (history, notes, material) | — (own data only) |
| Owner/Executive | Event overview, registration funnel, attendance rate, waitinglist demand, community growth, finance summary, speaker/MC performance, content performance, risk/issue queue | Private notes |
| Admin Event | Event setup checklist, registration monitor, ticket delivery, waitinglist manager, rundown manager, check-in monitor, Q&A moderation, issue queue | — |
| Panitia/PIC | Today's event, participant search (masked), manual check-in request, waitinglist onsite, rundown hari-H, check-in summary, Q&A pending, issue notes | Full finance report, private notes, cross-event export |
| Volunteer Scanner | Scan QR, manual code input, scan result, sync status, escalate | Full participant list, WA/email, payment, export, notes, finance |
| MC/Host | Event brief, rundown, MC script/cue notes, curated Q&A, speaker info, moments/recap cue | Participant raw list, WA/email, payment, private notes, export |
| Speaker | Event brief, audience aggregate, curated Q&A, material upload, quote approval, feedback summary, own profile preview | Participant raw data, WA/email, finance, private notes |
| Finance/Bendahara | Payment summary, Belum Bayar (unpaid), pending verification, rejected proof, need manual check, expiring seat lock, paid after reminder, no response, refund pending, finance export | Event content, rundown, check-in, private notes, Q&A detail (except public/curated) |
| Payment Support/WA Admin | Ticket search, resend, payment reminder queue, support case, escalation, follow-up history | Verify payment, refund, export, private notes |
| Content/Media | Official recap draft, community highlights pending, takedown requests, material consent, documentation upload, quote bank, template cards | Private notes, raw participant export |
| Partner Community | Collaboration event, public recap, aggregate attendance, public documentation, public speaker/MC profile | Raw participant data, WA/email, finance, private notes, internal review, raw export |
| Super Admin | System config, role & access, audit log, data recovery, notification health, storage monitor, security alerts | — (full access, but every action is audited) |
| DevOps/Developer | API health, notification jobs, scanner error, payment callback log, deployment status, database health, incident log | Should not use technical access for daily business ops |
| Auditor/Read-Only | Sensitive action log, export log, payment verification log, access log, change history, read-only reports | Any edit action |

## Operational queue baseline per actor

Each operational role needs a queue/filter, not just a generic dashboard:

| Role | Queue |
|---|---|
| Owner | Pending publish, at-risk events, high waitinglist, payment issue summary, content awaiting approval |
| Admin Event | Pending registration issue, duplicate registration, waitinglist, failed ticket resend, incomplete rundown, check-in issue |
| Panitia/PIC | Today's event, check-in problem, manual check-in request, onsite waitinglist, rundown change, Q&A pending moderation |
| Volunteer Scanner | Scan queue, failed scan, duplicate scan warning, offline/sync pending |
| MC | Current event brief, latest rundown, curated Q&A, cue update |
| Speaker | Upcoming event brief, curated Q&A, pending material upload, quote/material approval |
| Finance | Belum bayar, pending verification, rejected proof, expiring seat lock, need manual check, refund pending, paid after reminder |
| Payment Support | Need reminder, no response, ticket resend request, payment escalation to finance |
| Content | Official recap draft, highlight pending review, takedown request, material consent pending, documentation pending upload |
| Participant | Upcoming ticket, pending payment, waitinglist status, submitted moments pending review, saved notes/material |
| Partner | Collaboration event summary, public recap, agreed aggregate report |
| DevOps | Failed notification jobs, API error spike, scanner error, payment callback error, deploy/rollback status |
| Auditor | Sensitive action log, export log, role change log, payment verification log |

## Edit authority: Panitia specifically

Panitia may edit without approval: time, operational description, quota (if delegated), event-specific operational notes, internal rundown.

Panitia may **not** edit without Owner approval: main date, main location, primary speaker/MC, payment settings, event type, official live link, public cancellation notice.

## Related

- [Terang Jakarta Digital Platform](terang-jakarta-digital-platform.md)
- [RBAC & Privacy Rules](../concepts/rbac-privacy.md)
- [Speaker & MC Directory](../concepts/speaker-mc-directory.md)
- [Quality Gate](../concepts/quality-gate.md)
