# Protokol GitHub PR untuk Review Changes

Baca dan ikuti panduan ini hanya ketika meninjau **pull request GitHub (Mode PR)** atau ketika user meminta mengirim review ke GitHub.

## 1. Ambil Konteks dan Validasi Snapshot (Mode PR)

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

  Jika komentar inline tidak bisa diambil, laporkan batasannya; jangan menganggap temuan lama sudah selesai.
- **Baca issue tertaut:** ambil `ISSUE_URL` dari tautan issue itu sendiri agar issue lintas repo tidak tertukar, lalu baca beserta komentarnya:

  ```bash
  gh issue view "$ISSUE_URL" --json title,body,comments
  ```
- **Fallback versi `gh`:** jika `gh` tidak mendukung `closingIssuesReferences`, ulangi pembacaan tanpa field itu dan gunakan tautan eksplisit di body PR atau referensi dari user. Jika tidak menemukan acuan, lanjutkan berdasarkan konteks PR dan laporkan keterbatasannya; jangan menganggap tidak ada tautan yang tidak bisa diperiksa.
- **Baca aturan & kode pendukung pada revisi yang tepat:** ambil instruksi repo (`AGENTS.md`, `CONTRIBUTING.md`, style guide) dari `<BASE_SHA>` dan baca file konteks penuh dari `<HEAD_SHA>` (misalnya lewat `gh api --hostname "$PR_HOST" "repos/$PR_REPO/contents/<path>?ref=<SHA>" --jq '.content' | base64 -d`, atau `git show "<SHA>:<path>"` jika objek commit tersedia lokal) agar tidak keliru membaca working tree lokal yang berbeda revisi.

## 2. Periksa Bukti Verifikasi CI (Mode PR)

Baca `statusCheckRollup` dan bedakan check wajib dari opsional, misalnya:

```bash
gh pr checks "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --required
```

- Check wajib yang gagal memblokir merge; jelaskan jika penyebabnya tidak terkait diff.
- Untuk check opsional yang gagal, nilai dampak yang terbukti, bukan status merah saja.
- Bedakan hasil ini dari check yang masih berjalan atau tidak tersedia. Jika tidak bisa memastikan mana yang wajib, nyatakan batasannya dan jangan mengklaim semua syarat merge terpenuhi.

## 3. Kirim Review ke GitHub (Hanya Jika Diminta)

1. **Cek ulang SHA sebelum kirim:** periksa kembali SHA base dan head lewat API pada target PR yang sama. Jika salah satunya berubah sejak diff ditinjau, periksa kembali diff dan aturan yang terdampak, lalu perbarui temuan, lokasi, serta SHA. Jika tidak dapat menyelesaikannya, laporkan bahwa review belum selesai dan jangan kirim keputusan menyeluruh. Pengecekan ini mengurangi risiko perubahan bersamaan, tetapi tidak mengunci PR.
2. **Cek izin akun pembuat PR:** jangan kirim review formal sebelum pemeriksaan selesai. Jika akun aktif adalah pembuat PR, GitHub tidak mengizinkan `APPROVE`/`REQUEST_CHANGES` dari akun itu. Periksa:

   ```bash
   gh pr view "$PR_NUMBER" --repo "$PR_HOST/$PR_REPO" --json author -q .author.login
   gh api --hostname "$PR_HOST" user -q .login
   ```

   Jika login sama dengan author, gunakan event `COMMENT`, tetap tulis keputusan yang dimaksud pada body, dan jelaskan bahwa reviewer lain harus memberikan keputusan formal. Jangan mengklaim telah mengirim keputusan formal.
3. **Kirim review secara atomik:** gunakan **Format Body Review GitHub** di bawah untuk field `body`. Kirim body, event, dan seluruh komentar inline dalam satu panggilan GitHub API agar terikat pada satu `commit_id` dan tidak memecah notifikasi. Buat file sementara yang unik dan catat path yang dicetak:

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

   - Isi `event` dengan salah satu nilai `APPROVE`, `REQUEST_CHANGES`, atau `COMMENT` sesuai keputusan dan izin.
   - Gunakan `"side": "RIGHT"` untuk baris yang ditambah/tidak berubah pada sisi baru diff, dan `"side": "LEFT"` untuk baris yang dihapus pada sisi lama diff.
   - Jika tidak ada komentar inline, hilangkan field `comments` (atau kirim array kosong).
   - Pada panggilan Bash untuk pengiriman, isi `REVIEW_JSON` dengan path persis yang dicatat dan tetapkan kembali tuple target PR yang sama jika memakai shell baru:

   ```bash
   REVIEW_JSON='<path-yang-dicetak-mktemp>'
   gh api --hostname "$PR_HOST" --method POST "repos/$PR_REPO/pulls/$PR_NUMBER/reviews" --input "$REVIEW_JSON"
   rm -f "$REVIEW_JSON"
   ```
4. **Verifikasi hasil kirim:** periksa respons API dan SHA head setelah pengiriman. Jika head berubah, jelaskan bahwa review berlaku untuk commit yang ditinjau dan tinjau perubahan baru sebelum keputusan untuk head terbaru. Jika API menolak review (misalnya lokasi baris di luar hunk diff), perbaiki lokasi atau pindahkan catatan ke body review, dan jangan mengklaim keputusan terkirim sebelum API sukses.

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
- **[F1] 🔴 Blocker — `path/to/file:42` (`T[n]` jika ada):** [Masalah, dampak, saran perbaikan singkat, serta cara verifikasi untuk Blocker/Mayor.]
- [Beri ID berurutan `F2`, `F3`, ... dan kelompokkan sisanya menurut 🟠 Mayor, 🟡 Minor, atau 💭 Nit. Tulis “Tidak ada temuan.” jika memang tidak ada.]

## Verifikasi
- [Hasil uji atau check CI yang mendukung keputusan, sumber bukti (implementor / uji ulang / CI), serta pemeriksaan yang belum dilakukan atau bukti yang belum tersedia.]
```

**Contoh review parsial (ilustrasi):** `COMMENT` — draft menyatakan hanya mencakup `T1`; `T2` dan kriteria lintas tugas ditunda ke PR lain. Catat bahwa hasil `200` dan status `CANCELLED` dilaporkan implementor jika belum diuji ulang. Jika draft justru menjanjikan `T2` tetapi perubahan itu tidak ada, catat kriteria `T2` sebagai tidak terpenuhi dan gunakan `Request changes`.
