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

Tetapkan `PR_HOST`, `PR_REPO` (`owner/repo`), dan `PR_NUMBER` dari URL atau referensi yang diberikan user. Jika hanya ada nomor, pastikan repo tujuan dari konteks; tanyakan jika ambigu. Pakai tuple yang sama untuk semua pembacaan, pengecekan ulang, dan pengiriman review. Repo tujuan adalah tempat PR dibuka, bukan fork sumber atau repo checkout lokal.

```bash
gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json url,number,title,body,author,headRefName,baseRefName,headRefOid,additions,deletions,changedFiles,closingIssuesReferences,statusCheckRollup,reviews,comments
gh pr diff "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO"
```

Cocokkan `url` yang dikembalikan dengan target. Catat jumlah perubahan (`additions` + `deletions`), issue yang ditutup, status CI, dan `headRefOid` untuk mengikat review ke commit tersebut. Untuk re-review, baca `reviews`, `comments`, dan seluruh halaman komentar inline sebelum menyimpulkan temuan Blocker/Mayor sebelumnya sudah ditangani:

```bash
gh api --hostname "$PR_HOST" --paginate "repos/$PR_REPO/pulls/$PR_NUMBER/comments"
```

Jika komentar inline tidak bisa diambil, laporkan batasannya; jangan menganggap temuan lama sudah selesai. Jika ada issue tertaut, ambil `ISSUE_URL` dari tautan issue itu sendiri agar issue lintas repo tidak tertukar, lalu baca beserta komentarnya:

```bash
gh issue view "$ISSUE_URL" --json title,body,comments
```

Jika PR tidak menautkan issue, lanjutkan berdasarkan konteks PR dan beri tahu user bahwa issue acuan tidak ditemukan.

### 2. Nilai ukuran PR

- Jika perubahan lebih dari sekitar 400 baris, sarankan pemecahan. Tinjau bagian paling kritis dan nyatakan dengan jelas bahwa review belum mencakup seluruh perubahan.
- Jika PR menyentuh banyak modul tanpa hubungan yang jelas, catat sebagai pertanyaan atau saran pemecahan. Jangan berhenti meninjau bagian yang masih dapat dinilai.
- Sebutkan ukuran PR di ringkasan.

Angka 400 baris adalah panduan untuk menilai cakupan, bukan aturan otomatis bahwa PR tidak aman. Bedakan bagian yang sudah dan belum diperiksa.

### 3. Periksa kesesuaian dengan issue

Periksa apakah setiap tugas dan kriteria penerimaan telah dipenuhi, keputusan teknis dipatuhi, perubahan tetap dalam scope, dan perbedaan dari rencana memiliki alasan yang dapat diterima. Perbedaan yang memengaruhi perilaku atau acceptance criteria dapat menjadi temuan.

Lakukan dua lintasan secara eksplisit: (1) **Sumbu Spesifikasi (Kesesuaian Issue)** dan (2) **Sumbu Kualitas & Standar Kode**. Laporkan status masing-masing sumbu secara terpisah pada ringkasan agar kode rapi yang melenceng dari spec tidak tersamarkan (dan sebaliknya). Catat kriteria yang belum diperiksa sebagai belum diketahui, bukan terpenuhi atau gagal, lalu gabungkan temuan duplikat antar lintasan. Review independen boleh digunakan untuk perubahan berisiko tinggi jika tersedia dan diizinkan; tetap lakukan kedua lintasan sendiri jika tidak.

### 4. Periksa kualitas perubahan

Pilih pemeriksaan yang relevan untuk kode yang berubah; lewati aspek yang tidak berlaku.

**Kebenaran:** logika dan edge case; penanganan error; race condition; kompatibilitas migrasi dengan data yang ada.

**Keamanan:** validasi input di batas sistem; otorisasi; kebocoran data sensitif; query terparameterisasi; secret yang ter-commit.

**Performa:** query N+1; operasi blocking pada jalur sensitif; alokasi berlebihan pada loop panas.

**Pemeliharaan:** penamaan dan pola codebase; duplikasi; batas modul; tanggung jawab fungsi.

**Test:** menguji perilaku; mencakup jalur gagal yang relevan; tidak rapuh terhadap urutan atau kondisi eksternal; tidak dilemahkan atau di-skip tanpa alasan.

**Dokumentasi:** dokumentasi perilaku publik bila diperlukan; komentar menjelaskan alasan, bukan mengulang kode.

Gunakan instruksi dan konvensi terdokumentasi repository (`AGENTS.md`, `CONTRIBUTING.md`, style guide) sebagai acuan tertinggi; aturan repo selalu mengalahkan preferensi umum. Lewati persoalan gaya/format yang sudah ditegakkan oleh linter, formatter, atau typechecker agar review tetap fokus. Bedakan pelanggaran aturan keras dari saran penilaian (*judgement call*). Jangan menjalankan pemeriksaan yang berpotensi mengubah data atau lingkungan tanpa alasan yang jelas.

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

