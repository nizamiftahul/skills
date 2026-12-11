---
name: review-pr
description: Meninjau pull request GitHub berbahasa Indonesia terhadap issue terkait dan standar kode, lalu mengirim hasil review berbahasa Indonesia yang konstruktif. Gunakan ketika user meminta review, cek, atau feedback atas sebuah PR.
---

# Review PR

## Tujuan

Pastikan PR memenuhi issue terkait, aman, benar, dan mudah dipelihara. Sampaikan temuan secara jelas, spesifik, dan sopan agar membantu penulis memperbaiki kode dan memahami alasannya.

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta review, pengecekan, atau feedback atas pull request.

## Prinsip Utama

1. Issue adalah acuan utama. Periksa kriteria penerimaan, bukan selera pribadi.
2. Setiap temuan menyebut lokasi, alasan/dampak, dan saran perbaikan yang konkret.
3. Jelaskan alasan, bukan hanya instruksi perubahan.
4. Bedakan tingkat keparahan dan jangan menambahkan temuan demi mengisi daftar.
5. Kritik kode, bukan orangnya. Gunakan bahasa netral.
6. Batasi cakupan review pada PR yang sangat besar; nyatakan bagian yang belum ditinjau.

## Alur Kerja

### 1. Ambil konteks PR

```bash
gh pr view <nomor> --json number,title,body,author,headRefName,baseRefName,headRefOid,additions,deletions,changedFiles,closingIssuesReferences,statusCheckRollup
gh pr diff <nomor>
```

Catat jumlah perubahan (`additions` + `deletions`), issue yang ditutup, status CI, dan `headRefOid` untuk komentar inline.

Jika ada issue tertaut, baca issue beserta komentar terbarunya:

```bash
gh issue view <nomor-issue> --json title,body,comments
```

Jika PR tidak menautkan issue, lanjutkan berdasarkan konteks PR dan beri tahu user bahwa issue acuan tidak ditemukan.

### 2. Nilai ukuran PR

- Jika perubahan lebih dari sekitar 400 baris, sarankan pemecahan. Tinjau bagian paling kritis dan nyatakan dengan jelas bahwa review belum mencakup seluruh perubahan.
- Jika PR menyentuh banyak modul tanpa hubungan yang jelas, catat sebagai pertanyaan atau saran pemecahan. Jangan berhenti meninjau bagian yang masih dapat dinilai.
- Sebutkan ukuran PR di ringkasan.

### 3. Periksa kesesuaian dengan issue

Periksa apakah setiap tugas dan kriteria penerimaan telah dipenuhi, keputusan teknis dipatuhi, perubahan tetap dalam scope, dan perbedaan dari rencana memiliki alasan yang dapat diterima. Perbedaan yang memengaruhi perilaku atau acceptance criteria dapat menjadi temuan.

### 4. Periksa kualitas perubahan

Pilih pemeriksaan yang relevan untuk kode yang berubah; lewati aspek yang tidak berlaku.

**Kebenaran:** logika dan edge case; penanganan error; race condition; kompatibilitas migrasi dengan data yang ada.

**Keamanan:** validasi input di batas sistem; otorisasi; kebocoran data sensitif; query terparameterisasi; secret yang ter-commit.

**Performa:** query N+1; operasi blocking pada jalur sensitif; alokasi berlebihan pada loop panas.

**Pemeliharaan:** penamaan dan pola codebase; duplikasi; batas modul; tanggung jawab fungsi.

**Test:** menguji perilaku; mencakup jalur gagal yang relevan; tidak rapuh terhadap urutan atau kondisi eksternal; tidak dilemahkan atau di-skip tanpa alasan.

**Dokumentasi:** dokumentasi perilaku publik bila diperlukan; komentar menjelaskan alasan, bukan mengulang kode.

Gunakan instruksi dan konvensi repository. Jangan menjalankan pemeriksaan yang berpotensi mengubah data atau lingkungan tanpa alasan yang jelas.

### 5. Periksa CI

Periksa `statusCheckRollup`. Catat check yang gagal sebagai Blocker kecuali ada bukti kuat penyebabnya tidak terkait perubahan (misalnya layanan eksternal sedang down). Jelaskan dasar penilaiannya. Bedakan check gagal dari check yang masih berjalan atau tidak tersedia.

### 6. Klasifikasikan temuan

