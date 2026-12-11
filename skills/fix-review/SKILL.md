---
name: fix-review
description: Menindaklanjuti dan memperbaiki temuan hasil review pada pull request GitHub secara terverifikasi di branch PR terkait, lalu membalas komentar review dalam Bahasa Indonesia. Gunakan ketika user meminta memperbaiki feedback review PR, menanggapi komentar reviewer, atau menyelesaikan Request changes pada PR.
---

# Fix Review

## Tujuan

Tindak lanjuti temuan review pada pull request secara teknis, objektif, dan terverifikasi. Pastikan setiap perbaikan benar-benar menyelesaikan akar masalah tanpa merusak perilaku yang ada, dan setiap penolakan saran disertai alasan teknis yang jelas.

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta memperbaiki temuan review PR, menanggapi komentar reviewer, atau menyelesaikan status *Request changes*.

Jangan gunakan untuk membuat PR baru dari issue (gunakan `implement-issue` jika tersedia) atau meninjau PR orang lain (gunakan `review-pr` jika tersedia).

## Prasyarat

Sebelum mulai, pastikan:

- `gh` sudah login (`gh auth status`);
- working directory berada di repository yang benar;
- status git dipahami (`git status`), termasuk perubahan lokal yang belum di-commit.

Jika ada perubahan lokal yang tidak terkait, jangan mengubah atau memasukkannya ke commit perbaikan. Ikuti instruksi repository (`AGENTS.md`, `CONTRIBUTING.md`, dan skill lokal).

## Prinsip Utama

1. **Verifikasi sebelum mengubah.** Periksa setiap temuan terhadap kode nyata, test, dan issue acuan — hindari *blind fix* atau persetujuan basa-basi.
2. **Klarifikasi dulu bila ambigu.** Jika ada item feedback yang tidak jelas dan berpotensi memengaruhi item lain, tanyakan sebelum mengimplementasikan.
3. **Kebenaran teknis di atas kenyamanan.** Jika saran reviewer keliru secara teknis, melanggar keputusan final issue, merusak kompatibilitas, atau melanggar YAGNI, tolak secara sopan dengan bukti teknis.
4. **Satu temuan, satu verifikasi.** Kerjakan perbaikan secara terurut, uji masing-masing, lalu jalankan pemeriksaan akhir pada keadaan kode terbaru.
5. **Jaga batas scope.** Perbaikan hanya menyasar temuan review yang valid; saran fitur baru di luar scope issue dicatat untuk follow-up.

## Alur Kerja

### 1. Ambil konteks PR dan seluruh komentar review

Ambil metadata PR, review, komentar umum, dan komentar inline:

```bash
gh pr view <nomor> --json number,title,body,headRefName,baseRefName,headRefOid,closingIssuesReferences,reviews,comments,statusCheckRollup
gh api repos/{owner}/{repo}/pulls/<nomor>/comments
```

Jika PR menautkan issue, baca juga issue acuan (`gh issue view <nomor-issue> --json title,body,comments`) agar keputusan arsitektur final dan ruang lingkup tetap terjaga.

### 2. Evaluasi dan klasifikasikan setiap temuan

Baca seluruh komentar sebelum mengubah kode apa pun. Kelompokkan setiap temuan ke dalam salah satu kategori:

- **Valid & wajib diperbaiki:** Blocker, bug, celah keamanan, kriteria penerimaan issue yang belum terpenuhi, atau Mayor yang berdampak nyata.
- **Valid & opsional (Minor/Nit):** Perbaikan kecil yang aman dan cepat tanpa melebarkan scope.
- **Ambigu / butuh keputusan user:** Feedback tidak jelas, saling bertentangan, atau bertabrakan dengan keputusan final pada issue.
- **Perlu ditolak (*pushback*):** Keliru untuk stack/codebase ini, merusak fungsi/kompatibilitas yang ada, atau melanggar YAGNI/scope.

Jika ada temuan yang ambigu atau bertentangan dengan keputusan final issue, berhenti sejenak dan konfirmasi ke user sebelum mengubah kode.

### 3. Pastikan berada di branch PR yang tepat

