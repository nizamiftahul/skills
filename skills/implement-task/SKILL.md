---
name: implement-task
description: Kerjakan dan verifikasi perubahan kode dari rencana Markdown atau dokumen lain, instruksi langsung, GitHub issue, atau feedback pull request. Gunakan untuk melaksanakan tugas, bukan menyusun rencana atau menilai PR.
---

# Implement Task

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta mengimplementasikan rencana Markdown atau dokumen lain, instruksi langsung, GitHub issue, atau memperbaiki feedback review (lokal maupun pull request).

Jangan gunakan untuk menyusun rencana tanpa implementasi (gunakan `create-issue` jika tersedia) atau meninjau diff/PR tanpa mengubah kode (gunakan `review-changes` jika tersedia).

## Prinsip

1. **Scope minimal:** buat perubahan sekecil mungkin yang memenuhi kriteria; pertahankan kontrak dan keputusan final yang sudah disepakati kecuali user menyetujui perubahan.
2. **Lindungi perubahan lokal:** jaga agar perubahan lokal user di luar tugas tetap utuh dan terpisah dari hasil kerja.
3. **Bukti verifikasi nyata:** jalankan pemeriksaan langsung pada snapshot setelah edit terakhir sebelum melaporkan hasil lulus; nyatakan jujur bila ada check yang gagal atau belum dijalankan.
4. **Publikasi hanya jika diminta:** serahkan hasil lokal secara default; lakukan push, pembuatan/perubahan PR (judul, body, label, status), merge, force-push, atau balasan GitHub hanya atas instruksi eksplisit user.

## Alur Kerja

### 1. Pahami tugas
- Pilih bagian **Sumber Tugas** yang sesuai dan baca seluruh konteksnya.
- Periksa instruksi repository (`AGENTS.md`, `CONTRIBUTING.md`), status Git, dan pola kode/test yang relevan.
- Petakan hasil yang diminta, ruang lingkup, kriteria selesai, urutan dependensi, serta **Kontrak antarmuka** dan **Mode Kegagalan & Invarian** jika tercantum pada rencana. Tidak perlu memberi ID baru jika sumber tidak memakai ID.
- Catat apa saja yang diminta user untuk dipublikasikan (atau pastikan lokal saja).
- Putuskan detail internal (seperti penamaan helper atau struktur lokal) mengikuti pola repo; minta klarifikasi jika target, ruang lingkup, dependensi, kontrak publik, atau skema data belum jelas. Minta persetujuan sebelum operasi destruktif.

### 2. Isolasi perubahan
- Ikuti aturan branch dan commit repository.
- Lindungi perubahan lokal user; berhenti jika perubahan tugas tidak bisa diisolasi dengan aman.
- Catat keadaan awal (`base`, `HEAD`, status working tree) yang akan dipakai untuk memeriksa diff akhir.
- Saat melanjutkan sesi, cek `git log` dan pekerjaan yang sudah terverifikasi agar tidak mengulang tugas.

### 3. Kerjakan dan cek tiap unit
- Jika sumber mencantumkan dependensi, pastikan semua ID ada dan tidak membentuk siklus. Selesaikan dependensi lebih dulu.
- Jika satu tugas terblokir: laporkan ID/judul tugas, kendala, bukti dari kode jika ada, dan klarifikasi yang dibutuhkan. Tahan tugas tersebut beserta tugas yang bergantung padanya; lanjutkan tugas independen jika aman.
- Jika kendala berlaku untuk seluruh target atau ruang lingkup, tunggu klarifikasi sebelum mengubah kode.
- Untuk bug atau jalur gagal, reproduksi kegagalan lebih dulu lewat test atau pengecekan relevan sebelum memperbaiki (*red → green*).
- Pastikan **Kontrak antarmuka** dan **Mode Kegagalan & Invarian** yang relevan dari rencana ikut teruji.
- Perbaiki akar penyebab tanpa melemahkan test atau linter; jika 2–3 kali percobaan pada masalah yang sama gagal atau akar masalah tetap tidak jelas, hentikan perubahan dan laporkan sebagai blocker beserta bukti gagalnya. Catat perintah, hasil aktual, dan kriteria yang benar-benar terpenuhi.
- Jika membuat commit, pisahkan per unit logis dan cantumkan ID tugas atau referensi temuan bila ada.

