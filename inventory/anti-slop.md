# Peta sumber Anti-slop

## Identitas dan instalasi

- Entri `upstream.anti-slop` di [sources.toml](sources.toml), mencakup 7
  direktori (`skills/antislop`, `skills/antislop-code`,
  `skills/antislop-copywriting`, `skills/antislop-human`,
  `skills/antislop-layoutmobile`, `skills/antislop-pixel`,
  `skills/antislop-ui`) pada pin tercatat
  `823aa67efe896817bc6699769dd778f0dea04059`
  (`https://github.com/miqdadbadjuber/anti-slop`).
- `verified_revision` = **belum diverifikasi terhadap pin upstream** (tidak ada
  clone Git lokal `miqdadbadjuber/anti-slop` di mesin ini dan fetch
  jaringan/GitHub belum dijalankan). Salinan terpasang mencatat
  `skills/antislop/VERSION = 4.1.1`.
- `content_hash` gabungan (SHA-256 manifes 7 direktori terpasang, 27 berkas,
  urut byte menurut jalur relatif `skills/antislop*`) =
  `db42cb9969d0a4cb952ec1111321c1e109a009ae25d00412b72f701b43b373a0`.
- `content_hash` per direktori terpasang (format `SHA-256␠␠jalur\n` urut byte
  jalur relatif):
  - `skills/antislop` (2 berkas): `1f91e232023b39329f171efb078c5554d5fc0f465acfa79bdf4c33f59aeb338c`
  - `skills/antislop-code` (1 berkas): `5d1000da59fc9badd39e800d68dd807f0df0502e9f762daf7ac756edb69dfc04`
  - `skills/antislop-copywriting` (1 berkas): `aed9b5a34ffa42fdb7b1a7842275df09ec229f90a9bd24ec0c960b8822196b7d`
  - `skills/antislop-human` (6 berkas): `946caa19919250634377f4c48ed0c5817587560197a10264069b4b5fea110416`
  - `skills/antislop-layoutmobile` (1 berkas): `ec9119a98c7f65da0a80b86b7f3a8f44f3418c85e8684c43958a9a3621d63268`
  - `skills/antislop-pixel` (12 berkas): `e1bd131d8863d50af6e984aec699a45a26b42ca74d65eefe88a8268b9548f97d`
  - `skills/antislop-ui` (4 berkas): `83b3df80e26d8c26941d61325628397dcec6973aacb3120526214703258065ad`
- Status pemasangan di mesin ini: `terpasang` (kecocokan terhadap pin
  `823aa67e...` belum dikonfirmasi). Ketujuh direktori di
  `~/.agents/skills/antislop*` adalah direktori nyata tanpa `.git`, sedangkan
  ketujuh entri `~/.claude/skills/antislop*` adalah symlink yang menunjuk ke
  masing-masing direktori di `~/.agents/skills/antislop*`, sehingga mewakili
  **satu salinan fisik per direktori** (total 27 berkas: 11 `.md`, 12 `.py`,
  1 `.txt`, 3 tanpa ekstensi yaitu `VERSION` dan dua `LICENSE-web-quality-skills`).
- Pemeriksaan lintas jalur penemuan, plugin, dan cache lokal (`~/.agents/`,
  `~/.claude/` termasuk `~/.claude/plugins/`, `~/.codex/`, `~/.gemini/`,
  `~/.config/`, `~/.local/share/`, `~/.cache/`) tidak menemukan salinan skill
  ganda maupun plugin Anti-slop lain.
- **Konfigurasi runtime terpisah di `~/.config/antislop`** (bukan skill aktif
  dan tidak boleh disalin ke repo): menyimpan preferensi lokal pengguna
  (seperti mode tersimpan `during` yang dirujuk [UI.md](../UI.md)). Checkout
  AI Thinking masih mencatat sumber sebagai kandidat tanpa salinan kurasi di
  `skills/`.

## Komponen, dependensi, dan keputusan awal

