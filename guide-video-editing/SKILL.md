---
name: guide-video-editing
description: Operating manual for editing real recorded footage locally and autonomously — talking-head videos, screen recordings, Shorts/Reels/TikToks — using on-machine engines (FFmpeg, Whisper, yt-dlp, Remotion, HyperFrames). Covers engine setup, learning an editing style into a brand kit, transcription and cut planning with an approval dashboard, and final render and export. Use when Nandan has raw footage to cut, caption and render, not generate from scratch.
---

# Local Video Editing Guide

Builds on `guide-core`. This guide edits **footage that already exists**, locally on my machine. Generating new footage, AI clips, music or images is `guide-ai-media`; code-rendered motion-graphics format and YouTube export specs are `claude-build-playbook` §7; YouTube idea/script/title/thumbnail/SEO/monetization is `guide-startup-product` (CGE skills). Produce or plan there; cut and render here.

## 1. Purpose and scope

Take raw footage and turn it into a finished, captioned, correctly-levelled export — repeatably, on my own machine, with no cloud credits. The engines are local: FFmpeg (slicing, cuts, audio, render), Whisper / whisper.cpp (word-level transcription for caption sync and filler removal), yt-dlp (download reference material), Remotion and HyperFrames (animated captions, titles, overlays). The autonomy comes from a review gate: I approve a storyboard before anything renders.

Covers: engine install and test, style extraction into a brand kit, cut planning, caption and audio work, render and export. Not covered: generating footage that doesn't exist, cloud editors (that's `guide-ai-media` with Adobe/Runway), colour-grade-heavy cinematic work (a real NLE still wins there).

## 2. Skills and MCPs to use

| Need | Engine / skill | Where it runs |
|---|---|---|
| Slicing, jump cuts, audio extraction, final render | **FFmpeg** | Local, via Claude Code's shell (desktop-commander / terminal) |
| Word-level transcription, caption timing, filler detection | **Whisper** or **whisper.cpp** | Local; downloads a model once |
| Download reference/B-roll material | **yt-dlp** | Local; personal reference only |
| Animated captions, titles, motion graphics | `remotion-video-creation` (Remotion) | Local; Node |
| Styled overlays, graphic cards, lower thirds | `hyperframes` (+ `hyperframes-cli`, `media-use`) | Local; Node + FFmpeg |
| Style reference from a talk video | `rtf` (word-timed transcript + graphic cue points) | — |
| Storyboard review dashboard | An HTML artifact / `build-dashboard` | — |
| Brand/editing profile | `brand-style`, `brand-voice` | — |

No MCP is required — this is a local pipeline. Adobe/Runway/Higgsfield are optional and only for things local tools can't do (and they cost credits / need sign-in).

## 3. What each contributes

- **FFmpeg** — the workhorse: trims, concatenates, removes segments, extracts and replaces audio, normalises loudness, burns in subtitles, scales/crops to 9:16, and renders the final H.264 MP4. Deterministic and free.
- **Whisper / whisper.cpp** — turns speech into a word-level timestamped transcript. That transcript is what makes "remove dead air, pauses > 0.35s, false starts and filler words" possible, and what syncs animated captions to the spoken word. whisper.cpp is the lighter local build; pick the model size (base/small/medium) for speed vs accuracy.
- **yt-dlp** — downloads reference videos to study editing style, or B-roll I'm licensed to use. For personal reference and style study only — not to re-upload or repurpose someone else's content.
- **Remotion** — programmatic, React-based animated captions, kinetic titles and motion graphics, rendered to frames then muxed by FFmpeg.
- **HyperFrames** — styled overlays and graphic cards (lower thirds, callouts) rendered to MP4/transparent video.
- **Brand kit** — a saved `brand-kit.md` editing profile (fonts, caption style, highlight colour, jump-cut speed, filler threshold, punch-in zoom scale, SFX, audio ducking, colour tone) so every edit looks consistent.

## 4. When to activate them

| Situation | Do |
|---|---|
| First time on this machine | Prompt 1: install and test the engines |
| I have reference videos / a style to match | Prompt 2: extract the style into `brand-kit.md` |
| I have raw footage to edit | Prompt 3: transcribe, plan cuts, build the approval dashboard |
| Storyboard approved | Prompt 4: render and export |
| Just need a quick trim or format change | FFmpeg directly — no need for the full pipeline |

