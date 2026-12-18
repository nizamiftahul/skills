---
name: implement-task
description: Kerjakan dan verifikasi perubahan kode dari rencana Markdown atau dokumen lain, instruksi langsung, GitHub issue, atau feedback pull request. Gunakan untuk melaksanakan tugas, bukan menyusun rencana atau menilai PR.
---

# Implement Task

## Alur Kerja

1. **Pahami tugas.** Pilih bagian **Sumber Tugas** yang sesuai dan baca konteksnya. Periksa instruksi repository (`AGENTS.md`, `CONTRIBUTING.md`), status Git, dan pola kode/test yang relevan. Tentukan hasil, scope, kriteria selesai, urutan dependensi, dan apa yang user minta dipublikasikan. Tidak perlu memberi ID baru jika sumber tidak memakai ID. Minta klarifikasi jika target, dependensi, atau keputusan penting belum jelas. Jangan mengubah kontrak atau keputusan final, atau melakukan operasi destruktif, tanpa persetujuan.
2. **Isolasi perubahan.** Ikuti aturan branch dan commit repository. Lindungi perubahan lokal user: jangan menimpa atau menyertakannya; berhenti jika perubahan tugas tidak bisa diisolasi. Catat keadaan awal yang akan dipakai untuk memeriksa diff akhir. Saat melanjutkan sesi, cek riwayat commit dan pekerjaan yang sudah terverifikasi agar tidak mengulang tugas.
3. **Kerjakan dan cek tiap unit.** Selesaikan dependensi lebih dulu. Buat perubahan sekecil mungkin yang memenuhi kriteria. Untuk bug atau jalur gagal, tunjukkan kegagalan lewat test atau pengecekan relevan sebelum memperbaiki. Catat perintah, hasil, dan kriteria yang benar-benar terpenuhi. Perbaiki penyebab kegagalan tanpa melemahkan test atau linter. Jika membuat commit, pisahkan per unit logis dan cantumkan ID tugas atau temuan jika ada.
4. **Verifikasi keadaan akhir.** Jalankan pemeriksaan relevan sesuai sumber tugas dan repository; ulangi pemeriksaan terdampak setelah edit terakhir, rebase, atau merge. Tinjau `git status` dan diff aktual, termasuk perubahan lokal yang belum di-commit. Sebelum setiap push, periksa diff akhir **dan patch setiap commit** yang akan dikirim dengan `git log -p --diff-merges=first-parent <ref-awal>..HEAD`, termasuk perubahan yang hanya muncul pada merge commit. Gunakan ref terbaru yang terverifikasi pada branch tujuan, atau ref base remote untuk branch baru. Jangan push jika rentang belum pasti, atau jika ada perubahan di luar scope, debug sementara, atau rahasia dalam commit yang akan dikirim meski sudah dihapus dari diff akhir. Catat check yang gagal atau belum dijalankan beserta alasannya.
5. **Publikasikan sesuai permintaan.** Jika user tidak meminta push, PR, atau balasan GitHub, cukup serahkan hasil lokal. Untuk aksi GitHub yang diminta, cek repo dan izin; laporkan blocker jika aksi gagal. Jangan merge atau force-push tanpa instruksi eksplisit. Jika publikasi bergantung pada review lokal:
   - Sebelum push atau membuka PR, cocokkan SHA head lokal dan merge-base terhadap base branch tujuan yang telah diverifikasi dengan SHA laporan review. Pastikan review mencakup commit final, bukan perubahan belum di-commit. Jika tidak cocok, hentikan publikasi dan tinjau ulang bagian yang belum tercakup.
   - Tepat sebelum membuka PR, verifikasi SHA branch sumber pada repo remote yang akan dipakai, termasuk fork (`git ls-remote --exit-code "$SOURCE_REMOTE" "refs/heads/$SOURCE_BRANCH"`). Gunakan repo dan branch sumber itu secara eksplisit. Jika SHA remote tidak sama dengan head yang ditinjau atau tidak bisa diverifikasi, jangan buka PR.
   - Setelah PR dibuat, cek `headRefOid` dari PR yang baru dibuat. Jika berbeda dari SHA yang ditinjau atau tidak bisa diverifikasi, laporkan bahwa PR sudah dibuat tetapi hasil review belum berlaku untuk head PR; jangan menyatakan PR sudah lolos review.