Semua jalur relatif terhadap root upstream `miqdadbadjuber/anti-slop`.

| Direktori & berkas | Peran dan keterkaitan | Keputusan awal dan alasan |
| --- | --- | --- |
| `skills/antislop/` (`SKILL.md`, `VERSION`) | Modul inti Anti-slop (`v4.1.1`): aturan mode kerja (`during`, dll.), Delivery Gate, dan pengarah pemuatan modul turunan. | Pertahankan sebagai sumber aturan inti untuk kurasi filter UI di [UI.md](../UI.md). |
| `skills/antislop-ui/` (`SKILL.md`, `references/{CORE-WEB-VITALS,WEB-BASELINE}.md`, `LICENSE-web-quality-skills`) | Aturan UI/visual, warna, tata letak, gerak, serta performa halaman (`CORE-WEB-VITALS.md`, `WEB-BASELINE.md`). | Pertahankan sebagai modul utama pasangan `antislop` untuk alur [UI.md](../UI.md); petakan irisan/konfliknya dengan Unslop & Impeccable di Tahap 2. |
| `skills/antislop-human/` (`SKILL.md`, `references/{A11Y-PATTERNS,WCAG}.md`, `contrast-check.py`, `contrast-mcp.py`, `LICENSE-web-quality-skills`) | Panduan aksesibilitas (kontras, keyboard, fokus, state) dan dua skrip pemeriksa kontras berbasis **Python stdlib saja** (`os`, `re`, `sys`, `json` — tanpa dependensi pip eksternal). | Pertahankan instruksi dan evaluasi kedua skrip kontras (kandidat kuat untuk dipertahankan atau diuji kesetaraannya jika kelak ditulis ulang di Rust). |
| `skills/antislop-copywriting/` (`SKILL.md`) | Aturan penulisan copy UI, headline, CTA, dan pola anti-AI-writing. | Pertahankan sebagai modul opsional yang dimuat sesuai kebutuhan copywriting. |
| `skills/antislop-layoutmobile/` (`SKILL.md`) | Aturan reflow responsif dari ponsel ke desktop, grid, overflow, dan target sentuh. | Pertahankan sebagai modul opsional untuk audit/perbaikan tata letak mobile. |
| `skills/antislop-code/` (`SKILL.md`) | Kebersihan komentar kode (menghapus komentar AI-slop tanpa mengubah kode). | Pertahankan sebagai modul opsional terpisah di luar alur UI inti. |
| `skills/antislop-pixel/` (`SKILL.md`, `requirements.txt`, `scripts/{capture,diff,doctor,freeze,gate,measure,record,render,shots,spec}.py`) | Pipeline reproduksi UI 1:1 dan ekstraksi `design.md` dari screenshot/link/rekaman. Memerlukan Python + `playwright`, `pillow`, `numpy`, `scipy`, Chromium (`playwright install chromium`), opsional OCR (`pytesseract` / WinRT Windows), serta `ffmpeg`/`ffprobe` untuk mode rekaman layar. | Kecualikan dari paket Markdown portabel inti karena dependensi runtime eksternalnya berat; simpan hanya sebagai modul opsional terpisah bila dibutuhkan. |

## Provenance dan lisensi

- `inventory/sources.toml` mencatat lisensi utama `MIT` dan notice `LICENSE`,
  `skills/antislop-human/LICENSE-web-quality-skills`, serta
  `skills/antislop-ui/LICENSE-web-quality-skills`.
- **Terverifikasi lokal**: Kedua berkas `LICENSE-web-quality-skills` pada
  `antislop-human` dan `antislop-ui` identik byte demi byte dan berisi
  **MIT License — Copyright (c) 2026 Addy Osmani** (wajib dipertahankan saat
  impor/redistribusi materi turunan terkait).
- **Belum diperiksa pada pin**: Berkas `LICENSE` di root repo upstream
  `miqdadbadjuber/anti-slop` tidak ikut di dalam direktori terpasang
  `~/.agents/skills/antislop*`, sehingga teks `LICENSE` root pada pin
  `823aa67e...` belum dapat dibaca secara offline.
