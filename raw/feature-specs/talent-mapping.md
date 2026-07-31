# Talent Mapping — Elevathon Feature Spec

## Latar Belakang

Terang Jakarta menyelenggarakan event **Elevathon** yang mengumpulkan peserta dari berbagai latar belakang profesi dan minat. Selama ini data peserta hanya berisi nama, email, dan nomor telepon — tidak ada informasi tentang skill, bidang keahlian, atau minat dakwah mereka.

Akibatnya, tim Terang Jakarta tidak bisa:
- Mengetahui komposisi talent komunitas secara agregat
- Merancang program dakwah yang sesuai kebutuhan nyata peserta
- Menghubungi peserta yang relevan untuk program atau tim tertentu

Talent Mapping hadir untuk menjawab kebutuhan tersebut.

---

## Tujuan Fitur

1. **Mengenal komunitas lebih dalam** — siapa mereka, apa keahlian dan minat dakwah mereka
2. **Merancang program dakwah berbasis data** — program yang dirancang sesuai distribusi talent yang ada
3. **Pembentukan tim dakwah yang tepat** — menghubungkan orang-orang dengan skill dan minat yang relevan ke program yang sesuai

---

## Alur Pengguna (Peserta Elevathon)

### Mengisi Profil Talent

1. Peserta login ke aplikasi Terang Jakarta
2. Masuk ke halaman "Profil Talent"
3. Mengisi form talent mapping:
   - **Profesi** — pekerjaan saat ini (free text, contoh: "Software Engineer di Tokopedia")
   - **Bidang pekerjaan** — pilih satu dari daftar bidang
   - **Pendidikan terakhir** — pilih: SMA / Diploma / S1 / S2 / S3
   - **Kota domisili** — kota tempat tinggal
   - **Keahlian (Skills)** — pilih semua yang sesuai (multi-select)
   - **Minat dakwah** — bidang dakwah yang ingin digeluti (multi-select)
   - **Ketersediaan waktu** — pilih satu
   - **Motivasi** — mengapa bergabung dengan Terang Jakarta, harapan ke depan (free text)
4. Simpan → profil tersimpan dan bisa diperbarui kapan saja

**Catatan:** Profil talent bersifat permanen dan dapat diperbarui. Tidak terikat ke event tertentu.

---

## Daftar Pilihan Tetap (Controlled Vocabulary)

### Bidang Pekerjaan
Technology · Education · Healthcare / Medical · Finance / Accounting · Law · Business & Entrepreneurship · Arts & Creative · Social Services · Government · Other

### Skills / Keahlian
Public Speaking · Writing & Content · Design & Creative · Programming / IT · Video Editing · Photography · Teaching / Mentoring · Event Organizing · Finance & Accounting · Medical / Health · Law · Marketing & Social Media · Arabic Language · Quran Recitation (Tahsin/Tahfidz) · Translation · Counseling / Psychology

### Minat Dakwah
Halaqah / Tarbiyah · Media Dakwah · Kajian Umum · Sosial & Kemanusiaan · Pendidikan Islam · Kesehatan Muslim · Ekonomi Syariah · Dakwah Digital · Pemberdayaan Muslimah · Pemuda & Remaja

### Ketersediaan Waktu
Full time (aktif penuh) · Part time (beberapa jam per minggu) · Weekend only (sabtu-minggu saja) · Occasional (sesekali jika ada program)

---

## Alur Admin

### Melihat Statistik Komunitas

Admin membuka halaman **Talent Dashboard** yang menampilkan:
- Total peserta yang sudah mengisi profil talent
- Distribusi peserta per **bidang pekerjaan** (pie/bar chart)
- **Top skills** yang paling banyak dimiliki komunitas
- **Minat dakwah** yang paling diminati
- Distribusi **ketersediaan waktu**
- Distribusi **kota domisili**

Dari data ini, tim Terang Jakarta bisa menjawab pertanyaan seperti:
- "Apakah komunitas kita didominasi orang tech? Kalau iya, mungkin program dakwah digital relevan."
- "Berapa banyak yang siap full time? Dari situ bisa tentukan skala kegiatan."
- "Skill apa yang paling banyak? Bisa jadi modal program pelatihan atau pemberdayaan."

### Mencari Peserta Berdasarkan Talent

Admin bisa **filter dan cari** peserta berdasarkan:
- Bidang pekerjaan
- Skill tertentu
- Minat dakwah
- Ketersediaan waktu
- Kota domisili
- Nama atau email (search)

Contoh use case: "Cari semua peserta yang punya skill Design & Creative dan berminat di Media Dakwah dan tinggal di Jakarta."

### Membentuk Tim Dakwah

1. Admin membuat **tim baru** (nama, deskripsi, tujuan tim)
   - Contoh: "Tim Media Dakwah Ramadan 1447", "Tim Konten Instagram TJ"
2. Admin mencari peserta yang relevan berdasarkan talent mereka
3. Admin menambahkan peserta ke tim, dengan label peran opsional
   - Contoh: "Ketua Tim", "Desainer", "Penulis Konten", "Koordinator"
4. Admin dapat melihat daftar anggota tim beserta **snapshot talent profile** mereka
5. Admin dapat menambah/mengeluarkan anggota kapan saja

---

## Business Rules

- Setiap user hanya punya **satu** profil talent (upsert — bukan create ulang)
- Profil talent dapat diperbarui kapan saja oleh user
- Skill dan minat dakwah yang dipilih harus dari daftar yang tersedia (tidak bisa free text)
- Satu user bisa masuk ke **banyak tim** sekaligus
- Satu user tidak bisa masuk ke tim yang sama dua kali (prevented oleh DB constraint)
- Tim menggunakan soft delete — data historis tetap tersimpan
- Statistik dihitung secara real-time dari data profil yang tersedia

---

## Yang Tidak Termasuk (Out of Scope MVP)

- Export CSV / Excel (bisa ditambahkan sebagai fitur lanjutan)
- Rekomendasi otomatis "cocok untuk program X" (butuh data program yang lebih matang)
- Notifikasi WhatsApp/Email ke anggota tim baru
- Form talent yang berbeda-beda per event Elevathon
