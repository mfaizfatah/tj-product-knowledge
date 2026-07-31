# Technical Architecture & Scaling Baseline — Terang Jakarta Digital Platform

**Version:** v1.6 Master Baseline
**Status:** Master Baseline  
**Purpose:** Menetapkan stack teknis Year 1 yang low-budget, realistic, dan trigger-based scaling agar tidak over-engineering.

---

## 1. Year 1 Architecture Baseline

```text
User Browser / Mobile Browser
↓
Cloudflare DNS/CDN/WAF
↓
Nginx Reverse Proxy
↓
Single VM with Docker
├── React / Frontend App
├── Golang API
├── PostgreSQL
└── In-process scheduled jobs

External:
- Cloudflare R2 for object storage
- WAtZap for WhatsApp notification
- Resend/Mailgun for email
- New Relic for logs
- Telegram for alerts
- GitHub Actions + Container Registry for CI/CD
```

---

## 2. Explicit Non-Goals Year 1

```text
No Kubernetes
No Kafka
No RabbitMQ
No Redis by default
No microservices
No service mesh
No multi-region
No read replica
No separate worker service unless triggered
No full social media API integration
No full marketplace architecture
```

Reason: tidak cost-effective untuk stage awal.

---

## 3. Core Components

| Component | Baseline |
|---|---|
| Frontend | React/Next.js/mobile-first web. |
| Backend | Golang API. |
| Database | PostgreSQL. |
| Storage | Cloudflare R2 untuk banner, materi, dokumen, export. |
| Notification | WAtZap untuk WA, Resend/Mailgun untuk email. |
| Monitoring | New Relic logs. |
| Alert | Telegram alert. |
| Deployment | Docker on VM. |
| CI/CD | GitHub Actions → build image → deploy/pull on VM. |

---

## 4. Repository Governance

| Area | Location |
|---|---|
| Product baseline | `terangjakarta-apps/Master Business Architecture & System Design Document.md` |
| Feature specs | `terangjakarta-apps/features/` |
| PRD/progress | `terangjakarta-apps/prd.md`, `progress.md` |
| Cross-repo issues | `terangjakarta-apps` GitHub Issues |
| Backend ADR | backend repo `docs/adr/` |
| Swagger/OpenAPI | backend repo `docs/` / Swagger URL |
| Frontend docs | frontend repo |
| DevOps scripts | backend/devops repo sesuai struktur tim |

---

## 5. Data & Storage Rules

| Data | Storage Rule |
|---|---|
| Participant profile | PostgreSQL. |
| Event/ticket/attendance | PostgreSQL. |
| Notes title/summary/content/link | PostgreSQL. |
| Notes external link | PostgreSQL stores URL; third-party content is not guaranteed. |
| Notes upload files | Not MVP. |
| Banner/flyer | R2. |
| Speaker/MC photos | R2, compressed. |
| Material PDF/links | R2 or external link. |
| Export CSV | R2 with limited retention if generated async. |
| Event highlights metadata | PostgreSQL. |
| Highlight likes | PostgreSQL. |
| Highlight thumbnail/story snapshot | R2, compressed, admin/content upload only. |
| Logs | New Relic. |

---

## 6. Notification Baseline

Year 1 notification sender boleh in-process di Golang:

```text
Business event occurs
↓
Insert notification row as PENDING
↓
Scheduled sender polls pending rows
↓
Send through WAtZap/Email
↓
Update SENT / FAILED / RETRYING / DEAD
```

### WA Risk Controls

| Risk | Mitigation |
|---|---|
| WAtZap gagal | Web ticket tetap tersedia + email fallback. |
| WA failed > 5% | Telegram alert + cek provider. |
| WA failed > 10% | Pause non-critical blast + fallback email. |
| Blast cancellation > 100 | Throttle/stagger sending. |
| Pesan terlalu mirip | Personalize nama/event/ticket. |
| Non-opt-in | Consent checkbox saat registrasi. |

---

## 7. Security Baseline

| Area | Rule |
|---|---|
| Participant auth | OTP WA/email. |
| Speaker auth | Magic link with expiry. |
| Admin auth V1 | Key/session sederhana, roadmap individual account. |
| Super Admin | Break-glass, audited, rotate key. |
| OTP | 6 digits, 10 minutes, one-time use, failed attempts tracked. |
| Ticket QR | Contains ticket/registration code, validated server-side. |
| Private notes | Not visible to admin/owner. |
| Payment webhook future | Server-side verification only. |
| File upload | Type/size restriction. |
| Audit log | Append-only for sensitive action. |

