---
name: review-changes
description: Tinjau perubahan kode terhadap spesifikasi dan standar repo dalam Bahasa Indonesia. Gunakan untuk review diff lokal sebelum PR atau review pull request GitHub; kirim review ke GitHub hanya jika diminta.
---

# Review Changes

Pastikan perubahan memenuhi spesifikasi, benar, aman, dan mudah dipelihara. Gunakan mode **lokal** untuk branch, commit, atau perubahan lokal, dan mode **PR** untuk meninjau pull request. Ikuti cakupan yang diminta user jika kedua sumber tersedia. Pada kedua mode, laporkan temuan tanpa mengubah kode. Review lokal tidak membuka PR, tidak push, dan tidak memberikan approval formal GitHub.

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta meninjau diff lokal, commit, branch sebelum PR, atau pull request GitHub.

Jangan gunakan untuk menyusun rencana implementasi (gunakan `create-issue` jika tersedia) atau langsung mengubah kode/memperbaiki temuan (gunakan `implement-task` jika tersedia).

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

- **Baca konteks:** ambil sumber tugas dan hasil verifikasi dari handoff, atau minta referensi jika belum jelas. Jika acuan hanya tersedia di GitHub, ambil secara baca-saja. Jika tidak ada spesifikasi, nyatakan batasannya dan lanjutkan pemeriksaan kualitas.
- **Pastikan base dan head:** gunakan ref yang diberikan atau handoff; jika base tidak jelas, tanyakan sebelum menebak.
  - Tentukan `HEAD_SHA` dengan `git rev-parse <head-ref>`; gunakan `HEAD` hanya untuk branch yang sedang di-checkout.
  - Untuk review branch, tentukan `BASE_SHA` dengan `git merge-base <base-ref> "$HEAD_SHA"`; untuk rentang commit eksplisit, gunakan base yang diminta langsung.
  - Tinjau `git diff "$BASE_SHA" "$HEAD_SHA"` tanpa checkout branch lain.
- **Periksa perubahan belum di-commit:** jalankan `git status --short` pada working tree yang akan ditinjau.
  - Jika review mencakup pekerjaan belum di-commit, gunakan working tree yang dirujuk user atau handoff dan pastikan `git rev-parse HEAD` di sana sama dengan `HEAD_SHA` sebelum memakai `git diff "$BASE_SHA"`. Baca file baru yang masih *untracked* dalam scope secara terpisah.
  - Jika working tree tidak diketahui atau `HEAD` tidak cocok, tinjau hanya `git diff "$BASE_SHA" "$HEAD_SHA"` dan nyatakan bahwa perubahan lokal yang diminta belum ditinjau.
  - Catat perubahan lokal yang disertakan atau dikecualikan. Jika snapshot berubah saat review, tinjau bagian yang berubah sebelum memberi keputusan.

#### Mode PR

Tetapkan `PR_HOST`, `PR_REPO` (`owner/repo`), dan `PR_NUMBER` dari URL atau referensi yang diberikan user. Jika hanya ada nomor, pastikan repo tujuan dari konteks; tanyakan jika ambigu. Pakai tuple yang sama untuk semua pembacaan, pengecekan ulang, dan pengiriman review. Repo tujuan adalah tempat PR dibuka, bukan fork sumber atau repo checkout lokal.

```bash
gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json url,number,title,body,author,headRefName,baseRefName,headRefOid,additions,deletions,changedFiles,closingIssuesReferences,statusCheckRollup,reviews,comments
gh api --hostname "$PR_HOST" "repos/$PR_REPO/pulls/$PR_NUMBER" --jq '[.base.sha, .head.sha] | @tsv'
gh pr diff "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO"
gh api --hostname "$PR_HOST" "repos/$PR_REPO/pulls/$PR_NUMBER" --jq '[.base.sha, .head.sha] | @tsv'
```

