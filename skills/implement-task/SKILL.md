---
name: implement-task
description: Kerjakan dan verifikasi perubahan kode dari rencana Markdown atau dokumen lain, instruksi langsung, GitHub issue, atau feedback pull request. Gunakan untuk melaksanakan tugas, bukan menyusun rencana atau menilai PR.
---

# Implement Task

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta mengimplementasikan rencana Markdown atau dokumen lain, instruksi langsung, GitHub issue, atau memperbaiki feedback pull request.

Jangan gunakan untuk menyusun rencana tanpa implementasi (gunakan `create-issue` jika tersedia) atau meninjau diff/PR tanpa mengubah kode (gunakan `review-changes` jika tersedia).

## Prinsip

1. **Scope minimal:** buat perubahan sekecil mungkin yang memenuhi kriteria; jangan mengubah kontrak atau keputusan final tanpa persetujuan.
2. **Lindungi perubahan lokal:** jangan menimpa, menghapus, atau menyertakan perubahan lokal user yang berada di luar tugas.
3. **Verifikasi nyata:** jangan pernah mengklaim hasil uji yang belum dijalankan atau yang diambil dari snapshot sebelum edit terakhir.
4. **Publikasi hanya jika diminta:** jangan push, membuka atau mengubah PR (judul, body, label, atau status), merge, force-push, atau membalas GitHub tanpa instruksi eksplisit.

## Alur Kerja

### 1. Pahami tugas
- Pilih bagian **Sumber Tugas** yang sesuai dan baca konteksnya.
- Periksa instruksi repository (`AGENTS.md`, `CONTRIBUTING.md`), status Git, dan pola kode/test yang relevan.
- Tentukan hasil, scope, kriteria selesai, urutan dependensi, dan apa yang user minta dipublikasikan. Tidak perlu memberi ID baru jika sumber tidak memakai ID.
- Minta klarifikasi jika target, dependensi, atau keputusan penting belum jelas. Jangan melakukan operasi destruktif tanpa persetujuan.

### 2. Isolasi perubahan
- Ikuti aturan branch dan commit repository.
- Lindungi perubahan lokal user; berhenti jika perubahan tugas tidak bisa diisolasi.
- Catat keadaan awal yang akan dipakai untuk memeriksa diff akhir.
- Saat melanjutkan sesi, cek riwayat commit dan pekerjaan yang sudah terverifikasi agar tidak mengulang tugas.

### 3. Kerjakan dan cek tiap unit
- Jika sumber mencantumkan dependensi, periksa bahwa referensinya ada dan tidak membentuk siklus. Selesaikan dependensi lebih dulu.
- Jika satu tugas terblokir, laporkan ID atau judul tugas, kendala, bukti dari kode jika ada, dan klarifikasi yang dibutuhkan. Tahan tugas itu beserta tugas yang bergantung padanya; lanjutkan tugas independen jika aman.
- Jika kendala berlaku untuk seluruh target atau ruang lingkup, tunggu klarifikasi sebelum mengubah kode.
- Untuk bug atau jalur gagal, tunjukkan kegagalan lewat test atau pengecekan relevan sebelum memperbaiki.
- Perbaiki penyebab kegagalan tanpa melemahkan test atau linter. Catat perintah, hasil, dan kriteria yang benar-benar terpenuhi.
- Jika membuat commit, pisahkan per unit logis dan cantumkan ID tugas atau temuan jika ada.

### 4. Verifikasi keadaan akhir
- Jalankan pemeriksaan relevan sesuai sumber tugas dan repository; ulangi pemeriksaan terdampak setelah edit terakhir, rebase, atau merge.
- Tinjau `git status` dan diff aktual, termasuk perubahan lokal yang belum di-commit.
- Catat check yang gagal atau belum dijalankan beserta alasannya.
- Jika user meminta push atau PR, jalankan juga verifikasi pra-push pada **Protokol Publikasi GitHub**.

### 5. Publikasikan sesuai permintaan
- Jika user tidak meminta push, PR, atau balasan GitHub, cukup serahkan hasil lokal.
- Untuk aksi GitHub yang diminta, cek repo dan izin; laporkan blocker jika aksi gagal.
- Ikuti **Protokol Publikasi GitHub** sebelum push atau membuka PR.

### 6. Laporkan hasil
- Gunakan **Format Laporan Akhir**, termasuk jika pekerjaan terblokir.
- Pertahankan ID tugas atau referensi temuan dari sumber; jika tidak ada, sebutkan judul atau kriterianya.
- Jangan memilih model atau memulai review atas nama user.

## Protokol Publikasi GitHub

Jalankan bagian ini hanya ketika user meminta push atau membuka PR.

