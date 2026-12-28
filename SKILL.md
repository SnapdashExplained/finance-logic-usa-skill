---
name: finance-logic-usa
description: >-
  Produce high-retention USA personal finance & investing Shorts (1080x1920,
  28–40s) and matching 9:16 vertical thumbnails for Finance Logic USA. Uses
  emerald-gold editorial motion graphics (split comparison cards, crash/growth
  charts, inflation meters, HYSA/compounding visuals), VoiceStudio cloned
  narration (Eagle Focus Labs EN, profile_id 31d8d6c2), word-synced captions,
  and -14 LUFS audio mastering. Use whenever the user invokes
  "/finance-logic-usa" or asks for a Finance Logic USA Short.
---

# Finance Logic USA — Emerald-Gold Editorial Motion Graphics Skill (`/finance-logic-usa`)

End-to-end, **100% monetization-safe** USA personal finance Shorts production pipeline (`1080×1920` @ `30fps`, `28–40s`) with matching `9:16` high-CTR thumbnail and YouTube SEO packaging.

## Locked Brand & Channel Identity
- **Channel:** Finance Logic USA (`Education` · `English (United States)`)
- **Voiceover:** VoiceStudio MCP (`voicestudio -> generate_speech`)
  - Locked Profile: `Eagle Focus Labs EN` (`profile_id: "31d8d6c2"`, `language: "en"`, `speed: 1.05`, `steps: 16`, `paragraph_gap_ms: 260`, `trim_engine_silence: true`)
  - Instruct: `"calm authoritative US personal finance narrator, crisp clear pacing, engaging hook, confident delivery"`
- **Color Palette (Strictly Distinct from What If Synapse / Snapdash Explained):**
  - Background: Deep Emerald Obsidian (`#04110D` → `#082018`) + subtle financial ledger grid
  - Primary Accent: Mint Emerald (`#10B981`)
  - Secondary Accent: Warm Gold (`#F59E0B`)
  - Loss / Risk Accent: Alert Crimson (`#EF4444`)
  - Text: Crisp White (`#F8FAFC`)