### 4. Verifikasi keadaan akhir
- Jalankan pemeriksaan relevan sesuai sumber tugas dan repository; ulangi pemeriksaan terdampak setelah edit terakhir, rebase, atau merge.
- Tinjau `git status` dan diff aktual, termasuk perubahan lokal yang belum di-commit; pastikan bersih dari kode debug sementara, rahasia, dan perubahan di luar scope.
- Catat setiap check yang gagal atau belum dijalankan beserta alasannya.
- Jika user meminta push atau PR, jalankan checklist pra-push di [`references/github.md`](references/github.md).

### 5. Publikasikan sesuai permintaan
- Jika user tidak meminta push, PR, atau balasan GitHub, cukup serahkan hasil lokal.
- Jika user meminta aksi GitHub (push, PR, atau balasan review), baca [`references/github.md`](references/github.md), periksa repo serta izin, dan laporkan blocker bila aksi gagal.

### 6. Laporkan hasil
- Gunakan **Format Laporan Akhir**, termasuk jika pekerjaan terblokir.
- Pertahankan ID tugas atau referensi temuan dari sumber; jika tidak ada, sebutkan judul atau kriterianya.
- Serahkan pemilihan model dan keputusan memulai review sepenuhnya kepada user.

## Sumber Tugas

### File, dokumen lain, atau instruksi langsung
Baca sumber yang dirujuk, termasuk kriteria penerimaan, file terkait, dan mode kegagalan jika ada. Jika tidak ada format tugas formal, gunakan hasil yang diminta sebagai kriteria yang dapat diperiksa. Tidak perlu `gh` untuk pekerjaan lokal. Jika user meminta PR dari tugas lokal, baca **Format Body PR** dan protokol publikasi di [`references/github.md`](references/github.md) tanpa menambahkan tautan issue yang tidak ada.

### Feedback review (lokal atau PR)
1. Kelompokkan setiap temuan menjadi **valid**, **opsional**, **perlu klarifikasi**, atau **ditolak**.
2. Uji setiap temuan terhadap kode dan kontrak yang ada sebelum mengubah kode.
3. Kerjakan temuan wajib yang valid mulai dari dampak terbesar (Blocker → Mayor) beserta verifikasi yang diminta pada tiap temuan; lewati temuan opsional (Minor/Nit) kecuali user meminta ikut dikerjakan.
4. Klarifikasi feedback yang ambigu atau bertentangan sebelum mengubah bagian terdampak.
5. Catat alasan teknis bila ada temuan yang ditolak atau ditunda.
6. Jika feedback berasal dari **GitHub pull request** (atau user meminta push/balasan thread PR), baca juga bagian *Feedback Pull Request* di [`references/github.md`](references/github.md).

### GitHub issue atau publikasi GitHub
Baca [`references/github.md`](references/github.md) untuk perintah `gh`, verifikasi SHA, protokol push/PR, balasan thread, dan **Format Body PR**.

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user, bukan untuk body PR.

```markdown
## Ringkasan
- **Sumber tugas:** [Tautan, path, atau ringkasan instruksi.]
- **Perubahan utama:** [Ringkasan perubahan dan keputusan penting.]
- **Cakupan:** [Nama base branch tujuan, branch kerja (dan path worktree jika berbeda), SHA merge-base dan head, serta perubahan belum di-commit yang termasuk dalam hasil atau “Tidak ada”.]
- **Status kriteria:**
  - `[ID/judul tugas atau kriteria]`: **Terpenuhi / Tidak terpenuhi / Belum diperiksa** — [catatan singkat].

## Verifikasi
- `[perintah atau langkah]` (`T[n]` jika ada) — **Lulus / Gagal / Belum dijalankan**: [hasil pada snapshot akhir atau alasan].

## Status Publikasi
[Tulis “Lokal (tidak dipublikasikan).” jika tidak ada aksi publikasi yang diminta. Jika ada aksi publikasi atau pekerjaan berasal dari feedback PR, laporkan per aksi secara terpisah:]
- **Push:** [Dipublikasikan: commit `<SHA>` ke `<remote>/<branch>` / Tidak dilakukan (tidak diminta) / Gagal: kendala / Ditahan: alasan.]
- **PR:** [Dipublikasikan: URL PR / Tidak diubah (tidak diminta) / Gagal: kendala / Ditahan: alasan.]
- **Balasan review:** [Dipublikasikan: jumlah atau ringkasan thread yang dibalas / Tidak dilakukan (tidak diminta) / Gagal: kendala / Ditahan: alasan. Hilangkan baris ini jika sumber tugas bukan feedback PR.]

## Langkah Berikutnya
[Review yang disarankan atau tindakan untuk mengatasi blocker. Tulis “Tidak ada” jika selesai.]
```