- **Validasi snapshot:** cocokkan `url` dengan target, `.head.sha` API dengan `headRefOid`, serta pasangan SHA base/head sebelum dan sesudah mengambil diff (berlaku juga jika review hanya dilaporkan ke user). Jika ada perbedaan, abaikan snapshot itu dan ambil ulang metadata serta diff. Jika tidak bisa mendapat pasangan SHA yang cocok, laporkan keterbatasannya tanpa memberi keputusan menyeluruh.
- **Catat metadata:** jika cocok, catat ukuran perubahan (`additions` + `deletions`), issue yang ditutup, status CI, serta SHA base dan head.
- **Untuk re-review:** baca `reviews`, `comments`, dan seluruh halaman komentar inline sebelum menyimpulkan temuan Blocker/Mayor sebelumnya sudah ditangani:

```bash
gh api --hostname "$PR_HOST" --paginate "repos/$PR_REPO/pulls/$PR_NUMBER/comments"
```

- Jika komentar inline tidak bisa diambil, laporkan batasannya; jangan menganggap temuan lama sudah selesai.
- **Baca issue tertaut:** ambil `ISSUE_URL` dari tautan issue itu sendiri agar issue lintas repo tidak tertukar, lalu baca beserta komentarnya:

```bash
gh issue view "$ISSUE_URL" --json title,body,comments
```

- **Fallback versi `gh`:** jika `gh` tidak mendukung `closingIssuesReferences`, ulangi pembacaan tanpa field itu dan gunakan tautan eksplisit di body PR atau referensi dari user. Jika tidak menemukan acuan, lanjutkan berdasarkan konteks PR dan laporkan keterbatasannya; jangan anggap tidak ada tautan yang tidak bisa diperiksa.

### 2. Nilai cakupan perubahan

- Jika perubahan lebih dari sekitar 400 baris, pertimbangkan pemecahan. Prioritaskan bagian kritis dan nyatakan batas cakupan jika review parsial. Angka ini panduan, bukan alasan otomatis untuk menolak.
- Jika perubahan menyentuh banyak modul tanpa hubungan yang jelas, catat sebagai pertanyaan atau saran pemecahan. Jangan berhenti meninjau bagian yang masih dapat dinilai.
- Sebutkan ukuran perubahan di ringkasan.

### 3. Periksa kesesuaian dengan spesifikasi

Tetapkan cakupan review dari permintaan user dan spesifikasi. Untuk PR parsial yang cakupannya dinyatakan jelas, bedakan kriteria yang dijanjikan PR dari kriteria yang sengaja ditunda ke PR lain. Kriteria di luar cakupan PR bukan temuan hanya karena belum dikerjakan. Jika batasnya tidak jelas, jangan menganggap kriteria tersisa di luar cakupan atau terpenuhi; catat ketidakjelasannya.

Periksa apakah tugas dan kriteria dalam cakupan telah dipenuhi, keputusan teknis dipatuhi, perubahan tidak melebar, dan perbedaan dari rencana memiliki alasan yang dapat diterima. Status draft tidak mengubah kriteria yang sudah dijanjikan PR.

Lakukan dua lintasan secara eksplisit: (1) **Sumbu Spesifikasi (Kesesuaian Rencana atau Issue)** dan (2) **Sumbu Kualitas & Standar Kode**. Laporkan status masing-masing sumbu secara terpisah pada ringkasan agar kode rapi yang melenceng dari spec tidak tersamarkan (dan sebaliknya). Catat kriteria yang belum diperiksa sebagai belum diketahui, bukan terpenuhi atau gagal, lalu gabungkan temuan duplikat antar lintasan. Review independen boleh digunakan untuk perubahan berisiko tinggi jika tersedia dan diizinkan; tetap lakukan kedua lintasan sendiri jika tidak.

### 4. Periksa kualitas perubahan

Pilih pemeriksaan yang relevan untuk kode yang berubah; lewati aspek yang tidak berlaku.

**Kebenaran:** logika dan edge case; penanganan error; race condition; kompatibilitas migrasi dengan data yang ada.

