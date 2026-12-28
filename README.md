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

## What It Builds

Give your AI coding agent a single prompt like:
> `/finance-logic-usa Emergency Fund vs Investing`

And it automatically produces:
1. **Tight 28–40s Hook-First Script** engineered for USA personal finance retention.
2. **Cloned / Studio Narration + Word-Level Timestamps** (VoiceStudio MCP + Faster-Whisper alignment).
3. **Emerald-Gold Editorial Motion Graphics** — split comparison cards, animated crash/compounding charts, inflation erosion meters, and HYSA progress blocks rendered deterministically via HTML5 Canvas + Playwright + FFmpeg (`~35–40s` render time).
4. **10-Pose Animated Editorial Host Overlay** — waist-up transparent cutout analyst anchored to alternating bottom corners with subtle breathing/sway motion and beat-synced emotional poses.
5. **Auto-Fit Word-Synced Captions** — bold `56px` gold-highlighted captions with automatic max-width scaling (`≤860px`) so text never overflows the frame.
6. **Signature Finance Audio Mastering (`-14 LUFS`)** — warm editorial BGM with speech-triggered sidechain ducking + finance SFX (money chimes, warning thuds, crisp UI pops).
7. **Matching 9:16 High-CTR Thumbnail + USA SEO Packaging** (Title, Description, Tags, Pinned Comment).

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
