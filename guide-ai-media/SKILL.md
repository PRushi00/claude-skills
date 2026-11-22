---
name: guide-ai-media
description: Operating manual for AI media and content production — generated images, video, music, voice and 3D models, ads, product shots, social clips, explainers and demo videos. Use for StudioVerse demos, hackathon videos, product marketing and social content. Every paid generation needs approval.
---

# AI Media and Content Production Guide

Builds on `guide-core`. Code-rendered motion graphics and site backgrounds follow `claude-build-playbook` §7–8; this guide covers generated media and the production pipeline around it.

**If the MotionForge plugin is installed, prefer it for making a motion-design video from a brief or script** (reels, Shorts, explainers, kinetic type, faceless/UGC, 3D scenes). It runs the whole chain — hooks and script in 10 languages, consent-gated voice-over with word timings and captions, a 100-style library, brand kits, HyperFrames + three.js scenes, and a self-checking QA critic — further than the loose skills here. Start it with its `motion-director` skill. Use this guide for pure image generation, AI footage (Runway/Higgsfield) and the cloud edit tools. Editing an uploaded **photo** is `photo-editing`; editing **recorded footage** is `guide-video-editing`.

**Editing real recorded footage** (talking-head, screen recording, Shorts) — cutting dead air, word-level captions, levelling audio and rendering to 9:16/16:9 locally with FFmpeg + Whisper — is `guide-video-editing`, a self-contained local pipeline (no cloud credits). This guide stays for generated media and the Adobe/Runway cloud edit tools.

**For a YouTube video:** this guide makes and edits the footage. The channel strategy around it — finding the idea, writing the script, the title/thumbnail/intro package, post-upload SEO, diagnosing a flop, and monetization — lives in the CGE skills under `guide-startup-product` (`lite-cge-*`). Produce here; package and grow there.

## 1. Purpose and scope

Produce on-brand images, video, audio and 3D assets with the fewest generations and the least spend. Covers: briefs, choosing code-rendered vs generated media, generation, editing, versions per platform, and asset tracking. Not covered: website builds (Playbook).

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Brand and message | `brand-discovery`, `brand-voice`, `brand-style`, `content-creation`, `content-strategy` | — |
| Code-rendered motion (default for graphics, text, UI) | `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-video-creation`, `manim-video` (maths/technical explainers), `motion-foundations`, `motion-patterns` | — |
| Generated video and images | `fal-ai-media` | **Higgsfield** (image, video, audio, 3D, ads studio, upscale, background removal), **Runway** (video, image, music, speech, ads, upscale), **abracadabrax** (AI video, image-to-video, product photos, background music) |
| 3D models | `meshy-3d-generation`, `meshy-openclaw`, `contenta-cad` | cad-converter, Higgsfield 3D, domain-aware-threejs |
| 3D art / game assets / VFX (hand-built, not AI-generated) | **Blender Skills plugin** (`blender-director`, `blender-modeler`, style/genre skills) | Blender + Blender MCP |
| Editing and post | `video-editing`, `adobe-edit-quick-cut`, `adobe-cleanup-audio`, `adobe-resize-photos-and-videos`, `adobe-summarize-media`, `videodb`, `tasteforge-video` | Adobe (needs sign-in) |
| Image prep | `adobe-product-photo-cutout`, `adobe-expand-image`, `adobe-batch-edit-photos`, `adobe-create-social-variations` | Higgsfield/Runway background removal and upscale |
| Reference analysis | `rtf` (word-timed YouTube transcript + graphic cue points), `design-teardown` | Higgsfield video analysis |
| Design files | `figma-use-motion`, `figma-implement-motion`, `figma-use` | Figma |
| Distribution | `social-content-engine`, `social-publisher`, `crosspost` | (posting is always gated) |

## 3. What each contributes

