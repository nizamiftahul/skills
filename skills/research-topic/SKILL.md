---
name: research-topic
description: Lakukan riset teknis berbasis sumber primer atau kode nyata dan rangkum temuannya dalam Bahasa Indonesia (opsional disimpan ke Markdown). Gunakan saat membandingkan opsi teknis, mempelajari dokumentasi API/library, atau memetakan cara kerja codebase.
---

# Research Topic

## Tujuan

Menghasilkan catatan riset teknis yang faktual, berpijak pada sumber primer atau kode nyata di repository, dan jelas batasannya agar dapat dijadikan dasar keputusan desain atau perencanaan.

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta riset topik teknis, membandingkan beberapa library atau pendekatan arsitektur, memeriksa dokumentasi resmi atau dampak upgrade versi, atau memetakan alur kerja bagian tertentu di codebase.

Jangan gunakan untuk menyusun rencana implementasi (gunakan `create-issue` jika tersedia), mengubah kode (gunakan `implement-task` jika tersedia), meninjau diff/PR (gunakan `review-changes` jika tersedia), menginvestigasi bug spesifik (gunakan `diagnose-bug` jika tersedia), atau tanya-jawab mematangkan ide fitur (gunakan `grill-spec` jika tersedia).

## Prinsip

1. **Utamakan sumber primer:** rujuk langsung kode nyata di repository, dokumentasi resmi, spesifikasi, atau catatan rilis resmi, bukan sekadar ringkasan sekunder atau ingatan.
2. **Pisahkan fakta dari penilaian:** bedakan secara jelas antara fakta yang terverifikasi di sumber, klaim dari pengelola sumber, dan penilaian atau rekomendasi untuk konteks proyek.
3. **Sertakan rujukan yang dapat ditelusuri:** setiap temuan penting mencantumkan path file/simbol di codebase atau URL resmi beserta versi dan tanggal pengecekan.
4. **Catat batasan riset:** nyatakan secara eksplisit hal yang tidak diuji (misalnya tanpa benchmark empiris, sumber yang tidak dapat diakses, atau tautan yang mengarah ke branch utama yang dapat berubah).
5. **Simpan sesuai permintaan atau konvensi repo:** tulis ke file Markdown jika user meminta atau sesuai folder riset yang sudah ada di repository (misalnya `research/`); jangan mengubah kode aplikasi.

## Alur Kerja

### 1. Tetapkan pertanyaan dan kriteria
- Catat pertanyaan utama yang perlu dijawab serta konteks proyek (stack, versi dependency, atau batasan arsitektur yang relevan).
- Jika membandingkan beberapa opsi, tentukan kriteria pembanding yang jelas (misalnya kecocokan fitur, kompatibilitas, kompleksitas operasional, atau kematangan).
- Jika ruang lingkup terlalu luas atau ambigu, ajukan klarifikasi singkat sebelum mulai mengumpulkan data.

### 2. Kumpulkan fakta dari sumber primer
- **Untuk riset codebase:** baca file nyata, simbol, konfigurasi, dan alur terkait di repository; catat path dan lokasi yang relevan.
- **Untuk riset eksternal (library/API/framework):** periksa dokumentasi resmi, changelog, atau repository sumber resminya; catat versi dan tanggal akses.
- Jika suatu sumber tidak dapat diakses atau informasinya tidak ditemukan, catat sebagai keterbatasan tanpa mengarang isi sumber.

### 3. Susun temuan secara terstruktur
- Sajikan temuan secara ringkas: gunakan tabel perbandingan untuk evaluasi opsi, atau uraian terstruktur untuk pemetaan alur codebase.
- Tautkan setiap klaim utama ke sumber primernya.
- Jika relevan dengan proyek, pisahkan bagian analisis kecocokan terhadap codebase dari bagian fakta mentah.

### 4. Tuliskan batasan riset
Cantumkan batasan secara jujur: cakupan yang ditelaah, asumsi versi, hal yang tidak diukur secara empiris, serta sumber yang tidak dapat diverifikasi.

### 5. Simpan (jika diminta) dan laporkan
- Jika user meminta hasil disimpan ke file (atau mengikuti konvensi folder seperti `research/`), tulis dokumen Markdown dengan nama file deskriptif (`research/<topik>.md`).
- Laporkan ringkasan temuan menggunakan **Format Laporan Akhir**.

## Format Dokumen Riset (Jika Disimpan ke File)

```markdown
# [Judul Riset]

Tanggal riset: [Tanggal]. Konteks: [Repo, versi, atau cakupan yang ditelaah].

## Pertanyaan Riset
[Pertanyaan utama dan kriteria pembanding jika ada.]

## Fakta yang Ditemukan
[Tabel perbandingan atau poin terstruktur dengan rujukan sumber primer di tiap klaim penting.]

## Implikasi untuk Codebase (Opsional)
[Analisis kecocokan terhadap kondisi repo saat ini, dipisahkan dari fakta mentah.]

## Batasan Riset
- [Hal yang tidak diuji, asumsi versi, atau keterbatasan akses sumber.]
```

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user.

```markdown
## Ringkasan
- **Topik riset:** [Pertanyaan atau objek yang diteliti.]
- **Temuan utama:**
  - [Poin temuan kunci beserta rujukan singkatnya.]
- **Catatan / Implikasi:** [Ringkasan pilihan atau dampak yang menonjol, jika relevan.]

## Verifikasi
Sumber primer yang diperiksa (bukan hasil uji implementasi):
- `[path/to/file atau URL resmi]` — [cakupan atau versi yang diperiksa].
*(Catat sumber yang tidak dapat diakses atau hal yang tidak diuji secara empiris.)*

## Status Publikasi
[Disimpan ke `<path>` / Lokal (hanya di respons ini); tidak mengubah kode aplikasi.]

## Langkah Berikutnya
[Keputusan yang bisa diambil, lanjut ke `grill-spec` untuk mematangkan desain, atau `create-issue` untuk menyusun rencana. Tulis “Tidak ada” jika selesai.]
```

## Aturan Penulisan

- Seluruh dokumen dan laporan berbahasa Indonesia; istilah teknis lazim seperti API, dependency, benchmark, dan breaking change boleh dalam bahasa Inggris.
- Jangan menyajikan klaim pemasaran atau dokumentasi sumber seolah-olah hasil pengukuran sendiri.
- Jangan mengarang URL, versi, hasil benchmark, atau isi dokumentasi yang tidak benar-benar dibaca.
- Jangan mengubah kode aplikasi dari skill ini.
