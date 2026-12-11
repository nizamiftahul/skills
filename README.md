# Koleksi Skill AI

Kumpulan skill untuk membantu alur kerja pengembangan perangkat lunak dengan agen AI. Setiap skill memiliki instruksi dalam `SKILL.md` dan menghasilkan komunikasi berbahasa Indonesia.

## Skill tersedia

Alur kerja utama: `create-issue` → `implement-issue` → `review-pr` ⇄ `fix-review`.

- [create-issue](skills/create-issue/SKILL.md) — menyusun rencana implementasi berbasis vertical slice (lengkap dengan kontrak interface, mode kegagalan, dan verifikasi terukur) lalu membuat GitHub issue.
- [implement-issue](skills/implement-issue/SKILL.md) — mengerjakan issue tugas demi tugas di branch terpisah dengan bukti verifikasi pada keadaan kode akhir, lalu membuka pull request.
- [review-pr](skills/review-pr/SKILL.md) — meninjau pull request pada sumbu spesifikasi issue dan kualitas/standar kode, lalu mengirim review serta komentar inline secara atomik.
- [fix-review](skills/fix-review/SKILL.md) — memverifikasi dan memperbaiki temuan review pada pull request di branch terkait, lalu membalas komentar review secara faktual.

## Penggunaan

Salin direktori skill yang ingin digunakan ke direktori skill yang didukung agen AI Anda. Contohnya, untuk Codex, salin direktori tersebut ke `~/.codex/skills/`, lalu mulai ulang sesi agar skill ditemukan. Panggil skill berdasarkan namanya atau jelaskan pekerjaan yang sesuai dengan deskripsinya.

Keempat skill menggunakan GitHub CLI (`gh`) untuk berinteraksi dengan GitHub. Pastikan `gh` terpasang, sudah diautentikasi, dan memiliki akses ke repository yang dituju saat melakukan tindakan di GitHub.

## Catatan Riset

- [Perbandingan skill](research/perbandingan-skill.md) — catatan perbandingan koleksi skill ini terhadap Superpowers, Matt Pocock Skills, 100x Skills, dan ECC Skills beserta dasar peningkatannya.
