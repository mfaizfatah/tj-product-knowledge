# Traceability Matrix

## 1. Purpose

Traceability matrix menghubungkan keputusan bisnis, dokumen sumber, fitur, acceptance criteria, diagram, dan dampak development.

## 2. Traceability Legend

| Code | Meaning |
| --- | --- |
| DEC | Decision |
| DOC | Document |
| DIA | Diagram |
| FEAT | Feature |
| API | API / Backend impact |
| UI | Frontend impact |
| SOP | Operational impact |
| QA | Quality gate / testing impact |


## 3. Decision Traceability

| Decision ID | Decision | Source Document | Related Feature | Dev Impact | QA/SOP Impact | Status |
| --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Year 1 focus event platform | DOC-01, DOC-10, DOC-12 | FEAT event, registration, ticket, check-in | Prioritize event modules | SOP event-first | Locked |
| DEC-002 | TQC/Tahsin not full module in main platform Year 1 | DOC-01, DOC-10, DOC-12, DOC-14 | FEAT TQC entry point | No tahsin LMS tables/features | Prevent scope creep | Locked |
| DEC-003 | TQC as entry point/embedded access | DOC-01, DOC-03, DOC-10 | FEAT TQC entry point | Add link/embed config | Verify no LMS scope | Locked |
| DEC-004 | Kajian TQC can use event module | DOC-01, DIA-17 | FEAT event | TQC as program/unit | SOP same as event | Locked |
| DEC-005 | Business process flow includes actors | DOC-01, DOC-13, DIA-17 | All event features | Align role/access and flow | Owner deck/process validation | Locked |
| DEC-006 | Schedule publish is MVP | DOC-03, DOC-07, DOC-09, DOC-14 | FEAT schedule publish | Add publish_at, scheduler, status | Publish gate required | Locked |
| DEC-007 | Event lifecycle includes archived | DOC-07, DOC-10, DOC-14 | FEAT archive | Status engine and archive view | Post-event SOP | Locked |
| DEC-008 | Roadmap is 3 years | DOC-12, DOC-13 | Roadmap | Release planning | Owner narrative | Locked |
| DEC-009 | Role-based dashboard required | DOC-01, DOC-03, DOC-13 | Dashboards | Permission and UI separation | Access testing | Locked |
| DEC-010 | Use value/dukungan language | DOC-13, PPT deck | PPT | No dev impact | Owner communication | Locked |


## 4. Feature Traceability

| Feature ID | Feature | Source Docs | Diagram | API Impact | UI Impact | SOP/QA |
| --- | --- | --- | --- | --- | --- | --- |
| F-001 | Event Setup | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-002 | Schedule Publish | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-003 | Event Landing Page | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-004 | Registration Form | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-005 | Duplicate Registration Check | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-006 | Quota Management | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-007 | Waitinglist | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-008 | QR Ticket Generation | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-009 | WA/Email Ticket Delivery | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-010 | Reminder H-1/Hari-H | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-011 | QR Scanner Check-in | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-012 | Manual Check-in Override | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-013 | Online Attendance | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-014 | Payment/Infaq/HTM Monitoring | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-015 | Resend Ticket | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-016 | Notification Log | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-017 | Admin Dashboard | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-018 | Panitia/Scanner Dashboard | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-019 | Finance Dashboard | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-020 | Support Dashboard | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-021 | Materials / Recap | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-022 | Community Highlights | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-023 | Feedback Form | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-024 | Event Archive | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-025 | Audit Log | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |
| F-026 | TQC Entry Point | DOC-01, DOC-03, DOC-09, DOC-14 | DIA-17 | API/module required | Screen/dashboard required | Acceptance criteria + quality gate |


## 5. Document Traceability

| Document | Depends On | Must Update When |
| --- | --- | --- |
| DOC-01 Product Business Architecture | DEC-001 to DEC-010 | Scope, hierarchy, TQC boundary, process flow changes. |
| DOC-03 Feature Baseline | DEC-006, DEC-009 | Feature, acceptance criteria, MVP changes. |
| DOC-07 Lifecycle SOP | DEC-006, DEC-007 | Status lifecycle, SOP, reporting changes. |
| DOC-09 Delivery Plan | DOC-03, DOC-07 | Release plan or technical delivery changes. |
| DOC-10 Dev-Ready Lock | All decisions | Any locked decision changes. |
| DOC-12 Roadmap | DEC-001, DEC-002, DEC-008 | Roadmap, scope phasing changes. |
| DOC-13 PPT Package | PPT, docs, diagrams | Deck/package index changes. |
| DOC-14 Quality Gate | DOC-03, DOC-07 | Governance, quality gate changes. |
| DOC-15 Traceability Matrix | All | Any decision/feature/doc/diagram changes. |
| DIA-17 Business Process Flow | DOC-01, DOC-07 | Flow, role, lifecycle, TQC boundary changes. |


