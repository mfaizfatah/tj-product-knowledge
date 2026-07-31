# Risk & Mitigation Register — Terang Jakarta Digital Platform

**Status:** Owner-ready baseline  
**Scope:** Event Platform Year 1, Learning/Community roadmap Year 2–3, TQC boundary  
**Purpose:** Mengunci risiko utama, mitigasi, owner mitigasi, trigger eskalasi, dan dokumen terkait agar tim tidak hanya punya flow, tetapi juga punya kontrol risiko sebelum development dan sebelum event berjalan.

---

## 1. Prinsip Mitigasi

1. Risiko harus dikelola sejak design, bukan menunggu event hari-H.
2. Setiap risiko harus punya owner, fallback, dan evidence/checklist.
3. Risiko yang menyentuh peserta, payment/infaq, role access, TQC, dan event day wajib masuk quality gate.
4. MVP Year 1 tetap low-budget, tetapi tidak boleh mengorbankan keamanan data, kejelasan proses, dan kesiapan operasional.
5. Jika mitigasi belum siap, fitur boleh diturunkan scope-nya atau ditunda.

---

## 2. Risk Register Utama

| ID | Risiko | Area | Prob. | Impact | Mitigasi Utama | Owner | Trigger Eskalasi | Dokumen Terkait |
|---|---|---|---|---|---|---|---|---|
| R-001 | Scope melebar menjadi LMS/tahsin penuh | Product/TQC | High | High | Lock TQC boundary: tahsin app khusus; platform utama hanya entry point/event kajian | Owner/Product | Ada request tahsin placement/progress/class management masuk Year 1 | DOC-01, DOC-10, DOC-12, DOC-18 |
| R-002 | Event publish sebelum data lengkap | Event Management | Medium | High | Publish quality gate, publish blockers, preview approval, audit log | Admin/Product | Event publish tanpa lokasi/link/kuota/rule | DOC-03, DOC-07, DOC-14 |
| R-003 | Schedule publish gagal / event tidak muncul tepat waktu | Event Management/Tech | Medium | High | `publish_at`, scheduler check, manual publish fallback, monitoring status | Tech/Admin | Event belum published saat publish_at lewat | DOC-03, DOC-07, DOC-09, DOC-11 |
| R-004 | Duplicate registration menyebabkan kuota bocor | Registration | High | Medium | Rule 1 nomor WA = 1 tiket aktif per event, duplicate response menampilkan status existing | Backend/Product | Confirmed count > quota atau peserta duplicate hadir | DOC-03, DOC-07, D-03 |
| R-005 | Waitinglist kacau saat seat terbuka | Registration/Ops | Medium | Medium | Nomor antrian, offer seat, expiry konfirmasi, audit perubahan status | Admin/System | Banyak peserta komplain status tidak jelas | DOC-03, DOC-07, D-17 |
| R-006 | WA/email gagal tetapi peserta tidak tahu status | Notification/Support | Medium | High | Notification log, resend ticket, web ticket/magic link tetap tersedia, email sebagai backup | Support/Tech | Failed notification > 5% / ticket tidak diterima | DOC-11, RUNBOOK |
| R-007 | Check-in lambat saat hari-H | Event Day/Ops | Medium | High | Scanner test, backup device, manual lookup/input, offline queue jika diperlukan | Panitia/Admin | Antrean panjang / scanner down > 5 menit | DOC-14, SOP Panitia, RUNBOOK |
| R-008 | Panitia memakai akses admin penuh | RBAC/Security | Medium | High | Role-based dashboard, least privilege, temporary access, audit log | Owner/Admin | Panitia bisa edit event/payment tanpa kewenangan | DOC-02, DOC-08, DOC-14 |
| R-009 | Data peserta terlalu terbuka ke MC/Speaker/Partner | Privacy/Security | Medium | High | MC/speaker hanya melihat aggregate/curated Q&A, tidak melihat PII peserta | Owner/Admin | Ada request export data peserta untuk non-admin | DOC-02, DOC-06, DOC-14 |
| R-010 | Payment/infaq manual membingungkan finance/support | Finance | Medium | Medium | Finance dashboard, payment notes, unpaid queue, verification reason, refund/cancel notes | Finance/Admin | Banyak status pending/manual dispute | DOC-03, SOP Finance |
| R-011 | Refund/cancel event tidak punya jejak keputusan | Finance/Ops | Medium | High | Refund notes, cancellation reason, public communication template, audit log | Finance/Admin | Event cancelled/rescheduled atau paid event refund | DOC-07, DOC-14, RUNBOOK |
| R-012 | External notes/material link hilang | Content/Learning | Medium | Medium | Simpan metadata, title, summary, official recap; external link tidak jadi satu-satunya source | Content/Product | Link drive/notion expired atau inaccessible | DOC-04, DOC-05 |
| R-013 | Official recap terlambat sehingga engagement turun | Content | Medium | Medium | Post-event content SLA, recap checklist, owner/content assignment | Content/Admin | Recap belum publish > H+3 | DOC-05, SOP Content |
| R-014 | Speaker/MC brief tidak sinkron dengan rundown | Program/Ops | Medium | Medium | MC/speaker guide, curated Q&A, material upload, brief H-1 | Admin/MC | Rundown berubah tanpa pemberitahuan | DOC-06, SOP MC |
| R-015 | Server/app lambat saat traffic naik | Technical | Medium | High | Monitoring P95, DB CPU, visits/day; trigger split app/DB/cache/worker | Tech Lead | API P95 > 500ms, CPU/DB tinggi, concurrent registration war | DOC-11 |
| R-016 | Notification/reminder overload | Technical/Notif | Medium | Medium | Pending queue monitor, throttle, split worker jika trigger tercapai | Tech/Support | Pending notification > 500 selama 15 menit | DOC-11, D-13 |
| R-017 | Backup/restore tidak siap | Technical | Low-Med | High | Daily backup, monthly restore test recommended, export retention rule | Tech Lead | DB error/data loss/deployment incident | DOC-11, RUNBOOK |
| R-018 | Biaya infra/provider membesar sebelum value terbukti | Cost/Tech | Medium | Medium | Low-budget baseline, trigger-based scaling, no Redis/worker/microservice sebelum trigger | Owner/Tech | Provider cost melewati budget bulanan | DOC-11, DOC-12 |
| R-019 | Monetization/subscription terlalu cepat dan mengganggu trust komunitas | Roadmap/Community | Low-Med | Medium | Year 3 only if community value proven; owner approval; language tetap value/community-first | Owner/Product | Subscription diminta sebelum event/learning stabil | DOC-12 |
| R-020 | Deck terlihat terlalu teknis untuk owner | Communication | Medium | Medium | Owner deck memakai story: problem → direction → flow → role → capability → roadmap → benefit → mitigation appendix | Product/Owner | Owner bingung alur atau hanya melihat fitur tanpa proses | PPT-01 |

