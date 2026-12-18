---
name: review-changes
description: Tinjau perubahan kode terhadap spesifikasi dan standar repo dalam Bahasa Indonesia. Gunakan untuk review diff lokal sebelum PR atau review pull request GitHub; kirim review ke GitHub hanya jika diminta.
---

# Review Changes

Pastikan perubahan memenuhi spesifikasi, benar, aman, dan mudah dipelihara. Gunakan mode **lokal** untuk branch, commit, atau perubahan lokal, dan mode **PR** untuk meninjau pull request. Ikuti cakupan yang diminta user jika kedua sumber tersedia. Pada kedua mode, laporkan temuan tanpa mengubah kode. Review lokal tidak membuka PR, tidak push, dan tidak memberikan approval formal GitHub.

## Prinsip Utama

1. Issue, rencana, atau permintaan user menjadi acuan spesifikasi. Periksa kriteria penerimaan, bukan selera pribadi.
2. Setiap temuan menyebut lokasi, alasan/dampak, dan saran perbaikan yang konkret.
3. Jelaskan alasan, bukan hanya instruksi perubahan.
4. Bedakan tingkat keparahan dan jangan menambahkan temuan demi mengisi daftar.
5. Kritik kode, bukan orangnya. Gunakan bahasa netral.
6. Nyatakan bagian yang belum ditinjau jika perubahan terlalu besar untuk diperiksa seluruhnya.

## Alur Kerja

### 1. Ambil konteks perubahan

#### Mode lokal

- Baca sumber tugas dan hasil verifikasi dari handoff, atau minta referensi jika belum jelas. Jika acuan hanya tersedia di GitHub, ambil secara baca-saja. Jika tidak ada spesifikasi, nyatakan batasannya dan lanjutkan pemeriksaan kualitas.
- Pastikan base, head, dan cakupan perubahan sebelum menilai kode. Gunakan ref yang diberikan atau handoff; jika base tidak jelas, tanyakan sebelum menebak. Tentukan `HEAD_SHA` dengan `git rev-parse <head-ref>`; gunakan `HEAD` hanya untuk branch yang sedang di-checkout. Untuk review branch, tentukan `BASE_SHA` dengan `git merge-base <base-ref> "$HEAD_SHA"`; untuk rentang commit eksplisit, gunakan base yang diminta langsung. Tinjau `git diff "$BASE_SHA" "$HEAD_SHA"` tanpa checkout branch lain.
- Jalankan `git status --short`. Jika review mencakup pekerjaan belum di-commit, tinjau snapshot akhir file terlacak dengan `git diff "$BASE_SHA"` dari working tree terkait, lalu baca file baru yang masih *untracked* dalam scope secara terpisah. Nyatakan perubahan lokal mana yang disertakan atau dikecualikan. Jika snapshot berubah saat review, tinjau bagian yang berubah sebelum memberi keputusan.

#### Mode PR

Tetapkan `PR_HOST`, `PR_REPO` (`owner/repo`), dan `PR_NUMBER` dari URL atau referensi yang diberikan user. Jika hanya ada nomor, pastikan repo tujuan dari konteks; tanyakan jika ambigu. Pakai tuple yang sama untuk semua pembacaan, pengecekan ulang, dan pengiriman review. Repo tujuan adalah tempat PR dibuka, bukan fork sumber atau repo checkout lokal.

```bash
gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json url,number,title,body,author,headRefName,baseRefName,headRefOid,additions,deletions,changedFiles,closingIssuesReferences,statusCheckRollup,reviews,comments
gh api --hostname "$PR_HOST" "repos/$PR_REPO/pulls/$PR_NUMBER" --jq '[.base.sha, .head.sha] | @tsv'
gh pr diff "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO"
```

Cocokkan `url` yang dikembalikan dengan target dan `.head.sha` API dengan `headRefOid`. Jika SHA berbeda, ambil ulang konteks. Catat jumlah perubahan (`additions` + `deletions`), issue yang ditutup, status CI, serta SHA base dan head untuk mengikat review ke revisi yang benar. Untuk re-review, baca `reviews`, `comments`, dan seluruh halaman komentar inline sebelum menyimpulkan temuan Blocker/Mayor sebelumnya sudah ditangani:

```bash
gh api --hostname "$PR_HOST" --paginate "repos/$PR_REPO/pulls/$PR_NUMBER/comments"
```

Jika komentar inline tidak bisa diambil, laporkan batasannya; jangan menganggap temuan lama sudah selesai. Jika ada issue tertaut, ambil `ISSUE_URL` dari tautan issue itu sendiri agar issue lintas repo tidak tertukar, lalu baca beserta komentarnya:

```bash
gh issue view "$ISSUE_URL" --json title,body,comments
```

Jika versi `gh` tidak mendukung `closingIssuesReferences`, ulangi pembacaan tanpa field itu dan gunakan tautan eksplisit di body PR atau referensi dari user. Jika tidak menemukan acuan, lanjutkan berdasarkan konteks PR dan laporkan keterbatasannya; jangan anggap tidak ada tautan yang tidak bisa diperiksa.

### 2. Nilai cakupan perubahan

- Jika perubahan lebih dari sekitar 400 baris, pertimbangkan pemecahan. Prioritaskan bagian kritis dan nyatakan batas cakupan jika review parsial. Angka ini panduan, bukan alasan otomatis untuk menolak.
- Jika perubahan menyentuh banyak modul tanpa hubungan yang jelas, catat sebagai pertanyaan atau saran pemecahan. Jangan berhenti meninjau bagian yang masih dapat dinilai.
- Sebutkan ukuran perubahan di ringkasan.

