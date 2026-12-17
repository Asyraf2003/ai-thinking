# AI Thinking

Koleksi prinsip kerja dan skill AI pribadi. Tujuannya agar hasil kurasi
bisa disunting, dipakai lintas aplikasi, dan dipulihkan dari Git setelah
berganti perangkat.

## Mulai di sini

- **Melanjutkan pekerjaan** — baca [AGENTS.md](AGENTS.md) dan
  [titik lanjut](work/CURRENT_STATE.md). Ikuti [panduan pindah sesi](work/README.md)
  bila model atau PC berganti.
- **Mengerjakan satu unit** — ikuti [alur kerja](control/WORKFLOW.md)
  dan periksa [kriteria selesai](control/DOD.md) sesuai tahap.
- **Memahami arah proyek** — baca [prinsip kerja](PERSONALITY.md),
  [blueprint](control/BLUEPRINT.md) dan [pemilihan model](control/MODELS.md).
- **Meninjau koleksi** — periksa [aturan inventaris](inventory/README.md),
  [inventaris](inventory/sources.toml), [deskripsi UI](desc/ui.md), dan
  [aturan atribusi](licenses/README.md).

## Memakai koleksi

```sh
git clone https://github.com/Asyraf2003/ai-thinking.git
cd ai-thinking
```

Beri aplikasi AI akses ke checkout dan arahkan ke [AGENTS.md](AGENTS.md).
Untuk penilaian berbasis bukti, gunakan
[Objective Evaluation](skills/objective-evaluation/SKILL.md).
[Aturan UI](UI.md) membutuhkan skill eksternal yang tercantum di inventaris.
Clone memulihkan file yang disimpan di Git. Pemasangan ke masing-masing
aplikasi mengikuti mekanisme aplikasi tersebut.
