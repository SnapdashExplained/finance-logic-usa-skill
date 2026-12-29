---
name: finance-logic-usa
description: >-
  Dedicated interactive USA personal finance & investing video studio
  exclusively for Finance Logic USA (9:16 Shorts/Reels or 16:9 YouTube/Facebook,
  1–10 min). Starts by letting you choose between Explainer Infographic style
  (emerald-gold motion graphics + 10-pose host) or AniDoodle illustrated style,
  followed by live Google Trends 10–12 topic discovery, platform target
  selection (Facebook/Instagram, YouTube, or Both — generating two separate
  platform-safe BGM masters from FinanceLogic USA Brand Assets), smart duration
  recommendations, custom VoiceStudio voice artist (Andrew US Natural), 100%
  humanized script approval gate, 15-beat FinTech SFX, strict mandatory
  AV/SFX/visual sync verification before delivery, separate YouTube &
  Facebook/IG packaging + viral thumbnails, and upload timing + trend lifespan
  forecasts. Use whenever the user invokes "/finance-logic-usa" or asks for a
  Finance Logic USA video.
---

# Finance Logic USA — Dedicated Dual-Platform Video Studio (`/finance-logic-usa`)

End-to-end, **100% monetization-safe** USA personal finance video production studio built **exclusively for `FinanceLogic USA`**, supporting **Mobile (`9:16`, `1080×1920`)** and **Desktop (`16:9`, `1920×1080`)** from **1 to 10 minutes**, with **separate platform-safe BGM masters** for **YouTube** and **Facebook / Instagram**.

---

## Locked FinanceLogic USA Brand Paths & Assets
- **Channel Root:** `F:\FinanceLogic USA\`
  - Episode Projects: `F:\FinanceLogic USA\Projects\<episode_slug>\`
  - Final Exports: `F:\FinanceLogic USA\Export\`
- **Locked Voice Artist:** User's custom VoiceStudio cloned voice (**Andrew US Natural**, reference sample: `F:\FinanceLogic USA\Brand Assets\Sample_Andrew_US_Natural.mp3`). Always check `voicestudio -> list_profiles` to select the Andrew / FinanceLogic USA profile (fallback: `Eagle Focus Labs EN`, `profile_id: "31d8d6c2"`). Never substitute robotic Edge-TTS unless explicitly requested.
- **Platform-Separated Copyright-Free BGM Libraries:**
  1. **YouTube BGM Folder (`F:\FinanceLogic USA\Brand Assets\youtube bgm\`):**
     - Upbeat / Confident Explainer: `Diamond Ortiz - Crock Pot.mp3`, `Otis McDonald - Not For Nothing.mp3`, `Cxdy - Hollow Bells.mp3`
     - Urgent / Warning / Dark Finance: `Anno Domini Beats - Arms Dealer.mp3`, `Anno Domini Beats - God Fury.mp3`, `Anno Domini Beats - Still Standing.mp3`, `Aakash Gandhi - Cavalry.mp3`, `Reflective Realm Retreat - Visions of Oblivion.mp3`
  2. **Facebook & Instagram BGM Folder (`F:\FinanceLogic USA\Brand Assets\facebook bgm\`):**
     - Upbeat / Modern FinTech / Groove: `Market_Velocity ai music.mp3`, `Piano Trap.mp4`, `Dark Keys (Loop).mp4`
     - Urgent / Warning / Dark Finance: `Opus 808.mp4`, `No Demons (Instrumental).mp4`, `Omar's Revenge (Instrumental).mp4`, `Singularity.mp4`, `Game Winner.mp4`, `Ghost Town.mp4`, `Gunaah (Instrumental).mp4`
     - **Important Technical Rule:** `.mp4` tracks in `facebook bgm\` are audio-in-MP4 containers from Meta Sound Collection — ALWAYS extract audio via `ffmpeg -vn -ar 48000 -ac 2 -f f32le` and seamlessly loop with a smooth crossfade if the track is shorter than the video duration!
- **Real Royalty-Free Infographic SFX Pack:** `C:\Users\user\.gemini\config\skills\finance-logic-usa\assets\sfx\info_sfx_01.wav`–`info_sfx_13.wav`
- **10-Pose Transparent Editorial Host (`Option #4`):** `C:\Users\user\.gemini\config\skills\finance-logic-usa\assets\host\`