6. **Laporkan hasil.** Tulis dalam Bahasa Indonesia: perubahan, kriteria selesai/belum, hasil verifikasi akhir, keputusan yang perlu diketahui, dan blocker. Untuk handoff ke `review-changes`, sertakan sumber tugas, ref atau SHA base dan head, dan perubahan yang masih belum di-commit. Bedakan hasil lokal dari yang sudah dipublikasikan. Jangan memilih model atau memulai review atas nama user.

## Sumber Tugas

### File, dokumen lain, atau instruksi langsung

Baca sumber yang dirujuk, termasuk kriteria dan file terkait. Jika tidak ada format tugas formal, gunakan hasil yang diminta sebagai kriteria yang dapat diperiksa. Tidak perlu `gh` untuk pekerjaan lokal. Jika user meminta PR, ikuti template repo dan praktik publikasi pada bagian **GitHub issue**, tanpa menambahkan tautan issue yang tidak ada.

### GitHub issue

- Gunakan `gh` pada repo issue yang benar. Baca deskripsi dan komentar, misalnya `gh issue view <nomor> --json title,body,comments`. Cocokkan revisi rencana dengan permintaan user, periksa referensi dependensi dan siklus, lalu gunakan branch kerja terpisah dari base yang benar sesuai aturan repo.
- Jalankan rencana detail di issue atau dokumen tertaut yang sesuai dengan ruang lingkup dan kriteria penerimaan. Pilih detail kode yang tidak mengubah kontrak sesuai pola repo. Jika ada keputusan desain, dependensi, atau verifikasi penting yang belum jelas, laporkan ID/judul tugas, temuan dari kode, dan keputusan yang masih dibutuhkan. Kembalikan bagian itu ke user atau perencana; jangan mengganti desain dengan tebakan. Tahan hanya tugas itu dan tugas yang bergantung padanya; lanjutkan tugas independen yang aman.
- Sebelum push, tinjau perubahan yang akan terlihat pada PR dengan `git diff <base-ref>...HEAD`, menggunakan ref base yang benar, bukan `git diff` tanpa ref.
- Jika diminta membuat PR, gunakan base dan remote yang benar. Isi judul dan body PR dalam Bahasa Indonesia; ikuti template repo, sertakan `Closes #<nomor>` untuk issue di repo yang sama (atau referensi lengkap untuk repo lain), perubahan per tugas, bukti uji, serta risiko dan rollback bila relevan. Jika belum selesai atau verifikasi terblokir, buka draft hanya jika publikasi diminta dan hasil parsial layak ditinjau; jelaskan blocker.

### Feedback pull request

- Baca metadata PR, review, komentar, dan issue acuan jika ada. Ambil komentar inline dengan `gh api --paginate 'repos/<owner>/<repo>/pulls/<nomor>/comments'` setelah mengganti placeholder dengan **repo tempat PR dibuka**. Catat SHA head awal dan pasangan **repo sumber + branch sumber** (`headRepository`, `headRepositoryOwner`, `headRefName`), termasuk untuk fork.
- Kelompokkan feedback menjadi valid, opsional, perlu klarifikasi, atau ditolak. Uji temuan terhadap kode dan kontrak yang ada; kerjakan temuan valid mulai dari dampak terbesar. Klarifikasi feedback yang ambigu atau bertentangan sebelum mengubah bagian terdampak. Catat alasan teknis bila temuan ditolak atau ditunda.
- Kerjakan dari head PR yang terverifikasi. Sebelum push, tinjau `git diff <head-awal-PR>..HEAD` dan commit perbaikannya. Verifikasi ulang URL push dan branch tujuan terhadap repo sumber PR; gunakan tujuan eksplisit seperti `git push <remote-terverifikasi> HEAD:refs/heads/<branch-sumber>`, bukan mengasumsikan `origin`. Jika head PR sudah berubah, periksa perubahan baru dan ulangi verifikasi sebelum push. Jika tidak punya izin, laporkan blocker.
- Jika diminta membalas, tempatkan balasan inline di thread asal (`POST /repos/{owner}/{repo}/pulls/{nomor}/comments/{id-komentar-induk}/replies`), bukan sebagai komentar baru tingkat PR. Sebutkan apa yang diperbaiki, SHA yang sudah tersedia di PR bila ada, atau alasan belum ditangani. Jika push gagal atau belum dilakukan, jangan menyatakan perbaikan sudah tersedia di PR. Biarkan thread terbuka kecuali user meminta penyelesaian.