### Verifikasi commit final sebelum push
- Catat SHA yang akan dikirim dan jalankan pemeriksaan relevan pada SHA itu dari working tree yang bersih sebelum pengujian. Jika ada perubahan lokal yang perlu dipertahankan, gunakan worktree terpisah pada SHA tersebut.
- Jangan gunakan hasil dari snapshot dengan perubahan belum di-commit sebagai bukti. Jika SHA yang akan dikirim berubah setelah verifikasi, ulangi pemeriksaan terdampak.
- Periksa diff akhir **dan patch setiap commit** yang akan dikirim dengan `git log -p --diff-merges=first-parent <ref-awal>..HEAD`, termasuk perubahan yang hanya muncul pada merge commit. Gunakan ref terbaru yang terverifikasi pada branch tujuan, atau ref base remote untuk branch baru.
- Jangan push jika rentang belum pasti, atau jika ada perubahan di luar scope, debug sementara, atau rahasia dalam commit yang akan dikirim meski sudah dihapus dari diff akhir.

### Kesesuaian SHA jika publikasi bergantung pada review lokal
- Sebelum push atau membuka PR, cocokkan SHA head lokal dan merge-base terhadap base branch tujuan yang telah diverifikasi dengan SHA laporan review. Pastikan review mencakup commit final, bukan perubahan belum di-commit. Jika tidak cocok, hentikan publikasi dan tinjau ulang bagian yang belum tercakup.
- Tepat sebelum membuka PR, verifikasi SHA branch sumber pada repo remote yang akan dipakai, termasuk fork (`git ls-remote --exit-code "$SOURCE_REMOTE" "refs/heads/$SOURCE_BRANCH"`). Gunakan repo dan branch sumber itu secara eksplisit. Jika SHA remote tidak sama dengan head yang ditinjau atau tidak bisa diverifikasi, jangan buka PR.
- Setelah PR dibuat, baca SHA base dan head dari metadata PR yang baru dibuat. Cocokkan SHA head dan hasil `git merge-base "$PR_BASE_SHA" "$PR_HEAD_SHA"` dengan SHA head dan merge-base di laporan review. Jika objek commit belum tersedia lokal, ambil dari remote base atau sumber yang sudah diverifikasi; jangan mengganti SHA yang dilaporkan PR dengan ref lokal yang mungkin usang. Jika salah satu nilai berbeda atau tidak bisa diverifikasi, laporkan bahwa PR sudah dibuat tetapi hasil review sebelumnya tidak berlaku untuk diff saat ini. Tinjau ulang sebelum menyatakan PR lolos review.

## Sumber Tugas

### File, dokumen lain, atau instruksi langsung

Baca sumber yang dirujuk, termasuk kriteria dan file terkait. Jika tidak ada format tugas formal, gunakan hasil yang diminta sebagai kriteria yang dapat diperiksa. Tidak perlu `gh` untuk pekerjaan lokal. Jika user meminta PR, ikuti **Format Body PR** dan praktik publikasi pada bagian **GitHub issue**, tanpa menambahkan tautan issue yang tidak ada.

### GitHub issue

- Baca deskripsi dan komentar dengan `gh issue view "$ISSUE_URL" --json title,body,comments`. Jika user hanya memberi nomor, pastikan `ISSUE_REPO` (`host/owner/repo`), lalu gunakan `gh issue view "$ISSUE_NUMBER" --repo "$ISSUE_REPO" --json title,body,comments`. Tanyakan jika target ambigu. Cocokkan revisi rencana dengan permintaan user, lalu gunakan branch kerja terpisah dari base yang benar sesuai aturan repo.
- Jalankan rencana detail di issue atau dokumen tertaut yang sesuai dengan ruang lingkup dan kriteria penerimaan. Pilih detail kode sesuai pola repo tanpa mengubah kontrak; jika keputusan desain belum jelas, minta klarifikasi dari user atau perencana.
- Sebelum push, tinjau perubahan yang akan terlihat pada PR dengan `git diff <base-ref>...HEAD`, menggunakan ref base yang benar, bukan `git diff` tanpa ref.
- Jika diminta membuat PR, gunakan base dan remote yang benar serta ikuti **Format Body PR**. Jika belum selesai atau verifikasi terblokir, buka draft hanya jika publikasi diminta dan hasil parsial layak ditinjau; jelaskan blocker.

### Feedback pull request

- Tetapkan `PR_HOST`, `PR_REPO` (`owner/repo` tempat PR dibuka), dan `PR_NUMBER` dari referensi user; tanyakan jika ambigu. Gunakan target yang sama saat membaca, memeriksa ulang, atau membalas PR. Cocokkan URL yang dikembalikan dengan target. Catat SHA head awal dan pasangan **repo sumber + branch sumber**, termasuk untuk fork; repo sumber adalah tujuan push, bukan target API review. Jika ada issue acuan, baca dari URL issue itu sendiri.

  ```bash
  gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json url,headRefOid,headRepository,headRepositoryOwner,headRefName,body,reviews,comments
  gh api --hostname "$PR_HOST" --paginate "repos/$PR_REPO/pulls/$PR_NUMBER/comments"
  ```
