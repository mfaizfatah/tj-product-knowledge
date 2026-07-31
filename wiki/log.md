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