| Label | Arti | Dampak pada keputusan |
|---|---|---|
| 🔴 **Blocker** | Bug, celah keamanan, atau kriteria penerimaan yang tidak terpenuhi. Harus diperbaiki sebelum merge. | Request changes |
| 🟠 **Mayor** | Dampak signifikan pada maintainability, performa, atau kejelasan. | Request changes jika signifikan; selain itu Comment |
| 🟡 **Minor** | Perbaikan kecil yang boleh ditunda. | Tidak memblokir |
| 💭 **Nit** | Saran opsional atau gaya. | Tidak memblokir |

Aturan keputusan:

- Ada Blocker: **Request changes**.
- Kriteria penerimaan belum terpenuhi: minimal **Request changes**.
- Tidak ada Blocker tetapi ada Mayor signifikan: **Request changes** atau **Comment**, sesuai dampaknya dan jelaskan alasannya.
- Hanya Minor/Nit atau tidak ada temuan: **Approve** atau **Comment**, sesuai hasil review.

### 7. Tulis dan kirim review

Tulis body review ke file sementara. Untuk komentar inline, gunakan `headRefOid` yang dicatat di langkah 1, lokasi diff yang valid, dan format GitHub API:

```bash
gh api repos/{owner}/{repo}/pulls/<nomor>/comments \
  -f body="<komentar berbahasa Indonesia>" \
  -f commit_id="<headRefOid>" \
  -f path="<path/file>" \
  -F line=<nomor-baris> \
  -f side="RIGHT"
```

Kirim keputusan utama dengan salah satu perintah berikut:

```bash
# Request changes
gh pr review <nomor> --request-changes --body-file /tmp/review.md

# Approve
gh pr review <nomor> --approve --body-file /tmp/review.md

# Comment
gh pr review <nomor> --comment --body-file /tmp/review.md
```

Jangan kirim review formal sebelum pemeriksaan selesai. Jika akun aktif adalah pembuat PR, GitHub tidak mengizinkan approve/request changes dari akun itu. Periksa:

```bash
gh pr view <nomor> --json author -q .author.login
gh api user -q .login
```

Jika login sama dengan author, gunakan `--comment`, tetap tulis keputusan yang dimaksud pada body, dan jelaskan bahwa reviewer lain harus memberikan keputusan formal. Jangan mengklaim telah mengirim keputusan formal.

### 8. Laporkan kepada user

Ringkas keputusan, jumlah temuan per tingkat, temuan Blocker terpenting, cakupan yang belum ditinjau, dan URL PR.

## Format Body Review

```markdown
## Ringkasan
[2 sampai 4 kalimat: kesesuaian PR dengan issue, ukuran PR, dan kesiapan merge.]

## Kesesuaian dengan Issue
- [x] T1: [kriteria] terpenuhi.
- [ ] T2: [kriteria] belum terpenuhi. *Alasan:* [penjelasan spesifik].

## Temuan

### 🔴 Blocker
- **`path/to/file:42`**: [Masalah dan dampaknya].
  *Saran:* [Perbaikan konkret].

### 🟠 Mayor
- **`path/to/file:87`**: [Masalah dan dampaknya].
  *Saran:* [Perbaikan konkret].

### 🟡 Minor
- **`path/to/file:15`**: [Masalah/saran].

### 💭 Nit
- [Saran opsional].

## Hal yang Sudah Baik
- [Satu atau dua hal spesifik yang sudah dikerjakan dengan baik.]

## Keputusan
**[Request changes / Approve / Comment]**. [Alasan singkat.]
```

Jika kategori kosong, tulis “Tidak ada” atau hilangkan bagiannya. Jika tidak ada temuan, katakan dengan jelas.

## Aturan Penulisan

- Seluruh review berbahasa Indonesia yang sopan dan konstruktif.
- Gunakan “sebaiknya”, “perlu dipertimbangkan”, dan “bisa dipertimbangkan” untuk saran. Gunakan “harus” hanya untuk Blocker.
- Sebutkan file dan baris jika tersedia. Setiap temuan menjelaskan dampak dan saran; untuk pertanyaan yang belum pasti, ajukan pertanyaan alih-alih menyatakan kesalahan.
- Jangan menyetujui PR dengan Blocker meskipun user sedang terburu-buru.
- Jangan mengarang hasil CI, verifikasi, lokasi baris, atau kriteria yang belum diperiksa.

## Contoh Komentar

Kurang baik:

> Salah. Ganti.

Baik:

> **Mayor.** Pemanggilan `FindByID` di dalam loop membuat satu query terpisah untuk setiap item. Jika ada 500 item, ini dapat menghasilkan 500 round-trip ke database. Sebaiknya ambil semua ID sekaligus dengan `FindByIDs`, lalu petakan hasilnya.