### 3. Periksa kesesuaian dengan spesifikasi

Periksa apakah setiap tugas dan kriteria penerimaan telah dipenuhi, keputusan teknis dipatuhi, perubahan tetap dalam scope, dan perbedaan dari rencana memiliki alasan yang dapat diterima. Perbedaan yang memengaruhi perilaku atau acceptance criteria dapat menjadi temuan.

Lakukan dua lintasan secara eksplisit: (1) **Sumbu Spesifikasi (Kesesuaian Rencana atau Issue)** dan (2) **Sumbu Kualitas & Standar Kode**. Laporkan status masing-masing sumbu secara terpisah pada ringkasan agar kode rapi yang melenceng dari spec tidak tersamarkan (dan sebaliknya). Catat kriteria yang belum diperiksa sebagai belum diketahui, bukan terpenuhi atau gagal, lalu gabungkan temuan duplikat antar lintasan. Review independen boleh digunakan untuk perubahan berisiko tinggi jika tersedia dan diizinkan; tetap lakukan kedua lintasan sendiri jika tidak.

### 4. Periksa kualitas perubahan

Pilih pemeriksaan yang relevan untuk kode yang berubah; lewati aspek yang tidak berlaku.

**Kebenaran:** logika dan edge case; penanganan error; race condition; kompatibilitas migrasi dengan data yang ada.

**Keamanan:** validasi input di batas sistem; otorisasi; kebocoran data sensitif; query terparameterisasi; secret yang ter-commit.

**Performa:** query N+1; operasi blocking pada jalur sensitif; alokasi berlebihan pada loop panas.

**Pemeliharaan:** penamaan dan pola codebase; duplikasi; batas modul; tanggung jawab fungsi.

**Test:** menguji perilaku; mencakup jalur gagal yang relevan; tidak rapuh terhadap urutan atau kondisi eksternal; tidak dilemahkan atau di-skip tanpa alasan.

**Dokumentasi:** dokumentasi perilaku publik bila diperlukan; komentar menjelaskan alasan, bukan mengulang kode.

Gunakan instruksi dan konvensi terdokumentasi (`AGENTS.md`, `CONTRIBUTING.md`, style guide) dari repo dan revisi yang ditinjau, bukan dari checkout lain. Untuk PR, ambil aturan yang berlaku dari base PR dan baca kode pendukung pada revisi PR yang relevan. Jalankan pemeriksaan hanya pada snapshot yang sudah dipastikan benar. Jika repo atau revisi yang tepat tidak tersedia, batasi review pada bukti yang ada dan laporkan keterbatasannya. Lewati persoalan gaya/format yang sudah ditegakkan oleh linter, formatter, atau typechecker agar review tetap fokus. Bedakan pelanggaran aturan keras dari saran penilaian (*judgement call*). Jangan menjalankan pemeriksaan yang berpotensi mengubah data atau lingkungan tanpa alasan yang jelas.

### 5. Periksa bukti verifikasi

Untuk review lokal, cocokkan hasil test dengan snapshot yang ditinjau. Jalankan pemeriksaan aman yang relevan bila perlu, pada snapshot yang benar. Bedakan bukti yang dilaporkan implementor, yang dijalankan ulang, dan yang belum tersedia atau sudah kedaluwarsa. Untuk review PR, periksa `statusCheckRollup`: catat check gagal sebagai Blocker kecuali ada bukti kuat penyebabnya tidak terkait perubahan; bedakan dari check yang masih berjalan atau tidak tersedia.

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

### 7. Kirim ke GitHub hanya jika diminta

Lewati langkah ini untuk mode lokal atau jika user tidak meminta publikasi review. Untuk mode lokal, gunakan keputusan dalam bentuk rekomendasi: **Siap dibuka sebagai PR**, **Perlu perbaikan**, atau **Review belum lengkap**. Jangan menyatakan siap jika ada Blocker atau cakupan belum memadai.

Sebelum mengirim review PR yang diminta, periksa kembali SHA base dan head lewat API pada target PR yang sama. Jika salah satunya berubah sejak diff ditinjau, periksa kembali diff dan aturan yang terdampak, lalu perbarui temuan, lokasi, serta SHA. Jika tidak dapat menyelesaikannya, laporkan bahwa review belum selesai dan jangan kirim keputusan menyeluruh. Pengecekan ini mengurangi risiko perubahan bersamaan, tetapi tidak mengunci PR.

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

Ringkas keputusan, temuan per tingkat, cakupan, dan bukti verifikasi. Untuk mode lokal, sertakan SHA base dan head, perubahan belum di-commit yang tercakup jika ada, serta rekomendasi sebelum membuka PR. Jika review menjadi syarat publikasi, tinjau commit final terhadap merge-base dari base branch tujuan dan tandai snapshot sebagai **belum siap dipublikasikan** bila masih mencakup perubahan belum di-commit. Untuk mode PR, sertakan URL dan jelaskan apakah hasil hanya dilaporkan ke user atau sudah dikirim ke GitHub.

## Format Review

```markdown
## Ringkasan
[Kesesuaian dengan spesifikasi, ukuran perubahan, cakupan, dan bukti verifikasi.]
- **Sumbu Spesifikasi:** [Lulus / Perlu Perbaikan / Belum Ditinjau / Tidak Ada Spesifikasi]
- **Sumbu Kualitas & Standar:** [Lulus / Perlu Perbaikan / Belum Ditinjau]
- **Cakupan:** [Bagian yang sudah dan belum ditinjau, jika parsial.]

## Kesesuaian dengan Spesifikasi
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
**[Rekomendasi lokal atau keputusan review PR]**. [Alasan singkat.]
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
