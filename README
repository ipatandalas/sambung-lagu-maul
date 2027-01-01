# sambung-lagu-maul

Skill produksi video **9:16 TikTok/Reels — Serial "Lomba Sambung Lagu"** (full song, multi-kamera iPhone + Canon EOS R7) yang menggabungkan insting editorial manual **`r1`** dengan pipeline teknis & animasi **`v4`**.

> Terpisah dari [`reels-maul`](https://github.com/ipatandalas/reels-maul) (khusus *deadpan voice-only micro-essay* tanpa BGM). Repo ini khusus serial **Lomba Sambung Lagu** dengan musik studio penuh, *audio ducking*, *color matching*, *kinetic typography*, dan *dynamic reframing*.

## Cara Pakai Cepat (untuk 10 Lagu Berikutnya)

1. Siapkan 1 folder proyek berisi:
   - File lagu studio penuh (`.m4a` / `.mp3` / `.wav`)
   - Folder `footage orang nyanyi/`
   - Folder `penonton atau lainnya/`
2. Buka folder di **Antigravity IDE** (set mode **`Turbo`**).
3. Copy-paste prompt ini + isi checklist-nya:

```text
Gunakan aturan di SKILL.md (sambung-lagu-maul) dan eksekusi langsung sampai selesai + QA akhir tanpa berhenti meminta persetujuan.

- Judul Lagu & Artis: [Isi Judul — Artis]
- File Audio Studio: [nama file audio]
- Urutan & Nama Peserta:
  1. [Nama 1]
  2. [Nama 2]
  3. [Nama 3]
  ...
- Folder Footage: footage orang nyanyi/ & penonton atau lainnya/
- Output Final: [nama_pendek]_full_v1.mp4
```

## Ringkasan Aturan Terkunci
- **Durasi:** Lagu studio penuh (`full song`), B-roll pada jeda instrumental.
- **Intro:** Gaya editorial kotak serif-miring asli editan manual **`r1`** + animasi halus & SVG tematik sesuai judul lagu.
- **Framing:** *Tight editorial framing* ala `r1` — proportional dynamic zoom (`1.15x–1.35x`) pada shot wide, tanpa *stretch*.
- **Color Match:** Acuan iPhone; jinakkan exposure/highlights Canon EOS R7 (`transpose=2` jika portrait tanpa metadata rotasi).
- **Typography & Ornamen:** Animasi per-kata ala CapCut (pop-in/slide/overshoot), tanpa `"teng teng"` (ganti ikon not `♪ ♫` vektor), emoji 👏 saat tepuk tangan, **TikTok Safe Zone** (`x: 70–940`, `yTop: 220–1440`).
- **Kartu Nama:** Wajib nama asli (tanpa placeholder), tampil hanya saat wajah penyanyi disorot, ulangi jika giliran panjang.
- **Export TikTok-Safe:** `1080×1920`, `30 fps`, H.264 High, **`yuv420p` (`color_range=tv`, `bt709`)**, **`-13` s.d. `-14 LUFS`**, **True Peak `<= -1.0 dBFS`**.

## Struktur Repo
```text
sambung-lagu-maul/
├── README.md
└── SKILL.md
```
