<h1 align="center">Finance Logic USA — AI Video Agent Skill</h1>

<p align="center">
  <strong>Turn any personal finance topic into a broadcast-ready 1080×1920 vertical YouTube Short, 9:16 high-CTR thumbnail, and USA SEO package — built entirely from code.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-10B981?style=flat-square" alt="MIT License" />
  <img src="https://img.shields.io/badge/format-1080x1920%2030fps-F59E0B?style=flat-square" alt="1080x1920 30fps" />
  <img src="https://img.shields.io/badge/audio--14%20LUFS-10B981?style=flat-square" alt="-14 LUFS Mastered" />
  <img src="https://img.shields.io/badge/works%20with-Antigravity%20%C2%B7%20Claude%20Code%20%C2%B7%20Codex-0F172A?style=flat-square" alt="Agent Skill" />
</p>

---

## What It Builds (10-Stage Dual-Style, Dual-Platform Studio Workflow)

Invoke `/finance-logic-usa` and the skill walks you step-by-step through a complete studio pipeline:
1. **Visual Style Choice (First Question)** — **Explainer Infographic** *(emerald-gold motion graphics + 10-pose host)* or **AniDoodle Style** *(illustrated code-drawn 2D/3D explainer)*.
2. **Live Google Trends Topic Discovery** — pulls **10–12 trending USA finance questions** with live search interest metrics.
3. **Target Platform Choice** — **Facebook & Instagram**, **YouTube**, or **Both** *(automatically builds TWO separate platform-safe MP4 masters using YouTube-safe BGM for YouTube and Meta-safe BGM for Facebook/Instagram via lossless `-c:v copy` dual remux)*.
4. **Aspect Ratio Choice** — Mobile/Reels/Shorts (`9:16`, `1080×1920`) or Desktop/Long-Form (`16:9`, `1920×1080`).
5. **Duration + Smart Retention Advice** — `1, 2, 3, 5, or 5–10 min` with proactive runtime recommendations per topic.
6. **Locked Voice Artist** — your custom VoiceStudio voice artist (**Andrew US Natural**) or your own uploaded narration.
7. **100% Humanized Script Approval Gate** — conversational, non-AI-sounding script reviewed & refined with you **before** rendering.
8. **Dual-Platform Production + Strict 4-Point Sync Audit** — chosen visual style + 15-beat FinTech SFX + `-14 LUFS` broadcast mix, followed by mandatory AV sync, SFX beat alignment, visual/expression keyframe review, and monetization safety verification **before delivery**.
9. **Separate YouTube & Facebook/IG Packaging** — Titles, Keywords, Tags, Viral Thumbnails (`9:16` / `16:9`), Descriptions, and Hashtags.
10. **Upload Timing & Trend Lifespan Forecast** — best US/IST upload window + how many days the trend will stay hot.

---

## Included 10-Pose Animated Host Pack

All 10 transparent PNG sprites live in [`assets/host/`](assets/host/):

<p align="center">
  <img src="assets/host/host_all_10_preview.png" alt="10-Pose Finance Host Sprites" width="100%" />
</p>

| Pose | File | Used For |
| :--- | :--- | :--- |
| **1. Explaining** | `assets/host/explaining.png` | Data breakdowns & chart walkthroughs |
| **2. Questioning** | `assets/host/questioning.png` | Opening hooks & viewer dilemmas |
| **3. Negative / Warn** | `assets/host/negative.png` | Financial traps & cautionary alerts |
| **4. Positive / Thumbs** | `assets/host/positive.png` | Smart solutions, HYSA & safe wins |
| **5. Comment CTA** | `assets/host/comment_cta.png` | Closing comment-below engagement prompt |
| **6. Shocked** | `assets/host/shocked.png` | Market crashes & shocking fees |
| **7. Angry / Firm** | `assets/host/angry.png` | Inflation drag & bad money deals |
| **8. Stressed / Tense** | `assets/host/stressed.png` | Surprise bills & debt pressure |
| **9. Thinking** | `assets/host/thinking.png` | Calculations & side-by-side math |
| **10. Excited** | `assets/host/excited.png` | Compounding & $1M+ wealth milestones |

---

## Sample Output (`Emergency Fund vs Investing`)

- **Sample Video (1080×1920, 28.5s, -14 LUFS):** [`examples/emergency_fund_vs_investing_sample.mp4`](examples/emergency_fund_vs_investing_sample.mp4)
- **9:16 Thumbnail:**

<p align="center">
  <img src="examples/thumbnail_9x16.png" alt="Emergency Fund vs Investing 9:16 Thumbnail" width="320" />
</p>

---

## Quick Install

Clone this repository into your agent's skills directory:

```bash
git clone https://github.com/SnapdashExplained/finance-logic-usa-skill.git ~/.gemini/config/skills/finance-logic-usa
```

*(For Claude Code / Codex, copy `SKILL.md` and `assets/` into your `.claude/skills/finance-logic-usa/` or `.codex/skills/finance-logic-usa/` directory.)*

### Requirements
- **Python 3.10+** (`playwright`, `faster-whisper`, `numpy`, `pillow`)
- **FFmpeg** on `PATH`
- **Google Chrome** (used headless by Playwright)
- **VoiceStudio MCP** (or any WAV voiceover track)

---

## License

Released under the [MIT License](LICENSE) — 100% free for personal and commercial YouTube monetization.
