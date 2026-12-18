# Koleksi Skill AI

Kumpulan skill untuk membantu alur kerja pengembangan perangkat lunak dengan agen AI. Setiap skill memiliki instruksi dalam `SKILL.md` dan menghasilkan komunikasi berbahasa Indonesia.

## Skill tersedia

Alur kerja GitHub: `create-issue` → `implement-task` → `review-pr`. Gunakan kembali `implement-task` untuk menerapkan feedback PR, lalu `review-pr` untuk meninjau ulang.

- [create-issue](skills/create-issue/SKILL.md) — menyusun rencana implementasi berbasis vertical slice (lengkap dengan kontrak interface, mode kegagalan, dan verifikasi terukur). Membuat GitHub issue hanya jika diminta.
- [implement-task](skills/implement-task/SKILL.md) — mengerjakan dan memverifikasi perubahan dari rencana Markdown atau dokumen lain, instruksi langsung, GitHub issue, atau feedback PR.
- [review-pr](skills/review-pr/SKILL.md) — meninjau pull request pada sumbu spesifikasi issue dan kualitas/standar kode, lalu mengirim review serta komentar inline secara atomik.

## Penggunaan

Salin direktori skill yang ingin digunakan ke direktori skill yang didukung agen AI Anda. Contohnya, untuk Codex, salin direktori tersebut ke `~/.codex/skills/`, lalu mulai ulang sesi agar skill ditemukan. Panggil skill berdasarkan namanya atau jelaskan pekerjaan yang sesuai dengan deskripsinya.

Contoh: “Kerjakan rencana di `docs/plan.md`” menggunakan `implement-task` tanpa GitHub CLI. Push, pembuatan PR, dan balasan review hanya dilakukan jika diminta. Untuk interaksi GitHub, pastikan `gh` tersedia, sudah diautentikasi, dan memiliki akses ke repository tujuan.

Jika sebelumnya memasang `implement-issue` atau `fix-review`, ganti direktori skill tersebut dengan `implement-task` agar pemicu lama tidak tumpang tindih.

## Catatan Riset

- [Perbandingan skill](research/perbandingan-skill.md) — catatan perbandingan koleksi skill ini terhadap Superpowers, Matt Pocock Skills, 100x Skills, dan ECC Skills beserta dasar peningkatannya.
