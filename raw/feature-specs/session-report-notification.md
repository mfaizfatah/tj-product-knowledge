# Session Report Notification (Telegram)

## Tujuan

Mengirimkan laporan ringkasan peserta dan status pembayaran untuk setiap sesi yang sedang berjalan (status `ONGOING`) ke Telegram secara otomatis setiap jam. Memudahkan admin memantau siapa yang sudah/belum bayar tanpa harus membuka dashboard.

---

## Trigger

- **Cron schedule:** setiap jam tepat (`0 * * * *`)
- **Kondisi aktif:** hanya jika ada minimal satu sesi dengan status `ONGOING`
- **Skip otomatis:** jika tidak ada sesi ONGOING, cron selesai tanpa mengirim pesan

---

## Format Pesan Telegram

```
<b>Laporan Sesi : ClassName - SessionTitle</b>
<i>Update : Mon, 14 Jun 2026 09:00:00 WIB</i>

<b>Total Peserta</b>
Online : 5
Offline : 10

<b>Pembayaran</b>
Sudah : 13
Belum : 2

<b>Daftar Belum Bayar (PENDING)</b>
<b>Online :</b>
Budi Santoso | 08123456789 | WAITING_PAYMENT
<b>Offline :</b>
Siti Rahma | 08987654321 | WAITING_PAYMENT

<b>Peserta Online (CONFIRMED)</b>
Ahmad Fauzi | 08111111111 | CONFIRMED
Dewi Lestari | 08222222222 | CONFIRMED
```

- Satu pesan per sesi ONGOING
- Parse mode: HTML
- Waktu menggunakan zona `Asia/Jakarta` (WIB = UTC+7)

---

## Business Rules

| Kondisi | Perlakuan |
|---|---|
| Sesi gratis (price_min = 0) | Tidak ada payment row → dihitung sebagai **sudah bayar** |
| Payment status `CONFIRMED` | Sudah bayar |
| Payment status `PENDING` | Belum bayar → masuk "Daftar Belum Bayar" |
| Payment status `REJECTED` / `EXPIRED` | Tidak dihitung (tiket harusnya `CANCELLED`) |
| Tiket `CANCELLED` | Tidak ditampilkan sama sekali |
| HYBRID session | Peserta diklasifikasikan berdasarkan `attendance_type` tiket mereka |
| Telegram bot tidak dikonfigurasi | Cron berjalan tapi tidak mengirim pesan (skip gracefully) |

---

## Implementasi

### SQL Queries baru
- `ListOngoingSessions` — `internal/db/queries/sessions.sql`
- `ListSessionReportTickets` — `internal/db/queries/tickets.sql`  
  Join: `tickets → user_profiles → payments (LEFT JOIN on payment_id AND session_id)`

### Cron job
- File: `internal/cron/session_report.go`
- Job name: `session_report`
- Interfaces: `SessionReportSessionRepository`, `SessionReportTicketRepository`
- Menggunakan `*telegram.Client` yang sama dengan alerter (dari `cfg.Telegram`)

### Config
```json
"crons": {
  "session_report": {
    "enabled": true,
    "schedule": "0 * * * *"
  }
}
```

---

## Error Handling

- Gagal fetch tickets untuk satu sesi → log WARN, lanjut ke sesi berikutnya
- Gagal kirim Telegram untuk satu sesi → log WARN, lanjut ke sesi berikutnya
- Error tidak pernah memblok response HTTP