**Keamanan:** validasi input di batas sistem; otorisasi; kebocoran data sensitif; query terparameterisasi; secret yang ter-commit.

**Performa:** query N+1; operasi blocking pada jalur sensitif; alokasi berlebihan pada loop panas.

**Pemeliharaan:** penamaan dan pola codebase; duplikasi; batas modul; tanggung jawab fungsi.

**Test:** menguji perilaku; mencakup jalur gagal yang relevan; tidak rapuh terhadap urutan atau kondisi eksternal; tidak dilemahkan atau di-skip tanpa alasan.

**Dokumentasi:** dokumentasi perilaku publik bila diperlukan; komentar menjelaskan alasan, bukan mengulang kode.

Aturan pemeriksaan kualitas:
- Gunakan instruksi dan konvensi terdokumentasi (`AGENTS.md`, `CONTRIBUTING.md`, style guide) dari repo dan revisi yang ditinjau, bukan dari checkout lain. Untuk PR, ambil aturan yang berlaku dari base PR dan baca kode pendukung pada revisi PR yang relevan.
- Jalankan pemeriksaan hanya pada snapshot yang sudah dipastikan benar. Jika repo atau revisi yang tepat tidak tersedia, batasi review pada bukti yang ada dan laporkan keterbatasannya.
- Lewati persoalan gaya/format yang sudah ditegakkan oleh linter, formatter, atau typechecker agar review tetap fokus. Bedakan pelanggaran aturan keras dari saran penilaian (*judgement call*).
- Jangan menjalankan pemeriksaan yang berpotensi mengubah data atau lingkungan tanpa alasan yang jelas.

### 5. Periksa bukti verifikasi

- **Mode lokal:** cocokkan hasil test dengan snapshot yang ditinjau. Jalankan pemeriksaan aman yang relevan bila perlu pada snapshot yang benar. Bedakan bukti yang dilaporkan implementor, yang dijalankan ulang, dan yang belum tersedia atau sudah kedaluwarsa.
- **Mode PR:** baca `statusCheckRollup` dan bedakan check wajib dari opsional, misalnya dengan `gh pr checks "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --required`.
  - Check wajib yang gagal memblokir merge; jelaskan jika penyebabnya tidak terkait diff.
  - Untuk check opsional yang gagal, nilai dampak yang terbukti, bukan status merah saja.
  - Bedakan hasil ini dari check yang masih berjalan atau tidak tersedia. Jika tidak bisa memastikan mana yang wajib, nyatakan batasannya dan jangan mengklaim semua syarat merge terpenuhi.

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
- Kriteria penerimaan dalam cakupan yang terbukti tidak terpenuhi: **Request changes**. Kriteria yang belum diperiksa atau di luar cakupan bukan kegagalan.
- Tidak ada Blocker tetapi ada Mayor signifikan: **Request changes** atau **Comment**, sesuai dampaknya dan jelaskan alasannya.
- Review parsial tanpa Blocker atau Mayor signifikan: **Comment**, sebutkan bagian yang belum diperiksa. Review parsial tetap dapat menghasilkan **Request changes** untuk temuan yang sudah terbukti.
- Hanya Minor/Nit atau tidak ada temuan, dan cakupan review memadai: pilih **Approve** jika check wajib lulus (atau tidak ada bukti verifikasi yang tertunda) dan siap di-merge; pilih **Comment** jika check wajib masih berjalan/belum terverifikasi, ada pertanyaan terbuka, atau akun aktif adalah pembuat PR.

### 7. Kirim ke GitHub hanya jika diminta

