---
title: Risk & Mitigation Register
type: concept
tags: [risk, mitigation, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Risk & Mitigation Register

20 identified risks for the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md), each with owner, escalation trigger, and mitigation doc (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Principles

Risk is managed from design time, not discovered on event day. Every risk has an owner, a fallback, and evidence/checklist. Risks touching participants, payment/infaq, role access, TQC, or event day are mandatory quality-gate items. MVP stays low-budget but never at the expense of data security, process clarity, or operational readiness. If mitigation isn't ready, scope gets cut or delayed instead.

## Highest-severity risks (Prob. × Impact = High/High or High-driver)

| ID | Risk | Area | Prob. | Impact | Mitigation | Owner | Escalation trigger |
|---|---|---|---|---|---|---|---|
| R-001 | Scope creep into full LMS/tahsin | Product/TQC | High | High | Lock TQC boundary — see [TQC boundary](../entities/terang-jakarta-digital-platform.md#tqc-boundary) | Owner/Product | Request to add tahsin placement/progress/class mgmt to Year 1 |
| R-002 | Event publishes before data is complete | Event Mgmt | Medium | High | Publish quality gate, blockers, preview approval, audit log | Admin/Product | Publish attempted without location/link/quota/rule |
| R-003 | Schedule publish fails / event doesn't appear on time | Event Mgmt/Tech | Medium | High | `publish_at`, scheduler check, manual fallback, status monitoring | Tech/Admin | Event not published when `publish_at` has passed |
| R-004 | Duplicate registration leaks quota | Registration | High | Medium | 1 WA = 1 active ticket rule; duplicate shows existing status | Backend/Product | Confirmed count exceeds quota, or duplicate participants show up |
| R-006 | WA/email fails silently, participant unaware | Notification/Support | Medium | High | Notification log, resend, web ticket/magic link always available, email backup | Support/Tech | Failed notification rate >5% |
| R-007 | Slow check-in on event day | Event Day/Ops | Medium | High | Scanner test, backup device, manual lookup/input, offline queue if needed | Panitia/Admin | Queue backup, or scanner down >5 min |
| R-008 | Panitia uses full admin access | RBAC/Security | Medium | High | Role-based dashboard, least privilege, temporary access, audit log | Owner/Admin | Panitia can edit event/payment without authorization |
| R-009 | Participant data over-exposed to MC/Speaker/Partner | Privacy/Security | Medium | High | MC/speaker limited to aggregate/curated Q&A, no PII | Owner/Admin | Non-admin requests participant data export |
| R-011 | Refund/cancel event has no decision trail | Finance/Ops | Medium | High | Refund notes, cancellation reason, comms template, audit log | Finance/Admin | Event cancelled/rescheduled, or paid-event refund occurs |
| R-015 | Server/app slows under traffic | Technical | Medium | High | Monitor P95/DB CPU/visits-per-day; trigger split app/DB/cache/worker — see [Technical Architecture](technical-architecture.md) | Tech Lead | API P95 >500ms, high CPU/DB, concurrent registration surge |
| R-017 | Backup/restore untested | Technical | Low-Med | High | Daily backup, monthly restore test recommended, export retention rule | Tech Lead | DB error/data loss/deployment incident |

## Other tracked risks

R-005 (waitinglist confusion on seat release, Medium/Medium), R-010 (manual payment/infaq confuses finance/support, Medium/Medium), R-012 (external notes/material link disappears — see [Notes Experience](notes-experience.md), Medium/Medium), R-013 (official recap delayed hurts engagement, Medium/Medium), R-014 (speaker/MC brief out of sync with rundown — see [Speaker & MC Directory](speaker-mc-directory.md), Medium/Medium), R-016 (notification/reminder overload, Medium/Medium), R-018 (infra/provider cost grows before value is proven, Medium/Medium), R-019 (monetization introduced too early damages community trust, Low-Med/Medium), R-020 (owner deck too technical, Medium/Medium).

## Mitigation gates before development

| Gate | Control question |
|---|---|
| Product Scope Gate | Is the feature still event-first, not creeping into full LMS/tahsin? |
| Publish Gate | Can the event NOT publish with incomplete required data? |
| Registration Gate | Are duplicate/quota/waitinglist/ticket flows safe? |
| Event Day Gate | Does panitia have a fallback for QR/WA/network failure? |
| Finance Gate | Does payment/infaq/refund have an owner and a note trail? |
| Privacy Gate | Do non-admins avoid seeing unnecessary PII? |
| Technical Gate | Does the feature fit the low-budget baseline with monitoring/fallback? |
| Content Gate | Is recap/material independent of a single external link? |

## Owner meeting risk narrative

> The platform's main risk isn't purely technical — it's scope and operations. That's why Year 1 is locked to event-first, TQC/tahsin stays unmerged, and every event must pass a quality gate before publishing. If WA, scanner, payment, or network fail, the team still has a manual fallback and an audit log. This keeps the platform realistic and low-budget, while staying safe for real events.

## Update rule — when to re-review this register

New role added; new event status added; new payment gateway added; TQC/tahsin scope opened further; participant notes/file-upload introduced; subscription/monetization added; traffic/event scale exceeds the Year 1 safe range (see [Technical Architecture](technical-architecture.md)); an event-day incident occurs; owner requests a major roadmap change.

## Related

- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
- [Quality Gate](quality-gate.md)
- [RBAC & Privacy Rules](rbac-privacy.md)
- [Technical Architecture](technical-architecture.md)
