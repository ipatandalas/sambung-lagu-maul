---
name: sambung-lagu-maul
description: Produce, color-match, sync, animate, QA-check, and revise full-song 9:16 TikTok/Reels multi-camera "Lomba Sambung Lagu" videos in Maul's locked workflow (r1 editorial framing + v4 technical & kinetic pipeline). Use when starting a new Sambung Lagu episode, pasting footage/audio folders, or requesting revisions for the series.
---
# sambung-lagu-maul

Locked production skill for Maulana Ardi's **9:16 TikTok/Reels "Lomba Sambung Lagu"** series (full-song, multi-camera iPhone + Canon EOS R7, CapCut-style kinetic typography, automated color match, and editorial dynamic reframing).

> **Why separate from `reels-maul`?** `reels-maul` is deadpan voice-only micro-essay (no BGM, black intertitles, Tape FX). **`sambung-lagu-maul`** is **full studio music + live multi-cam vocals + audio ducking + editorial reframing + dynamic typography**.

---

## 0. Mandatory Input Checklist (Fill Before Rendering!)

Always ask for or confirm these **4 items** before starting a render so there are zero placeholder name-card revisions:

- [ ] **Judul Lagu & Artis** (e.g., `Wali — Ada Gajah di Balik Batu`)
- [ ] **File Audio Studio Penuh** (`.m4a` / `.mp3` / `.wav`, full duration)
- [ ] **Daftar Nama Peserta SESUAI URUTAN TAMPIL** (e.g., `1. Pak Maulana`, `2. Pak Yanuar`, `3. Ibu Yuyun`, `4. Pak Raihan`, `5. Bu Marlidha`) — **NEVER** invent or use placeholder labels like `"PESERTA 5 • FINAL ROUND!"`
- [ ] **Folder Footage** (e.g., `footage orang nyanyi/`, `penonton atau lainnya/`) + optional manual reference edit (like `r1.mp4`)

If the user supplies all items above, **execute end-to-end immediately in Turbo/Auto mode** without stopping to ask for mid-run approval.

---

## 1. Visual & Editorial Framing Standard (Locked from `r1` + `v4`)

### Format & Delivery (TikTok / IG Reels Safe)
- Resolution: **`1080×1920`** (9:16 portrait), **`30 fps`**
- Codec: **H.264 High Profile** (`libx264`), clean HD (no vignette)
- Pixel format & color range (**MANDATORY**): **`yuv420p`**, **`color_range=tv` (limited-range)**, **`color_space=bt709`** (prevents TikTok/IG contrast crush from Canon full-range `yuvj420p`)
- Target bitrate: ~`12–14 Mbps` (or `CRF 18`)

### Editorial Framing Philosophy (Learned from Manual `r1` vs. Automated `v3/v4`)
- **Faces & expressions lead every cut** (Walter Murch priority: Emotion > Story > Rhythm). Do NOT leave singers tiny inside wide canopy/tarp shots.
- **Proportional Dynamic Zoom & Re-framing (`1.15x–1.35x`):**
  - On wide singing shots where the singer's face/upper body is small, apply **proportional scale/crop (`1.15x–1.35x`)** centered on the face/upper body — **NEVER non-uniform stretch/distort**.
  - Cut excess empty ceiling/canopy space so reactions feel close and alive, like `r1`.
  - Mix natural framing rhythm: gentle **push-in** on emotional/chorus builds, **pull-out** for crowd reactions/stage context, and occasional **punch-in** on comedic/mistake beats.
  - Keep heads uncropped and clear of TikTok UI & top/bottom text safe zones.

### Camera Handling & Color Matching (iPhone + Canon EOS R7)
- **Orientation auto-check (MANDATORY):** Inspect contact sheets for every camera batch.
  - iPhone `.MOV` (`hevc`): typically native portrait (`ROT = -90`).
  - Canon EOS R7 `.MP4` (`h264`, 50fps): recorded portrait **without rotation metadata** — apply **`transpose=2` (90° CCW)** after verifying on contact sheet.
- **Color Correction & Grading (One Cohesive Tone):**
  - Use **iPhone clips as the color/exposure reference**.
  - Tame Canon EOS R7 clips (which run bright/overexposed): lower exposure & highlights (`curves`), balance shadows/contrast and white balance to match skin tones & white shirts across both cameras.
  - Apply subtle unifying color grading across all clips so cuts between iPhone and Canon feel seamless.

---

## 2. Intro Title, Name Cards & Motion Graphics

### Intro Title Style — Maul's Original `r1` Editorial Style (`00:00–00:12`)
- **Default intro visual style:** Clean, tasteful **editorial serif-italic boxed card** inspired by Maul's manual `r1` edit:
  - Crisp white/light stacked slightly angled cards with thin dark ink outline (`Lomba` / `Sambung Lagu` in elegant italic serif) and clean tagline beneath (`lirik & nada dijual terpisah`).
  - Add subtle **twinkling corner sparkles** and smooth animated entrance/exit (never static).
- **Song title reveal (`~00:04–00:12`):** Show **`[Artis] — [Judul Lagu]`** clearly inside the safe zone with smooth animated **vector/SVG thematic accents** tailored to the **current song's title/theme** (e.g., elephant + rock for *Ada Gajah di Balik Batu*; switch motif for every new song).

