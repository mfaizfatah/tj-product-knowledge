# Admin: Lihat Bukti Pembayaran Peserta

## Latar Belakang

Saat ini admin bisa melihat `payment_status` peserta di `GET /admin/sessions/:session_id/tickets`, tapi **tidak bisa melihat bukti transfer (proof image)** langsung dari halaman detail sesi. Untuk melihat bukti bayar, admin harus call endpoint terpisah `GET /admin/payments?session_id=X&type=TICKET` dan secara manual mencocokkan data peserta.

Karena pembayaran tipe `TICKET` **auto-confirm** tanpa review admin, bukti bayar hanya tersimpan di database tanpa pernah ditampilkan ke admin—sehingga tidak bisa diaudit jika ada sengketa.

Fitur ini menambahkan `proof_image_url` dan `payment_id` langsung ke response admin list tiket, serta menambahkan endpoint detail payment untuk view satu record payment lengkap.

---

## Business Rules

- `proof_image_url` hanya diisi jika tiket punya `payment_id` (sesi berbayar) DAN user sudah submit bukti bayar.
- URL yang dikembalikan adalah **presigned URL dengan expiry 1 jam** (via Cloudflare R2), konsisten dengan endpoint `GET /admin/payments`.
- Tiket sesi gratis (`payment_id = NULL`) → `proof_image_url` dan `payment_id` tidak muncul di response (omitempty).
- Tipe payment yang tercakup: `TICKET` saja (dari endpoint tiket per sesi). Endpoint `GET /admin/payments` tetap menangani `DONATION` dan `INFAQ` seperti sebelumnya.
- Admin tidak bisa approve/reject TICKET payment dari endpoint ini—auto-confirm sudah terjadi saat user submit. Field ini hanya untuk keperluan audit.

---

## Perubahan Backend

### 1. SQL Query — `ListTicketsWithUserBySessionID`

**File:** `internal/db/queries/tickets.sql`

Tambahkan LEFT JOIN ke tabel `images` melalui `payments`:

```sql
LEFT JOIN payments py ON py.id = t.payment_id
LEFT JOIN images img   ON img.id = py.proof_image_id
```

Tambahkan field ke SELECT:

```sql
t.payment_id        AS payment_id,
img.r2_key          AS proof_r2_key,
img.is_public       AS proof_is_public
```

> Setelah edit query, jalankan `make sqlc` untuk regenerate `internal/db/sqlc/`.

### 2. Domain Entity — `TicketWithUser`

**File:** `internal/domain/ticket/entity.go`

Tambahkan field:

```go
PaymentID     *int64
ProofR2Key    *string
ProofIsPublic *bool
```

### 3. Repository Mapper

**File:** `internal/repository/ticket/mapper.go` (atau file yang memetakan sqlc row ke `TicketWithUser`)

Map field baru dari sqlc row:

```go
PaymentID:     row.PaymentID,
ProofR2Key:    nullableString(row.ProofR2Key),
ProofIsPublic: nullableBool(row.ProofIsPublic),
```

### 4. Usecase — Resolusi URL Proof

**File:** `internal/usecase/ticket/admin_list.go`

Tambahkan `imageResolver` interface ke `UseCase` (sama persis dengan pola yang sudah ada di `internal/usecase/payment/admin_list.go`):

```go
type imageResolver interface {
    ResolveURL(ctx context.Context, r2Key string, isPublic bool) (string, error)
}
```

Setelah query ke repository, lakukan resolusi URL untuk tiap tiket yang punya `ProofR2Key`:

```go
for i, tw := range result.Items {
    if tw.ProofR2Key == nil {
        continue
    }
    url, err := uc.imageResolver.ResolveURL(ctx, *tw.ProofR2Key, deref(tw.ProofIsPublic))
    if err != nil {
        slog.WarnContext(ctx, "failed to resolve proof url", "err", err)
        continue
    }
    result.Items[i].ProofImageURL = &url
}
```

Tambahkan `ProofImageURL *string` ke `TicketWithUser` domain entity.

Wire `imageResolver` di `internal/app/builder.go` bagian `WithUsecases`, sama dengan cara `paymentUC` sudah di-wire.

### 5. Handler — `adminTicketResponse`

**File:** `internal/delivery/http/ticket/handler.go`

Tambahkan field ke struct `adminTicketResponse`:

```go
PaymentID     *int64  `json:"payment_id,omitempty"`
ProofImageURL *string `json:"proof_image_url,omitempty"`
```

Tambahkan mapping di `toAdminTicketResponse`:

```go
PaymentID:     tw.PaymentID,
ProofImageURL: tw.ProofImageURL,
```

### 6. Endpoint Baru — Detail Payment (nice-to-have)

Tambahkan endpoint untuk admin lihat satu payment secara langsung:

**Route:** `GET /admin/payments/:id`

**Handler:** `paymentHandler.AdminGet`

**Response:** sama dengan `paymentWithUserResponse` yang sudah ada (sudah include `proof_image_url`).

**SQL Query:** `GetPaymentByIDForAdmin` — SELECT satu row dari `payments` JOIN `users` JOIN `images`.

> Endpoint ini berguna untuk frontend yang perlu redirect ke halaman detail payment dari konteks lain (notifikasi, email, dsb.).

