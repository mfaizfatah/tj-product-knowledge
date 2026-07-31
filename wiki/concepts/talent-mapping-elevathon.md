---
title: Talent Mapping (Elevathon)
type: concept
tags: [elevathon, talent-mapping, out-of-baseline, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# Talent Mapping (Elevathon)

A fully-specced feature (`talent-mapping.md`) for the **Elevathon** event that does not appear anywhere in the [Master Business Architecture](../entities/terang-jakarta-digital-platform.md) — see [source](../sources/2026-07-31-feature-specs.md). Flagged here as a scope item that hasn't been reconciled with the master baseline's traceability matrix; worth confirming with the product owner whether it should be formally added there.

## Why it exists

Elevathon draws participants from many professional backgrounds, but participant data previously captured only name/email/phone — no skill, expertise, or dakwah-interest data. Without it, the team couldn't see the community's talent composition, design programs matched to real participant capability, or find the right people for a given initiative.

## What it does

**Participant side:** a permanent, updatable "Profil Talent" form (not tied to any specific event) capturing: profession (free text), field of work (fixed list — Technology, Education, Healthcare, Finance, Law, Business, Arts, Social Services, Government, Other), education level, city, skills (multi-select from a fixed list — Public Speaking, Writing, Design, Programming, Video Editing, Photography, Teaching, Event Organizing, Finance, Medical, Law, Marketing, Arabic, Quran Recitation, Translation, Counseling), dakwah interests (multi-select — Halaqah/Tarbiyah, Media Dakwah, Kajian Umum, Social/Humanitarian, Islamic Education, Muslim Health, Islamic Economy, Digital Dakwah, Women's Empowerment, Youth), time availability (Full time / Part time / Weekend only / Occasional), and free-text motivation.

**Admin side:**
1. **Talent Dashboard** — aggregate stats: total profiles completed, distribution by field of work, top skills, top dakwah interests, availability distribution, city distribution. Meant to answer questions like "is our community tech-dominated? does digital dakwah make sense?" or "how many are full-time available, so what scale of program can we run?"
2. **Search/filter participants** by field, skill, interest, availability, city, or name/email — e.g. "find everyone with Design skill, interested in Media Dakwah, living in Jakarta."
3. **Team formation** — admin creates a named team (e.g. "Tim Media Dakwah Ramadan 1447"), searches for relevant participants by talent, adds them with an optional role label (e.g. "Ketua Tim", "Desainer"), can view a team's members with their talent snapshot, and can add/remove members anytime.

## Business rules

One talent profile per user (upsert, not create-new); skills/interests must come from the fixed controlled vocabulary (no free text); a user can belong to many teams but not the same team twice (DB constraint); teams use soft delete to preserve history; stats are computed live, not cached/batched.

## Explicitly out of scope (MVP)

CSV/Excel export, automatic "good fit for program X" recommendations, WhatsApp/email notifications to new team members, and per-Elevathon-event variant talent forms.

## Resolved: separate initiative, not part of the master baseline (2026-07-31)

Confirmed with the team: Talent Mapping is an **Elevathon-specific initiative**, not a generalized "community growth asset" feature meant to extend or supersede [Speaker & MC Directory](speaker-mc-directory.md). It does not need to be added to the master baseline's traceability matrix. Treat this page as documentation of a standalone feature, not as a pending scope question.

## Related

- [Speaker & MC Directory](speaker-mc-directory.md) — overlapping "community growth asset" concept, narrower scope
- [tj-api Admin Operations](tj-api-admin-ops.md) — Master Data (city reference) this form depends on
- [Master Business Architecture](../entities/terang-jakarta-digital-platform.md) — traceability matrix this feature isn't yet part of
