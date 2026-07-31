# Documentation & PPT Package

## 1. Purpose

Dokumen ini menjadi indeks paket dokumentasi dan deck presentasi Terang Jakarta Digital Platform.

## 2. Package Structure

```text
docs/
├── master/
├── diagrams/
├── ppt/
├── pptx/
└── operational/
```

## 3. Master Documents

| No | File | Purpose | Update Status |
| --- | --- | --- | --- |
| 00 | 00-master-index.md | Index utama dokumentasi | Existing |
| 01 | 01-product-business-architecture.md | Business/product architecture | Updated |
| 02 | 02-actor-role-access.md | Actor, role, access | Existing; sync if role changes |
| 03 | 03-feature-baseline-acceptance.md | Feature baseline and acceptance criteria | Updated |
| 04 | 04-notes-experience.md | Notes experience | Existing |
| 05 | 05-official-recap-community-highlights.md | Official recap and highlights | Existing |
| 06 | 06-speaker-mc-community-collaboration.md | Speaker/MC collaboration | Existing |
| 07 | 07-completeness-lifecycle-sop-reporting.md | Lifecycle, SOP, reporting | Updated |
| 08 | 08-dashboard-app-development-coverage.md | Dashboard and app coverage | Existing; sync if dashboard changes |
| 09 | 09-app-development-delivery-plan.md | Delivery plan | Updated |
| 10 | 10-final-gap-lock-dev-ready.md | Dev-ready final lock | Updated |
| 11 | 11-technical-architecture-scaling.md | Technical architecture and scaling | Existing; minor sync for scheduler |
| 12 | 12-roadmap-release-plan.md | Roadmap and release plan | Updated |
| 13 | 13-documentation-ppt-package.md | Documentation and PPT package index | Updated |
| 14 | 14-governance-quality-gate.md | Governance and quality gate | Updated |
| 15 | 15-traceability-matrix.md | Traceability matrix | Updated |


## 4. PPT Package

| File | Purpose |
| --- | --- |
| Terang_Jakarta_Business_Architecture (1).pptx | Main owner/supporter deck, 10 slides. |
| docs/ppt/01-business-architecture-deck.md | Source/narrative markdown for owner deck. |
| docs/pptx/01_Business_Architecture_PreDev.pptx | Editable PPTX synced with current owner deck; can be expanded later into internal/pre-dev detail deck. |


## 5. Training Decks

| Deck | Audience | Purpose |
| --- | --- | --- |
| 01-business-architecture-deck.md | Owner/supporter/core team | Explain platform value, flow, scope, roadmap. |
| 02-technical-architecture-deck.md | Developer/backend/frontend/devops | Explain architecture, API, DB, deployment, scheduler. |
| 03-operational-training-deck.md | Panitia/admin/support | Explain daily/event-day operation. |
| 04-role-dashboard-training-deck.md | Admin, finance, scanner, support, content | Explain role dashboard and permissions. |
| 05-partner-speaker-mc-collaboration-deck.md | Speaker, MC, partner | Explain collaboration, brief, materials, Q&A, recap. |


## 6. Diagram Package Priority

| File | Purpose |
| --- | --- |
| 17-business-process-flow-event-community.md | Main business process flow with actors. |
| 16-roadmap-timeline.md | 3-year roadmap timeline. |
| 18-tqc-boundary-map.md | TQC boundary: app khusus tahsin vs event module platform utama. |
| 02-event-lifecycle.md | Event status lifecycle. |
| 14-rbac-delegation-flow.md | Role access and delegation. |
| 13-notification-flow.md | Notification coverage for WA/email. |


## 7. Document Sync Rule

| Change | Documents to Update |
| --- | --- |
| Business process flow | 01, 03, 07, 09, 10, 13, 14, 15, diagram 17, PPT. |
| TQC boundary | 01, 10, 12, 13, 15, diagram 17, diagram 18, PPT. |
| Roadmap | 01, 12, 13, 15, diagram 16, PPT. |
| Schedule publish | 03, 07, 09, 10, 14, 15, diagram 17. |
| Role dashboard | 02, 08, 13, 15, diagram 14/17, PPT. |
| Quality gate | 07, 10, 14, 15. |


## 8. Owner Meeting Priority Package

1. Terang_Jakarta_Business_Architecture (1).pptx
2. docs/diagrams/17-business-process-flow-event-community.md
3. docs/master/12-roadmap-release-plan.md
4. docs/master/01-product-business-architecture.md
5. docs/master/10-final-gap-lock-dev-ready.md

## 9. Dev Kickoff Priority Package

1. docs/master/10-final-gap-lock-dev-ready.md
2. docs/master/03-feature-baseline-acceptance.md
3. docs/master/07-completeness-lifecycle-sop-reporting.md
4. docs/master/09-app-development-delivery-plan.md
5. docs/master/14-governance-quality-gate.md
6. docs/master/15-traceability-matrix.md
7. docs/diagrams/17-business-process-flow-event-community.md

## 10. Final Lock

Paket ini mengunci owner deck 10 slide, source PPTX yang tersinkron, business process flow aktor, roadmap 3 tahun, TQC boundary, schedule publish, lifecycle, quality gate, dan traceability.


---

## Risk & Mitigation Documentation Addendum

Untuk owner meeting dan kesiapan dev, paket dokumen ditambah satu dokumen pengunci risiko:

| File | Fungsi | Status |
|---|---|---|
| `docs/master/16-risk-mitigation-register.md` | Risk register utama, mitigasi, owner mitigasi, trigger eskalasi, dan evidence gate. | Required addendum |

Business Architecture Deck boleh memakai slide 11 sebagai appendix risiko/mitigasi jika owner/supporter meminta penjelasan kesiapan kontrol.