- **Mode lokal atau publikasi tidak diminta:** lewati pengiriman ke GitHub. Gunakan keputusan **Perlu perbaikan** jika ada temuan yang memblokir, **Review belum lengkap** jika cakupan belum memadai, atau **Siap dibuka sebagai PR** jika cakupan memadai dan tidak ada temuan yang memblokir. Jika review menjadi syarat publikasi, kesiapan hanya berlaku untuk commit final yang sudah ditinjau.
- **Cek ulang SHA sebelum kirim:** periksa kembali SHA base dan head lewat API pada target PR yang sama. Jika salah satunya berubah sejak diff ditinjau, periksa kembali diff dan aturan yang terdampak, lalu perbarui temuan, lokasi, serta SHA. Jika tidak dapat menyelesaikannya, laporkan bahwa review belum selesai dan jangan kirim keputusan menyeluruh. Pengecekan ini mengurangi risiko perubahan bersamaan, tetapi tidak mengunci PR.
- **Cek izin akun pembuat PR:** jangan kirim review formal sebelum pemeriksaan selesai. Jika akun aktif adalah pembuat PR, GitHub tidak mengizinkan `APPROVE`/`REQUEST_CHANGES` dari akun itu. Periksa:

```bash
gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json author -q .author.login
gh api --hostname "$PR_HOST" user -q .login
```

Jika login sama dengan author, gunakan event `COMMENT`, tetap tulis keputusan yang dimaksud pada body, dan jelaskan bahwa reviewer lain harus memberikan keputusan formal. Jangan mengklaim telah mengirim keputusan formal.

- **Kirim review secara atomik:** gunakan **Format Body Review GitHub** untuk field `body`. Kirim body, event, dan seluruh komentar inline dalam satu panggilan GitHub API agar terikat pada satu `commit_id` dan tidak memecah notifikasi. Buat file sementara yang unik dan catat path yang dicetak:

```bash
mktemp "/tmp/review-${PR_NUMBER}.XXXXXX"
```

Tulis payload JSON ke path tersebut. Contoh struktur payload:

```json
{
  "commit_id": "<headRefOid-yang-ditinjau>",
  "event": "COMMENT",
  "body": "<Markdown sesuai Format Body Review GitHub>",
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

Isi `event` dengan salah satu nilai `APPROVE`, `REQUEST_CHANGES`, atau `COMMENT` sesuai keputusan dan izin. Jika tidak ada komentar inline, hilangkan field `comments` (atau kirim array kosong). Pada panggilan Bash untuk pengiriman, isi `REVIEW_JSON` dengan path persis yang dicatat dan tetapkan kembali tuple target PR yang sama jika memakai shell baru:

```bash
REVIEW_JSON='<path-yang-dicetak-mktemp>'
gh api --hostname "$PR_HOST" --method POST "repos/$PR_REPO/pulls/$PR_NUMBER/reviews" --input "$REVIEW_JSON"
rm -f "$REVIEW_JSON"
```

- **Verifikasi hasil kirim:** periksa respons API dan SHA head setelah pengiriman. Jika head berubah, jelaskan bahwa review berlaku untuk commit yang ditinjau dan tinjau perubahan baru sebelum keputusan untuk head terbaru. Jika API menolak review (misalnya lokasi baris di luar hunk diff), perbaiki lokasi atau pindahkan catatan ke body review, dan jangan mengklaim keputusan terkirim sebelum API sukses.

### 8. Laporkan kepada user

Gunakan **Format Laporan Akhir**, termasuk untuk review parsial. Jika review menjadi syarat publikasi, tinjau commit final terhadap merge-base dari base branch tujuan dan tandai snapshot sebagai **belum siap dipublikasikan** bila masih mencakup perubahan belum di-commit.

## Format Body Review GitHub

Tulis body dalam Bahasa Indonesia agar keputusan dan bukti bisa dipahami tanpa membaca semua komentar inline. Pakai komentar inline untuk detail per baris. Masukkan temuan penting yang tidak bisa diberi lokasi inline ke body, dengan dampak dan saran perbaikan.

```markdown
## Keputusan
- **Keputusan:** [Keputusan dan alasan singkat. Jika event COMMENT karena akun aktif adalah pembuat PR, tulis rekomendasi dan jelaskan bahwa keputusan formal belum diberikan.]
- **Sumbu Spesifikasi:** [Lulus / Perlu Perbaikan / Belum Ditinjau / Tidak Ada Spesifikasi]
- **Sumbu Kualitas & Standar:** [Lulus / Perlu Perbaikan / Belum Ditinjau]

