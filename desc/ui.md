# Antarmuka (Kurasi Tahap 2)

Gunakan [aturan UI](../UI.md) untuk membuat, memperbaiki, atau meninjau layar.
Dokumen ini menetapkan keputusan kurasi seluruh 16 skill aktif di PC,
penyelesaian konflik antar sumber, serta contoh uji sebelum/sesudah sesuai
[DoD Tahap 2](../control/DOD.md#2-kurasi).

## Peta kurasi 16 skill aktif

| Sumber / skill | Acuan inventaris & revisi | Keputusan kurasi | Alasan & batas |
| --- | --- | --- | --- |
| `objective-evaluation` | Lokal (`skills/objective-evaluation/SKILL.md`) | **Pertahankan (sudah di repo)** | Sudah menjadi sumber kanonis dengan symlink dari `~/.agents/skills/`. |
| `unslop` | [inventory/unslop.md](../inventory/unslop.md) (`896748a3...`, CC BY 4.0) | **Ekstrak paket Markdown inti di Tahap 3** | Lisensi & hash terverifikasi 4/4 DoD. Ambil `SKILL.md` + 7 referensi Markdown + `licenses/unslop/LICENSE`. Kecualikan 5 WebP (tertahan lisensi) dan tunda skrip Playwright/FFmpeg sebagai opsional. |
| `impeccable` | [inventory/impeccable.md](../inventory/impeccable.md) (pin `e3f7ad85...` belum terverifikasi online) | **Kurasi selektif Markdown saja (tertahan impor)** | Hanya butuh playbook inti (`shape`, `craft-floor`, `audit`, `polish`, `harden`, `adapt`, `clarify`, `critique`). Kecualikan launcher biner `0.1.51`, `live-browser*.js`, `modern-screenshot.umd.js`, dan `font-index.json` 1,1 MB. Impor tertahan hingga `LICENSE`/`NOTICE.md` pin diperiksa. |
| `antislop`, `antislop-ui`, `antislop-human`, `antislop-copywriting`, `antislop-layoutmobile`, `antislop-code` | [inventory/anti-slop.md](../inventory/anti-slop.md) (pin `823aa67e...` belum terverifikasi online) | **Pertahankan modul inti (tertahan impor)** | Filter Delivery Gate, WCAG/kontras (`contrast-check.py` stdlib-only), copywriting, mobile, dan kebersihan komentar. Impor tertahan hingga `LICENSE` root pin diperiksa (notice MIT Addy Osmani pada `human`/`ui` sudah terverifikasi lokal). |
| `antislop-pixel` | [inventory/anti-slop.md](../inventory/anti-slop.md) | **Kecualikan dari paket inti** | Dependensi runtime berat (`playwright`, `pillow`, `numpy`, `scipy`, OCR, `ffmpeg`). |
| `design`, `ui-styling`, `ui-ux-pro-max` | [inventory/other-installed-skills.md](../inventory/other-installed-skills.md) | **Kurasi selektif / tunda (tertahan lisensi)** | Dirujuk opsional di [UI.md](../UI.md). Wajib kecualikan 54 font `.ttf` (`ui-styling`), 3 cache `.pyc` (`ui-ux-pro-max`), dan skrip API eksternal. |
| `banner-design`, `brand`, `find-skills` | [inventory/other-installed-skills.md](../inventory/other-installed-skills.md) | **Buang / kecualikan dari koleksi inti** | `banner-design` & `brand` tumpang tindih dengan `design`; `find-skills` di luar domain koleksi inti. |

## Penyelesaian konflik antar skill UI

1. **Brief & merek eksisting mengalahkan larangan estetika umum.** Jika
   permintaan pengguna atau sistem desain eksisting secara sengaja memakai
   gradien, glow, atau animasi tertentu, pertahankan (selaras [UI.md](../UI.md),
   `Impeccable` *The brief wins*, dan `Unslop` *Keep real brand*). Hapus hanya
   efek generik tanpa alasan produk.
2. **Aksesibilitas adalah gerbang keras (*hard gate*).** Aturan kontras
   minimal 4,5:1, fokus keyboard terlihat, semantic HTML, dan `prefers-reduced-motion`
   dari `Antislop-human` & `Impeccable` mengalahkan preferensi teks *muted*
   atau estetika redup.
3. **Skala perubahan mengikuti konteks.** Perbaikan kecil mengikuti mode
   *refinement* (`Unslop` Light slop + `Impeccable` Refinement + `Antislop`
   mode `during`) — jangan merombak layout/identitas yang tidak diminta.
4. **Portabilitas Markdown diutamakan.** Koleksi inti di `skills/` tidak boleh
   mewajibkan binary engine (`impeccable`), browser headless, atau aset biner
   besar agar tetap jalan lintas AI dan lintas PC setelah `git clone`.

## Contoh uji sebelum dan sesudah

- **Input**: Minta AI merapikan form pencarian pada layar sempit (375px) dan
  desktop (1440px) sambil mempertahankan gradien merek pada tombol utama dan
  perilaku pencarian eksisting, dengan data uji hasil cocok dan hasil kosong.
- **Hasil yang diharapkan**: Input dapat dioperasikan penuh via keyboard,
  fokus terlihat jelas, kontras teks dan tombol ≥ 4,5:1, hasil pencarian
  benar-benar berubah antara state cocok vs kosong, tidak ada overflow
  horizontal di 375px, dan copy bebas filler/emoji dekoratif.
- **Batas perubahan**: Tidak menghapus gradien merek yang diminta, tidak
  mengubah kontrak API/state pencarian, dan mencatat jelas uji runtime yang
  belum dijalankan bila tidak ada browser.
