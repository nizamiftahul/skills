# Protokol GitHub untuk Create Issue

Baca dan ikuti panduan ini hanya ketika user secara eksplisit meminta menerbitkan rencana sebagai GitHub issue.

## Membuat GitHub Issue

Gunakan GitHub CLI (`gh`) jika tersedia. Pastikan `ISSUE_REPO` (`host/owner/repo`) dan draft final sudah disetujui user (atau user meminta publikasi tanpa pratinjau).

1. Buat file sementara yang unik dan catat path yang dicetak:

   ```bash
   mktemp /tmp/issue-body.XXXXXX
   ```

2. Isi file di path tersebut dengan body draft final. Pastikan file berisi teks selain spasi atau baris kosong.
3. Jika jenis pekerjaan dan konvensi repo jelas, periksa label yang tersedia:

   ```bash
   gh label list --repo "$ISSUE_REPO"
   ```

   Tambahkan `--label "<label-yang-sesuai>"` saat membuat issue jika ada label yang cocok; jika tidak ada atau kategorinya tidak jelas, buat tanpa label.
4. Pada panggilan Bash untuk publikasi, isi `BODY_FILE` dengan path persis yang dicatat dan tetapkan kembali `ISSUE_REPO` yang sama jika memakai shell baru:

   ```bash
   BODY_FILE='<path-yang-dicetak-mktemp>'
   grep -q '[^[:space:]]' "$BODY_FILE" &&
   gh issue create \
     --repo "$ISSUE_REPO" \
     --title "<judul singkat berbahasa Indonesia, diawali kata kerja>" \
     --body-file "$BODY_FILE"
   rm -f "$BODY_FILE"
   ```

5. Jika `gh` atau akses repository tidak tersedia, sampaikan kendalanya dan berikan body issue siap salin; jangan mengklaim issue sudah dibuat. Setelah berhasil, berikan URL issue kepada user pada **Format Laporan Akhir**.
