# The AI Video Editor — copy-ready prompts

Four prompts, run in order. Fill the [BRACKETS]. Phases 1 and 2 are one-time; 3 and 4 repeat per video. Claude follows `guide-video-editing` when running these.

---

## Prompt 1 — Engine Installation & Diagnostics

```
I want you to be my autonomous AI video editor.

Set up and configure these video rendering engines on my system:
1. FFmpeg (for video slicing, jump cuts, audio extraction, and final rendering)
2. Whisper / whisper.cpp (for local, word-level timestamped transcription and caption syncing)
3. yt-dlp (for downloading high-resolution reference material)
4. Remotion (for programmatic kinetic captions, titles, and motion graphics)
5. HyperFrames (for rendering styled video overlays and graphic cards)

Check my machine's prerequisites first. Show me your installation plan and ask for confirmation before making changes. Test each tool on a brief dummy sample and report when everything is ready.
```

---

## Prompt 2 — Visual Style Extraction & Brand Kit

```
Learn the editing style from the sample videos inside my "References/" folder (or from these links if provided):

[PASTE LINKS OR LEAVE BLANK IF USING LOCAL FILES]

Instructions:
1. Analyze the reference videos by sampling frames and reviewing audio pacing.
2. Evaluate key editing dynamics:
- Font hierarchy, text casing, caption placement, and active word-highlight colors.
- Jump-cut speed, filler-pause removal threshold, and punch-in zoom scaling (e.g., 1.15x on keyword punches).
- Motion graphics, lower thirds, sound effects (wooshes, pops), and background audio ducking levels.
- Overall color grading, contrast, and visual tone.
3. Create an original, cohesive editing profile and save it to "Brand Kit/brand-kit.md".

Show me the profile for approval before we use it for actual edits.
```

---

## Prompt 3 — Storyboarding & Cut Planning

```
Edit my new video project located in: "Raw Footage/[PROJECT_NAME]"

1. Run Whisper transcription on Aroll.mp4. Remove dead air, pauses longer than 0.35s, false starts, and filler words while keeping my natural speech cadence intact.
2. Apply the style guidelines from "Brand Kit/brand-kit.md".
3. Plan word-level animated captions in the vertical safe zone, punch-in zooms on key hooks, and insert assets from the Assets/ sub-folder at relevant timestamps.
4. Level spoken audio to -14 LUFS and duck background music by -18dB under dialogue.

Deliverable:

Save an interactive Storyboard Review Dashboard into "Storyboards/". Break the edit into beat-by-beat cards showing planned cuts, spoken lines, B-roll placements, and graphic cues, along with [Approve], [Reject], and [Notes] options. Wait for my feedback before rendering.
```

---

## Prompt 4 — Final 9:16 Render & Export

```
The storyboard for "Raw Footage/[PROJECT_NAME]" is approved.

1. Execute the full edit using Remotion and FFmpeg into a vertical 9:16 MP4 (1080x1920, 60fps, crisp audio).
2. Save the final export directly to: "Exports/[PROJECT_NAME]_Final.mp4".
3. Do not overwrite or modify any original raw footage in "Raw Footage/".
4. Provide a final summary showing cuts made, total duration, and confirmation of the export path.
```

---

### Notes
- These run on your own machine through Claude Code's local shell. The engines are local — no cloud credits.
- Phase 1 installs software: Claude must show the plan and get your yes first.
- Change 9:16 / 1080×1920 / 60fps in Prompt 4 if you want 16:9 (1920×1080) for standard YouTube.
- Keep raw footage safe — the pipeline always works on copies and writes to `Exports/`.
