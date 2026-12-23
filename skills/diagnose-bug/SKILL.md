---
name: diagnose-bug
description: Investigasi bug, test tidak stabil, atau penurunan performa dalam Bahasa Indonesia hingga akar penyebabnya terbukti. Gunakan saat penyebab masalah belum diketahui; fokus pada diagnosis tanpa langsung mengubah kode produksi.
---

# Diagnose Bug

## Tujuan

Temukan akar penyebab yang terbukti untuk bug, error, test tidak stabil, atau penurunan performa melalui reproduksi nyata dan pengujian terarah, bukan tebakan. Hasil akhirnya adalah laporan diagnosis yang siap diteruskan ke `create-issue` atau `implement-task`.

## Kapan Skill Ini Dipakai

Gunakan ketika user melaporkan bug, crash, perilaku tidak sesuai, test yang kadang gagal, atau penurunan performa yang akar penyebabnya belum pasti.

Jangan gunakan jika penyebab masalah sudah jelas dan tinggal menyusun rencana (gunakan `create-issue` jika tersedia), langsung menerapkan perbaikan (gunakan `implement-task` jika tersedia), atau meninjau diff/PR (gunakan `review-changes` jika tersedia).

## Prinsip

1. **Reproduksi sebelum menduga:** bangun cara yang dapat diulang untuk memunculkan gejala persis user sebelum menyimpulkan penyebab di kode.
2. **Sederhanakan skenario:** perkecil input dan langkah reproduksi agar hanya bagian yang benar-benar memicu masalah yang tersisa.
3. **Bandingkan beberapa dugaan:** susun lebih dari satu kemungkinan penyebab dan uji secara terpisah agar tidak terpaku pada dugaan pertama.
4. **Jaga kebersihan repo dan kerahasiaan data:** samarkan rahasia, token, atau kredensial pada output yang ditampilkan, dan hapus seluruh log atau skrip sementara sebelum selesai.
5. **Pisahkan diagnosis dari perbaikan:** secara default, jangan mengubah kode produksi atau membuat commit; serahkan perbaikan ke `implement-task` atau rencanakan di `create-issue` kecuali user meminta langsung diperbaiki setelah penyebab ditemukan.

## Alur Kerja

### 1. Catat gejala dan konteks
- Catat gejala persis yang dilaporkan user: pesan error, perilaku keliru, waktu respons, kondisi pemicu, dan lingkungan.
- Periksa `git status`, riwayat commit terbaru (`git log`), dan area kode terkait sekilas untuk memahami konteks tanpa langsung menyimpulkan penyebab.
- Catat perubahan lokal user yang sudah ada agar tetap utuh selama investigasi.

### 2. Reproduksi masalah
Buat satu perintah atau langkah berulang yang memicu gejala yang sama persis dengan laporan user, misalnya:
- menjalankan test spesifik (unit, integrasi, atau end-to-end);
- mengirim permintaan HTTP atau menjalankan perintah CLI dengan data contoh;
- memutar ulang payload/log kejadian secara terisolasi;
- melacak commit pemicu dengan `git bisect` bila masalah baru muncul setelah perubahan tertentu.

Untuk **masalah yang tidak selalu muncul (flaky)**, jalankan berulang atau secara paralel sampai kegagalan cukup sering terjadi untuk diamati. Untuk **penurunan performa**, ambil angka pengukuran awal (waktu eksekusi, profiler, atau rencana query) sebelum menyelidiki penyebabnya.

Tahap ini selesai bila ada satu perintah konkret yang sudah dijalankan dan terbukti memunculkan gejala user. Jika reproduksi tidak dapat dilakukan karena keterbatasan lingkungan, data, atau akses, **berhenti di sini**. Jelaskan langkah yang sudah dicoba dan sebutkan data atau akses yang dibutuhkan dari user. Jangan menebak akar penyebab tanpa bukti reproduksi.

