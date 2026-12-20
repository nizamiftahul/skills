---
name: create-issue
description: Susun rencana implementasi fitur atau perbaikan dalam Bahasa Indonesia. Gunakan saat user meminta rencana lokal atau GitHub issue; publikasikan issue hanya jika diminta.
---

# Create Issue

## Tujuan

Ubah permintaan user menjadi rencana yang menjadi kontrak implementasi, baik sebagai dokumen lokal maupun GitHub issue. Rencana harus cukup jelas agar implementor dapat bekerja tanpa mengambil keputusan arsitektur yang belum disepakati.

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta membuat plan, rencana implementasi, tugas pengembangan, atau GitHub issue.

Jangan gunakan untuk diskusi konsep tanpa rencana, implementasi langsung (gunakan `implement-task` jika tersedia), atau review kode (gunakan `review-changes` jika tersedia).

## Prinsip

1. Plan adalah dokumen, bukan kode. Signature, kontrak API, atau potongan pendek boleh dipakai untuk memperjelas; jangan sertakan implementasi lengkap.
2. Pecah pekerjaan menjadi vertical slice yang menghasilkan perilaku utuh dan dapat diuji.
3. Setiap tugas harus punya dependensi eksplisit, cara verifikasi konkret, dan kriteria penerimaan objektif.
4. Tetapkan keputusan teknis penting beserta alasan agar implementor tidak perlu menebak. Cantumkan alternatif hanya jika membantu menjelaskan keputusan.
5. Usahakan tugas selesai dalam satu sesi dan menyentuh sekitar delapan file atau kurang. Untuk tugas yang lebih besar, pecah jika setiap bagian masih menghasilkan perilaku yang dapat diverifikasi.

## Alur Kerja

### 1. Pahami permintaan

Catat hasil yang diinginkan dan batas ruang lingkup. Periksa codebase terlebih dahulu agar tidak menanyakan hal yang bisa dicek sendiri. Jika masih ada ketidakjelasan kritis yang memengaruhi kontrak atau arsitektur, ajukan pertanyaan ringkas secara berkelompok beserta opsi rekomendasi sebelum melanjutkan.

### 2. Eksplorasi codebase

Periksa struktur area terkait, file yang mungkin berubah, pola implementasi yang sudah dipakai, test terkait, dan konvensi penamaan, migrasi, serta konfigurasi. Rujuk file nyata yang ditemukan. Jangan mengarang nama file atau perintah verifikasi.

### 3. Tetapkan keputusan teknis

Untuk pilihan teknis penting, tulis keputusan, alasan, dan alternatif relevan. Jika keputusan bergantung pada informasi yang tidak tersedia, ajukan pertanyaan kepada user sebelum membuat issue.

### 4. Susun tugas

Beri ID berurutan (`T1`, `T2`, ...). Untuk setiap tugas, pastikan:

- menghasilkan perilaku atau hasil yang dapat diverifikasi secara mandiri;
- tidak menggabungkan dua hasil berbeda (judul yang mengandung “dan” perlu ditinjau);
- menyebutkan dependensi; jika tugas mengonsumsi atau menghasilkan antarmuka untuk tugas lain, tulis kontraknya (nama fungsi, endpoint, tipe, atau payload kunci);
- merujuk file terkait dan pola acuan yang ditemukan;
- mencantumkan verifikasi konkret;
- memiliki kriteria penerimaan objektif;
- menggunakan sekitar delapan file atau kurang sebagai panduan, bukan syarat mutlak.

Hindari pemecahan horizontal seperti membuat semua migrasi, lalu semua handler, lalu semua test. Sertakan schema/API/test dalam slice yang sama jika semuanya dibutuhkan untuk memverifikasi satu perilaku.

Jika satu tugas tetap utuh tetapi urutan perubahan, koordinasi dependensi, atau verifikasinya tidak jelas dari ringkasan, **susun rencana detail saat menulis draft**. Cantumkan langkah berurutan, dependensi, bagian kode dan kontrak yang berubah, keputusan teknis yang relevan, serta cara memverifikasi tiap langkah dengan hasil yang diharapkan. Jangan jadikan panjang deskripsi atau jumlah file sebagai pemicu tunggal. Untuk tugas sederhana, ringkasan tugas dan verifikasinya cukup.