---

## Perubahan Frontend

**File:** `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx`

Tambahkan tombol/link "Lihat Bukti" di baris tiket jika `proof_image_url` tersedia:

```tsx
{ticket.proof_image_url && (
  <a
    href={ticket.proof_image_url}
    target="_blank"
    rel="noopener noreferrer"
    className="text-xs text-blue-600 underline"
  >
    Lihat Bukti
  </a>
)}
```

Letakkan di bawah `PaymentBadge` yang sudah ada (dari fitur `admin-payment-status-session-detail`).

> **Catatan URL expiry:** Presigned URL berlaku 1 jam. Jika admin membuka halaman dan baru mengklik link lebih dari 1 jam kemudian, link sudah expired. Sebaiknya tidak di-cache di state frontend; biarkan admin refresh halaman untuk URL baru.

---

## Files yang Diubah

| Repo | File |
|---|---|
| `tj-api` | `internal/db/queries/tickets.sql` |
| `tj-api` | `internal/db/sqlc/` (auto-generated via `make sqlc`) |
| `tj-api` | `internal/domain/ticket/entity.go` |
| `tj-api` | `internal/repository/ticket/mapper.go` |
| `tj-api` | `internal/usecase/ticket/admin_list.go` |
| `tj-api` | `internal/usecase/ticket/usecase.go` (tambah `imageResolver` field + interface) |
| `tj-api` | `internal/delivery/http/ticket/handler.go` |
| `tj-api` | `internal/app/builder.go` (wire imageResolver ke ticketUC) |
| `tj-api` | `internal/db/queries/payments.sql` (tambah `GetPaymentByIDForAdmin`) |
| `tj-api` | `internal/delivery/http/payment/handler.go` (tambah `AdminGet`) |
| `tj-api` | `internal/delivery/http/router.go` (daftarkan route baru) |
| `terangjakarta-web-frontend` | `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx` |

---

## Verification

1. `make sqlc && make build` — pastikan compile tanpa error.
2. Buat tiket untuk sesi berbayar, upload bukti bayar via `PATCH /payments/:id/proof`.
3. `GET /admin/sessions/:session_id/tickets` — response harus include `payment_id` dan `proof_image_url` untuk tiket yang sudah submit bukti.
4. Tiket yang belum submit bukti → `proof_image_url` tidak ada di response.
5. Tiket sesi gratis (`payment_id` null) → `payment_id` dan `proof_image_url` tidak ada.
6. Klik link "Lihat Bukti" di UI → file terbuka di tab baru.
7. (Opsional) `GET /admin/payments/:id` → return detail payment lengkap dengan `proof_image_url`.

---

## Bugs

| ID | Ringkasan | Severity | Status | Issues |
|----|-----------|----------|--------|--------|
| BUG-1 | Link "Lihat Bukti" tidak muncul di tab Attended pada halaman detail sesi | medium | OPEN | apps#22, fe#96 |

### BUG-1: Bukti bayar tidak tampil di tab Attended — `OPEN`

- **Severity:** medium
- **Reported:** 2026-07-18
- **Resolved:** —
- **Issues:** [apps#22](https://github.com/TQCDEV/terangjakarta-apps/issues/22), [fe#96](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/96)

**Summary:** Di halaman admin detail sesi (`session-live.tsx`), tab "Registered" dan "Online" sudah menampilkan link "Lihat Bukti" (komponen `PaymentInfo`) untuk peserta yang punya `proof_image_url`, tapi tab **"Attended"** tidak menampilkannya sama sekali walaupun datanya sudah ada di response API (`GET /admin/sessions/:session_id/tickets`).

**Steps to Reproduce:**
1. Buka admin web, masuk ke detail sesi OFFLINE/HYBRID yang berbayar dan sudah `Completed`.
2. Klik tab "Offline" lalu sub-tab "Attended".
3. Perhatikan kolom peserta yang sudah check-in dan sudah submit bukti bayar.

**Expected:** Link "Lihat Bukti" muncul di baris peserta yang punya `proof_image_url`, sama seperti di tab "Registered".
**Actual:** Tidak ada link/indikator bukti bayar sama sekali di tab "Attended".

**Root Cause / Scope:**
- BE: tidak ada — endpoint `GET /admin/sessions/:session_id/tickets` (`internal/delivery/http/ticket/handler.go`) sudah mengembalikan `proof_image_url` untuk semua tiket tanpa terkecuali (LEFT JOIN `payments`/`images`, tidak difilter oleh status). Sudah dikonfirmasi sesuai spec di dokumen ini.
- FE: `terangjakarta-web-frontend/src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx` — block `TabsContent` untuk tab "attended" (sekitar baris 158–202) tidak memanggil `<PaymentInfo ticket={t} />` di dalam `<TableCell>`-nya, berbeda dengan tab "Registered" (baris ~145) dan tab "Online" (baris ~276) yang sudah memanggilnya. Perbaikan: tambahkan `<PaymentInfo ticket={t} />` di TableCell tab attended.

**Progress:**
- 2026-07-18: Bug ditemukan saat review tab Attended di halaman detail sesi Wedclass.
- 2026-07-18: Issue dibuat (parent apps#22, child fe#96).
