# Protokol GitHub untuk Implement Task

Baca dan ikuti panduan ini hanya ketika sumber tugas berasal dari GitHub issue / feedback pull request, atau ketika user secara eksplisit meminta push, pembuatan PR, atau balasan review di GitHub.

## Sumber Tugas: GitHub Issue

1. Baca deskripsi dan komentar issue:
   - Dengan URL: `gh issue view "$ISSUE_URL" --json title,body,comments`
   - Dengan nomor saja: pastikan `ISSUE_REPO` (`host/owner/repo`), lalu jalankan `gh issue view "$ISSUE_NUMBER" --repo "$ISSUE_REPO" --json title,body,comments`. Tanyakan jika target ambigu.
2. Cocokkan revisi rencana dengan permintaan user, lalu buat branch kerja terpisah dari base yang benar sesuai aturan repo.
3. Jalankan rencana detail di issue atau dokumen tertaut sesuai ruang lingkup dan kriteria penerimaan. Pilih detail kode mengikuti pola repo tanpa mengubah kontrak; minta klarifikasi jika keputusan desain belum jelas.
4. Sebelum push, tinjau perubahan yang akan terlihat di PR dengan `git diff <base-ref>...HEAD` menggunakan ref base yang benar (bukan `git diff` tanpa ref).
5. Jika diminta membuka PR, gunakan base dan remote yang benar serta ikuti **Format Body PR** di bawah. Jika belum selesai atau verifikasi terblokir, buka draft PR hanya jika publikasi diminta dan hasil parsial layak ditinjau; jelaskan blocker.

## Sumber Tugas: Feedback Pull Request (GitHub)

### 1. Ambil metadata dan komentar PR
Tetapkan `PR_HOST`, `PR_REPO` (`owner/repo` tempat PR dibuka), dan `PR_NUMBER` dari referensi user; tanyakan jika ambigu. Gunakan target yang sama untuk membaca, memeriksa ulang, dan membalas PR.

```bash
gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json url,headRefOid,headRepository,headRepositoryOwner,headRefName,body,reviews,comments
gh api --hostname "$PR_HOST" --paginate "repos/$PR_REPO/pulls/$PR_NUMBER/comments"
```

- Cocokkan URL yang dikembalikan dengan target.
- Catat SHA head awal dan pasangan **repo sumber + branch sumber** (termasuk untuk fork). Repo sumber adalah tujuan push, bukan target API review.
- Jika ada issue acuan, baca dari URL issue itu sendiri.

### 2. Perbaiki dari head PR yang terverifikasi
- Kerjakan dari head PR yang terverifikasi. Ikuti aturan triase feedback di `SKILL.md`.
- Sebelum push, tinjau `git diff <head-awal-PR>..HEAD` dan setiap commit perbaikannya.
- Verifikasi ulang URL push dan branch tujuan terhadap repo sumber PR. Gunakan tujuan eksplisit:
  ```bash
  git push <remote-terverifikasi> HEAD:refs/heads/<branch-sumber>
  ```
  (jangan mengasumsikan `origin`).
- Jika head PR sudah berubah di remote, periksa perubahan baru dan ulangi verifikasi sebelum push. Jika tidak punya izin push, laporkan blocker.
- Pertahankan metadata PR (judul, body, label, reviewer, status draft/ready) apa adanya kecuali user meminta perubahan secara eksplisit.

### 3. Balas thread review (hanya jika diminta)
- Pastikan `$PARENT_COMMENT_ID` adalah ID komentar induk/root pada PR tersebut (`in_reply_to_id == null`), bukan ID komentar balasan atau komentar baru tingkat PR.
- Untuk balasan satu baris sederhana:
  ```bash
  gh api --hostname "$PR_HOST" --method POST \
    "repos/$PR_REPO/pulls/$PR_NUMBER/comments/$PARENT_COMMENT_ID/replies" \
    -f body="$REPLY_BODY"
  ```
- Untuk balasan multi-baris atau berisi karakter khusus/backtick, buat file JSON sementara dengan `mktemp /tmp/pr-reply.XXXXXX`, kirim dengan `--input "$REPLY_JSON"`, lalu hapus file sementara tersebut setelah selesai (`rm -f "$REPLY_JSON"`).
- Sebutkan apa yang diperbaiki, SHA yang sudah tersedia di PR bila ada, atau alasan belum ditangani. Jika push gagal atau belum dilakukan, jangan menyatakan perbaikan sudah tersedia di PR.
- Biarkan thread tetap terbuka kecuali user meminta penyelesaian (*resolve*).

## Protokol Publikasi GitHub (Push & PR)

Jalankan checklist ini sebelum push atau membuka PR.

### 1. Verifikasi commit final sebelum push
1. Catat SHA yang akan dikirim dan jalankan pemeriksaan relevan pada SHA itu dari working tree yang bersih. Jika ada perubahan lokal yang perlu dipertahankan, uji di worktree terpisah pada SHA tersebut.
2. Pastikan bukti uji berasal dari commit final (bukan snapshot dengan perubahan belum di-commit). Jika SHA berubah setelah verifikasi, ulangi pemeriksaan terdampak.
3. Periksa diff akhir **dan patch setiap commit** yang akan dikirim:
   ```bash
   git log -p --diff-merges=first-parent <ref-awal>..HEAD
   ```
   Gunakan ref terbaru yang terverifikasi pada branch tujuan, atau ref base remote untuk branch baru.
4. Hentikan push jika rentang belum pasti, atau jika ada perubahan di luar scope, kode debug sementara, atau rahasia pada commit mana pun dalam rentang (meski sudah dihapus di diff akhir).

### 2. Kesesuaian SHA jika publikasi bergantung pada review lokal
1. **Sebelum push atau membuka PR:** cocokkan SHA head lokal dan `merge-base` terhadap base branch tujuan yang terverifikasi dengan SHA di laporan review. Pastikan review mencakup commit final, bukan perubahan belum di-commit. Jika tidak cocok, hentikan publikasi dan tinjau ulang bagian yang belum tercakup.
2. **Tepat sebelum membuka PR:** verifikasi SHA branch sumber pada repo remote yang akan dipakai (termasuk fork):
   ```bash
   git ls-remote --exit-code "$SOURCE_REMOTE" "refs/heads/$SOURCE_BRANCH"
   ```
   Gunakan repo dan branch sumber tersebut secara eksplisit. Jika SHA remote berbeda dari head yang ditinjau atau tidak bisa diverifikasi, hentikan pembuatan PR.
3. **Setelah PR dibuat:** baca SHA base dan head dari metadata PR baru, lalu cocokkan SHA head serta `git merge-base "$PR_BASE_SHA" "$PR_HEAD_SHA"` dengan laporan review.
   - Jika objek commit belum tersedia lokal, ambil dari remote base atau sumber yang terverifikasi (jangan mengganti SHA PR dengan ref lokal yang mungkin usang).
   - Jika salah satu nilai berbeda atau tidak bisa diverifikasi, laporkan bahwa PR sudah dibuat tetapi hasil review sebelumnya tidak berlaku untuk diff saat ini; tinjau ulang sebelum menyatakan PR lolos review.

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