Letakkan detail di bawah tugas terkait (boleh dilipat dengan `<details>` pada GitHub). Bila memakai dokumen terpisah, tampilkan isinya saat meminta persetujuan draft dan pastikan tautannya dapat dibuka implementor saat issue diterbitkan; jika belum bisa diakses, masukkan detailnya langsung ke body issue. Ruang lingkup dan kriteria penerimaan tetap di issue. Rencana detail menjabarkan cara kerja, bukan menambah scope atau menyerahkan keputusan desain kepada implementor.

Periksa bahwa setiap ID dependensi ada, tidak ada siklus, dan urutan tugas dapat dijalankan. Perbaiki dependensi yang tidak valid sebelum plan diselesaikan.

### 5. Tinjau kriteria penerimaan

Kriteria harus dapat dicek, misalnya status respons dan perubahan data untuk kondisi tertentu, atau test spesifik yang lulus. Hindari kriteria samar seperti “fitur berjalan dengan baik” atau “kode rapi”.

Untuk setiap langkah verifikasi, cantumkan kondisi lulus yang dapat diamati, termasuk kasus gagal atau edge case yang penting. Jika lingkungan belum tersedia, jelaskan langkah konkret yang dapat dijalankan implementor dan prasyaratnya; jangan mengarang perintah atau output. Jika cara verifikasi belum diketahui, tandai sebagai pertanyaan terbuka yang perlu diselesaikan sebelum issue siap diimplementasikan.

### 6. Tinjau keseluruhan plan

Lakukan pemeriksaan akhir sebelum menampilkan plan:

1. **Cakupan permintaan:** setiap kebutuhan user terpetakan ke tugas `T[n]` atau tercatat di bagian “Tidak Termasuk”. Untuk hasil lintas tugas, kaitkan kriteria penerimaan keseluruhan ke ID tugas yang relevan dan sebutkan cara membuktikannya.
2. **Konsistensi lintas tugas:** istilah, nama fungsi/endpoint, tipe data, dan kontrak interface antar tugas cocok dan sesuai codebase.
3. **Tanpa placeholder samar:** ganti frasa seperti “tangani edge case” atau “tambahkan validasi secukupnya” dengan kondisi spesifik.
4. **Mode kegagalan dan invarian:** identifikasi kondisi gagal atau invarian penting yang mudah lolos dari happy path (sesuaikan dengan kompleksitas, misalnya 3 sampai 5 untuk fitur non-trivial dan boleh lebih sedikit untuk perubahan sederhana — seperti transisi status ilegal, input kosong/duplikat, idempotensi, atau race condition) dan pastikan masing-masing tercakup pada test tugas terkait.
5. **Siap diserahkan:** plan memuat tujuan, ruang lingkup, keputusan teknis final, pertanyaan terbuka, tugas vertical slice dengan dependensi dan verifikasi terukur, kriteria objektif, risiko, serta tindak lanjut jika ada. Tugas kompleks sudah punya rencana detail yang dapat diakses. Jika keputusan desain penting belum jelas, selesaikan dengan user sebelum menyatakan tugas siap dikerjakan. Tulis dalam Bahasa Indonesia tanpa implementasi lengkap.

### 7. Serahkan rencana atau minta persetujuan publikasi

Jika user hanya meminta rencana, tampilkan rencana (atau simpan ke file Markdown jika diminta), lalu serahkan dengan **Format Laporan Akhir**. Jangan membuat GitHub issue.

Jika user meminta dibuatkan issue, tetapkan `ISSUE_REPO` dalam format `host/owner/repo` dari referensi user atau konteks yang jelas. Tanyakan jika repo tujuan ambigu. Tampilkan repo tujuan dan draft final (judul, body, ruang lingkup, isi tugas, keputusan teknis, serta pertanyaan terbuka), lalu tunggu persetujuan atas keduanya. Jika user telah menyetujui draft dan repo yang sama atau meminta publikasi tanpa pratinjau, tidak perlu persetujuan ulang; repo tujuan tetap harus dipastikan.

