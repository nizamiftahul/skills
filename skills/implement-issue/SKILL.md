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

Berhenti dan laporkan kepada user jika ada konflik dengan kode yang ada, file/modul acuan tidak ditemukan, pertanyaan terbuka belum dijawab, atau implementasi memerlukan keputusan yang tidak tercatat. Jangan menebak keputusan arsitektur yang seharusnya ditetapkan di issue.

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
4. Tulis atau perbarui test sesuai kriteria penerimaan.
5. Jalankan verifikasi yang disebut issue dan instruksi repository.
6. Cocokkan hasil dengan setiap kriteria penerimaan; centang hanya yang benar-benar terpenuhi.
7. Buat commit kecil untuk tugas atau unit logis yang selesai.

Jangan lanjut ke tugas berikutnya sebelum tugas saat ini selesai dan terverifikasi. Jika verifikasi gagal, telusuri dan perbaiki penyebabnya. Jangan menghapus, melewati (`t.Skip`), melemahkan test, atau mematikan linter semata-mata agar pemeriksaan lulus. Jika kegagalan berasal dari luar scope, catat dan nilai apakah PR perlu draft.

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

Sebelum push, tinjau diff dan `git status`. Pastikan tidak ada kredensial atau file rahasia seperti `.env`, kunci privat, atau perubahan yang tidak terkait.

### 6. Push dan buat pull request

Push branch issue dan buat PR yang menautkan issue. Tulis body ke file sementara agar format Markdown terjaga. Gunakan base branch repository yang benar.

Contoh:

```bash
git push -u origin HEAD
gh pr create \
  --base <base-branch> \
  --title "<judul PR dalam Bahasa Indonesia>" \
  --body-file /tmp/pr-body.md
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

## Hasil Verifikasi
- [x] [Build/test/linter yang benar-benar lulus]

## Kriteria Penerimaan
- [x] T1: [kriteria yang terpenuhi]
- [ ] [Kriteria yang belum terpenuhi beserta alasannya]

## Di Luar Scope
- [Temuan yang sengaja tidak dikerjakan dan sebaiknya menjadi issue baru]

## Catatan untuk Reviewer
- [Bagian yang perlu perhatian khusus]
```

Sesuaikan body dengan template PR repository jika ada, tanpa menghilangkan informasi penting. Jangan menandai pemeriksaan, kriteria, atau langkah uji sebagai selesai jika tidak benar-benar dijalankan.

## Aturan

- Judul dan body PR wajib berbahasa Indonesia.
- Jangan mengubah keputusan final pada issue tanpa persetujuan user. Jika keputusan harus berubah, berhenti dan minta arahan.
- Jangan mengerjakan hal di luar scope; catat sebagai saran di PR.
- Jangan commit rahasia atau perubahan yang tidak terkait.
- Jangan menghapus atau melemahkan test yang gagal.
- Ikuti branch protection, workflow kontribusi, dan instruksi repository.