- **Tertahan (*held*) untuk impor/redistribusi**: Seluruh impor materi
  `upstream.anti-slop` ke `skills/` ditahan hingga pin `823aa67e...` dan
  `LICENSE` root upstream diverifikasi langsung dari clone/repo upstream.
  Ikuti [aturan atribusi koleksi](../licenses/README.md) saat kurasi/ekstraksi
  kelak diizinkan.

## Bukti dan cara verifikasi ulang

Hasil inspeksi statis lokal (tanpa menjalankan skrip, server MCP kontras,
Playwright, maupun aktivasi skill):

- Seluruh **27/27** berkas pada 7 direktori `~/.agents/skills/antislop*`
  dihitung manifes SHA-256-nya (`db42cb9969d0a4cb952ec1111321c1e109a009ae25d00412b72f701b43b373a0`).
- Validasi statis struktur & sintaks: **12/12** berkas `.py` valid secara
  sintaks (diperiksa via Python parser), `contrast-check.py` dan
  `contrast-mcp.py` terkonfirmasi hanya mengimpor pustaka standar Python,
  **6/6** tautan Markdown relatif lintas berkas valid (0 rusak), dan kedua
  `LICENSE-web-quality-skills` identik byte demi byte.
- Sweep jalur penemuan, plugin, dan cache lokal mengonfirmasi 1 salinan fisik
  per direktori (`~/.agents/skills/antislop*` + symlink
  `~/.claude/skills/antislop*`) serta 1 direktori konfigurasi lokal
  `~/.config/antislop` (bukan skill aktif).
- **Yang belum diverifikasi (blokir penutupan penuh DoD Tahap 1)**: pencocokan
  `content_hash` salinan terpasang terhadap blob Git pada pin
  `823aa67efe896817bc6699769dd778f0dea04059` dan pembacaan `LICENSE` root pada
  pin tersebut (membutuhkan clone upstream lokal atau akses jaringan GitHub).

Catatan model dan penalaran (untuk evaluasi [MODELS](../control/MODELS.md)):
pemetaan statis lokal ini dilakukan oleh `Gemini 4 Neon` (penalaran `low`);
verifikasi pin upstream & audit lintas model masih menunggu sesi berikutnya.

Untuk mengulang perhitungan `content_hash` gabungan 7 direktori secara lokal
(tanpa menulis `__pycache__`):

```sh
python3 -c '
import ast, hashlib
from pathlib import Path
base = Path.home() / ".agents/skills"
dirs = ["antislop", "antislop-code", "antislop-copywriting", "antislop-human", "antislop-layoutmobile", "antislop-pixel", "antislop-ui"]
items = []
for d in dirs:
    root = base / d
    for p in root.rglob("*"):
        if p.is_file() or p.is_symlink():
            if p.suffix == ".py":
                ast.parse(p.read_text(encoding="utf-8"))
            items.append((f"skills/{d}/{p.relative_to(root).as_posix()}", p))
items.sort(key=lambda x: x[0])
lines = [f"{hashlib.sha256(p.read_bytes()).hexdigest()}  {rel}\n" for rel, p in items]
print(hashlib.sha256("".join(lines).encode()).hexdigest(), len(lines))
'
```

**DoD Tahap 1 — 2/4 (50%, parsial — belum masuk pembilang Tahap 1).**
Kriteria 3 (pembedaan salinan/symlink/config lokal `~/.config/antislop` dan
keputusan awal per modul) serta kriteria 4 (peta & penahanan lisensi tersimpan
di `inventory/`) lulus. Kriteria 1 (verifikasi byte terhadap pin `823aa67e...`)
dan kriteria 2 (pemeriksaan `LICENSE` root pada pin) masih tertahan karena
ketiadaan clone Git upstream lokal / jaringan.