### 8. Buat issue

Gunakan GitHub CLI (`gh`) jika tersedia. Buat file sementara yang unik dan catat path yang dicetak:

```bash
mktemp /tmp/issue-body.XXXXXX
```

Isi file di path tersebut dengan body draft final yang telah disetujui, atau draft final jika user meminta publikasi tanpa pratinjau. Pastikan file berisi teks selain spasi atau baris kosong. Pada panggilan Bash untuk publikasi, isi `BODY_FILE` dengan path persis yang dicatat dan tetapkan kembali `ISSUE_REPO` yang sama jika memakai shell baru:

```bash
BODY_FILE='<path-yang-dicetak-mktemp>'
grep -q '[^[:space:]]' "$BODY_FILE" &&
gh issue create \
  --repo "$ISSUE_REPO" \
  --title "<judul singkat berbahasa Indonesia, diawali kata kerja>" \
  --body-file "$BODY_FILE"
rm -f "$BODY_FILE"
```

Jika jenis pekerjaan dan konvensi repo jelas, periksa label yang tersedia dengan `gh label list --repo "$ISSUE_REPO"`, lalu tambahkan `--label "<label-yang-sesuai>"` saat membuat issue. Jika tidak ada label yang cocok atau kategorinya tidak jelas, buat tanpa label. Jika `gh` atau akses repository tidak tersedia, sampaikan kendalanya dan berikan body issue siap salin; jangan mengklaim issue sudah dibuat. Setelah berhasil, berikan URL issue kepada user.

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user, termasuk saat meminta persetujuan. Tampilkan judul dan draft jika perlu ditinjau, atau tautkan file Markdown yang sudah disimpan. Format di bawah bukan pengganti isi rencana atau body issue.

```markdown
## Ringkasan
- **Tujuan:** [Ringkasan hasil akhir yang direncanakan.]
- **Sumber permintaan:** [Ringkasan permintaan atau tautan/path acuan.]
- **Lokasi rencana/draft:** [Path file Markdown, draft di respons ini, atau URL issue.]

## Verifikasi
Belum dijalankan (baru direncanakan):
- `T[n]`: `[perintah atau langkah]` — lulus jika [kondisi yang dapat diamati].
*(Pemeriksaan draft bukan hasil uji implementasi.)*

## Status Publikasi
[Lokal (tidak dipublikasikan) / Menunggu persetujuan: repo tujuan / Dipublikasikan: URL issue / Gagal: aksi dan kendala.]

## Langkah Berikutnya
[Implementasi, persetujuan, atau keputusan yang dibutuhkan. Tulis “Tidak ada” jika selesai.]
```

## Format Rencana dan Body Issue