---

## 8. Performance Baseline

| Area | Target |
|---|---|
| Check-in response | < 1 second normal condition. |
| Booking response | < 2 seconds normal condition. |
| Dashboard summary | < 5 seconds Year 1. |
| Ticket availability | Web ticket always available even if notification fails. |
| Backup | Daily PostgreSQL backup. |
| Restore test | Monthly recommended. |

---

## 9. Scaling Trigger Matrix

### 9.1 Year 1 Safe Operating Range

| Area | Safe Range |
|---|---:|
| Event/session per month | ≤ 8 |
| Average participants per event | ≤ 500 |
| Visits per day | ≤ 10,000 |
| Notifications per day | ≤ 5,000 |
| Admin concurrent | ≤ 20 |
| Database size | ≤ 10 GB |

### 9.2 Split App and DB

| Trigger | Action |
|---|---|
| > 10,000 cumulative participants | Evaluate separate App VM and DB VM / managed PostgreSQL. |
| > 500 participants/event for 3 events | Split app/DB if bottleneck proven. |
| DB CPU > 60% for 30 minutes during event | Upgrade/split DB. |
| DB size > 10 GB | Review backup/restore and DB separation. |
| Backup duration > 15 minutes | Optimize or split DB. |

### 9.3 Add Redis Cache

Redis only if proven bottleneck:

| Trigger | Use Case |
|---|---|
| API P95 > 500ms for 3 events | Cache active event/dashboard. |
| Dashboard load > 5 seconds | Cache summary. |
| Event page view > 10,000/day | Cache event info/seat summary. |
| OTP request > 1,000/day | Temporary state/rate counter. |

### 9.4 Split Worker Service

| Trigger | Action |
|---|---|
| Notifications > 5,000/day | Split worker. |
| Pending notification > 500 for 15 minutes | Split/tune worker. |
| Reminder delay > 10 minutes | Worker + queue improvement. |
| Export > 5,000 rows frequent | Async export worker. |

### 9.5 Load Balancer & Multi-App

| Trigger | Action |
|---|---|
| > 100,000 visits/month | Add load balancer + second app VM. |
| > 300 concurrent registration war | Multi-app + load balancer. |
| CPU app > 70% sustained | Scale out. |
| > 3 events same day | Review multi-app. |

### 9.6 Xendit/Payment Full Integration

| Trigger | Action |
|---|---|
| > 2 paid events/month | Full Xendit API + webhook. |
| > 100 payment transactions/month | Finance dashboard + settlement flow. |
| Manual reconciliation > 2 hours/event | Payment automation. |
| Refund occurs routinely | Refund workflow. |

---

## 10. Monitoring & Alerting

| Trigger | Level | Action |
|---|---|---|
| API error > 1% for 5 minutes | Critical | Telegram alert, check logs. |
| API P95 > 500ms for 10 minutes | Warning | Check endpoint/DB/VM. |
| CPU > 80% for 15 minutes | Warning | Check containers. |
| Memory > 80% for 15 minutes | Warning | Check leak/restart if needed. |
| Disk > 80% | Warning | Clean logs/backup/export. |
| WA failed > 5% | Warning | Check WAtZap/fallback. |
| WA failed > 10% | Critical | Pause non-critical blast. |
| Notification DEAD > 10/event | Warning | Manual review/support. |
| Seat < 10 | Info | Alert owner. |
| Waitinglist > 30 | Warning | Consider quota/session. |

---

## 11. Technical Quality Gate

- [ ] Feature does not require infra beyond Year 1 unless trigger exists.
- [ ] No Redis/worker/microservice introduced without documented trigger.
- [ ] Data stored in correct location: DB vs R2 vs external link.
- [ ] Upload size/type policy defined.
- [ ] Notification failure fallback defined.
- [ ] Logs and critical errors observable.
- [ ] Sensitive actions audited.
- [ ] PII exposure reviewed.
- [ ] Backup/restore impact considered for new data.

---

---

[← Back to Master Index](00-master-index.md)
