# Koleksi Skill AI

Kumpulan skill untuk membantu alur kerja pengembangan perangkat lunak dengan agen AI. Setiap skill memiliki instruksi dalam `SKILL.md` dan menghasilkan komunikasi berbahasa Indonesia.

## Skill tersedia

- [create-issue](skills/create-issue/SKILL.md) — menyusun rencana implementasi dan membuat GitHub issue.
- [implement-issue](skills/implement-issue/SKILL.md) — mengerjakan issue secara bertahap dan membuat pull request.
- [review-pr](skills/review-pr/SKILL.md) — meninjau pull request terhadap issue dan standar repository.

## Penggunaan

Salin direktori skill yang ingin digunakan ke direktori skill yang didukung agen AI Anda. Contohnya, untuk Codex, salin direktori tersebut ke `~/.codex/skills/`, lalu mulai ulang sesi agar skill ditemukan. Panggil skill berdasarkan namanya atau jelaskan pekerjaan yang sesuai dengan deskripsinya.

Ketiga skill menggunakan GitHub CLI (`gh`) untuk berinteraksi dengan GitHub. Pastikan `gh` terpasang, sudah diautentikasi, dan memiliki akses ke repository yang dituju saat melakukan tindakan di GitHub.
