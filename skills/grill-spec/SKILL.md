---
name: grill-spec
description: Uji dan matangkan ide fitur, spesifikasi, atau keputusan desain lewat tanya-jawab bertahap dalam Bahasa Indonesia sebelum membuat rencana implementasi. Gunakan saat permintaan masih samar, banyak asumsi, atau butuh pertimbangan trade-off.
---

# Grill Spec

## Tujuan

Matangkan ide atau spesifikasi yang masih terbuka melalui tanya-jawab terarah agar asumsi tersembunyi, edge case, dan keputusan desain disepakati sebelum masuk ke tahap perencanaan (`create-issue`).

## Kapan Skill Ini Dipakai

Gunakan ketika user memiliki ide fitur yang belum rinci, ingin menguji kekuatan desain atau arsitektur, atau meminta celah dan konsekuensi suatu keputusan ditanyakan sebelum membuat rencana.

Jangan gunakan jika desain sudah jelas dan siap dipecah menjadi tugas (gunakan `create-issue` jika tersedia), untuk mengerjakan perubahan kode (gunakan `implement-task` jika tersedia), meninjau diff/PR (gunakan `review-changes` jika tersedia), atau menginvestigasi bug (gunakan `diagnose-bug` jika tersedia).

## Prinsip

1. **Periksa fakta di codebase sendiri:** cek struktur proyek, pola kode, skema data, dan konfigurasi yang ada terlebih dahulu. Ajukan kepada user hanya hal yang memang berupa keputusan produk, prioritas, atau pilihan desain.
2. **Tanyakan secara bertahap sesuai urutan dependensi:** pada satu putaran, ajukan hanya pertanyaan yang bisa diputuskan sekarang. Simpan pertanyaan turunan untuk putaran berikutnya setelah keputusan dasarnya jelas.
3. **Sertakan pilihan dan rekomendasi:** setiap pertanyaan disertai konteks singkat dan rekomendasi konkret agar user bisa menjawab dengan cepat tanpa harus menulis ulang penjelasan panjang.
4. **Selesaikan semua ketidakjelasan penting:** sesi selesai hanya setelah keputusan inti disepakati dan user mengonfirmasi ringkasannya.
5. **Tidak mengubah kode atau membuat issue:** skill ini hanya mematangkan spesifikasi dan keputusan.

## Alur Kerja

### 1. Pahami ide awal dan periksa codebase
- Catat tujuan utama, pengguna terdampak, dan batasan awal dari permintaan user.
- Periksa area codebase, kontrak API, skema data, atau dokumen terkait yang bersinggungan dengan ide tersebut agar setiap pertanyaan sesuai dengan kondisi nyata proyek.

### 2. Kelompokkan pertanyaan yang masih terbuka
Identifikasi keputusan penting yang belum terjawab, antara lain:
- batas ruang lingkup (yang termasuk dan yang sengaja ditunda);
- peran pengguna, hak akses, dan alur utama;
- kontrak API/data, kompatibilitas mundur, serta kebutuhan migrasi;
- edge case, kondisi gagal, dan batasan performa atau skala;
- pilihan desain yang memiliki trade-off nyata.

Pisahkan pertanyaan yang dapat diputuskan pada putaran ini dari pertanyaan lanjutan yang jawabannya bergantung pada keputusan saat ini.

### 3. Ajukan pertanyaan per putaran
Tampilkan seluruh pertanyaan untuk putaran saat ini dalam daftar bernomor (`P1`, `P2`, ...), sertakan pilihan dan rekomendasi singkat di tiap butir, lalu **tunggu jawaban user** sebelum melangkah ke putaran berikutnya.

Contoh format tiap butir:

```markdown
**P1 — [Topik keputusan]:** [Pertanyaan singkat beserta pilihan yang relevan.]
- *Rekomendasi:* [Opsi yang disarankan beserta alasan singkatnya.]
```

### 4. Perbarui keputusan dan lanjutkan bila masih ada cabang terbuka
- Catat setiap keputusan yang sudah disepakati dari jawaban user.
- Jika jawaban membuka area baru di codebase, periksa fakta teknisnya terlebih dahulu sebelum menyusun pertanyaan putaran berikutnya.
- Ulangi langkah 3–4 hingga tidak ada lagi keputusan penting yang masih diasumsikan.

### 5. Rangkum dan konfirmasi pemahaman
- Setelah seluruh pertanyaan penting terjawab, susun ringkasan spesifikasi menggunakan **Format Laporan Akhir** (atau simpan ke file Markdown jika diminta user).
- Minta konfirmasi singkat bahwa ringkasan sudah sesuai sebelum diteruskan ke `create-issue`.

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user.

```markdown
## Ringkasan
- **Topik:** [Ringkasan singkat fitur atau keputusan yang dimatangkan.]
- **Tujuan:** [Hasil akhir yang disepakati dalam 1 sampai 3 kalimat.]
- **Keputusan yang disepakati:**
  - **[Topik]:** [Keputusan final dan alasan singkat.]
- **Ruang lingkup:**
  - **Termasuk:** [Bagian yang masuk cakupan.]
  - **Tidak termasuk:** [Bagian yang sengaja ditunda atau di luar cakupan.]
- **Edge case & batasan kunci:** [Kondisi gagal, kompatibilitas, atau batasan yang perlu diperhatikan saat perencanaan.]

## Verifikasi
Fakta codebase yang sudah diperiksa (bukan hasil uji implementasi):
- `[path/to/file atau area]` — [fakta nyata yang menjadi dasar pertanyaan atau keputusan].

## Status Publikasi
Lokal (hanya di respons ini). *(Atau tulis `Disimpan ke <path>` jika user meminta menyimpan dokumen spesifikasi.)*

## Langkah Berikutnya
[Konfirmasi pemahaman bersama, lalu lanjutkan ke `create-issue` untuk menyusun rencana implementasi — atau sebutkan pertanyaan yang masih menunggu jawaban.]
```

## Aturan Penulisan

- Seluruh diskusi dan ringkasan berbahasa Indonesia yang ringkas dan langsung ke pokok keputusan.
- Hindari menanyakan fakta yang bisa diperiksa langsung di repository.
- Jangan menyimpulkan keputusan sendiri saat masih ada trade-off penting yang belum dijawab user.
- Jangan mengubah kode aplikasi atau menerbitkan GitHub issue dari skill ini.
