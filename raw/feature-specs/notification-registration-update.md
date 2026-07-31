# Plan: Update Registration Notification Templates

## Context

Template WhatsApp dan email saat registrasi berhasil perlu diupdate agar sesuai dengan desain di Stitch (Terang Jakarta brand tone).

**Referensi Stitch (project `9753502980471144154`):**
- WA: screen `e4fbc8b30425408798bc71a65cdc3274` — *Luxury Digital Passport - WhatsApp Notification (Master Aligned)*
- Email: screen `f8705008f5f947bead66faf0d58c295a` — *Luxury Digital Passport - Gmail Notification (Complete with Prep Info)*

---

## Desired State

### WhatsApp — Offline

```
Assalamu'alaikum Warahmatullahi Wabarakatuh, {fullName}.

Terima kasih telah bergabung dalam perjalanan cahaya kami. Digital
Passport Anda untuk malam ini telah diterbitkan dan siap digunakan.

🌿 Jangan lupa bawa tumbler dan alat sholat ya! Mari bersama-sama
menjaga keindahan malam ini dengan mengurangi sampah plastik.
```
+ image QR (implementasi saat ini sudah kirim image via Watzap)

### WhatsApp — Online

```
Assalamu'alaikum Warahmatullahi Wabarakatuh, {fullName}.

Terima kasih telah bergabung dalam perjalanan cahaya kami. Digital
Passport Anda untuk malam ini telah diterbitkan dan siap digunakan.

💬 Gabung Grup WhatsApp: {waGroupURL}
🔗 Link Zoom akan dikirimkan H-1 acara.
```
+ image QR

> Jika `waGroupURL` kosong tapi ada `zoomURL`, tampilkan Zoom saja. Jika keduanya ada, tampilkan keduanya.

---

### Email — Offline

**Subject:** `Tiket Anda Sudah Siap! — Terang Jakarta`

**Struktur HTML:**

```
[HEADER]
  Logo: TERANG JAKARTA

[HERO]
  Background: foto Jakarta skyline malam
  Headline: "Tiket Anda Sudah Siap!"
  Subtitle: "Selamat bergabung dalam perjalanan cahaya eksklusif di jantung ibu kota."

[BODY]
  Assalamualaikum Warahmatullahi Wabarakatuh, {fullName}.
  Ini adalah Digital Passport eksklusif Anda untuk acara Terang Jakarta.

[REMINDER BOX]
  🗓️ Jangan lupa bawa tumbler ya! Mari bersama-sama menjaga keindahan
     malam ini dengan mengurangi sampah plastik. 🌿

[PASSPORT CARD]  ← dark card
  Label:   LUXURY DIGITAL PASSPORT
  Nama:    {fullName}
  No Tiket: {shortCode}          ← format apa adanya, mis. AB3X7K
  Tanggal: {sessionDate}         ← Rabu, 24 Jan 2024
  Waktu:   {sessionTime} WIB
  Lokasi:  {location}
  QR:      <img src="{qrImageURL}">
  Label QR: SCAN AT THE ENTRANCE

[CTA BUTTONS]
  🟡 "Gabung Grup WhatsApp"  → {waGroupURL}    (hidden jika kosong)
  ⬛ "Buka Peta Lokasi"      → {mapsURL}        (hidden jika kosong)

[PERSIAPAN KEHADIRAN]
  Icons: 🧴 BAWA TUMBLER | 🕌 ALAT SHOLAT | 🔋 CEK BATERAI HP
  Text:
    Harap tunjukkan Digital Passport ini di pintu masuk. Kami menyarankan
    untuk tiba 15 menit sebelum acara dimulai untuk kenyamanan maksimal.
    Sampai jumpa di malam yang penuh cahaya!

[FOOTER]
  TERANG JAKARTA
  © 2024 Terang Jakarta. All rights reserved.
  Privacy Policy | Terms of Service | Unsubscribe
```

### Email — Online

Sama dengan offline, dengan penyesuaian:
- Reminder box: hilangkan tumbler/alat sholat
- CTA: ganti "Buka Peta Lokasi" → "Bergabung via Zoom" (jika ada `zoomURL`)
- CTA "Gabung Grup WhatsApp" tetap ada jika `waGroupURL` tersedia
- Persiapan Kehadiran: ganti icon/teks menjadi `💡 CEK KONEKSI` | `🔋 CEK BATERAI HP` | `🎧 SIAPKAN HEADSET`
- Teks: *"Pastikan koneksi internet Anda stabil. Link Zoom aktif 15 menit sebelum acara. Sampai jumpa di malam yang penuh cahaya!"*

---

## Hero Image Email

Gambar Jakarta skyline belum di-upload. Setelah di-upload ke R2, akan tersedia sebagai public URL.

**Pendekatan:** inject via env var `EMAIL_HERO_IMAGE_URL` di `config/config.go` — jika kosong, hero section tetap tampil tapi tanpa gambar (fallback ke warna solid `#10141a`). Ini menghindari rebuild binary hanya untuk ganti URL gambar.

```go
// config/config.go
HeroImageURL: getEnv("EMAIL_HERO_IMAGE_URL", ""),
```

```go
// pkg/email/sender.go — hero section
heroStyle := `background-color:#10141a;`
if heroImageURL != "" {
    heroStyle = fmt.Sprintf(`background-image:url('%s');background-size:cover;`, heroImageURL)
}
```

`EMAIL_HERO_IMAGE_URL` ditambahkan ke:
- `config.json.example`
- `.env.example` (jika ada)
- Dokumentasi deploy

---

## Perubahan Kode

### Signature sender baru

```go
// pkg/whatsapp/sender.go
func (s *Sender) TicketRegistered(
    phoneNo, fullName, className, sessionTitle,
    sessionTime, location, mapsURL, ticketCode string,
)
func (s *Sender) TicketOnlineRegistered(
    phoneNo, fullName, className, sessionTitle,
    sessionTime, waGroupURL, zoomURL, ticketCode string,
)

// pkg/email/sender.go
func (s *Sender) TicketRegistered(
    to, fullName, shortCode, className, sessionTitle,
    sessionDate, sessionTime, location, mapsURL, waGroupURL, ticketCode string,
)
func (s *Sender) TicketOnlineRegistered(
    to, fullName, shortCode, className, sessionTitle,
    sessionDate, sessionTime, waGroupURL, zoomURL, ticketCode string,
)
```

### Files yang diubah

| File | Perubahan |
|------|-----------|
| `pkg/whatsapp/sender.go` | Template baru + param `fullName`, `zoomURL` |
| `pkg/email/sender.go` | Template HTML baru (hero + passport card + CTA + prep section) + param baru |
| `internal/usecase/ticket/notify.go` | Pass `profile.FullName`, `tw.ShortCode`, `tw.ZoomURL` ke sender calls |

Tidak ada perubahan di domain, repository, handler, atau SQL.

### `notify.go` — data yang perlu di-pass

| Data | Source |
|------|--------|
| `fullName` | `profile.FullName` (sudah di-fetch) |
| `shortCode` | `tw.ShortCode` (sudah ada sejak feat short_code) |
| `zoomURL` | `tw.ZoomURL` (sudah ada di `TicketWithSession`) |
| `waGroupURL` | `tw.WaGroupURL` (sudah ada) |
| `sessionTime` | sudah ada via `formatTimeWIB` |

Semua data sudah tersedia, tidak perlu perubahan di layer bawah.