---

## 3. Mitigation Gate Sebelum Development

| Gate | Pertanyaan Kontrol | Evidence Minimum |
|---|---|---|
| Product Scope Gate | Apakah fitur masih event-first dan tidak melebar ke LMS/tahsin penuh? | DOC-10 decision lock, DOC-18 boundary |
| Publish Gate | Apakah event tidak bisa publish jika data wajib belum lengkap? | Publish blockers, validation test |
| Registration Gate | Apakah duplicate, quota, waitinglist, ticket sudah aman? | Test case registration/waitinglist |
| Event Day Gate | Apakah panitia punya fallback jika QR/WA/jaringan bermasalah? | SOP panitia, manual override test |
| Finance Gate | Apakah payment/infaq/refund punya owner dan jejak catatan? | Finance dashboard/notes, refund SOP |
| Privacy Gate | Apakah non-admin tidak melihat PII yang tidak perlu? | RBAC matrix, role test |
| Technical Gate | Apakah fitur sesuai low-budget baseline dan punya monitoring/fallback? | DOC-11 quality gate |
| Content Gate | Apakah recap/material tidak bergantung pada external link tunggal? | Official recap metadata/checklist |

---

## 4. Owner Meeting Risk Narrative

Narasi singkat untuk owner/supporter:

```text
Risiko utama platform bukan hanya teknis, tetapi scope dan operasional.
Karena itu Year 1 dikunci event-first, TQC/tahsin tidak digabung penuh, dan setiap event harus melewati quality gate sebelum publish.
Jika WA, scanner, payment, atau jaringan bermasalah, tim tetap punya fallback manual dan audit log.
Dengan pendekatan ini platform tetap realistis, low-budget, tetapi aman untuk dipakai event nyata.
```

---

## 5. Update Rule

Risk register wajib direview jika terjadi salah satu kondisi berikut:

1. menambah role baru;
2. menambah status event baru;
3. menambah payment gateway;
4. membuka TQC/tahsin lebih dalam;
5. membuat notes/upload file peserta;
6. menambah subscription/monetization;
7. traffic/event scale melewati safe range Year 1;
8. terjadi incident event day;
9. owner meminta perubahan roadmap besar.
