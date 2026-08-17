# Log

Append-only. One entry per ingest/query/lint. Keep the `## [YYYY-MM-DD] type | Title` prefix consistent so it stays greppable (`grep "^## \[" log.md | tail -5`).

## [2026-07-31] ingest | Master Business Architecture & System Design Document (v1.6)

Batch-ingested 17 files (index + docs/master/00-16) copied into `raw/master-business-architecture/`.

- Created 2 entity pages: `entities/terang-jakarta-digital-platform.md`, `entities/actors-roles.md`
- Created 9 concept pages: `rbac-privacy.md`, `feature-baseline.md`, `event-lifecycle.md`, `notes-experience.md`, `official-recap-community-highlights.md`, `speaker-mc-directory.md`, `technical-architecture.md`, `roadmap-release-plan.md`, `quality-gate.md`, `risk-register.md`
- Created 1 source summary page cross-linking all 17 raw docs to the wiki pages they fed
- Updated `index.md` with all new pages
- Flagged gap: doc 13 (Documentation & PPT Package) references a diagram/PPT package (`docs/diagrams/`, `docs/ppt/`, `docs/pptx/`) not included in this ingest — worth sourcing later if visual material becomes relevant
- Flagged minor inconsistency: release numbering differs between `feature-baseline.md` (R1-R6) and `technical-architecture.md` (R0-R7) — not reconciled in source, noted in both pages

## [2026-07-31] query | Open discussion items follow-up

User asked what open discussions remain unresolved. Surfaced doc 10's "Open Questions and Recommended Defaults" table (8 unlocked product questions, e.g. payment mandatory?, multi-session events?, login required?) which had not been filed as its own wiki section during initial ingest — added as a new section to `concepts/feature-baseline.md` with cross-link to `technical-architecture.md` (schema impact of multi-session events) and `notes-experience.md`. Also pointed to open risk items R-001, R-017, R-019 in `concepts/risk-register.md` as still-unresolved.

## [2026-07-31] ingest | tj-api backend codebase audit + open questions resolved

User answered the 8 open questions from `feature-baseline.md`, then asked to check `terangjakarta-web-backend` (`tj-api`) against them since the platform is partially built already.

- Inspected live `tj-api` codebase (schema, system-design.md, migrations) — created source page `sources/2026-07-31-tj-api-backend-audit.md` and concept page `concepts/backend-implementation-status.md` (feature-by-feature built/partial/not-built table vs. F-001–F-026)
- Resolved feature-baseline.md open questions table: payment optional, online attendance required, multi-session events supported, login required, basic profile (flagged as richer-than-basic in practice), WhatsApp mandatory — all confirmed and already matched by existing `tj-api` implementation
- User initially proposed TQC become a full platform Unit (contradicting locked DEC-002/DEC-003 and risk R-001) — flagged the conflict before filing; user then confirmed master baseline stays as-is, TQC remains entry-point-only, not merged. No change made to DEC-002/DEC-003 or R-001.
- Structural gap found and flagged: no `programs`/`units` table exists in `tj-api` at all — the baseline's 3-level hierarchy (Unit/Program → Series → Event) is currently flattened to 2 levels (`classes → sessions`). Noted this is a separate open task from the TQC decision — if/when a Unit/Program table is built (e.g. for TerangKids), it should not be built as a TQC-enablement feature.
- "Are notes public?" remains the one genuinely unresolved open question (not yet built in `tj-api`, no new decision made)
- Updated `index.md` with new source and concept pages

## [2026-07-31] ingest | terangjakarta-apps/features/ — 30 dev-ready feature specs