- Nilai tingkat keparahan berdasarkan **dampak nyata bagi pengguna atau sistem**, bukan semata-mata tertulis atau tidaknya kasus tersebut di issue; diamnya issue bukan izin untuk bug, crash, atau celah keamanan.
- Ada Blocker: **Request changes**.
- Kriteria penerimaan belum terpenuhi: minimal **Request changes**.
- Tidak ada Blocker tetapi ada Mayor signifikan: **Request changes** atau **Comment**, sesuai dampaknya dan jelaskan alasannya.
- Review parsial tanpa Blocker atau Mayor signifikan: **Comment**, sebutkan bagian yang belum diperiksa. Review parsial tetap dapat menghasilkan **Request changes** untuk temuan yang sudah terbukti.
- Hanya Minor/Nit atau tidak ada temuan, dan cakupan review memadai: **Approve** atau **Comment**, sesuai hasil review.

### 7. Tulis dan kirim review

Sebelum mengirim review, periksa kembali `headRefOid` pada target PR yang sama. Jika berubah sejak diff ditinjau, tinjau perubahan baru dan perbarui temuan, lokasi, serta SHA; jika tidak dapat menyelesaikannya, laporkan bahwa review belum selesai dan jangan kirim keputusan menyeluruh. Pengecekan ini mengurangi risiko perubahan bersamaan, tetapi tidak mengunci head PR.

Kirim ringkasan review, keputusan utama, dan seluruh komentar inline secara atomik dalam satu panggilan GitHub API agar terikat pada satu `commit_id` dan tidak memecah notifikasi. Tulis payload JSON ke file sementara yang unik:

```bash
REVIEW_JSON=$(mktemp "/tmp/review-${PR_NUMBER}-XXXXXX.json")
```

Contoh struktur payload:

```json
{
  "commit_id": "<headRefOid-yang-ditinjau>",
  "event": "APPROVE | REQUEST_CHANGES | COMMENT",
  "body": "<body review berbahasa Indonesia>",
  "comments": [
    {
      "path": "path/to/file",
      "line": 42,
      "side": "RIGHT",
      "body": "<komentar inline berbahasa Indonesia>"
    }
  ]
}
```

Jika tidak ada komentar inline, hilangkan field `comments` (atau kirim array kosong). Kirim dengan:

```bash
gh api --hostname "$PR_HOST" "repos/$PR_REPO/pulls/$PR_NUMBER/reviews" --input "$REVIEW_JSON"
```

Periksa respons API dan SHA head setelah pengiriman. Jika head berubah, jelaskan bahwa review berlaku untuk commit yang ditinjau dan tinjau perubahan baru sebelum keputusan untuk head terbaru. Jika API menolak review (misalnya lokasi baris di luar hunk diff), perbaiki lokasi atau pindahkan catatan ke body review, dan jangan mengklaim keputusan terkirim sebelum API sukses.

Jangan kirim review formal sebelum pemeriksaan selesai. Jika akun aktif adalah pembuat PR, GitHub tidak mengizinkan approve/request changes dari akun itu. Periksa:

```bash
gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json author -q .author.login
gh api --hostname "$PR_HOST" user -q .login
```

Jika login sama dengan author, gunakan event `COMMENT`, tetap tulis keputusan yang dimaksud pada body, dan jelaskan bahwa reviewer lain harus memberikan keputusan formal. Jangan mengklaim telah mengirim keputusan formal.

### 8. Laporkan kepada user

Ringkas keputusan, jumlah temuan per tingkat, temuan Blocker terpenting, cakupan yang belum ditinjau, dan URL PR.

## Format Body Review

```markdown
## Ringkasan
[2 sampai 4 kalimat: kesesuaian PR dengan issue, ukuran PR, dan kesiapan merge.]
- **Sumbu Spesifikasi (Issue):** [Lulus / Perlu Perbaikan / Belum Ditinjau / Tidak Ada Issue]
- **Sumbu Kualitas & Standar:** [Lulus / Perlu Perbaikan / Belum Ditinjau]
- **Cakupan:** [Bagian yang sudah dan belum ditinjau, jika parsial.]

## Kesesuaian dengan Issue
- [x] T1: [kriteria] terpenuhi.
- [ ] T2: [kriteria] tidak terpenuhi. *Alasan:* [penjelasan spesifik].
- T3: [kriteria] belum ditinjau. *Alasan:* [batas cakupan atau kendala].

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

Pakai “Belum Ditinjau” jika cakupan suatu sumbu belum cukup untuk menyimpulkan lulus atau gagal. Temuan yang sudah terbukti tetap dilaporkan. Jika kategori temuan kosong, tulis “Tidak ada” atau hilangkan bagiannya. Jika tidak ada temuan, katakan dengan jelas.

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