## 6. Testing Traceability

| Test Area | Related Feature | Required Evidence |
| --- | --- | --- |
| Event publish guard | F-001, F-002 | Incomplete event cannot publish. |
| Schedule publish | F-002 | Event appears only after publish_at. |
| Registration | F-004 | Participant can register successfully. |
| Duplicate check | F-005 | Same WA cannot create second active ticket. |
| Quota/waitinglist | F-006, F-007 | Full quota sends participant to waitinglist. |
| Ticket generation | F-008 | QR ticket unique and valid. |
| Notification | F-009, F-016 | Sent/failed status recorded. |
| Reminder | F-010 | Reminder sent/logged. |
| Scanner | F-011 | Valid QR check-in works. |
| Manual override | F-012 | Override requires reason and logs action. |
| Online attendance | F-013 | Code/link records online presence. |
| Finance | F-014 | Payment verified and changes status. |
| Resend ticket | F-015 | Support can resend with log. |
| Dashboard | F-017 to F-020 | Role sees correct data only. |
| Recap/materials | F-021 | Recap visible after publish. |
| Feedback | F-023 | Feedback stored and summarized. |
| Archive | F-024 | Event archives without losing data. |
| TQC entry point | F-026 | TQC link/embed works, no full LMS scope. |


## 7. Change Impact Matrix

| Change Request | Impact Level | Must Review Docs | Notes |
| --- | --- | --- | --- |
| Add new registration field | Medium | DOC-03, DOC-14, DOC-15 | Check data minimization. |
| Add new event status | High | DOC-07, DOC-09, DOC-14, DOC-15 | Impacts backend/frontend/SOP. |
| Add payment gateway | High | DOC-03, DOC-09, DOC-14, DOC-15 | Not MVP unless approved. |
| Add full TQC tahsin module | Very High | DOC-01, DOC-10, DOC-12, DOC-14, DOC-15 | Major scope change. |
| Add notes feature | Medium | DOC-04, DOC-12, DOC-15 | Year 2 recommended. |
| Add PWA/mobile | High | DOC-09, DOC-11, DOC-12, DOC-15 | Year 3 target. |
| Change roadmap | Medium | DOC-12, DOC-13, DOC-15 | Owner deck impact. |
| Change role access | High | DOC-02, DOC-08, DOC-14, DOC-15 | Security impact. |


## 8. Final Traceability Lock

All development tickets should reference one decision ID, one feature ID, one source document, one acceptance criteria set, and one QA/test evidence item.


---

## Risk Traceability Addendum

| Risk ID | Source Decision | Related Feature/Flow | Primary Mitigation Doc | Test/Evidence |
|---|---|---|---|---|
| R-001 | DEC-002/DEC-003 | TQC boundary | DOC-16, DOC-18 | Scope review before issue creation |
| R-002 | DEC-006/DEC-007 | Schedule publish / publish gate | DOC-03, DOC-07, DOC-14, DOC-16 | Publish blocker test |
| R-004 | DEC-005 | Registration duplicate check | DOC-03, D-03, DOC-16 | Duplicate registration test |
| R-005 | DEC-005 | Waitinglist | DOC-03, D-17, DOC-16 | Waitinglist queue test |
| R-006 | DEC-009 | WA/email notification | DOC-11, RUNBOOK, DOC-16 | Failed notification/resend test |
| R-007 | DEC-005 | Check-in | SOP Panitia, RUNBOOK, DOC-16 | Scanner/manual override test |
| R-008 | DEC-009 | RBAC dashboard | DOC-02, DOC-08, DOC-14, DOC-16 | Role permission test |
| R-010 | DEC-009 | Finance dashboard/payment notes | DOC-03, SOP Finance, DOC-16 | Payment status test |
| R-015 | Technical baseline | Scaling trigger | DOC-11, DOC-16 | Monitoring trigger evidence |
| R-020 | PPT owner narrative | Owner deck | PPT-01, DOC-13, DOC-16 | Owner review feedback |