### Singer Name Cards (`nametag`) — Strict Rules (from `v4`)
- **Exact names only** from the Input Checklist (never generic labels like `"PESERTA 5 • FINAL ROUND!"`).
- Place in upper safe zone (e.g., `yTop ≈ 265px`, `x` centered in `[70..940]`), consistent pill design across singers (distinct clean pastel accent per singer or rotating `SKY`/`PINK`/`MINT`/`YELLOW`).
- **Timing rule (CRITICAL):**
  - Show the `nametag` **ONLY while that singer is visibly on screen / singing** — NEVER over an unrelated crowd cutaway before they appear.
  - If a singer has a long turn or returns after a break/other clip, **re-display their `nametag`** at the re-entry timestamp (e.g., `Pak Raihan` at `02:47` AND `03:27`).
  - Verify **zero collision** with callouts/headlines (stagger start/end cleanly).
- Keep comic callouts (e.g., `"SUARA PALING AMAN!"`, `"SALAH LIRIK!!"`) accurately assigned to the **right singer**.

### Online Editing Ornaments & Rhythm Graphics
- **NO literal `"teng teng teng teng"` text.** Replace instrumental hits/pre-chorus beats with **animated vector music notes (`♪ ♫`)** bouncing smoothly with sine/beat easing (no stiff linear snapping).
- **Applause moments:** Add high-resolution **Apple Color Emoji 👏** inside a tight circular badge with radial impact bursts & sparkles, timed precisely to the actual applause duration.
- Add subtle editorial ornaments (sparkle accents, animated underline sweeps, small reaction badges) proportionally without cluttering faces.

---

## 3. Kinetic Typography & TikTok Safe Zone

### TikTok Safe Zone (`1080×1920`, MANDATORY)
- Safe horizontal band: **`x ∈ [70 .. 940]`** (center ≈ `505px`, max text width `770px` with overshoot headroom)
- Safe vertical band: **`yTop ∈ [220 .. 1440]`**
  - Upper badges/callouts: `yTop ≈ 240–345px`
  - Main bottom lyrics: `yTop ≈ 1130–1310px` (never buried under TikTok caption bar)

### CapCut-Style Per-Word Animation (NEVER Static Text)
- Every lyric line MUST animate dynamically like CapCut text:
  - Staggered **per-word pop-in** (`easeOutBack` overshoot) + subtle slide-up (`easeOutCubic`)
  - Gentle rhythmic scale punch/bounce on emphasized keywords
  - Smooth fade/scale exit (never harsh jump disappearance)
- **Full song coverage check:** Audit every verse/chorus/bridge timestamp so **no lyric section is accidentally skipped** (e.g., the `01:48` fix in v3). Use balanced **2–3 line stacks** with clear vertical spacing on dense lyrics.
- Mix fonts cleanly for editorial poster readability (Display Bold + Italic Serif accent + Condensed where helpful), dark outline + tight shadow for bright outdoor legibility.

---

## 4. Audio Pipeline (Full Song + Dynamic Ducking)

- **Default duration: FULL SONG** (exact studio audio length, with B-roll/crowd reactions covering instrumental breaks).
- **Multi-camera sync:** Use FFT cross-correlation (`sync_audio.swift` / `sync_results.json`) to align iPhone & Canon clips to the studio track with sub-second precision.
- **Dynamic audio ducking:** Keep live singer vocals & crowd laughter crisp in front during active singing/funny moments; smoothly raise studio track during instrumental/B-roll sections.
- **Mastering targets (MANDATORY):**
  - Integrated Loudness: **`-13.0` to `-14.0 LUFS`** (never hot like `r1`'s `-8.5 LUFS`)
  - True Peak: **`<= -1.0 dBFS`** (apply `loudnorm TP=-1.5` + `alimiter -1.6dB` before AAC encode so post-AAC peak stays safely below `-1.0 dBFS`)
  - Output codec: **AAC LC, `48 kHz`, stereo, `~192 kbps`**

---

## 5. Execution Workflow, Versioning & Mac Hygiene

1. **Inspect & Map:** Probe all clips (`ffprobe`), check rotation metadata, generate contact sheets, verify song duration & structure, and map every singer's exact appearance timestamps.
2. **Sync & Build:** Reuse proven scripts inside `render_work/` (`sync_audio.swift`, `build_video_*.py`, `kinetic_overlay_*.swift`). Never overwrite earlier renders — save each version cleanly (`<song>_v1.mp4`, `<song>_v2.mp4`, ...).
3. **Self-Check Before Final Render:** Render PNG previews of intro card, kinetic lyric stack, SVG/emoji ornaments, reframed close-ups, and name cards with safe-zone guides; fix overlaps internally before full encode.
4. **Fast Revisions:** For overlay/text/name-card edits only, **reuse existing color-matched segments** in `render_work/segs_*/` and re-composite only the overlay. For zoom/framing edits, **re-encode only the modified segments**.
5. **Final QA Gate (MANDATORY):**
   - `ffprobe`: verify `1080×1920`, `30 fps`, `h264`, **`yuv420p`**, **`color_range=tv`**, **`bt709`**, exact full-song duration.
   - `ffmpeg -af ebur128=peak=true`: verify **`-13` to `-14 LUFS`** and **True Peak `<= -1.0 dBFS`**.
   - Visual contact sheet across intro, every singer's `nametag`, applause/music-note ornaments, zoomed wide shots, and outro.
6. **MacBook Air M2 (8 GB / 256 GB) Tips:** Prepend `export PATH="/opt/homebrew/bin:$PATH"`. Monitor free SSD space (keep >= 40–50 GB free); once a song's final MP4 is approved, archive or delete obsolete draft renders and intermediate `segs_*/` folders.
7. **Matching Caption (when requested):** Follow `reels-maul` caption default — all-lowercase, zero emojis, zero hashtags, 1 blunt deadpan punchline sentence (max 12 words).