- Kelompokkan feedback menjadi valid, opsional, perlu klarifikasi, atau ditolak. Uji temuan terhadap kode dan kontrak yang ada; kerjakan temuan valid mulai dari dampak terbesar. Klarifikasi feedback yang ambigu atau bertentangan sebelum mengubah bagian terdampak. Catat alasan teknis bila temuan ditolak atau ditunda.
- Kerjakan dari head PR yang terverifikasi. Sebelum push, tinjau `git diff <head-awal-PR>..HEAD` dan commit perbaikannya. Verifikasi ulang URL push dan branch tujuan terhadap repo sumber PR; gunakan tujuan eksplisit seperti `git push <remote-terverifikasi> HEAD:refs/heads/<branch-sumber>`, bukan mengasumsikan `origin`. Jika head PR sudah berubah, periksa perubahan baru dan ulangi verifikasi sebelum push. Jika tidak punya izin, laporkan blocker.
- Jangan mengubah metadata PR (judul, body, label, reviewer, atau status draft/ready) saat memperbaiki feedback PR, kecuali user meminta secara eksplisit.
- Jika diminta membalas, kirim ke thread asal dengan `gh api --hostname "$PR_HOST" --method POST "repos/$PR_REPO/pulls/$PR_NUMBER/comments/$PARENT_COMMENT_ID/replies" -f body="$REPLY_BODY"`. Pastikan `$PARENT_COMMENT_ID` adalah ID komentar induk/root pada PR tersebut (`in_reply_to_id == null`), bukan ID komentar balasan atau komentar baru tingkat PR. Jika balasan multi-baris atau berisi karakter khusus/backtick, kirim payload JSON lewat file sementara (`mktemp /tmp/pr-reply.XXXXXX`) dengan `--input` lalu hapus file tersebut setelah terkirim. Sebutkan apa yang diperbaiki, SHA yang sudah tersedia di PR bila ada, atau alasan belum ditangani. Jika push gagal atau belum dilakukan, jangan menyatakan perbaikan sudah tersedia di PR. Biarkan thread terbuka kecuali user meminta penyelesaian.

## Format Body PR

Tulis judul dan body dalam Bahasa Indonesia. Utamakan template repo; pakai format di bawah jika tidak ada template. Pertahankan ID tugas dari sumber jika ada.

- **PR menyelesaikan issue dan menargetkan branch default:** gunakan `Closes #<nomor>` untuk repo yang sama atau `Closes <owner>/<repo>#<nomor>` untuk repo lain di host yang sama.
- **Pekerjaan parsial, target bukan branch default, atau issue di host lain:** rujuk issue tanpa `Closes`, misalnya `Terkait #42` atau tautan lengkap. Jika tidak ada issue, hilangkan referensinya.

```markdown
## Ringkasan
[Tujuan perubahan serta blocker atau pekerjaan tersisa jika draft.]

Closes #<nomor> <!-- atau: Terkait #<nomor>; hilangkan jika tidak ada issue -->

## Perubahan per Tugas
- [x] **[ID atau judul tugas]:** [Ringkasan perubahan dan kriteria penerimaan yang terpenuhi.]
- [ ] **[ID atau judul tugas]:** [Bagian yang masih tertunda, jika PR parsial/draft.]

## Verifikasi
- `[perintah atau langkah]` — **Lulus / Gagal / Belum dijalankan**: [hasil aktual atau alasan].
- **Sebelum → Sesudah (opsional, untuk bugfix/API/UI):** [Ringkasan perilaku sebelum dan sesudah perubahan, atau langkah singkat cara menguji manual.]

## Risiko & Rollback
[Risiko, mitigasi, serta cara membatalkan perubahan jika relevan. Hilangkan bagian ini jika tidak relevan.]
```

**Contoh PR parsial (ilustrasi):** `Terkait #42`. `T1` menambah endpoint pembatalan; `T2` (tampilan status) belum dikerjakan. Di bagian Verifikasi, tulis hasil aktual untuk API, misalnya “Lulus — order `PENDING` berubah menjadi `CANCELLED` setelah respons `200`”, dan “Belum dijalankan — pemeriksaan halaman detail menunggu `T2`”.

## Format Laporan Akhir

Gunakan format ini dalam Bahasa Indonesia untuk respons ke user, bukan untuk body PR.

```markdown
## Ringkasan
- **Sumber tugas:** [Tautan, path, atau ringkasan instruksi.]
- **Perubahan utama:** [Ringkasan perubahan dan keputusan penting.]
- **Cakupan:** [Nama base branch tujuan, SHA merge-base dan head, serta perubahan belum di-commit yang termasuk dalam hasil atau “Tidak ada”.]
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