- **hyperframes** — HTML/CSS/GSAP compositions rendered to MP4; deterministic, editable, cheap. First choice for titles, UI demos, kinetic type, logo stings.
- **remotion-video-creation** — React-based video when the project is already React. Flag Remotion's company licence on client work.
- **manim-video** — precise technical and mathematical animation.
- **Higgsfield / Runway / abracadabrax** — photoreal or stylised footage, images, music and voice that code cannot draw. They spend credits.
- **fal-ai-media** — access to fal-hosted image/video models (needs a FAL key).
- **meshy** — text/image-to-3D models, textures, rigging; output GLB for the web via cad-converter if needed.
- **rtf** — finds the moments in a reference or talk video where a graphic would help, with in/out times.
- **adobe-*** — practical post-production: cuts, audio cleanup, resizing, cutouts, variations.

## 4. When to activate them

| Request | Route |
|---|---|
| Text, UI, logo, data, diagrams in motion | Code-rendered (`hyperframes`, `manim-video`) — no credits |
| Real people, places, physical products in motion | Generated (Higgsfield/Runway) — approval required |
| Product photo on a new background | `adobe-product-photo-cutout` or Higgsfield/Runway background tools |
| Music bed | Code-synthesised first (Playbook §7); abracadabrax/Runway music only with approval |
| 3D object for a site | `meshy-3d-generation` → GLB → Playbook §6 |
| Many aspect ratios | Build once, re-frame (`adobe-resize-photos-and-videos`, composition variants) |

**Connection check first:** confirm the Higgsfield, Runway or abracadabrax tools are present; Adobe needs sign-in; fal needs `FAL_KEY`; meshy signs in through the browser. If missing, stop and ask me to connect. **Before any generation, check the credit balance (Higgsfield `balance`, Runway plans/credits) and show me the quote.** HyperFrames' Pro skills (`reverse-any-video`, `style-sampling`) need a paid plan — ask before using them.

## 5. How they work together

**Ad / promo chain:** `brand-voice` + `content-creation` (script, one message) → storyboard (shots, durations, which are code vs generated) → quote and approval → generate only the generated shots (one test shot first) → `hyperframes` for titles, UI and end card → `video-editing` / `adobe-edit-quick-cut` assembly → `adobe-cleanup-audio` → per-platform exports → contact-sheet critique (Playbook §12).

**Product shots:** source photo → `adobe-product-photo-cutout` → scene generation or `abracadabrax` product photo → `adobe-create-social-variations`.

**Explainer:** `rtf` or script → `manim-video` / `hyperframes` scenes → voice (Runway speech, approval) → edit.

## 6. End-to-end workflow

1. **Brief** (Playbook Appendix A structure): goal, audience, one message, format(s), length, look, sound, deadline, budget in credits.
2. **Shot list** marking each shot code-rendered or generated, with reasons.
3. **Quote** credits for generated shots; get approval.
4. **Test one shot** at low cost; check composition, continuity, artefacts, hands/faces, any rendered text.
5. **Generate the rest** with fixed seeds, references and style settings for consistency.
6. **Assemble and finish:** edit, titles, sound, colour consistency.
7. **Critique loop** (Playbook §12): contact sheet every 0.5 s, fix, re-check; minimum 3 rounds.
8. **Export** per platform; verify with `ffprobe`.
9. **Log assets** in the manifest.

## 7. Quality checks and validation

- Message clear muted; text readable at phone size; first 2 seconds hook.
- No artefacts: warped hands, melting text, flicker, identity drift between shots.
- Consistent colour, lighting and style across generated and code-rendered shots.
- Audio: no clipping, about −14 LUFS for social, effects in sync.
- Exports: correct resolution, fps, duration, H.264 `yuv420p`, AAC, faststart; vertical safe zones respected.
- Credits spent vs quoted, reported.

## 8. Common mistakes and limits

- Generating what code can draw (text, UI, charts, logos) — slower, costlier, worse.
- Spending credits without a quote and a test shot.
- Likeness of real people, celebrities, or other brands' characters and logos — do not generate.
- AI influencer or voice clones of real people without their written consent — refuse.
- Licence blind spots: check each model's commercial terms and the platform's AI-content disclosure rules.
- Generated text inside images is unreliable; add text in code.

## 9. Reports and deliverables

- Final files per platform, plus the source composition (`/motion`) for re-renders.
- **Asset manifest:** file, tool/model, prompt or source, seed, licence/terms, credits used, date.
- **Production report:** brief, shot list (code vs generated), rounds of critique and what changed, ffprobe results, total credits.
