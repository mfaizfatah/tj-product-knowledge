# Feature: Tombol Chat WhatsApp di Admin Participant List

## Context

Di halaman detail session (`/admin/[seriesId]/sessions/[sessionId]`), admin sudah bisa melihat nomor HP peserta (lihat [admin-participant-phone.md](admin-participant-phone.md)), tapi untuk menghubungi via WhatsApp admin harus copy-paste manual nomor tersebut ke aplikasi WA. Ini memperlambat **Payment Reminder Flow** yang dijalankan tim support (lihat [payment-support-wa-admin-sop.md](../docs/operational/payment-support-wa-admin-sop.md) — *"Japri participant"*), terutama untuk peserta berstatus **Belum Bayar**.

Fitur ini menambahkan tombol/ikon WhatsApp di baris peserta yang, saat diklik, langsung membuka chat WA ke nomor peserta tsb (`wa.me` deep link) — tanpa perlu copy-paste manual.

---

## Desired State

Di tabel peserta halaman detail session, setiap baris dengan `user_phone` terisi menampilkan tombol ikon WhatsApp di sebelah kanan info user (area yang saat ini kosong, antara badge status dan kolom "Registered at" — lihat screenshot referensi).

Klik tombol → buka tab baru ke:
```
https://wa.me/<nomor_tanpa_plus>?text=<pesan_default_opsional>
```

Berlaku di semua tab yang menampilkan `user_phone`/`phone_number`:
- Offline → Registered
- Offline → Attended
- Online → Registered

Tombol **tidak muncul** jika nomor HP peserta kosong/null.

---

## API

Tidak ada perubahan API/backend. `user_phone` (tickets) dan `phone_number` (attendance) sudah tersedia di response (format E.164 `+628...`, lihat [admin-participant-phone.md](admin-participant-phone.md)).

---

## Frontend Changes

**File:** `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx`

### 1. Helper pembentuk link WA

Tambah helper untuk normalisasi nomor (strip `+` dan karakter non-digit — `wa.me` butuh digit murni) dan membangun URL:

```ts
const buildWaHref = (phone: string, name?: string | null) => {
  const digits = phone.replace(/\D/g, "");
  const text = encodeURIComponent(
    name ? `Halo ${name}, ` : "Halo, ",
  );
  return `https://wa.me/${digits}?text=${text}`;
};
```

### 2. Komponen tombol

```tsx
const WhatsAppButton = ({ phone, name }: { phone?: string | null; name?: string | null }) => {
  if (!phone) return null;
  return (
    <a
      href={buildWaHref(phone, name)}
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat via WhatsApp"
      className="inline-flex items-center justify-center rounded-full p-1.5 text-green-600 hover:bg-green-100"
    >
      <WhatsAppIcon className="h-4 w-4" />
    </a>
  );
};
```

Gunakan icon WhatsApp yang tersedia di icon set project (`lucide-react` tidak punya brand icon WA — cek apakah project sudah punya SVG/asset brand icon, atau pakai inline SVG sederhana).

### 3. Penempatan di tabel

Tambahkan `<WhatsAppButton phone={t.user_phone} name={t.user_name} />` di kolom kanan (sebagai elemen terpisah di `<TableCell>` User, sejajar dengan area kosong pada screenshot), di tiga tempat:
- Offline registered tab (`active.map`)
- Offline attended tab (gunakan `phone_number` dari attendance)
- Online registered tab (`onlineTickets.map`)

---

## Business Rules

| Rule | Detail |
|------|--------|
| Tombol conditional | Hanya tampil jika nomor HP tersedia (tidak ada placeholder disabled) |
| Format nomor untuk wa.me | Strip `+` dan karakter non-digit dari `user_phone`/`phone_number` sebelum dipakai di URL |
| Pesan default | Opsional — sapaan singkat berisi nama peserta jika tersedia, admin bebas edit sebelum kirim |
| Target link | Buka tab baru (`target="_blank"`), tidak menavigasi keluar dari halaman admin |
| Tidak ada tracking | Klik tombol tidak dicatat/di-log — murni shortcut UI |

---

## Files to Modify

| File | Perubahan |
|------|-----------|
| `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx` | Tambah helper `buildWaHref`, komponen `WhatsAppButton`, dan render di 3 tabel |

Backend: tidak ada perubahan.

---

## Acceptance Criteria

- [ ] Tombol WhatsApp tampil di baris peserta yang punya nomor HP, di ketiga tab (Offline Registered, Offline Attended, Online Registered)
- [ ] Klik tombol membuka `wa.me/<nomor>` di tab baru dengan nomor yang benar (tanpa `+`, tanpa spasi)
- [ ] Baris tanpa nomor HP tidak menampilkan tombol
- [ ] Tidak ada perubahan pada data/API — murni penambahan UI