---

## Mandatory 10-Stage Interactive Workflow (Follow Strictly in Order)

### Stage 1 — Visual Style Selection (FIRST QUESTION — 2 Options)
- Before anything else, ask the user:
  **"Ye Finance Logic USA video kis style mein banani hai?"**
  1. **Explainer Infographic** *(Emerald-gold graphic design, motion animation, KPI cards, live charts + 10-pose Option #4 Editorial Host)*
  2. **AniDoodle Style** *(Illustrated code-drawn 2D/3D explainer using the installed `anidoodle` skill at `C:\Users\user\.gemini\config\skills\anidoodle\SKILL.md`, paired with FinanceLogic USA's Andrew US Natural voice, platform-safe BGM libraries, 15-beat SFX, and strict AV sync verification)*
- If the user picks **AniDoodle Style**, read `C:\Users\user\.gemini\config\skills\anidoodle\SKILL.md` before Stage 8 production so the visual engine follows AniDoodle's full craft while preserving all FinanceLogic USA audio, BGM, sync, and packaging gates.

### Stage 2 — Live Google Trends Topic Discovery (10–12 Topics)
- Run a **real-time Google Trends / web search (`search_web`)** for the hottest logical personal finance questions and trending USA finance topics right now.
- Present a clean **10–12 topic table** with each topic's **live trend status / search demand & why Americans are searching it right now**.
- Ask: **"In 10–12 topics mein se kaunsa topic select karna hai?"**

### Stage 3 — Target Platform Selection (Mandatory Q&A)
- Ask: **"Ye video kis platform ke liye banani hai?"**
  1. **Facebook & Instagram** *(uses copyright-free BGM from `Brand Assets\facebook bgm\`)*
  2. **YouTube** *(uses copyright-free BGM from `Brand Assets\youtube bgm\`)*
  3. **Both (YouTube + Facebook & Instagram)** *(builds **TWO separate final MP4 masters** — `<Episode>_YouTube.mp4` with YouTube BGM + `<Episode>_Facebook_IG.mp4` with Facebook/IG BGM — sharing the exact same rendered video stream via lossless `-c:v copy` dual remux so zero extra render time!)*

### Stage 4 — Aspect Ratio Selection (`9:16` vs `16:9`)
- Ask: **"Mobile / Reels / Shorts (`9:16`, `1080×1920`) mein banana hai ya Desktop / Long-Form (`16:9`, `1920×1080`) mein?"**

### Stage 5 — Duration Selection + Smart Retention Recommendation
- Ask desired length: **`1 min`**, **`2 min`**, **`3 min`**, **`5 min`**, or **`5–10 min` (`8 / 9 / 10 min`)**.
- **Proactively recommend the best runtime** for the chosen topic so retention stays high, and lock the user's final choice.

### Stage 6 — Voiceover Confirmation
- Confirm using the user's locked custom VoiceStudio voice artist (**Andrew US Natural** / cloned voice), or ask if they want to upload their own recorded WAV/MP3 for this episode.

### Stage 7 — 100% Humanized Script & Approval Gate (MANDATORY BEFORE RENDER)
- Pull **latest live US numbers** via `search_web` (current HYSA APY, US CPI inflation %, Fed rate, IRS 401(k)/IRA limits).
- Write a **100% humanized, natural conversational script** (zero AI clichés, sharp pattern-interrupt hook, lived-in US paycheck math, beat-by-beat emotion/visual cues).
- **Show the full script FIRST and wait for explicit approval** before generating voiceover or rendering video.

### Stage 8 — Dual-Platform Production + STRICT Mandatory AV/SFX/Visual Sync Audit
- Render the `9:16` or `16:9` H.264 video stream in the chosen Stage 1 visual style (**Explainer Infographic** OR **AniDoodle**) with auto-fit word-synced captions.
- Build platform-specific `-14 LUFS` (`TP ≤ -1.2 dBFS`) audio masters:
  - **YouTube Master:** VO (`-6 to -10 dB`) + sidechain-ducked YouTube BGM (`youtube bgm\`, `-26 to -32 dB`) + 15-beat FinTech SFX (`-16 to -22 dB`, `-2.5 dB` limiter) + dramatic 0.5s trap cutout + 0.35s end fade.
  - **Facebook/IG Master:** Exact same VO + 15-beat SFX + sidechain-ducked Facebook/IG BGM (`facebook bgm\`).
- **MANDATORY SELF-VERIFICATION GATE (DO NOT DELIVER UNTIL ALL 4 PASS):**
  1. **AV Sync & Loudness Check (`ffprobe` + `ebur128`):** Confirm video/audio duration drift `< 0.1s`, `48kHz stereo AAC`, `-14 LUFS`, `True Peak ≤ -1.0 dBFS` on BOTH MP4s.
  2. **Beat & SFX Alignment Check:** Confirm every scene cut, dollar counter roll, chart/illustration reveal, and trap cutout lands on the exact `words.json` timestamp with zero dead silence gaps (`< -30 dB`).
  3. **Visual & Expression Sync Check (`read_file` keyframes from every scene):**
     - Verify host expression / AniDoodle visual matches the exact spoken emotion on every opening and mid-video beat.
     - Verify ZERO text overlap on KPI cards, toggles, or charts.
     - Verify auto-fit captions (`56px`, `maxWidth ≤ 860px` on 9:16 / `≤ 1480px` on 16:9) stay 100% inside safe margins.
  4. **Platform Monetization Safety Audit:** Confirm YouTube MP4 uses ONLY `youtube bgm\`, Facebook/IG MP4 uses ONLY `facebook bgm\`, 100% original visuals, zero watermarks/reused clips.
- Only AFTER all 4 checks pass (fixing and re-rendering anything caught!), deliver **both verified MP4 files** (`_YouTube.mp4` and `_Facebook_IG.mp4`) + full Sync & Safety Audit report.

### Stage 9 — Separate YouTube & Facebook/IG Viral Packaging (On Request)
- Ask whether to generate complete separate packaging for **YouTube** and **Facebook / Instagram**:
  - **YouTube:** `< 55 char` Title + alternatives, SEO Description, ~475-char US Finance Tags, Hashtags, Pinned Comment, and `9:16` / `16:9` Viral Thumbnail.
  - **Facebook / Instagram:** Hook-first Feed/Reel Caption, FB/IG Hashtags, First Comment engagement booster, and matching Thumbnail.

### Stage 10 — Best Upload Time & Trend Lifespan Forecast
- Deliver exact peak USA finance upload windows in **US EST/PST + IST** and an honest **Trend Lifespan Forecast** (peak window + secondary search wave).

---

## Locked Brand Kit, 10-Pose Host & Technical Specs
- **Palette:** Deep Emerald Obsidian (`#04110D` → `#082018`), Mint Emerald (`#10B981`), Warm Gold (`#F59E0B`), Alert Crimson (`#EF4444`), Crisp White (`#F8FAFC`).
- **10-Pose Host Sprites (`assets/host/`):** `explaining`, `questioning`, `negative`, `positive`, `comment_cta`, `shocked`, `angry`, `stressed`, `thinking`, `excited` — anchored to alternating bottom-left/right corners with subtle breathing (`scaleY ±1.4%`), gentle bob (`±5.5px`), micro sway (`±1.5°`), and `-26 dB` pose-switch micro-pops.
- **Word Alignment:** Decode WAV via `ffmpeg -ar 16000 -ac 1 -f f32le` → pass numpy array to `faster_whisper` (`tiny.en`) to bypass PyAV issues; clean ASR typos & merge split currency/percent tokens.
- **Fast Zero-Deadlock Render:** Playwright headless Chrome `page.screenshot(type="jpeg", quality=92)` piped to FFmpeg `-vcodec mjpeg` → H.264 (`crf 18`, `yuv420p`, `+faststart`); ALWAYS redirect FFmpeg `stderr` to `ffmpeg.log` (never unread `subprocess.PIPE`).
- **YPP Proof Archival:** Retain `vo_raw.wav`, `words.json`, `scenes.json`, `scene.html`, audio scripts, and `render.py` per episode under `F:\FinanceLogic USA\Projects\<episode_slug>\`.
