# Koleksi Skill AI

Kumpulan skill untuk membantu alur kerja pengembangan perangkat lunak dengan agen AI. Setiap skill memiliki instruksi dalam `SKILL.md` dan menghasilkan komunikasi berbahasa Indonesia.

## Skill tersedia

### Alur inti
- [create-issue](skills/create-issue/SKILL.md) — menyusun rencana implementasi, termasuk langkah dan verifikasi detail untuk tugas kompleks. Membuat GitHub issue hanya jika diminta.
- [implement-task](skills/implement-task/SKILL.md) — mengerjakan dan memverifikasi perubahan dari rencana, instruksi langsung, GitHub issue, atau feedback PR.
- [review-changes](skills/review-changes/SKILL.md) — meninjau diff lokal atau PR terhadap spesifikasi dan standar kode. Mengirim review serta komentar inline ke GitHub hanya jika diminta.

### Investigasi, riset, dan pematangan desain
- [diagnose-bug](skills/diagnose-bug/SKILL.md) — menginvestigasi bug, test flaky, atau regresi performa secara sistematis hingga akar masalah terverifikasi tanpa langsung mengubah kode produksi.
- [grill-spec](skills/grill-spec/SKILL.md) — menguji dan mematangkan ide fitur, asumsi, serta trade-off desain lewat tanya-jawab terstruktur sebelum menyusun rencana.
- [research-topic](skills/research-topic/SKILL.md) — melakukan riset teknis berbasis sumber primer atau kode nyata dan merangkum temuannya (opsional disimpan ke Markdown).

## Alur kerja

**Tahap awal (opsional, model kuat):** pakai `diagnose-bug` saat akar masalah bug/performa belum diketahui, `research-topic` saat butuh fakta dari dokumentasi resmi/codebase, atau `grill-spec` saat ide fitur masih samar dan perlu diuji sebelum direncanakan.

1. **Model kuat — rencana.** Gunakan `create-issue` untuk menetapkan desain dan kriteria penerimaan. Rencana detail untuk tugas kompleks termasuk dalam draft, bukan pekerjaan yang ditunda ke implementor.
2. **Model hemat — implementasi.** Gunakan `implement-task` untuk mengerjakan issue dan menjalankan test. Minta hasil lokal tanpa membuka PR agar diff, base/head, dan bukti verifikasi siap ditinjau.
3. **Model kuat — review.** Jalankan `review-changes` pada diff commit final terhadap base branch tujuan. Jika ada temuan, gunakan `implement-task` untuk memperbaiki dan tinjau ulang bagian yang berubah. Buka PR hanya untuk snapshot yang sudah ditinjau. Pakai mode PR jika butuh review di GitHub; review lokal tidak memenuhi syarat approval formal.

Pilih model secara manual sebelum setiap tahap (di Pi, gunakan `/model`). Skill tidak memilih atau mengganti model.

Seluruh skill memakai urutan laporan akhir yang sama: **Ringkasan → Verifikasi → Status Publikasi → Langkah Berikutnya**. Isi tetap sesuai tahap: diagnosis mencatat bukti reproduksi, riset mencatat sumber primer, pematangan desain mencatat fakta codebase, rencana menjelaskan cara menguji, implementasi mencatat hasil uji, dan review menilai bukti serta memberi keputusan. Pertahankan ID tugas dari rencana agar hasil implementasi dan review bisa ditelusuri. Format laporan ke user tidak menggantikan template issue atau PR.

## Penggunaan

### Pemasangan dengan `npx`

Pasang seluruh skill atau pilih secara interaktif menggunakan `npx skills`:

```bash
# Pilih skill dan agen secara interaktif
npx skills@latest add nizamiftahul/skills

# Pasang semua skill secara global tanpa prompt konfirmasi
npx skills@latest add nizamiftahul/skills --all -g -y

# Jika agen belum terdeteksi di daftar (contoh: pi), tentukan dengan -a
npx skills@latest add nizamiftahul/skills --all -g -a pi -y
```

### Pemasangan manual

Salin direktori skill yang ingin digunakan ke direktori skill yang didukung agen AI Anda.

Setelah terpasang, mulai ulang sesi agen agar skill ditemukan. Panggil skill berdasarkan namanya atau jelaskan pekerjaan yang sesuai dengan deskripsinya.

Contoh: “Kerjakan rencana di `docs/plan.md`” menggunakan `implement-task` tanpa GitHub CLI. Push, pembuatan PR, dan balasan review hanya dilakukan jika diminta. Untuk interaksi GitHub, pastikan `gh` tersedia, sudah diautentikasi, dan memiliki akses ke repository tujuan.

Jika sebelumnya memasang `implement-issue` atau `fix-review`, ganti dengan `implement-task`. Jika memasang `review-pr`, ganti dengan `review-changes` agar pemicu lama tidak tumpang tindih.