### 3. Persempit skenario
- Pastikan kegagalan yang muncul sama dengan keluhan user, bukan error lain akibat konfigurasi atau lingkungan lokal.
- Kurangi input, konfigurasi, atau langkah satu per satu sambil mengulang perintah reproduksi hingga tersisa skenario paling sederhana yang tetap memicu masalah.

### 4. Uji dugaan penyebab
- Susun beberapa dugaan penyebab secara berurutan (misalnya `D1`, `D2`, `D3`) beserta cara membuktikan atau menggugurkan masing-masing dugaan.
- Uji satu dugaan per percobaan agar hasil pengamatan tidak saling bercampur:
  - utamakan inspeksi langsung (debugger, penelusuran alur eksekusi, profiler, atau rencana query);
  - jika butuh log sementara, pasang hanya pada titik yang membedakan dugaan dan beri penanda yang konsisten agar mudah dicari dan dihapus kembali.
- Catat bukti untuk setiap dugaan yang terbukti maupun yang gugur.

### 5. Pastikan akar penyebab dan bersihkan sisa investigasi
- Pastikan akar penyebab yang ditemukan menjelaskan seluruh gejala yang dilaporkan, bukan hanya sebagian.
- Tentukan area kode yang perlu diubah dan jenis pengujian yang tepat untuk mencegah masalah terulang (catat bila struktur kode saat ini menyulitkan pengujian langsung).
- Hapus seluruh log sementara, skrip uji sekali pakai, dan perubahan percobaan. Periksa `git status` dan `git diff` untuk memastikan tidak ada sisa investigasi yang tertinggal dan perubahan lokal user tetap utuh.

### 6. Laporkan hasil diagnosis
Gunakan **Format Laporan Akhir**, termasuk jika investigasi terhenti karena masalah belum dapat direproduksi.

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user.

```markdown
## Ringkasan
- **Gejala:** [Gejala persis yang dilaporkan user.]
- **Status diagnosis:** [Akar penyebab terbukti / Reproduksi terblokir / Belum konklusif]
- **Akar penyebab:** [Penjelasan mekanisme terjadinya masalah beserta lokasi `path/to/file:baris`, atau “Belum ditemukan”.]
- **Dugaan yang diuji:**
  - `D1`: [Dugaan] — **Terbukti / Gugur** ([bukti singkat]).
  - `D2`: [Dugaan] — **Terbukti / Gugur / Tidak perlu diuji** ([bukti singkat]).
- **Arah perbaikan & pengujian:** [Saran perbaikan akar penyebab dan jenis test regresi yang dianjurkan.]

## Verifikasi
- **Reproduksi:** `[perintah yang dijalankan]` — **Memicu gejala / Gagal direproduksi**: [ringkasan output tanpa data sensitif].
- **Pengukuran awal (opsional, untuk performa):** [Angka waktu/query sebelum perbaikan.]
- **Kebersihan repo:** [Seluruh log dan file sementara telah dihapus / Tidak ada instrumen sementara yang ditambahkan.]

## Status Publikasi
Lokal (tidak mengubah kode produksi; tidak ada commit/push). *(Atau sebutkan path file Markdown jika user meminta menyimpan catatan diagnosis.)*

## Langkah Berikutnya
[Lanjutkan ke `create-issue` untuk perbaikan yang kompleks, `implement-task` untuk perbaikan langsung yang terarah, atau sebutkan data/akses yang dibutuhkan dari user jika reproduksi terblokir.]
```

## Aturan Penulisan

- Seluruh laporan berbahasa Indonesia; istilah teknis lazim seperti stack trace, query plan, profiler, dan timeout boleh dalam bahasa Inggris.
- Samarkan semua kredensial, API key, token, atau data sensitif pada perintah dan cuplikan output.
- Jangan mengarang akar penyebab, output perintah, atau lokasi baris yang belum diverifikasi langsung.
- Jangan mengubah kode produksi selama diagnosis kecuali user memintanya secara eksplisit.