**Connection check first (guide-core §2), adapted for local tools:** before each phase, check the engine is installed (`ffmpeg -version`, `whisper --help` or the whisper.cpp binary, `yt-dlp --version`, `node --version`). **If an engine is missing, stop and ask me before installing anything** — installing or updating software is a system change and an approval gate. Tell me what you'll install and why. Never silently install, and never run a render that will take a long time without telling me first.

## 5. How they work together — the 4-phase pipeline

Each phase maps to one copy-ready prompt (see `prompts.md` in this folder).

1. **Engine install & diagnostics** — check prerequisites, show an install plan, get approval, install FFmpeg + Whisper + yt-dlp + Remotion + HyperFrames, test each on a tiny dummy sample, report.
2. **Style extraction & brand kit** — sample frames and audio pacing from reference videos (local `References/` folder or links), evaluate font/caption/colour/jump-cut/zoom/SFX/ducking, write an original editing profile to `Brand Kit/brand-kit.md`, show it for approval.
3. **Storyboard & cut planning** — Whisper-transcribe the A-roll, remove dead air / pauses > 0.35s / false starts / fillers while keeping natural cadence, apply the brand kit, plan word-level captions in the vertical safe zone, punch-in zooms on hooks, insert assets at timestamps, level dialogue to −14 LUFS and duck music by −18 dB. Deliver an **interactive Storyboard Review Dashboard** (beat-by-beat cards with planned cuts, spoken lines, B-roll and graphic cues, and Approve / Reject / Notes). Wait for my feedback before rendering.
4. **Final render & export** — execute the approved edit with Remotion + FFmpeg to vertical 9:16 MP4 (1080×1920, 60fps, clean audio), save to `Exports/[PROJECT]_Final.mp4`, never modify the original `Raw Footage/`, and report cuts made, total duration and the export path.

Folder convention per project: `Raw Footage/`, `References/`, `Brand Kit/`, `Assets/`, `Storyboards/`, `Exports/`.

## 6. End-to-end workflow

1. Confirm the project folder and that raw footage sits in `Raw Footage/[PROJECT]` — **work on copies, never the originals**.
2. Run Phase 1 once per machine (skip if engines already pass their version checks).
3. Run Phase 2 once per style (reuse `brand-kit.md` across videos until the look changes).
4. Phase 3: transcribe → plan → dashboard → **stop for my approval**.
5. Phase 4: render → export → summary. Verify the output.
6. Hand off (section 9).

## 7. Quality checks and validation

- Output verified with `ffprobe`: 1080×1920, 60fps (or the agreed spec), H.264 `yuv420p`, AAC audio present, faststart.
- Captions sit inside the vertical safe zone (clear of the top ~15% and bottom ~25%), match the spoken word, and are readable at phone size.
- Cuts keep natural cadence — no clipped word starts, no unnatural breaths removed.
- Dialogue near −14 LUFS; music ducked under speech; no clipping.
- Original `Raw Footage/` is byte-for-byte untouched (check timestamps/hashes).
- Render summary lists cuts made and final duration, and the export path exists.

## 8. Common mistakes and limits

- **Editing the original.** Always copy into a working file; never overwrite `Raw Footage/`.
- **Installing engines without asking.** System changes are gated — show the plan first.
- **Over-aggressive silence removal** that clips words or kills natural pacing — tune the filler threshold, don't just maximise it.
- **Whisper model mismatch** — tiny/base is fast but misses words; medium is accurate but slow. Pick deliberately; a bad transcript makes bad cuts.
- **yt-dlp misuse** — downloading others' videos is for personal reference/style study only, not re-uploading or repurposing. Respect copyright and platform terms.
- **Remotion licence** — free for individuals and small teams; a company licence is required at larger scale. Flag it for any client/commercial work.
- **Long renders with no warning** — a 60fps vertical render can take real time; tell me before kicking it off, and use a sane FFmpeg preset (veryfast unless I ask for best quality).
- **Not a full NLE** — for frame-precise multi-track grading and complex transitions, a real editor (DaVinci/Premiere) still wins. This pipeline is for fast, repeatable talking-head / short-form edits.

## 9. Reports and deliverables

- **Phase 1:** install plan, what was installed/updated, per-engine test result.
- **Phase 2:** `Brand Kit/brand-kit.md` editing profile, shown for approval.
- **Phase 3:** the Storyboard Review Dashboard in `Storyboards/` (Approve/Reject/Notes), plus the cleaned transcript.
- **Phase 4:** `Exports/[PROJECT]_Final.mp4`, an `ffprobe` confirmation, and a summary of cuts, duration and export path.
- Keep the project composition/config so the edit can be re-rendered when the brand kit changes.