Pastikan working tree bersih dan berada di branch `headRefName` milik PR (checkout atau tarik perubahan terbaru dari remote bila perlu). Hindari menimpa perubahan lokal yang belum di-commit dan hindari force-push ke branch bersama tanpa instruksi eksplisit.

### 4. Kerjakan perbaikan secara terurut

Urutkan pengerjaan dari dampak terbesar:

1. **Blocker & perbaikan kegagalan CI** (bug, keamanan, acceptance criteria).
2. **Mayor** (logika, performa, maintainability signifikan).
3. **Minor / Nit** yang disetujui untuk diterapkan.

Untuk setiap item perbaikan:

1. Baca konteks file dan test terkait.
2. Untuk bug atau celah perilaku, tambahkan atau perbarui test yang mereproduksi masalahnya lebih dahulu dan pastikan test gagal sebelum perbaikan diterapkan (atau verifikasi jalur gagalnya).
3. Terapkan perbaikan seminimal mungkin sesuai akar masalah tanpa mengubah bagian di luar scope.
4. Jalankan verifikasi relevan dan baca output serta exit code-nya.
5. Buat commit kecil yang jelas (satu commit per temuan atau kelompok temuan logis).

Format pesan commit:

```text
fix(review): <deskripsi singkat perbaikan dalam Bahasa Indonesia>
```

### 5. Verifikasi akhir

Jalankan pemeriksaan proyek yang relevan (build, typecheck, lint, test) pada **keadaan kode akhir** setelah seluruh perbaikan selesai. Wajib jalankan ulang pemeriksaan terdampak setelah edit terakhir.

Tinjau `git diff --stat`, diff perubahan, dan `git status`. Pastikan tidak ada rahasia, sisa kode debug, atau perubahan di luar temuan review.

### 6. Push dan balas komentar review

Push commit perbaikan ke branch PR:

```bash
git push origin HEAD
```

Balas setiap komentar inline **langsung di thread komentarnya**, bukan sebagai komentar top-level baru:

```bash
gh api repos/{owner}/{repo}/pulls/<nomor>/comments/<comment-id>/replies \
  -f body="<balasan ringkas berbahasa Indonesia, sertakan SHA commit perbaikan bila diubah>"
```

Untuk ringkasan tindak lanjut secara keseluruhan (misalnya menanggapi review utama atau merangkum beberapa perbaikan sekaligus), tulis ke file sementara yang unik lalu kirim komentar PR:

```bash
REPLY_FILE=$(mktemp /tmp/pr-reply-<nomor>-XXXXXX.md)
gh pr comment <nomor> --body-file "$REPLY_FILE"
```

Jangan mengklaim komentar terkirim jika perintah API gagal. Jangan menutup atau me-resolve thread secara paksa kecuali diminta; biarkan reviewer memverifikasi.

### 7. Laporkan kepada user

Berikan ringkasan singkat berbahasa Indonesia yang mencakup:

- daftar temuan yang diperbaiki beserta SHA commit-nya;
- temuan yang ditolak atau ditunda beserta alasan teknisnya;
- hasil verifikasi akhir (perintah, status, dan pemeriksaan yang belum/tidak bisa dijalankan);
- URL PR dan apakah PR sudah siap di-review ulang (`review-pr`).

## Format Ringkasan Balasan PR

```markdown
## Tindak Lanjut Review

### Diperbaiki
- **`path/to/file:42`** — [Ringkasan perbaikan] (`<sha-pendek>`).

### Tidak Diterapkan / Diskusi
- **`path/to/file:87`** — [Alasan teknis atau pertanyaan klarifikasi].

### Verifikasi
- [x] `[perintah verifikasi]` — lulus pada `<sha-terakhir>`.
```

Hilangkan bagian yang kosong agar balasan tetap ringkas.

## Aturan Penulisan

- Tulis seluruh balasan dalam Bahasa Indonesia yang netral, sopan, dan faktual.
- Hindari respons basa-basi (seperti “Anda benar sekali!” atau permintaan maaf berlebihan); nyatakan fakta perbaikan atau alasan teknis secara langsung.
- Sertakan SHA commit singkat saat menyatakan temuan telah diperbaiki.
- Jangan mengklaim perbaikan atau verifikasi lulus sebelum dijalankan pada keadaan kode akhir.
- Jangan merge PR kecuali user meminta secara eksplisit.
