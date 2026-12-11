---
name: implement-issue
description: Mengimplementasikan GitHub issue berbahasa Indonesia secara bertahap di branch terpisah, memverifikasi setiap tugas, lalu membuka pull request berbahasa Indonesia yang terhubung ke issue. Gunakan ketika user meminta mengerjakan atau mengimplementasikan issue, atau membuat PR dari issue.
---

# Implement Issue

## Tujuan

Kerjakan issue sesuai rencana, tugas demi tugas, dengan verifikasi di setiap langkah, lalu hasilkan pull request yang mudah ditinjau. Jangan mengubah keputusan yang sudah final di issue tanpa persetujuan user.

## Kapan Skill Ini Dipakai

Gunakan ketika user meminta mengerjakan issue, mengimplementasikan issue, atau membuat PR dari issue.

Jangan gunakan jika issue belum memiliki rencana implementasi yang cukup jelas. Dalam kasus itu, arahkan user ke `create-issue` jika tersedia.

## Prasyarat

Sebelum mulai, pastikan:

- `gh` sudah login (`gh auth status`);
- working directory berada di repository yang benar;
- status git dipahami (`git status`), termasuk perubahan lokal yang belum di-commit.

Jika ada perubahan lokal yang tidak terkait, jangan mengubah atau memasukkannya ke PR. Tanyakan kepada user sebelum melanjutkan jika perubahan itu membuat pengerjaan tidak aman atau tidak dapat diisolasi. Ikuti instruksi repository (`AGENTS.md`, CONTRIBUTING, dan skill lokal) untuk memulai issue, memilih branch, dan menjalankan pemeriksaan. Instruksi proyek seperti `/start-issue <n>` didahulukan dari prosedur branch generik di bawah.

## Alur Kerja

### 1. Baca issue

Ambil issue dan komentarnya:

```bash
gh issue view <nomor> --json number,title,body,labels,comments
```

Pahami tujuan, ruang lingkup, keputusan final, tugas (T1, T2, ...), dependensi, kriteria penerimaan, dan komentar yang memperbarui rencana.

Periksa bahwa referensi dependensi ada dan tidak membentuk siklus. Jika urutan kerja tidak dapat ditentukan, laporkan masalahnya dan minta klarifikasi sebelum mengerjakan tugas yang terdampak.

Berhenti dan laporkan kepada user untuk kondisi berikut: perubahan keputusan arsitektur final di issue, operasi destruktif atau berisiko keamanan, pertanyaan terbuka yang belum dijawab, atau konflik besar dengan kode yang ada. Untuk detail teknis mikro yang tidak mengubah kontrak maupun scope, ambil keputusan paling konsisten dengan pola codebase lalu catat pilihan beserta dampaknya pada bagian `Keputusan Implementasi` di PR.

Jika sesi pengerjaan panjang atau melanjutkan dari sesi sebelumnya, periksa `git log` dan commit `T1..Tn` yang sudah ada agar tidak mengulang tugas yang telah selesai.

### 2. Siapkan branch terpisah

Ikuti alur repository terlebih dahulu. Jika tidak ada alur khusus dan working tree bersih, gunakan branch dasar default repository, perbarui dari remote bila sesuai, lalu buat branch issue.

Awalan branch:

- `feat/` untuk fitur baru;
- `fix/` untuk perbaikan bug;
- `refactor/` untuk refactor tanpa perubahan perilaku;
- `docs/` untuk dokumentasi saja.

Contoh: `feat/42-batalkan-order`. Jangan checkout atau menimpa branch yang memiliki perubahan lokal. Jangan memaksa nama branch `main` jika repository memakai branch dasar lain.

### 3. Kerjakan tugas satu per satu

Untuk setiap tugas:

1. Pastikan dependensinya selesai.
2. Baca file terkait dan pola acuan di issue.
3. Implementasikan hanya perubahan yang termasuk dalam tugas dan scope issue.
4. Tulis atau perbarui test sesuai kriteria penerimaan. Untuk perbaikan bug atau jalur gagal, pastikan test terbukti gagal lebih dahulu sebelum perbaikan diterapkan (atau verifikasi kondisi gagalnya) agar tidak menghasilkan test *false positive*.
5. Jalankan verifikasi yang disebut issue dan instruksi repository.
6. Cocokkan hasil dengan setiap kriteria penerimaan; centang hanya yang benar-benar terpenuhi.
7. Buat commit kecil untuk tugas atau unit logis yang selesai.

Selesaikan dan verifikasi tugas saat ini sebelum lanjut ke tugas berikutnya. Jika verifikasi gagal, telusuri dan perbaiki akar penyebabnya tanpa menghapus, melewati (`t.Skip`), melemahkan test, atau mematikan linter. Jika kegagalan berasal dari luar scope, catat dan nilai apakah PR perlu draft.

Catat perintah atau langkah verifikasi, hasil, dan exit code jika tersedia. Hasil hanya berlaku untuk keadaan kode saat pemeriksaan dijalankan; wajib jalankan ulang pemeriksaan terdampak setelah edit terakhir, perbaikan lint/review, atau rebase/merge. Hindari klaim spekulatif seperti “seharusnya lulus” atau menganggap linter lulus berarti build/test aman.

