# Master Baseline Index — Terang Jakarta Digital Platform

## 1. Fungsi Dokumen Master Baseline

Dokumen ini adalah **dokumen induk / baseline utama** untuk Terang Jakarta Digital Platform.

Dokumen ini menjadi dasar penyusunan dan pengecekan:

1. `README.md` sebagai index navigasi repo;
2. `prd.md` sebagai requirement produk yang lebih operasional;
3. `progress.md` sebagai roadmap dan status berjalan;
4. feature specs di folder `features/`;
5. GitHub Issues dan backlog;
6. desain UI/UX;
7. implementasi backend dan frontend;
8. dokumen operasional dan PPT turunan;
9. diagram package di `docs/diagrams/`;
10. SOP/guide di `docs/operational/`;
11. PPT outline di `docs/ppt/`.

Dokumen ini **bukan pengganti** `README.md`, `prd.md`, `progress.md`, atau feature specs. Masing-masing file tetap ada sesuai fungsinya. Namun semua dokumen tersebut harus konsisten dengan Master Baseline ini.

Dengan kata lain:

```text
Master Baseline = acuan utama / polisi kelengkapan
README.md       = index navigasi repo
prd.md          = requirement produk operasional
progress.md     = roadmap dan status berjalan
features/       = spesifikasi fitur per modul
docs/ppt/       = outline PPT untuk briefing
docs/diagrams/  = source diagram Mermaid
docs/operational/ = SOP dan guide pemakaian
GitHub Issues   = task/action item yang dikerjakan tim
```

Dokumen ini digunakan untuk menjawab:

1. Apakah fitur yang dibuat masih sesuai arah produk?
2. Apakah role dan akses sudah aman?
3. Apakah scope Year 1 tidak terlalu muluk?
4. Apakah TQC/tahsin tidak tercampur terlalu dalam dengan event platform?
5. Apakah notes tetap punya historical value walaupun external link hilang?
6. Apakah catatan peserta tetap low-budget dan tidak memaksa desain bawaan aplikasi?
7. Apakah rundown acara sudah mendukung owner, panitia, MC, dan speaker?
8. Apakah Speaker & MC Directory sudah diposisikan sebagai portfolio dan alat kolaborasi?
9. Apakah rencana membuka komunitas lain dilakukan bertahap?
10. Apakah dokumen teknis tetap di repo teknis masing-masing?
11. Apakah roadmap, issue, dan backlog punya prioritas jelas?
12. Apakah risiko utama sudah punya mitigasi, owner, trigger eskalasi, dan fallback?

---

## 2. Isi Dokumen Master Ini

Dokumen ini adalah versi **single-file** dari master baseline. Semua bagian baseline berada di file ini, sehingga tim tidak perlu membuka banyak file untuk mengecek arah produk.

| Bagian | Fungsi |
|---|---|
| Master Baseline Index | Menjelaskan fungsi dokumen sebagai acuan utama untuk PRD, progress, feature specs, issue, desain, dan implementasi. |
| Product & Business Architecture | Visi produk, scope unit, positioning, hierarchy, lifecycle, dan capability map. |
| Actor, Role & Access | Semua aktor, kebutuhan mereka, akses yang boleh/tidak boleh, dan privacy rule. |
| Feature Baseline & Acceptance Checklist | Fitur wajib, fitur pembeda, fitur future, acceptance criteria, dan checklist kelengkapan. |
| Notes Experience | Hybrid notes: in-app summary/text, external note link, reflection card, historical rule, dan batasan upload. |
| Speaker, MC & Collaboration | Speaker/MC portfolio, internal review, public profile, dan kolaborasi komunitas. |
| Technical Architecture & Scaling | Stack teknis low-budget, integrasi, deployment, monitoring, dan scaling trigger. |
| Roadmap & Release Plan | Roadmap Year 1–3 dengan urutan realistis. |
| Documentation & PPT Package | Paket dokumen dan PPT yang perlu/opsional dibuat. |
| Governance & Quality Gate | Quality gate / checklist “polisi” sebelum fitur dianggap aman masuk development. |
| Traceability Matrix | Matriks keterlacakan dari keputusan produk ke feature specs/issues. |
| Risk & Mitigation Register | Risiko utama, mitigasi, owner mitigasi, trigger eskalasi, dan evidence gate. |

---

## 3. Posisi terhadap Repo

Struktur repo yang disarankan untuk kondisi saat ini:

```text
terangjakarta-apps/
├── README.md
├── prd.md
├── progress.md
├── Master Business Architecture & System Design Document.md
├── terangjakarta-docs-setup.md
├── features/
├── .claude/
│   └── commands/
└── .github/ISSUE_TEMPLATE/       # bila nanti ditambahkan
```

Catatan: file master ini tetap boleh berada di root karena README sudah menautkan langsung ke file ini. Jika nanti repo semakin besar, file ini boleh dipindah ke `docs/Terang_Jakarta_Master_Baseline.md`, tetapi README harus ikut diperbarui.

---

## 4. Source of Truth

| Area | Source of Truth |
|---|---|
| Product vision & master baseline | `Master Business Architecture & System Design Document.md` |
| PRD ringkas | `prd.md` |
| Feature specs | `features/` |
| Progress/roadmap berjalan | `progress.md` |
| Feature request & cross-repo task | GitHub Issues di `terangjakarta-apps` |
| Backend ADR | `tj-api/docs/adr/` atau backend repo aktual |
| Swagger / OpenAPI | backend repo / Swagger URL |
| Frontend implementation docs | frontend repo |
| DevOps script & env detail | devops/backend repo sesuai struktur tim |