## Cakupan
- **Sumber tugas:** [Tautan issue/rencana atau “Tidak ada spesifikasi”.]
- **Snapshot:** Base `<BASE_SHA>` → Head `<HEAD_SHA>`.
- **Bagian ditinjau:** [Seluruh diff / parsial: sebutkan bagian yang ditinjau dan yang belum ditinjau.]

## Temuan Utama
- **🔴 Blocker — `path/to/file:42` (`T[n]` jika ada):** [Masalah, dampak, dan saran perbaikan singkat.]
- [Kelompokkan sisanya menurut 🟠 Mayor, 🟡 Minor, atau 💭 Nit. Tulis “Tidak ada temuan.” jika memang tidak ada.]

## Verifikasi
- [Hasil uji atau check CI yang mendukung keputusan, sumber bukti (implementor / uji ulang / CI), serta pemeriksaan yang belum dilakukan atau bukti yang belum tersedia.]
```

**Contoh review parsial (ilustrasi):** `COMMENT` — draft menyatakan hanya mencakup `T1`; `T2` dan kriteria lintas tugas ditunda ke PR lain. Catat bahwa hasil `200` dan status `CANCELLED` dilaporkan implementor jika belum diuji ulang. Jika draft justru menjanjikan `T2` tetapi perubahan itu tidak ada, catat kriteria `T2` sebagai tidak terpenuhi dan gunakan `Request changes`.

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user. Pertahankan ID tugas dari sumber; jika tidak ada, sebutkan judul atau kriterianya. Status publikasi mengacu pada pengiriman review, bukan keberadaan PR.

```markdown
## Ringkasan
- **Sumber tugas:** [Tautan, path, ringkasan instruksi, atau “Tidak ada spesifikasi”.]
- **Cakupan:** [Ukuran perubahan, SHA base/head, bagian yang belum ditinjau, dan perubahan belum di-commit yang disertakan atau dikecualikan. Tambahkan URL PR untuk mode PR.]
- **Sumbu Spesifikasi:** [Lulus / Perlu Perbaikan / Belum Ditinjau / Tidak Ada Spesifikasi]
- **Sumbu Kualitas & Standar:** [Lulus / Perlu Perbaikan / Belum Ditinjau]
- **Keputusan:** [Rekomendasi lokal atau keputusan review PR, dan alasannya.]

### Kesesuaian dengan Spesifikasi
- T1: [kriteria] — **Terpenuhi**. [Bukti.]
- T2: [kriteria] — **Tidak terpenuhi**. [Alasan.]
- T3: [kriteria] — **Belum diperiksa**. [Kendala atau bukti yang kurang.]
- T4: [kriteria] — **Di luar cakupan PR**. [Bagian yang sengaja ditunda, jika ada.]

### Temuan
- **🔴 Blocker — `path/to/file:42`**: [Masalah dan dampaknya]. *Saran:* [Perbaikan konkret].
- [Kelompokkan sisanya menurut tingkat Mayor, Minor, atau Nit.]

### Hal yang Sudah Baik
- [Satu atau dua hal spesifik, jika ada.]

## Verifikasi
[Per perintah, langkah, atau check CI: Lulus / Gagal / Belum dijalankan bila relevan. Bedakan bukti implementor, uji ulang, check berjalan, dan bukti yang belum tersedia atau kedaluwarsa.]

## Status Publikasi
[Lokal (tidak dipublikasikan) jika pengiriman tidak diminta / Dipublikasikan: URL dan event yang benar-benar terkirim / Gagal: kendala / Ditahan: alasan.]

## Langkah Berikutnya
[Perbaikan, review lanjutan, atau tindakan berikutnya. Tulis “Tidak ada” jika selesai.]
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