User asked whether `terangjakarta-apps/features/` had been ingested (it hadn't) and whether it should be — confirmed yes given it's the actual dev-ready spec layer, likely closer to real `tj-api` behavior than the master baseline. User chose full-batch ingest of all 30 files.

- Copied 30 files into `raw/feature-specs/`, created source page `sources/2026-07-31-feature-specs.md`
- Created 8 new concept pages grouped by domain (not 1:1 with source files): `tj-api-ticketing-lifecycle.md` (session/class/ticketing/hybrid/seat-lock/waitlist/attendance-confirmation/location), `tj-api-attendance.md`, `tj-api-payment.md`, `tj-api-auth-profile.md`, `tj-api-notifications.md`, `tj-api-admin-ops.md` (audit trail + participant tools + master data), `talent-mapping-elevathon.md`, `known-bugs.md`
- Corrected `concepts/backend-implementation-status.md` in several places where the earlier codebase-skim audit was wrong or incomplete: sessions actually have 3 types (OFFLINE/ONLINE/HYBRID, not 2), TICKET payments auto-confirm by design (not a gap), WA gateway is Watzap not Fonnte, notification log absence confirmed as deliberate (not just unseen), reminder mechanism is actually two separate systems (seat lock + attendance confirmation)
- Flagged new scope-reconciliation item: `talent-mapping-elevathon.md` describes a fully-specced feature (Elevathon skill/talent profiling, admin dashboard, team formation) that does not appear anywhere in the master baseline's traceability matrix — surfaced as an open question for the team, not resolved
- Updated `index.md` with all new pages

## [2026-07-31] query | Resolved three open questions

User answered the three open items from the previous entry:
1. "Are notes public?" — still undecided, no change (remains the one open item in `concepts/feature-baseline.md`)
2. Talent Mapping (Elevathon) — confirmed a **separate initiative**, not part of the master baseline / traceability matrix. Updated `concepts/talent-mapping-elevathon.md` to mark this resolved (was previously an open question for the wiki maintainer).
3. Diagram/PPT package (`docs/diagrams/`, `docs/ppt/`, `docs/pptx/`) — decided **not to ingest**. Updated `sources/2026-07-31-master-business-architecture.md` to mark this an intentional scope decision, not a pending gap.
- Updated `index.md` wording for Talent Mapping entry to reflect resolution

## [2026-07-31] ingest | terangjakarta-apps/docs/operational/ — 9 SOP files

Following up on one of the remaining open items (gap #6, "should docs/operational/ be ingested") — user said yes.

- Copied 9 SOP files + README into `raw/operational-sop/`, created source page `sources/2026-07-31-operational-sop.md`
- Created one consolidated concept page `concepts/operational-sops.md` (not 9 separate pages — each source file is short and mostly restates existing RBAC boundaries per role; the page focuses on new workflow/escalation content: owner/admin event checklist stages, panitia escalation table, finance/support flows, content takedown ordering, volunteer scan-result table, and the incident runbook)
- Notable finding: the incident runbook's first step for "WA/email failed" is "check notification log" — but `concepts/tj-api-notifications.md` already established no such persisted log exists in `tj-api` by design. Flagged this as a real operational gap (documented incident response assumes tooling that isn't built) rather than silently reconciling it
- Updated `index.md` with new source and concept pages

## [2026-07-31] query | Direct code review of tj-api waitlist implementation

User asked whether backend code could be checked for edge cases/bugs beyond what the specs document. Read `internal/usecase/waitinglist/*.go`, `internal/repository/waitinglist/repository.go`, `internal/db/queries/waiting_list.sql`, `internal/usecase/ticket/register.go`, `internal/cron/ticket_expire.go`, `internal/cron/attendance_expiry.go` directly (not just the specs already ingested).

Found two new, code-confirmed bugs not present anywhere in the ingested specs:
- **BUG-6 (High):** `register.go` creates a `payments` row before the capacity-checked atomic ticket insert for paid sessions — two non-transactional writes. If the ticket insert loses a race for the last seat (`session_full`), the payment is never expired/cleaned up, unlike the equivalent path in `waitinglist/confirm.go` which does handle this correctly. Orphaned `PENDING` payments aren't touched by `payment_proof_cleanup` (only cleans CONFIRMED/REJECTED) — would show as phantom unpaid entries in Finance dashboards/Telegram digest indefinitely.
- **BUG-7 (Medium):** `attendance_expiry.go` (H-2 confirmation-deadline cron) calls `Advance()` once per expired ticket with no per-session dedup, unlike `ticket_expire.go` (seat-lock cron) which explicitly dedupes via a map — same root scenario (batch expiry frees N seats for one session), same fix already exists elsewhere in the codebase, just not reused here. Can over-notify waitlisted users when only some of them will actually get a seat.

User asked to write these into the actual project source (not just this wiki) so they can become GitHub issues:
- Appended BUG-6 and BUG-7 to `terangjakarta-apps/features/waiting-list.md` (the live project repo, not `raw/`), following the file's existing BUG-N format exactly — summary, severity, steps to reproduce, expected/actual, root cause/scope, progress
- Updated `concepts/known-bugs.md` in this wiki to add both to the Open table and extended "Pattern worth remembering" with two new patterns: non-transactional multi-step writes need compensating cleanup, and "once per X" logic must dedupe across a batch not just per item
- Did not push this wiki's git repo or touch `raw/` (source snapshots stay immutable) — only the live `terangjakarta-apps` file and this wiki's `concepts/known-bugs.md` were changed

## [2026-08-17] ingest | Master Business Architecture & System Design Document -- full-parity update

User asked to ingest `terangjakarta-apps/Master Business Architecture & System Design Document.md` explicitly as an update to the already-ingested v1.6 baseline, not as new requirements. The root file had evolved from the 17-file split (`docs/master/00-16`, ingested 2026-07-31) into a single, much more detailed 38-section document -- same product/domain/decisions, but with orthogonal state machines, seat/venue mechanics, and a formal contract-governance layer spelled out explicitly. Archived to `raw/master-business-architecture-fullparity/master-business-architecture-and-system-design-document.md`.

- Updated `sources/2026-07-31-master-business-architecture.md` in place (kept the original filename/date since it's the same underlying document) -- added a version-history note and a change-map table instead of creating a duplicate dated source page
- Refreshed 6 existing pages in place: `entities/terang-jakarta-digital-platform.md` (Unit/Class/Run/Session hierarchy relabeled, architecture reading-model funnel, TQC current-state lock, current safety defaults, control-plane distinction), `entities/actors-roles.md` (4 logical surfaces, expanded actor table down to Unit/Class/Session granularity, workspace principle), `concepts/event-lifecycle.md` (9 orthogonal ticket-state dimensions, session-change impact-aware lifecycle, scanner/exception-desk states, attendance-confirmation default), `concepts/rbac-privacy.md` (privacy principles, sensitive-boundary table, cross-repo ownership/CTR contract-governance chain), `concepts/technical-architecture.md` (Global UI State Model, high-traffic architecture outcome, analytics allowlist), `concepts/quality-gate.md` (contract-governance chain, acceptance-summary highlights, current safety defaults)
- Light touch on `concepts/feature-baseline.md` -- added the P0/P1/P2 implementation-priority framing as a third axis alongside the existing R1-R6/R0-R7 release numbering (not a replacement)
- Created 4 new concept pages for material that was previously only implicit or fragmentary: `concepts/waitinglist-lifecycle.md`, `concepts/registration-queue-and-capacity.md`, `concepts/assigned-seat-and-venue.md`, `concepts/payment-domain-and-reconciliation.md`
- Cross-linked `concepts/tj-api-payment.md` to the new payment page
- **Flagged, not silently reconciled:** `payment-domain-and-reconciliation.md`'s "Gap vs. current tj-api implementation" section surfaces a direct contradiction -- the new spec says manual proof upload is never itself a verification event, but `tj-api` auto-confirms TICKET payments on proof submission today. Needs a product call (accept as intentional Year-1 simplification, or treat as a gap to close).
- Flagged, not ingested: two upstream governance documents in the same repo (`TERANG-JAKARTA-ALL-IN.md`, `Development-Source-of-Truth.md`) and a set of referenced sub-documents (`docs/master/17-26`, `docs/contracts/12-16`, `docs/contracts/actor-menu-state-exception-registry.json`, `docs/diagrams/`, `docs/backend-coordination/`) that this document points to but weren't part of this ingest
- Updated `index.md` with all refreshed/new pages
- Note: an earlier attempt to parallelize this update across background subagents was cancelled by the user before any file was touched (Edit was denied permission in the backgrounded sessions) -- this ingest was redone directly in the main session instead

## [2026-08-17] query | Structural gaps between document and tj-api implementation

User asked what structural gaps exist between the master document and the actual `tj-api` implementation. Synthesized from existing pages (`backend-implementation-status.md`, `tj-api-ticketing-lifecycle.md`, `tj-api-payment.md`, `tj-api-admin-ops.md`, `payment-domain-and-reconciliation.md`) -- no new source reading, pure cross-referencing.

- Filed the synthesis as a new comparison page: `comparisons/document-vs-implementation-structural-gaps.md` -- a summary table across 10 structural areas (domain hierarchy depth, actor/role model, ticket-state dimensionality, payment state/methods, payment verification model, assigned seat/venue, Class enrollment policy, mode switch, notification reliability, audit log richness, exception-desk case tracking), plus a "Reading the gaps" section distinguishing intentionally-deferred capability from the one genuine contradiction (payment proof-upload-as-verification)
- Called out the actor/role model as the widest practical gap (entire RBAC model is enforced by convention only -- `tj-api` has just `USER`/`ADMIN`) and the payment verification rule as the one actual contradiction rather than a missing feature
- Updated `index.md` with the new Comparisons entry

## [2026-08-17] query | tj-api error code glossary

User asked for a full dictionary of tj-api's error codes. Grepped all 30 `raw/feature-specs/*.md` files for `| HTTP-status | \`error_code\` |` table rows -- 13 files defined their own error table (auth, google-sso, invite-user, profile, class, session, ticketing, hybrid_session, waiting-list, payment, attendance, attendance-confirmation, online-attendance-join); the other 17 (admin-UI tweaks, cron jobs, notification plumbing) reuse existing endpoints' errors and don't introduce new codes -- confirmed by a broader loose grep, not just assumed.

- Created `concepts/tj-api-error-codes.md` -- full glossary grouped by domain (generic/shared, auth & profile, class & session, ticketing & registration, waitlist, payment, attendance), plus a closing section on the 400/409/422 status-code pattern (malformed input vs. concurrency conflict vs. resource-state-invalid) and a note that 400/401/403/404 are deliberately excluded from Telegram alerting
- Updated `index.md` with the new page
- Also fixed a data-integrity issue found mid-session: `raw/master-business-architecture-fullparity/` was empty -- the file copied there at the start of this session had disappeared (likely a side effect of the cancelled background-agent attempt). Re-copied it from the live `terangjakarta-apps/` source; verified byte-identical size (110899 bytes) to the original copy

## [2026-08-17] lint | Full wiki lint pass

Ran the Lint workflow end to end: broken-link/anchor scan (Python script, GitHub-slug-accurate), orphan-page check (inbound-link count per page), stale-terminology scan, and a read-through of the 5 pages untouched by the 2026-08-17 update (roadmap-release-plan.md, risk-register.md, speaker-mc-directory.md, notes-experience.md, official-recap-community-highlights.md) to check for contradictions.

**Fixed (unambiguous):**
- 4 broken anchors, all pointing to `feature-baseline.md#open-questions--recommended-defaults` (missing the `-not-yet-locked` suffix the real heading has) -- in `backend-implementation-status.md`, `tj-api-auth-profile.md` (x2), `sources/2026-07-31-tj-api-backend-audit.md`
- 1 stale placeholder anchor -- `tj-api-auth-profile.md` linked `[Master Data](#master-data-not-yet-in-wiki)`, a same-page placeholder left over from before Master Data had its own section; now correctly points to `tj-api-admin-ops.md#master-data`
- 8 missing cross-links added: `tj-api-error-codes.md` linked from all 4 tj-api-*.md domain pages it covers (ticketing, payment, attendance, auth-profile) -- it previously had zero inbound links from content pages, only from `index.md`/`log.md`; `comparisons/document-vs-implementation-structural-gaps.md` linked from `backend-implementation-status.md` and `tj-api-payment.md` (same problem -- zero content-page inbound links before this); `roadmap-release-plan.md`'s TQC dependency row linked to the platform page's TQC current-state lock; `actors-roles.md`'s Partner Community row linked to `speaker-mc-directory.md`'s 5-stage collaboration rollout model (a much more detailed page on the same actor that wasn't cross-referenced)

**No broken links/anchors remain** -- verified with a full re-scan after fixes (checks file-exists + GitHub-style heading-slug match for every `.md` link and same-page `#anchor` in the wiki).

**Flagged for human judgment, not auto-fixed:**
1. `risk-register.md` R-011 ("Refund/cancel event has no decision trail," mitigation: "Refund notes, cancellation reason, comms template, audit log") predates the 2026-08-17 payment gap analysis, which found `tj-api` has **no refund/credit/adjustment lifecycle at all** -- R-011's mitigation describes a manual-notes process, which is consistent with that gap rather than contradicting it, but the risk's severity/mitigation may be worth re-reviewing now that the gap is explicit (see [Payment Domain & Reconciliation](../concepts/payment-domain-and-reconciliation.md)). Not changed -- this is a severity judgment call, not an unambiguous fix.
2. Participant/member journey (login triggers, onboarding steps, participant home/navigation, action center, recurring-engagement) is described in the raw source (Sections 6, 7, 10, 11 of the full-parity doc) but was deliberately not ingested into its own wiki page during the 2026-08-17 batch (judged as UI-spec, not product knowledge, at the time) -- user asked about this separately; offered to create `concepts/participant-journey.md`, awaiting confirmation.
3. `terangjakarta-apps/docs/master/17-25` (Domain Unit/Class/Session, Actor/Menu/State/Exception catalog, Hybrid/Mode Change, High-Traffic Ticketing, Exception Case Tracker, Reporting/Export/Feedback, Guest-First/Auth, Youth/Beginner Positioning, TQC Incubation) turned out to **actually exist** in the live repo -- the 2026-08-17 source-page update flagged these as "referenced but not ingested" without checking whether they exist; confirmed via `ls` that they do. These are likely more detailed than the Master document's own summary of the same topics and are a good candidate for a follow-up ingest.
- No other stale claims or contradictions found in the 5 untouched pages read this pass -- they're consistent with the updated baseline (e.g. Speaker/MC directory's staged partner-collaboration model isn't contradicted by, and usefully deepens, the new Partner Community actor entry)
