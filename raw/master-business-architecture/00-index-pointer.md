# Master Business Architecture & System Design Document
## Terang Jakarta Digital Platform

**Version:** v1.6 Split Baseline  
**Status:** Master Index / Split Documentation  
**Purpose:** File ini adalah index utama untuk membaca dokumen master yang sudah dipisah per domain agar tidak terlalu panjang.

---

## Cara Pakai

Gunakan file ini sebagai pintu masuk utama. Detail per topik ada di folder:

```text
docs/master/
```

## Quick Direction

```text
Role & permission       → docs/master/02-actor-role-access.md
Dashboard per aktor     → docs/master/08-dashboard-app-development-coverage.md
API/data model          → docs/master/10-final-gap-lock-dev-ready.md
Tech architecture       → docs/master/11-technical-architecture-scaling.md
Roadmap                 → docs/master/12-roadmap-release-plan.md
Docs/PPT package        → docs/master/13-documentation-ppt-package.md
Quality gate            → docs/master/14-governance-quality-gate.md
Traceability            → docs/master/15-traceability-matrix.md

PPT outlines            → docs/ppt/
Diagram Mermaid         → docs/diagrams/
Operational SOP         → docs/operational/
```

---

## Document Map

| File | Isi |
|---|---|
| [00-master-index.md](docs/master/00-master-index.md) | Master Baseline Index — Terang Jakarta Digital Platform |
| [01-product-business-architecture.md](docs/master/01-product-business-architecture.md) | Product & Business Architecture Baseline — Terang Jakarta Digital Platform |
| [02-actor-role-access.md](docs/master/02-actor-role-access.md) | Actor, Role & Access Baseline — Terang Jakarta Digital Platform |
| [03-feature-baseline-acceptance.md](docs/master/03-feature-baseline-acceptance.md) | Feature Baseline & Acceptance Checklist — Terang Jakarta Digital Platform |
| [04-notes-experience.md](docs/master/04-notes-experience.md) | Notes Experience Baseline — Hybrid Notes, External Link & Share Card |
| [05-official-recap-community-highlights.md](docs/master/05-official-recap-community-highlights.md) | Official Recap & Community Highlights Baseline |
| [06-speaker-mc-community-collaboration.md](docs/master/06-speaker-mc-community-collaboration.md) | Speaker, MC Directory & Community Collaboration Baseline |
| [07-completeness-lifecycle-sop-reporting.md](docs/master/07-completeness-lifecycle-sop-reporting.md) | Completeness Gap Closure Baseline — Lifecycle, SOP, Reporting & Exception Handling |
| [08-dashboard-app-development-coverage.md](docs/master/08-dashboard-app-development-coverage.md) | Dashboard & App Development Coverage Baseline — Terang Jakarta Digital Platform |
| [09-app-development-delivery-plan.md](docs/master/09-app-development-delivery-plan.md) | App Development Baseline — Modules, Screens & Delivery Plan |
| [10-final-gap-lock-dev-ready.md](docs/master/10-final-gap-lock-dev-ready.md) | Final Gap Lock Baseline — Dev-Ready Extension |
| [11-technical-architecture-scaling.md](docs/master/11-technical-architecture-scaling.md) | Technical Architecture & Scaling Baseline — Terang Jakarta Digital Platform |
| [12-roadmap-release-plan.md](docs/master/12-roadmap-release-plan.md) | Roadmap & Release Plan Baseline — Terang Jakarta Digital Platform |
| [13-documentation-ppt-package.md](docs/master/13-documentation-ppt-package.md) | Documentation & PPT Package Baseline — Terang Jakarta Digital Platform |
| [14-governance-quality-gate.md](docs/master/14-governance-quality-gate.md) | Governance & Quality Gate — Terang Jakarta Digital Platform |
| [15-traceability-matrix.md](docs/master/15-traceability-matrix.md) | Master Traceability Matrix — Terang Jakarta Digital Platform |

---

## Supporting Folder Map

| Folder | Fungsi |
|---|---|
| `docs/ppt/` | Outline PPT untuk business, technical, operational, role dashboard, partner/speaker/MC. |
| `docs/diagrams/` | Diagram Markdown + Mermaid sebagai source diagram di repo. |
| `docs/operational/` | SOP/guide untuk owner, panitia, finance, support, content, MC/speaker, incident, participant FAQ. |

---

## Repo Placement

```text
terangjakarta-apps/
├── README.md
├── prd.md
├── progress.md
├── Master Business Architecture & System Design Document.md
└── docs/
    ├── master/
    │   ├── 00-master-index.md
    │   ├── 01-product-business-architecture.md
    │   ├── 02-actor-role-access.md
    │   └── ...
    ├── ppt/
    ├── diagrams/
    └── operational/
```