### 4. Commit

Gunakan commit kecil dan satu commit per tugas atau unit logis. Sertakan ID tugas pada pesan commit jika issue memilikinya.

Format:

```text
<tipe>(<T-ID>): <deskripsi singkat dalam Bahasa Indonesia>
```

Tipe yang dapat dipakai: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`.

Contoh: `feat(T1): tambah endpoint pembatalan order`.

### 5. Verifikasi akhir

Jalankan pemeriksaan akhir yang ditentukan issue dan repository, seperti build, test, typecheck, atau lint. Jangan mengarang perintah berdasarkan contoh bahasa pemrograman lain.

Pastikan bukti verifikasi mencakup keadaan kode akhir. Laporkan pemeriksaan yang gagal, belum dijalankan, atau tidak tersedia beserta alasannya.

Sebelum push, tinjau `git diff --stat`, diff perubahan, dan `git status`. Pastikan tidak ada kredensial atau file rahasia (`.env`, kunci privat), sisa kode debug (`console.log`, `print`, `fmt.Println`, `TODO` sementara), atau perubahan di luar scope.

### 6. Push dan buat pull request

Push branch issue dan buat PR yang menautkan issue. Tulis body ke file sementara yang unik agar format Markdown terjaga dan tidak bertabrakan antar sesi. Gunakan base branch repository yang benar.

Contoh:

```bash
PR_BODY_FILE=$(mktemp /tmp/pr-body-<nomor>-XXXXXX.md)
git push -u origin HEAD
gh pr create \
  --base <base-branch> \
  --title "<judul PR dalam Bahasa Indonesia>" \
  --body-file "$PR_BODY_FILE"
```

Jika implementasi belum selesai atau ada blocker, buat PR draft hanya jika hasil parsial masih layak ditinjau dan jelaskan blocker pada bagian Status. Jika tidak aman atau tidak bermakna untuk membuka PR, berhenti dan laporkan statusnya kepada user.

Jangan merge PR kecuali user meminta secara eksplisit. Jangan force-push ke branch dasar. Jangan menutup issue manual; gunakan `Closes #<nomor>` agar PR menutupnya saat merge.

### 7. Laporkan hasil

Berikan ringkasan singkat berbahasa Indonesia yang mencakup URL PR, tugas selesai/belum, perbedaan keputusan implementasi dari rencana, hasil verifikasi, serta temuan di luar scope yang layak menjadi issue terpisah.

Jika `gh` atau akses repository tidak tersedia, jangan mengklaim PR telah dibuat. Berikan ringkasan perubahan/status dan jelaskan blocker dengan jelas.

## Format Body PR

```markdown
## Ringkasan
Jelaskan apa yang berubah dan mengapa, dalam 2 sampai 4 kalimat.

## Status
- [x] Selesai / [ ] Draft (jelaskan blocker jika draft)

## Terkait Issue
Closes #<nomor>

## Perubahan per Tugas
- **T1**: [ringkasan perubahan]
  - `path/to/file`: [deskripsi]

## Keputusan Implementasi
Tidak ada perbedaan dari rencana.

## Cara Menguji
1. [Perintah atau langkah konkret yang benar-benar dijalankan]

## Hasil Verifikasi & Bukti
- [x] [Build/test/linter yang benar-benar lulus, sertakan ringkasan output atau before/after bila relevan]

## Risiko Merge & Rollback
*(isi bila relevan; hapus jika perubahan kecil dan mudah di-revert)*
- **Sifat perubahan:** Two-way door (mudah di-revert) / One-way door (mis. migrasi DB destruktif).
- **Blast radius & rollback:** [Area terdampak, kompatibilitas migrasi/flag, dan langkah pemulihan].

## Kriteria Penerimaan
- [x] T1: [kriteria yang terpenuhi]
- [ ] [Kriteria yang belum terpenuhi beserta alasannya]

## Di Luar Scope
- [Temuan yang sengaja tidak dikerjakan dan sebaiknya menjadi issue baru]

## Catatan untuk Reviewer
- [Bagian yang perlu perhatian khusus]
```

Sesuaikan body dengan template PR repository jika ada, tanpa menghilangkan informasi penting. Tandai pemeriksaan, kriteria, atau langkah uji sebagai selesai hanya jika benar-benar dijalankan pada kondisi kode akhir.

## Aturan

- Tulis judul dan body PR dalam Bahasa Indonesia.
- Patuhi keputusan final pada issue; minta persetujuan user sebelum mengubah keputusan arsitektur.
- Jaga perubahan tetap dalam scope issue; catat temuan di luar scope sebagai saran di PR.
- Jaga kebersihan commit: bebaskan dari rahasia, kode debug sementara, atau perubahan yang tidak terkait.
- Pertahankan keutuhan test dan linter; perbaiki akar masalah bila gagal alih-alih melemahkan pemeriksaan.
- Ikuti branch protection, workflow kontribusi, dan instruksi repository.
