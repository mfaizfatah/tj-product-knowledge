# Feature: Payment Proof Image Cleanup

## 1. Overview

Payment proof images (bukti transfer) di-upload user ke Cloudflare R2 di folder `payments/`. Setelah payment di-CONFIRMED atau REJECTED, file tidak pernah dihapus — menumpuk di R2 selamanya. Fitur ini menambah cron job harian yang menghapus proof image yang sudah lebih dari 2 bulan untuk menghemat storage R2.

---

## 2. Kriteria Penghapusan

Proof image dihapus jika memenuhi **semua** kondisi berikut:

| Kondisi | Nilai |
|---------|-------|
| `payments.status` | `CONFIRMED` atau `REJECTED` |
| `payments.proof_image_id` | NOT NULL |
| `payments.updated_at` | `< NOW() - INTERVAL '2 months'` |
| `images.deleted_at` | NULL (belum dihapus) |

**PENDING tidak disentuh** — user mungkin masih akan upload ulang atau sedang dalam proses review.

---

## 3. Flow Eksekusi Job

```
Cron trigger (0 2 * * *)
  │
  ├── GetExpiredProofImages()
  │     SELECT p.id, p.proof_image_id, i.r2_key
  │     FROM payments p JOIN images i ...
  │     WHERE status IN ('CONFIRMED','REJECTED')
  │       AND proof_image_id IS NOT NULL
  │       AND p.updated_at < NOW() - INTERVAL '2 months'
  │       AND i.deleted_at IS NULL
  │
  └── for each result:
        1. r2Client.Delete(ctx, r2Key)         — hapus file dari R2
        2. imageRepo.SoftDelete(ctx, imageID)  — soft delete record images
        3. paymentRepo.ClearProofImage(ctx, paymentID)  — set proof_image_id = NULL

Return: jumlah proof image yang berhasil dihapus
```

Jika satu item gagal (misal R2 error), item tersebut di-skip dan dicatat di log — job tetap lanjut ke item berikutnya.

---

## 4. SQL Queries

```sql
-- name: GetExpiredProofImages :many
SELECT p.id AS payment_id, p.proof_image_id, i.r2_key
FROM payments p
JOIN images i ON i.id = p.proof_image_id
WHERE p.status IN ('CONFIRMED', 'REJECTED')
  AND p.proof_image_id IS NOT NULL
  AND p.updated_at < NOW() - INTERVAL '2 months'
  AND i.deleted_at IS NULL;

-- name: ClearProofImage :execrows
UPDATE payments
SET proof_image_id = NULL, updated_at = NOW(), updated_by = 'system'
WHERE id = $1 AND proof_image_id IS NOT NULL;
```

---

## 5. Konfigurasi

Di `config.json`:

```json
"crons": {
  "session_complete": { "enabled": true, "schedule": "0 * * * *" },
  "payment_proof_cleanup": { "enabled": false, "schedule": "0 2 * * *" }
}
```

Schedule rekomendasi: `0 2 * * *` — setiap hari jam 02:00 UTC (09:00 WIB). Default `enabled: false` — harus diaktifkan eksplisit di production.

---

## 6. Logging

Setiap run menghasilkan satu JSON log line di stdout (konsisten dengan middleware dan session_complete job):

```json
{ "timestamp": "...", "level": "info", "job": "payment_proof_cleanup", "message": "job completed", "duration_ms": 120, "affected": 5 }
```

Jika ada item yang gagal dihapus, dicatat sebagai WARN terpisah sebelum log completed.

---

## 7. Implementasi

### File baru

| File | Isi |
|------|-----|
| `internal/cron/payment_proof_cleanup.go` | `PaymentProofCleanupJob(paymentRepo, imageRepo, r2)` dengan consumer interfaces |

### File dimodifikasi

| File | Perubahan |
|------|-----------|
| `internal/db/queries/payments.sql` | Tambah `GetExpiredProofImages`, `ClearProofImage` |
| `internal/repository/payment/repository.go` | Implementasi 2 method baru |
| `config/config.go` | `PaymentProofCleanup CronJobConfig` di struct `Crons` |
| `config.json.example` | Contoh config baru |
| `internal/app/builder.go` | Tambah `runner.Add("payment_proof_cleanup", ...)` di `WithCron()`, field `cronImageRepo` + `cronR2Client` |

### Consumer interfaces

```go
// internal/cron/payment_proof_cleanup.go

type proofPaymentRepository interface {
    GetExpiredProofImages(ctx context.Context) ([]ExpiredProof, error)
    ClearProofImage(ctx context.Context, paymentID int64) error
}

type proofImageRepository interface {
    SoftDelete(ctx context.Context, id int64) error
}

type proofR2Client interface {
    Delete(ctx context.Context, key string) error
}

type ExpiredProof struct {
    PaymentID   int64
    ProofImageID int64
    R2Key       string
}
```

### Referensi pattern

- `internal/cron/session_complete.go` — consumer interface + JobFunc pattern
- `internal/cron/runner.go` — `JobFunc = func(ctx context.Context) (int64, error)`
- `pkg/r2/client.go` — `Delete(ctx, key)` method yang sudah ada

---

## 8. Acceptance Criteria

- [ ] Proof image CONFIRMED/REJECTED yang `updated_at > 2 bulan` terhapus dari R2
- [ ] Record `images` ter-soft-delete (`deleted_at` terisi)
- [ ] `payments.proof_image_id` di-set NULL setelah proof dihapus
- [ ] PENDING payments tidak tersentuh
- [ ] Kegagalan satu item tidak menghentikan seluruh job
- [ ] Log stdout menampilkan `affected: N` (jumlah proof terhapus)
- [ ] Config `enabled: false` secara default
