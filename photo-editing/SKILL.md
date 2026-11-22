---
name: photo-editing
description: Edit an uploaded photo with short codes — identity-locked portrait and photo editing (studio relight, background swap, outfit change, cleanup, upscale, headshot, restore, exposure fix, pose). Use when Nandan uploads a photo and types a code like /studio-quality or /background, or stacks several codes. Every edit keeps the person's real face unless told otherwise.
---

# Photo Editing (short codes)

Builds on `guide-core`. This is image editing of a photo Nandan uploads. For generating a new image from scratch, or AI video, see `guide-ai-media`. For editing recorded video footage, `guide-video-editing`.

## 1. Purpose and scope

Fast, repeatable photo edits driven by short codes. When Nandan types a code, apply its instruction to the photo he uploaded. If he stacks several codes, apply all of them in one edit. **Every edit follows `/identity-lock` unless he says otherwise.**

Scope: his own photos and photos he is allowed to edit. Not for: making a real person appear to do or say something they didn't, deepfakes of others, removing watermarks from images he doesn't own, or edits that misrepresent a real person. If a request would do that, stop and say so.

## 2. What you need (connection check first)

Photo editing needs a connected image-editing model. **Check one is available before running a code; if not, stop and tell Nandan which to connect:**
- Higgsfield `generate_image` / edit, Runway image tools (cloud, may use credits), or
- Adobe image skills (`adobe-*`, needs sign-in), or
- whatever image-edit tool is connected in the session.

Say which engine you're using, and get approval before any paid generation.

## 3. The codes

| Code | Does |
|---|---|
| `/identity-lock` | **Default on every edit.** Keep the face exactly: same face shape, eyes, nose, mouth, skin tone, skin texture, age, hairline and expression. Do not beautify, slim, smooth or restyle the face. Edit only what's asked around it. |
| `/studio-quality` | Relight like a pro studio shoot: soft key, gentle fill, clean shadows, accurate white balance, sharp focus on the eyes, natural skin texture. Same framing, same person. |
| `/clean-up` | Remove background clutter and distractions (stray objects, people, cables, signs, mess) and fill in naturally. Main subject untouched. |
| `/pose-only` | Change only the body pose to the one described. Keep face, hair, clothes, background and lighting the same. |
| `/upscale` | Sharper, higher resolution. Recover fine detail in hair, fabric and edges without adding features or changing the face. |
| `/background [describe]` | Replace the background with the one described, matching light direction and colour so the person looks really there. |
| `/outfit [describe]` | Change only the clothing to what's described. Keep face, body shape, pose and background. |
| `/fix-light` | Exposure only: lift dark shadows, recover blown highlights, correct colour casts. Nothing else. |
| `/headshot` | Clean professional headshot: shoulders up, neutral studio background, soft flattering light, same face. |
| `/restore` | Repair an old or damaged photo: remove scratches, dust, creases and fading, restore natural colour. Keep every face as it is. |
| `/original-check` | After each edit, compare the face with the original upload and report whether anything about it changed. If it did, redo the edit. |

## 4. How to apply

1. Confirm which uploaded photo the code applies to (the most recent, unless told otherwise).
2. Combine stacked codes into one edit instruction, with `/identity-lock` always included unless Nandan said otherwise.
3. Run the edit on the connected engine.
4. Run `/original-check` by default: compare the face to the original; if it drifted, redo.
5. Return the edited image and say what changed and what engine/credits were used.

## 5. Quality checks

- Face matches the original (identity-lock held) unless a face change was explicitly asked.
- Only the requested region changed; everything else intact.
- Light direction and colour of a new background/outfit match the subject.
- No artefacts: warped hands, melted edges, mismatched shadows.
- Resolution/aspect as asked.

## 6. Mistakes and limits

- Never silently beautify or slim a face — that breaks identity-lock.
- Don't edit a photo of someone else in a way that misrepresents them.
- Cloud image models cost credits and vary in quality — show a result, get approval before re-running expensive edits.
- Rendered text inside an image is unreliable; add text in a design tool instead.

## 7. Deliverables

The edited image, a one-line note of what changed, the engine used and any credits spent, and the `/original-check` result.
