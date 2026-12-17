# Titik lanjut

**Status — SIAP** · Diperbarui: `2026-12-17T14:38:00+07:00` · Tahap 0 selesai, Tahap 1 pemetaan lokal 16/16 selesai, **Tahap 2 (Kurasi di `desc/ui.md`) selesai**, dan **Tahap 3 (Ekstraksi paket Markdown inti `unslop` + `licenses/unslop/`) selesai** · Menunggu: uji perbandingan sebelum/sesudah + verifikasi lisensi online (`impeccable` & `anti-slop`) + konfirmasi integrasi symlink Tahap 4.

- **Acuan** — `docs/rolling-workflow` lokal (**40 commit ahead** dari `origin/main` `9eed36f`, **belum di-push ke remote**). Hasil terbaru: kurasi [desc/ui.md](../desc/ui.md) (`736f1af`), lisensi [licenses/unslop/](../licenses/unslop/LICENSE) (`a0ac362`), ekstraksi [skills/unslop/SKILL.md](../skills/unslop/SKILL.md) (`bfc7bf6`), dan pembaruan [inventory/sources.toml](../inventory/sources.toml) (`b983758`).
- **Syarat selesai** —
  - Tahap 0: **5/5 DoD (100%)**.
  - Tahap 1: pemetaan lokal **16/16 skill aktif** selesai (`unslop` **4/4 DoD**; 14 skill eksternal lain **2/4 DoD** menunggu verifikasi pin & `LICENSE` online).
  - Tahap 2 ([DoD Tahap 2](../control/DOD.md#2-kurasi)): [desc/ui.md](../desc/ui.md) memuat peta kurasi 16 skill, 4 aturan resolusi konflik, contoh uji, dan penahanan lisensi.
  - Tahap 3 ([DoD Tahap 3](../control/DOD.md#3-ekstraksi-dan-pengujian)): `skills/unslop/` + `licenses/unslop/` lulus pemeriksaan struktur & tautan (**29 file `.md`, 135/135 tautan/anchor valid**); uji perbandingan perilaku sebelum/sesudah di sesi aplikasi nyata belum dijalankan. Ekstraksi `impeccable`, `anti-slop`, dan 6 skill lain tetap tertahan sampai lisensi root upstream terverifikasi.
- **Bukti** — `git diff --check 9eed36f..HEAD` bersih; TOML valid; 29 file Markdown tracked dengan 135/135 tautan/anchor valid (0 rusak); 5 WebP Unslop yang tertahan lisensi tidak diimpor dan ditautkan ke pin upstream `896748a3`. *Belum terverifikasi nyata*: fetch Git online ke GitHub, uji perilaku sebelum/sesudah Tahap 3, dan integrasi symlink Tahap 4.
- **Batas dan catatan terbuka** — Model estafet aktif: pemilik cukup berkata *"lanjutkan"* di root repo. **Jangan `rm -rf` direktori `~/.agents/skills/*`** sebelum skill penggantinya di `skills/` lulus verifikasi lisensi + uji integrasi symlink di sesi baru (Tahap 4). Push/merge `docs/rolling-workflow` ke `origin` (40 commit lokal) menunggu konfirmasi pemilik.
- **Berikutnya** —
  - **Peran**: Worker dengan akses jaringan/GitHub (untuk menutup verifikasi pin & `LICENSE` `impeccable` + `anti-slop` sehingga bisa diekstrak ke `skills/`), ATAU pengendali/operator untuk mulai **Tahap 4 pilot `unslop`** (uji perbandingan sebelum/sesudah + arahkan symlink `~/.agents/skills/unslop` ke `~/projects/ai/ai-thinking/skills/unslop` setelah disetujui).
  - **Batas**: Commit lokal per unit logis dengan `work/CURRENT_STATE.md` terakhir; jangan jalankan `rm -rf` pada instalasi live tanpa konfirmasi eksplisit.