```markdown
## Konteks
Penjelasan singkat latar belakang dan masalah yang ingin diselesaikan.

## Tujuan
Hasil akhir yang diharapkan dalam 1 sampai 3 kalimat.

## Ruang Lingkup

### Termasuk
- ...

### Tidak Termasuk
- [Batas pekerjaan yang sengaja tidak dikerjakan dalam issue ini.]

## Keputusan Teknis
Keputusan berikut sudah final. Implementor tidak boleh mengubahnya tanpa konfirmasi.

- **[Topik]**: [Keputusan]. *Alasan:* [alasan singkat].

## Pertanyaan Terbuka
Tidak ada.

## Rencana Implementasi

Verifikasi semua dependensi sebelum memulai tugas yang membutuhkannya. Jika suatu tugas terblokir, lanjutkan tugas independen yang aman.
**Urutan eksekusi:** `T1` → `T2` → `T3` *(opsional; sertakan jika terdapat lebih dari 2 tugas agar alur dependensi terlihat sekilas).*

### T1: [Judul tugas, kata kerja di depan]
- **Deskripsi:** [Apa yang dikerjakan dan hasil yang diharapkan].
- **Dependensi:** Tidak ada / T[n].
- **Kontrak antarmuka:** [Wajib jika tugas mengonsumsi atau menghasilkan antarmuka untuk tugas lain: sebutkan bagian yang dipakai atau disediakan dan ID tugas terkait. Lewati jika dependensi hanya menentukan urutan kerja.]
- **File terkait:**
  - `path/to/file` (ubah/tambah)
- **Pola acuan:** [Contoh file nyata di codebase yang harus diikuti].
- **Verifikasi:** `[perintah test atau langkah pengecekan]`; lulus jika [hasil yang dapat diamati].
- **Rencana detail:** [Untuk tugas kompleks: langkah berurutan, keputusan teknis, dependensi, dan verifikasi per langkah; isi di bawah tugas atau tautkan dokumen yang dapat diakses. Hapus bagian ini untuk tugas sederhana.]
- **Kriteria penerimaan:**
  - [ ] [Kriteria objektif].
  - [ ] [Kriteria objektif].

### T2: [Judul tugas]
...

## Kriteria Penerimaan Keseluruhan
- [ ] `T1` + `T2`: [Hasil lintas tugas yang dapat diamati]. Verifikasi: [perintah atau langkah]; lulus jika [hasil yang diharapkan].
- [ ] [Pemeriksaan tingkat proyek yang benar-benar diperlukan, jika ada]; lulus jika [hasil yang diharapkan].

## Mode Kegagalan & Invarian (Fokus Uji)
- [Kondisi gagal atau invarian kritis, misalnya transisi status ilegal / duplikasi / input kosong] → diuji di `T[n]`.

## Risiko dan Catatan untuk Implementor
- [Risiko nyata dan cara menghindarinya].

## Tindak Lanjut
- [Pekerjaan lanjutan yang konkret, terpisah dari issue ini. Tautkan issue terkait jika sudah ada.]
```

Hilangkan “Kriteria Penerimaan Keseluruhan” jika semua hasil sudah tercakup dan tidak ada pemeriksaan tingkat proyek tambahan. Hilangkan “Tindak Lanjut” jika tidak ada pekerjaan lanjutan; bagian ini tidak perlu mengulang “Tidak Termasuk”. Untuk “Pertanyaan Terbuka”, biarkan berisi “Tidak ada.” atau hilangkan jika seluruh pertanyaan sudah terjawab pada versi final. Jika repository mewajibkan template issue, ikuti template tersebut sambil mempertahankan informasi yang relevan.

## Aturan Penulisan

- Seluruh isi issue berbahasa Indonesia; istilah teknis lazim seperti endpoint, handler, migration, test, dan schema boleh dalam bahasa Inggris.
- Judul issue singkat, diawali kata kerja, misalnya “Tambah endpoint pembatalan order”.
- Gunakan ID tugas secara konsisten di seluruh issue.
- Jangan menulis tugas yang hanya mengatakan “implementasikan fitur”.
- Jangan mengklaim verifikasi telah dijalankan jika hanya merencanakannya.

## Contoh Kriteria Tugas

### T1: Batalkan order berstatus menunggu pembayaran
- **Deskripsi:** Tambahkan `POST /orders/{id}/cancel`. Endpoint hanya mengizinkan pembatalan ketika status order `PENDING`; status lain menghasilkan `409 Conflict` dengan kode `ORDER_NOT_CANCELLABLE`.
- **Dependensi:** Tidak ada.
- **File terkait:** File handler, service, dan test order yang ditemukan di repository.
- **Pola acuan:** Ikuti endpoint konfirmasi order yang sudah ada.
- **Verifikasi:** Kirim permintaan pembatalan untuk satu order `PENDING` dan satu order `SHIPPED`. Periksa respons dan baca ulang status kedua order.
- **Kriteria penerimaan:**
  - [ ] Order `PENDING` berubah menjadi `CANCELLED` dan endpoint mengembalikan `200`.
  - [ ] Order `SHIPPED` tetap `SHIPPED` dan endpoint mengembalikan `409` dengan kode `ORDER_NOT_CANCELLABLE`.

**Contoh kriteria lintas tugas:** Jika `T2` menampilkan status order di halaman detail, `T1` + `T2` lulus jika halaman menunjukkan `CANCELLED` setelah order `PENDING` dibatalkan lewat API dan halaman dimuat ulang. Ini berbeda dari uji `T1` yang hanya memeriksa respons API dan data.