- **Reference Implementation:** `f:\Learning Videos for Antigravity\finance_logic_emergency_vs_investing\`

## Locked Animated Host Character Overlay (Option #4 — Sharp Editorial Analyst, 10 Poses)
- **Assets Folder:** `C:\Users\user\.gemini\config\skills\finance-logic-usa\assets\host\`
  1. `explaining.png` — Confident smile, open palm gesturing up toward charts/KPIs
  2. `questioning.png` — Raised eyebrow, chin-thinking + palm-up questioning gesture
  3. `negative.png` — Concerned/worried face, palm-out warning gesture
  4. `positive.png` — Bright encouraging smile, thumbs-up gesture
  5. `comment_cta.png` — Warm leaning-in smile pointing downward (comment CTA)
  6. `shocked.png` — Wide eyes, jaw dropped disbelief (crazy stats, hidden fees, crashes)
  7. `angry.png` — Intense frustrated frown, clenched fist / firm warning (scams, inflation traps)
  8. `stressed.png` — Hand on forehead, tense financial stress (surprise bills, debt)
  9. `thinking.png` — Analytical deep-thought pose (math breakdowns, comparisons)
  10. `excited.png` — Big triumphant grin, celebratory fist-pump (compounding milestones, $1M payoff)
- **Placement & Framing:**
  - Compact waist-up overlay anchored to the **bottom-left or bottom-right corner** (height `~360–420px`, alternating sides smoothly across scenes so it never blocks key charts or center captions at `y = 1415`).
  - Keep captions above/clear of the character or offset cleanly so face and hand gestures stay 100% unobstructed.
- **Subtle Living Motion (Static Sprite, Alive Feel):**
  - Gentle spring pop-in/slide-up when entering a scene or switching expression pose.
  - Continuous subtle idle breathing (`scaleY` ±1.5%), gentle vertical bob (`±5px`), and micro horizontal shuffle/tilt (`±1.8°`) synced to narration cadence so the host feels alive without distracting from the data.
- **Expression-to-Beat Mapping:**
  - Hook / Question → `questioning.png`
  - Explaining data / neutral breakdown → `explaining.png`
  - Mistake / crash / inflation / loss → `negative.png`
  - Solution / 2-step logic / growth payoff → `positive.png`
  - Closing CTA ("Comment below") → `comment_cta.png`

## Monetization-Safe Guardrails
1. **100% Original Visuals:** Every frame rendered deterministically via HTML5 Canvas / Playwright + FFmpeg — zero third-party stock clips or templates copied verbatim.
2. **Rotate Layouts (No Fixed Template):** Alternate opening visual across episodes:
   - **Layout A — Split Clash (`A vs B`):** Side-by-side emerald vs gold comparison cards.
   - **Layout B — Shock Stat Counter:** Giant animated dollar/percentage KPI hit (`$100K`, `-3.0%`).
   - **Layout C — Live Portfolio Curve:** Animated compounding or market-drop line chart from second 0.
3. **Archive Raw Proof:** Retain `vo_raw.wav`, `words.json`, `scenes.json`, `scene.html`, `prepare_audio.py`, and `render.py` in each episode folder for YPP verification.

## Fast Render & Audio Pipeline
0. **Interactive Intake & Real-Time Google Trend Discovery (Mandatory First Step):**
   - **If invoked without a topic (`/finance-logic-usa`):**
     1. First ask the user **1 short question**: *"Kis type ki Finance Logic USA video chahiye?"* (Options: **1. Investing & Stocks**, **2. Saving, HYSA & Credit Cards**, **3. Taxes, 401(k) & Retirement**, **4. Money Mistakes & Inflation**, **5. Today's Top Trending USA Finance News**).
     2. Immediately run a **real-time Google/web search (`search_web`)** for the most-searched, currently trending USA personal finance queries in that category right now (current month/year).
     3. Present **5 high-search-volume trending topic ideas** (each with a 1-line hook + why people are searching it right now) and wait for the user to pick `1–5` before writing the script.
   - **If invoked with a topic (`/finance-logic-usa <topic>`):**
     - Run a quick real-time `search_web` lookup to pull the **latest live US numbers** (current HYSA APY, latest US CPI inflation %, Fed rate, or IRS 401(k)/IRA limits) so every stat shown on screen is accurate and current.
1. **Script (`28–40s`, ~85–115 words):**
   - `0–4s`: Punchy money question or costly mistake hook.
   - `4–15s`: Real math / mistake / hidden trap with animated chart or erosion bar.
   - `15–28s`: Clear 2–3 step finance logic + compounding payoff curve.
   - `Final 3–4s`: Clean editorial 2-option choice card (`Comment 1 or 2 ↓`).
2. **Voiceover & Word Timings:**
   - Generate WAV via `voicestudio -> generate_speech` (`profile_id: "31d8d6c2"`).
   - Decode WAV to `16kHz mono float32` via `ffmpeg` and pass numpy array to `faster_whisper` (`tiny.en`) to avoid PyAV errors; clean any ASR typos and merge number+`%` tokens.
3. **Audio Mastering (`-14 LUFS`) & Signature Finance SFX:**
   - Synthesize warm editorial finance ambient pad + rich finance-specific SFX on key beats:
     - **Money / Coin / Ka-Ching chime** on dollar figures, HYSA interest (`4% APY`), and compounding milestones (`$1M+`).
     - **Alert buzz / low thud** on market crashes, surprise bills, and `-3%` inflation warnings.
     - **Crisp UI pop / soft whoosh** on scene cuts and host slide-ins.
   - Mix with FFmpeg `sidechaincompress` ducking + `loudnorm=I=-14:TP=-1.0:LRA=7`.
4. **Fast Zero-Deadlock Render (`~35–45s`):**
   - Render frames via headless Chrome (Playwright) using `page.screenshot(type="jpeg", quality=92)` piped into FFmpeg `-vcodec mjpeg` → H.264 (`crf 18`, `yuv420p`, `+faststart`).
   - **Important:** Always redirect FFmpeg `stderr` to a log file (`ffmpeg.log`), never an unread `subprocess.PIPE`.
5. **Captions & Safe Zones:**
   - Bold 2–3 word chunks at `y = 1315` (clear of charts above and host below), base font **`56px`** with **automatic max-width fit (`maxWidth = 880px`)** so NO caption ever touches or overflows the left/right edges of `1080px`! Active spoken word highlighted in `#F59E0B` gold on dark pill backing.
6. **9:16 Thumbnail & USA SEO Packaging:**
   - Generate opaque high-CTR `1080×1920` thumbnail (clean solid top/bottom bands so no underlying frame text bleeds through) with 2–4 punchy words.
   - Deliver `< 55 char` title + `#Shorts #Finance`, description, ~450-char US finance tags, and a ready-to-post pinned comment.