---

## 5. Prinsip Penggunaan

1. Setiap feature spec di `features/` harus bisa ditelusuri ke bagian terkait di `Master Business Architecture & System Design Document.md`.
2. Setiap GitHub Issue besar harus menyebut feature spec terkait.
3. Setiap fitur yang menyentuh data peserta, catatan, MC, pembicara, atau finance wajib lolos quality gate.
4. Detail API, migration, dan source code tidak ditulis ulang di master baseline agar tidak duplikatif.
5. Master baseline hanya berubah bila ada keputusan produk/arsitektur besar.

---

## 6. Status Keputusan Kunci

| Keputusan | Status |
|---|---|
| Year 1 fokus Event Platform / WedClass-style events | Approved baseline |
| TQC/tahsin tidak digabung penuh; hanya entry point/link/embed pada platform utama | Approved baseline |
| Struktur platform disederhanakan menjadi Unit/Program → Kegiatan → Event/Sesi | Approved baseline |
| Batch hanya opsional untuk kegiatan berangkai, bukan struktur wajib untuk semua event | Approved baseline |
| Notes menggunakan hybrid model: in-app summary/text + optional external note link | Approved baseline |
| External note link tidak menjadi satu-satunya historical source karena link bisa hilang/expired | Approved baseline |
| Upload bebas untuk catatan peserta tidak masuk MVP | Approved baseline |
| Reflection card/share card 9:16 opsional, bukan core mandatory | Approved baseline |
| Rundown acara menjadi fitur operasional untuk owner/admin, panitia, MC, dan speaker | Approved baseline |
| MC boleh melihat historical/event brief secara aggregate, tetapi tidak boleh melihat PII peserta | Approved baseline |
| Speaker & MC Directory menjadi portfolio + internal review | Approved baseline |
| Komunitas lain masuk bertahap melalui partner event dulu | Approved baseline |
| `terangjakarta-apps` menjadi pusat feature docs dan cross-repo issues | Approved baseline |
| ADR/Swagger tetap di repo teknis masing-masing | Approved baseline |

---

---

## Supporting Package Map

| Folder | Fungsi | Source Control |
|---|---|---|
| `docs/ppt/` | Outline deck PPT untuk briefing. | Mengacu ke `docs/master/13-documentation-ppt-package.md`. |
| `docs/diagrams/` | Diagram Mermaid sebagai source visual di repo. | Mengacu ke master baseline dan dapat diexport ke PNG/SVG. |
| `docs/operational/` | SOP/guide untuk pelaksanaan event dan support. | Mengacu ke lifecycle, role/access, dan runbook. |


---

## Split Document Map

| File | Isi |
|---|---|
| [00-master-index.md](00-master-index.md) | Master Baseline Index — Terang Jakarta Digital Platform |
| [01-product-business-architecture.md](01-product-business-architecture.md) | Product & Business Architecture Baseline — Terang Jakarta Digital Platform |
| [02-actor-role-access.md](02-actor-role-access.md) | Actor, Role & Access Baseline — Terang Jakarta Digital Platform |
| [03-feature-baseline-acceptance.md](03-feature-baseline-acceptance.md) | Feature Baseline & Acceptance Checklist — Terang Jakarta Digital Platform |
| [04-notes-experience.md](04-notes-experience.md) | Notes Experience Baseline — Hybrid Notes, External Link & Share Card |
| [05-official-recap-community-highlights.md](05-official-recap-community-highlights.md) | Official Recap & Community Highlights Baseline |
| [06-speaker-mc-community-collaboration.md](06-speaker-mc-community-collaboration.md) | Speaker, MC Directory & Community Collaboration Baseline |
| [07-completeness-lifecycle-sop-reporting.md](07-completeness-lifecycle-sop-reporting.md) | Completeness Gap Closure Baseline — Lifecycle, SOP, Reporting & Exception Handling |
| [08-dashboard-app-development-coverage.md](08-dashboard-app-development-coverage.md) | Dashboard & App Development Coverage Baseline — Terang Jakarta Digital Platform |
| [09-app-development-delivery-plan.md](09-app-development-delivery-plan.md) | App Development Baseline — Modules, Screens & Delivery Plan |
| [10-final-gap-lock-dev-ready.md](10-final-gap-lock-dev-ready.md) | Final Gap Lock Baseline — Dev-Ready Extension |
| [11-technical-architecture-scaling.md](11-technical-architecture-scaling.md) | Technical Architecture & Scaling Baseline — Terang Jakarta Digital Platform |
| [12-roadmap-release-plan.md](12-roadmap-release-plan.md) | Roadmap & Release Plan Baseline — Terang Jakarta Digital Platform |
| [13-documentation-ppt-package.md](13-documentation-ppt-package.md) | Documentation & PPT Package Baseline — Terang Jakarta Digital Platform |
| [14-governance-quality-gate.md](14-governance-quality-gate.md) | Governance & Quality Gate — Terang Jakarta Digital Platform |
| [15-traceability-matrix.md](15-traceability-matrix.md) | Master Traceability Matrix — Terang Jakarta Digital Platform |
| [16-risk-mitigation-register.md](16-risk-mitigation-register.md) | Risk & Mitigation Register — Terang Jakarta Digital Platform |
