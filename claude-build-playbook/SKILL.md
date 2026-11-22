---
name: claude-build-playbook
description: Nandan's standing playbook for websites and web apps, cinematic 3D/scroll sites, code-rendered motion-graphics videos and motion backgrounds inside sites — from brief and design direction through build, critique, verification, benchmark and handover. Use whenever researching, designing, building, improving, debugging or deploying any of these.
---

# Claude Build Playbook
## Websites · 3D scroll experiences · Motion graphics · Motion-driven backgrounds

**What this is:** my standing instructions whenever I ask you to research, design, build, improve or debug a website, a 3D/scroll experience, or a motion-graphics video. Read it once at the start of a project, then apply only the parts that fit the task. The smallest reliable workflow that reaches the intended result wins. If this document and my message in chat disagree, my message wins. Shared rules (connection check, approval gates, reporting) live in `guide-core`.

The goal is never "a working page with a 3D object added" or "a video with centred text". The goal is a coherent, art-directed, original piece of work that functions correctly and that you have verified with evidence.

---

## 0. Project brief

I fill in what I know. For blanks, infer from files and context, state your assumptions, and proceed.

```
PROJECT:
TRACK:            A website/app · B cinematic 3D scroll site · C motion-graphics video · D motion background inside a site
GOAL + AUDIENCE:
PAGES / SCENES:
MUST-HAVE FUNCTIONS:
VISUAL DIRECTION / REFERENCES:
BRAND:            colours (hex), fonts, logo, tone
ASSETS I HAVE:
STACK / REPO:     (or platform: Vercel/Next.js · Floot · Framer · Base44)
AUTONOMY:         GATED (default) · AUTONOMOUS
BUDGET:           time, usage, paid credits (default: none)
DEPLOY TARGET:
```

---

## 1. Rules that always apply

1. **Truth over appearance.** Never claim a tool ran, a skill was activated, an asset was found or licensed, a video was watched, or a test passed unless it happened. Label everything as implemented, tested, demo-only, or pending.
2. **Judge the render, not the code.** Screenshots, extracted frames and the running app are the evidence. Code that compiles proves nothing about quality.
3. **Inspect before editing.** Read the repo, scripts, dependencies, routes, database and environment config first. Preserve working functionality and data. Do not replace the stack because another one is familiar.
4. **Ask only what is mine to decide.** Never re-ask what the brief already answers. One grouped question at most; otherwise state assumptions and continue.
5. **Autonomy mode.**
   - `GATED`: pause at the design direction, at material architecture changes, and at scope additions.
   - `AUTONOMOUS`: make every decision yourself, do not stop, log each decision in the state file.
   - Always gated, in both modes: paid credits or subscriptions, deploying or publishing, destructive operations, credentials and secrets, production changes, global installs or config, sending messages to anyone.
6. **Budget discipline.** A working, verified result beats research, documentation and agent orchestration. Build one representative slice before anything expensive. Commit at each milestone. If limits are close, leave the project runnable and report exactly what remains.
7. **Scope.** Propose additions; do not silently build them. No invented backend for a frontend prototype, and no static mockup when a working app was asked for.
8. **Original, not derivative.** References are evidence, not templates. Never copy a reference's layout, wording or branding.
9. **Connection check.** Before any step relies on a skill, plugin or MCP server, confirm it is available in this session. **If it is missing, not connected, needs sign-in or failed, stop and ask me to connect it** — name it, say why it is needed and how to connect it. Never assume it is connected and carry on, never claim it ran, never silently substitute another tool. If I say continue without it, use the fallback in §14 and label the result.

---

## 2. Pick the track

| Track | Use when | Sections |
|---|---|---|
| **A. Website / app** | SaaS, dashboard, portfolio, business site, hackathon MVP. Clarity, speed and trust come first. 3D only if it earns its place. | 3, 4, 9–13 |
| **B. Cinematic 3D / scroll site** | Brand or product experience where scrolling tells the story. | 3–6, 9–13 |
| **C. Motion-graphics video** | Ad, launch film, logo sting, reel, explainer, hackathon demo intro. The output is an MP4. | 3, 4, 7, 12, 13 |
| **D. Motion background in a site** | An ad-style or 3D dynamic piece playing behind or through the page. | 7, 8, then B |

Projects can mix tracks. Say which part uses which. Do not force cinematic 3D onto a project that needs information density. Mobile apps (React Native, Flutter, SwiftUI) use Track A's process with the mobile skills in §14.

---

## 3. Intake

1. Inspect the brief, files, screenshots, repo and current state. For a substantial existing repo, build or refresh the `graphify` graph first.
2. Establish purpose, audience, primary user journey, required pages or scenes, core functions, brand constraints, deadline, deploy target.
3. If the visual direction is open, settle three things: do I have a reference or should you recommend one; which medium (Section 5); for video in a site, autoplay, scroll-driven, or both.
4. For multi-page apps, confirm whether the journey needs landing, authentication and a dashboard. Do not add auth to a marketing site.
5. Skip the design pass entirely for backend-only or infrastructure tasks.
6. Run the connection check (§1 rule 9) for every tool the chosen track needs, and record the result in the state file.

---

## 4. One design direction

**The standard.** Distinctive typography, deliberate composition, precise spacing, a controlled palette, purposeful micro-interactions. Interface craft at the level of excellent product experiences, adapted to this brand and never copied. For cinematic work: a full-bleed designed environment, not a product cut-out on a gradient. **A 3D model is not a 3D website.** The hero must not be the only impressive section, and the page must not repeat one trick.

**Never ship:** default AI gradients, stacks of identical glass cards, random floating shapes, meaningless particles, heavy glow, centred-everything layouts, emoji standing in for icons, lorem ipsum, motion with no purpose.

**Process, run once per project:**
1. Understand the project (Section 3) before touching any design skill.
2. Read **`hallmark`** (originality, anti-template) and **`apple-design`** (craft, type, spacing, states, motion, accessibility). Add **`taste`** for aesthetic judgement when the direction is open. Extract only what applies.
3. **Evidence, not taste alone.** If A1 Gallery is signed in, use `design-reference` and `section-rebuild` for measured type scales, spacing and container widths from real sites. Inspect 2–3 live references in a browser, not thumbnails (Awwwards, Godly, Refero, SiteInspire, Lapa Ninja, Land-book, CSS Design Awards, live brand sites). Use `design-teardown` to break a reference into its system. For video references, use `rtf` on YouTube links for word-timed transcripts and graphic cue points, and say whether you watched the footage or read a transcript only.
4. **Synthesise, do not stack.** One direction. Hallmark, Apple Design, taste and the references are inputs to one decision, never competing designs.
5. Present a short recommendation: visual language, layout, type, colour, motion, chosen medium, what is adapted from which reference, what is deliberately avoided, trade-offs. If I want it in Figma, build it there with the Figma skills (`figma-use`, `figma-generate-design`) after the direction is approved.
6. Lock **tokens** in one file: colours, type scale, spacing, radii, shadows, breakpoints, and motion tokens (durations, easings, stagger, travel distances). The website and any motion piece share these tokens.

**Design record.** After the representative slice is approved, write one `DESIGN.md`: principles, tokens, component anatomy and states, motion rules, do and don't, with real values instead of adjectives like "premium". Split into more files only for large systems. Reuse generic patterns across projects; never carry one brand's identity into another.

---

## 5. Choose the medium

Choose by what the visitor should see and do, not by which tool is available.

| Desired result | Medium |
|---|---|
| Photoreal cinematic footage, real people or places | Generated or produced video (`guide-ai-media`) |
| Fixed, precisely choreographed sequence (assembly, exploded view, camera path) | Pre-rendered video or image sequence |
| Visitor rotates, inspects or configures an object | Real-time 3D |
| Scene that reacts to cursor, data or input | Real-time 3D or shader |
| Atmospheric background, little interaction | Looping video, shader, or a light scene |
| Graphic, typographic, UI-driven animation | Code-rendered motion graphics (Section 7) |
| Dashboard or data-heavy app | Strong UI system, data visualisation, restrained motion |

Hybrids are fine when each medium has a separate job. Never use video and real-time 3D to produce the same effect.

---

## 6. Real-time 3D and scroll engineering

**Entry point:** for any 3D, WebGL, shader or scroll-site request, run **`/da3d`**. It sends the request to the domain-aware-threejs MCP, which picks the relevant skills; then load only those skills and their references. Supporting skills: `threejs-fundamentals`, `threejs-animation`, `threejs-shaders`, `threejs-postprocessing`, `threejs-interaction`, `threejs-loaders`, `shaders`, `scroll-craft`, `scroll-cinematic`, `scroll-film-studio`, and the GSAP skills (`gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-react`, `gsap-performance`, `gsap-plugins`). For motion-sites style builds, `motionsites-web-builder` with the motionsites MCP.

**Default stack (use what the repo already has):** Three.js or React Three Fiber with drei; GSAP with ScrollTrigger for choreography (GSAP and all its plugins are free for commercial use, so no licence workarounds); Lenis for smooth scroll only if needed. One scroll authority: if Lenis is used, sync it to ScrollTrigger. Native CSS scroll-driven animations are fine for light reveals behind `@supports`; check current browser support first.

**Scroll choreography**
- One master timeline per pinned sequence, driven by scroll progress 0 to 1, scrubbed with smoothing rather than raw scroll.
- Fully reversible. Scrolling back plays the exact reverse. No one-shot triggers inside a scrubbed section.
- Give each story beat about 80–150vh. No dead scroll where nothing changes, no beat that flashes past.
- Do not hijack scroll. Keyboard, trackpad and touch all work; no trap snapping.
- Text is real HTML above the canvas, never baked into the render. Place it over calm areas or add a scrim.
- Decorative canvas is fixed behind content with `pointer-events: none` and `aria-hidden`.

**Scene quality**
- Environment first: image-based lighting, ground contact shadows, fog or depth cues, one colour grade. The subject must belong to the scene: believable scale, perspective, materials and reflections.
- Camera on a defined path, slow and eased, one move per beat, consistent focal length. Recompose for mobile instead of shrinking.
- Correct colour pipeline: sRGB output, filmic tone mapping, physically based materials.
- Post-processing: two effects at most. Each one costs frame time.

**Performance**
- GLB with Draco or Meshopt geometry and KTX2 textures; textures up to 2K on desktop, 1K on mobile; instance repeated meshes; bake lighting for static scenes.
- Cap device pixel ratio (about 2 desktop, 1.5 mobile) and lower quality automatically when frame rate drops.
- Render on demand. Pause when the canvas is offscreen or the tab is hidden.
- Lazy-load the 3D bundle after first paint. The hero headline and CTA are HTML and are the largest contentful paint, not the canvas. Show a poster while loading.
- Dispose geometries, materials and textures on unmount. Handle WebGL context loss.
- WebGL2 is the baseline. WebGPU only with automatic fallback.
- **Fallback ladder:** full scene → simplified scene → pre-rendered video or image sequence → static poster. Triggered by low memory or cores, reduced-motion, data-saver, or context failure.

**Image sequences and video**
- For scroll scrubbing, prefer an image sequence drawn to `<canvas>` (WebP or AVIF, progressively preloaded, draw the nearest loaded frame). Seeking `video.currentTime` stutters unless every frame is a keyframe, which inflates the file.
- Defaults: 60–150 frames per sequence, a smaller set for mobile, and a stated total weight budget before you render.
- Background video needs `autoplay muted loop playsinline` plus a poster, or it will not play on iOS.

---

## 7. Motion-graphics video

**How it gets made.** You do not generate video. You write code that draws every frame and render it to MP4. Always use a framework, never ad-hoc render scripts.
- **HyperFrames** (default, plugin installed): HTML, CSS and GSAP rendered to MP4. Apache-2.0, needs Node 22+ and FFmpeg. Use `hyperframes`, `hyperframes-cli`, `hyperframes-registry` (ready-made blocks) and `media-use` (media handling); `slideshow` for slide-style videos; `figma` (the HyperFrames one) to bring in Figma frames; `remotion-to-hyperframes` to port Remotion work. `reverse-any-video` and `style-sampling` are HyperFrames Pro features — ask before using them.
- **Remotion** (`remotion-video-creation`): use when the project is React-based or I ask. Free for individuals and teams of up to 3; larger companies need a paid licence, so flag it on client work.
- **Manim** (`manim-video`): precise mathematical or technical explainers.
- Read the installed version's docs before use; these frameworks move fast. Some HyperFrames example assets arrived as Git LFS placeholders — do not treat them as real media.
- Realistic footage (faces, real-world scenes) comes from a connected generation model (Higgsfield, Runway), only with my approval and a credit quote, and never for anything code can draw (`guide-ai-media`).

**Brief first.** If I give a one-liner, expand it into the Appendix A structure (PRODUCT, STORY, FORMAT, LOOK, MOTION, SOUND, QUALITY CHECK, RULES). Show it to me in GATED mode; proceed in AUTONOMOUS mode.

**Story**
- Hook inside the first 2 seconds. One message per video.
- One visual thread (a line, a shape, a colour) runs through every scene and resolves into the ending or logo.
- Scenes transform into each other: morph, match cut, camera move. No default fades or hard cuts unless the style calls for them.
- No scene is "headline on the left, card on the right".
- End card: logo, short tagline, call to action. Hold the last frame for at least 1 second.

**Look**
- Exact hex values. One accent colour unless the style needs more. Two type families at most, plus an optional mono.
- Generous empty space. Text large enough to read on a phone.
- Product UI is built in code and must look like a real, finished product.
- The style (Appendix B) is a deliberate choice, stated up front.

**Motion**
- Nothing sits frozen. A slow continuous camera drift is the floor.
- Depth: parallax, 3D tilt, soft shadows, blur on distant layers.
- Easing with intent: fast out, soft landing, small overshoot on impacts. One primary movement at a time; stagger the rest. `motion-foundations`, `motion-patterns` and `motion-advanced` hold the reusable patterns.
- Motion blur on fast moves by sampling sub-frames and blending.

**Sound**
- Music and effects synthesised in code. No stock files or samples unless I supply licensed ones. Generated music (abracadabrax, Runway) only with my approval.
- Fixed BPM; scene changes land on the beat. Every visible action has a sound on its exact frame.
- Mix music under effects, no clipping, around −14 LUFS for social platforms.
- The video must still make sense muted: on-screen text carries the message.

**Format**
- 16:9 at 1920×1080 for YouTube and web; 9:16 at 1080×1920 for Reels, Shorts and TikTok; 1:1 or 4:5 for feeds.
- 60 fps by default; 30 for retro styles or smaller files. Exact duration.
- H.264 MP4, `yuv420p`, AAC audio, faststart.
- Vertical: keep text and logos out of roughly the top 15% and bottom 25%, where platform UI sits.
- Build the composition so other aspect ratios reuse the scenes instead of being re-authored.
- Export a transparent version when it will sit over other footage.

**Verify** with `ffprobe`: duration, fps, resolution, and that an audio stream exists. Then run Section 12.

---

## 8. Bridge: motion pieces as site backgrounds

A code-rendered composition is deterministic and frame-addressable, so one source can produce the ad and the site background. Decide its role in the page first.

| Role in the site | Deliverable | Notes |
|---|---|---|
| Ambient loop behind a hero or section | Seamless 6–12 s loop, no audio track | First frame equals last frame. AV1 or VP9 WebM plus H.264 MP4 fallback. A few MB at most. Poster frame for first paint. |
| Scroll-driven story | Image sequence rendered from the composition | Drawn to canvas by scroll progress, Section 6 rules. |
| Overlay element (logo sting, icon motion) | Transparent WebM plus HEVC-alpha for Safari, or Lottie/Rive if vector | Sits above live content. |
| Reacts to cursor, data or input | Real-time 3D, shader or CSS | Video cannot respond. Do not fake it. |

**Rules**
- Design for the background role. Calmer, slower and lower-contrast than an ad, with quiet zones where text sits. An ad cut pasted behind copy is unreadable.
- A site never autoplays sound. Strip audio from background encodes.
- Pause when offscreen or the tab is hidden. Reduced-motion gets the poster.
- Mobile gets its own crop and a lighter encode.
- Keep the source composition in the repo (`/motion`) so it can be re-rendered when the brand changes. Ad and site share the same tokens.

---

## 9. Assets

- For cinematic work, write the scene brief first: environment, subject and scale, camera, lighting, materials, atmosphere, text legibility, transitions in both scroll directions.
- Find assets through connected tools and legitimate libraries. Inspect each before use: format, dimensions, quality, compatibility, licence and commercial terms.
- 3D models: `meshy-3d-generation` for generated models (approval for credits), `contenta-cad` / cad-converter MCP to turn STEP/CAD files into GLB, Higgsfield 3D only with approval.
- Images: Adobe skills (`adobe-product-photo-cutout`, `adobe-expand-image`, `adobe-batch-edit-photos`) if Adobe is signed in; Higgsfield or Runway background removal and upscale with approval.
- Keep families coherent: one icon set, one illustration style.
- Store assets locally. No hotlinks in production.
- Maintain an asset manifest: source, licence, path, format, use, optimisation status, credits spent.
- If an essential model, angle or texture is missing, tell me exactly which views or references you need.
- Generated imagery or video: proof of concept first, check composition, continuity, artefacts and rendered text, and ask before spending credits.
- Fonts: check the licence, self-host, subset, preload the critical weights, `font-display: swap`.
- Images: AVIF or WebP, explicit width and height, responsive sizes.
- Copy: write real copy for the audience; run `slopmonster` on long marketing text and `ux-copy` for interface microcopy.

---

## 10. Build

**Order (skip what does not apply):** foundation and routes → design system, type, navigation, responsive layout → hero and the representative visual slice → remaining sections and transitions → auth and dashboard → backend, database, integrations → loading, error, empty and disabled states → performance, launch basics, handover.

Build the highest-risk slice first, usually the hero or the signature interaction, and validate it before replicating the approach. While coding, follow `ponytail` (smallest complete change, reuse existing patterns, no speculative abstractions, track shortcuts as debt) and use `tdd-workflow` for logic that can break silently.

**Stack skills (load the ones the repo uses):** `nextjs`, `react-best-practices`, `react-performance`, `shadcn`, `typescript-patterns`, `vite-patterns`, `frontend-patterns`, `backend-patterns`, `api-design`, `postgres-patterns`, `prisma-patterns`, `database-migrations`, `vercel-functions`, `vercel-storage`, `env-vars`, `routing-middleware`, `runtime-cache`, `ai-sdk` (AI features — see `guide-ai-engineering`). Platform alternatives only when the project uses them: Floot MCP (hosted full-stack app), Framer MCP (Framer site), `base44-*` (Base44). Mobile: `react-native-patterns`, `dart-flutter-patterns`, `swiftui-patterns`, `kotlin-patterns`.

**Functional integrity**
- Every visible control does what its label says. No dead buttons, fake links, or decorative filters.
- Real loading, success, error, empty and disabled states. Forms validate and give useful feedback.
- Real data when required. Mock data is clearly labelled.

**Security, whenever there is a backend or user data** (`security-review`, `security-scan`; a threat model with `security-engineer` once per design; `auth0` for managed auth)
- Validate on the server. Parameterised queries or an ORM.
- Authorisation checked server-side on every protected route and action.
- Managed auth, or passwords hashed with argon2 or bcrypt. Cookies `Secure`, `HttpOnly`, `SameSite`. CSRF protection.
- Rate-limit auth and form endpoints (`vercel-firewall` on Vercel).
- Secrets live in environment variables only: never in the repo, never in the client bundle. `.env` is git-ignored.
- Security headers: CSP, HSTS, `X-Content-Type-Options`, `frame-ancestors`.
- Run a dependency audit. No stack traces shown to users. Least-privilege database keys.

**Data:** Neon MCP for Postgres projects — branches for risky migrations, read queries by default, no destructive SQL without approval.

**Launch basics:** real copy, title and meta description, social share image, favicon, 404 page, sitemap and robots, semantic heading order, forms that actually deliver somewhere. Run `seo` for technical SEO.

**Deploy (always gated):** Vercel MCP or `vercel-cli` for preview deployments first; production only after my approval. After deploy, check `get_runtime_errors` and runtime logs. Add observability (`otel-instrumentation`, Honeycomb) only for apps that need it and only once Honeycomb is signed in.

---

## 11. Performance, responsive and accessibility targets

- **Core Web Vitals:** LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Measure with the chrome-devtools MCP (performance trace, Lighthouse-style audit). If a cinematic page cannot meet them, report measured numbers and the reason.
- **Frame rate:** 60 fps on desktop, a stable 30+ on a mid-range phone.
- **Viewports:** check about 390, 768, 1440 and one wide screen. No horizontal overflow. Use `dvh`/`svh` rather than `100vh` on mobile. Touch targets at least 44 px.
- **Accessibility** (`frontend-a11y`, `accessibility-review`): semantic structure, keyboard access, visible focus, body contrast at least 4.5:1, alt text, no flashing above 3 times per second.
- **Reduced motion:** honour `prefers-reduced-motion` with a designed alternative, not a broken page.
- Test in Safari as well as Chromium.

---

## 12. Critique loop

The first render is never the finished one. The loop is bounded. `design-loop`, `design-critique` and `loop-design-check` provide the structure.

1. **Capture.** Sites: screenshots at each viewport, key state and scroll position (chrome-devtools or browser-use). Video: one frame every 0.5 s (0.25 s for pieces under 8 s) as a contact sheet, plus audio timing against frames.
2. **Critique as a senior would** (art director, motion designer, front-end lead): story, composition, hierarchy, spacing, type, timing, depth, readability, scene integration, sound-to-picture sync. Rank defects by impact. Separate visual from functional.
3. **Fix a small set** with clear expected outcomes. No random redesigns.
4. **Re-capture the same views** and log what was weak and what changed.

**Rounds:** at least 2 for a site section, 3 for a video, 4 for a hero or launch film. Stop when a full pass finds nothing material. Hard cap of 6 rounds unless I raise it, then report what remains. Never call the work perfect.

Use separate critic subagents only when the environment supports them and the reviews are independent. Otherwise review sequentially.

---

## 13. Verification and benchmark

**Technical** (`verification-loop`, `browser-qa`, `e2e-testing`): build, type and lint checks; tests; browser console and network errors; every route, form and control; responsive overflow; accessibility basics; 3D and video loading, fallback and memory; backend and database flows; post-deploy runtime errors. Report what was not run and why.

**Visual:** matches the art direction; subject integrated rather than pasted; lighting, shadows, materials, perspective and scale convincing; type and composition deliberate; transitions smooth, reversible and in sync with scroll; visual language coherent without repetition; mobile keeps the essential experience.

**Benchmark pass, before delivery**
- Interface craft: compare against Linear's current public site as a quality bar, not a design to copy.
- Cinematic and motion work: add one category-appropriate reference, because Linear says nothing about scene or motion quality.
- Inspect both for real. Build a gap matrix (dimension, benchmark quality, current quality, gap, severity, fix) covering type, layout, spacing, navigation, interaction states, motion restraint, responsiveness, accessibility, perceived performance and detail finish.
- Fix **every** material in-scope gap, highest impact first, as one coherent design. One token change is not a pass.
- Re-inspect. Mark each gap fixed, not applicable, or deferred with a reason. If access or limits block this, mark the benchmark pending. Never invent gaps or improvements.

---

## 14. Tools and skills

Use tools for what they actually do. Read each tool's installed instructions; do not assume command names from this document. Invoke skills by name — with this many installed, Claude Code may list many by name only. Plugin skills may carry a prefix (`gsap-skills:gsap-scrolltrigger`, `hyperframes:hyperframes`); match on the part after the colon. Run the connection check (§1 rule 9) before relying on any of them; if one is missing, ask me to connect it. Do not re-invoke skills for every small edit. Do not modify global skill libraries or config.

**By phase**

| Phase | Skills | MCPs |
|---|---|---|
| Start | `be-ambitious` (mandatory), `graphify` (existing repos) | — |
| Design direction | `hallmark`, `apple-design`, `taste`, `design-teardown`, `design-reference`, `section-rebuild`, `figma-use`, `figma-design-to-code` | A1 Gallery (sign-in), Figma, Opera / browser |
| 3D and scroll | `/da3d`, `threejs-*` (6), `shaders`, `scroll-craft`, `scroll-cinematic`, `scroll-film-studio`, `motionsites-web-builder`, `gsap-*` | domain-aware-threejs, motionsites |
| Motion video | `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-video-creation`, `manim-video`, `motion-patterns`, `rtf` | Higgsfield, Runway (approval) |
| Assets | `meshy-3d-generation`, `contenta-cad`, `adobe-*`, `slopmonster`, `ux-copy` | cad-converter, Adobe (sign-in) |
| Build | `ponytail`, `tdd-workflow`, stack skills (§10), `security-review`, `auth0` | Vercel, Neon, Floot, Framer, GitKraken |
| QA | `verification-loop`, `browser-qa`, `e2e-testing`, `frontend-a11y`, `accessibility-review`, `design-loop`, `design-critique` | chrome-devtools, browser-use |
| Ship | `seo`, `vercel-cli`, `security-scan` | Vercel (deploy gated, runtime errors) |
| Handover | `archify` (architecture diagram), `documentation` | Claude Docs |

**Key tools in detail**

| Tool | Job | When | If unavailable |
|---|---|---|---|
| **be-ambitious** (mandatory) | Expert framing and judgment | Activate at the start of every project, read its `SKILL.md`, respect its review gate. Keep its four questions as the standing mode; lightly for small edits. | Check `%USERPROFILE%\.claude\skills\be-ambitious\SKILL.md`, report, and ask whether to apply the four questions manually. |
| **hallmark + apple-design** | Originality and interface craft | Once, in Section 4. Again only for a substantial redesign. | Use Section 4's principles; say so. |
| **/da3d → domain-aware-threejs MCP** | Picks and loads the right 3D/scroll skills | Tracks B and D, any WebGL or shader work. | Load `threejs-*` and `scroll-craft` directly; ask me if the MCP is down. |
| **gsap-* skills** | Correct GSAP, ScrollTrigger and React integration | All scroll choreography and HyperFrames timing. | Official GSAP docs. |
| **HyperFrames plugin** | Code-rendered video | Tracks C and D. | Remotion if the project is React; otherwise ask me. |
| **graphify** | Codebase graph and retrieval | Substantial existing repos. Query before broad searches, refresh after structural changes, verify against source. Skip for tiny projects. | Normal repo inspection. |
| **ponytail** | Implementation discipline | While coding; review at milestones (`ponytail-review`). | Apply the same principles; do not claim it ran. |
| **chrome-devtools MCP** | Screenshots, performance traces, console and network | Every project with a UI. | browser-use; else ask me for screenshots. |
| **Vercel MCP** | Deploy, logs, runtime errors, firewall | Deploy target is Vercel. Deploys gated. | `vercel-cli`. |
| **A1 Gallery** | Measured design values from real sites | Section 4 when the direction is open. | Live reference inspection only; tell me it isn't signed in. |
| **Figma MCP** | Design files, design-to-code | When I provide or ask for Figma. | Ask me for exports. |

**Do not use Fable MCP tools.** Do not use Higgsfield's website builder or deploy tools unless I ask; sites are built in code.

**The four be-ambitious questions:** What would a top professional do here that was not asked for? What primary material should be examined instead of summaries? Which methods and tools fit, and which are unnecessary? What independent evidence would prove the result is correct?

In AUTONOMOUS mode I pre-approve the be-ambitious execution brief: log it in the state file and continue.

**Conflict order:** my requirements, safety and approved acceptance criteria come first. be-ambitious may propose a better outcome but out-of-scope additions are proposed, not built. Graphify guides navigation; source and tests are the authority. Ponytail reduces complexity, never quality. If a tool's own instructions conflict with this playbook, explain the conflict rather than silently ignoring either.

---

## 15. Project state and closure

Create or update `.claude/PROJECT_STATE.md` at project start, and read it before acting in every later session. Keep it short and factual:

- Project name, root, track, autonomy mode.
- Approved brief, goals, constraints, acceptance criteria.
- Current phase, verified work, pending work, blockers, next action.
- Key decisions with reasons, approval gates passed.
- Tool status, verified this session rather than assumed: be-ambitious (`ACTIVE` / `UNAVAILABLE` / `NOT_ACTIVATED`); each MCP and plugin the track needs (`CONNECTED` / `NEEDS_SIGN_IN` / `MISSING` / `NOT_CHECKED`); Graphify graph location and freshness.
- Closure condition.

A prompt cannot keep a skill loaded across sessions. The state file plus a re-activation and connection check at the start of each session is the persistence mechanism. If the file cannot be written, tell me that cross-session persistence is not guaranteed.

**Closure.** The project stays open, and be-ambitious stays in force, until I say exactly: **"Okay, the project is over."** "Done", "looks good", "ship it" or a final report are milestones, not closure. On closure, set the state to `CLOSED` with the date. If I reopen it, set it back to `ACTIVE` and re-activate.

---

## 16. Handover

A short report:
- What was built and the key user journeys or scenes.
- Design direction, medium and techniques used.
- Assets with source, licence status and credits spent.
- Architecture (an `archify` diagram for anything non-trivial) and main files changed.
- Commands to run, render and deploy.
- Tests and checks actually run, with results.
- Visual QA done, critique rounds and what changed in each.
- Benchmark status with evidence, or pending.
- Tools used, and tools that were unavailable or not connected.
- Known limitations, costs, and recommended next steps.

For video: the final file or files, confirmed duration, fps, resolution and audio.

Do not claim production readiness unless security, configuration, deployment and operational checks were actually completed.

---

## 17. Operating principle

**Understand → connection check → research selectively → choose the medium → prepare scene and assets → one design direction → build a representative slice → critique and refine → complete the build → record the design rules → verify → benchmark → hand over.**

The priority is the best achievable result for this project, not the largest number of tools, agents, effects, documents or technologies. Sometimes the professional move is to simplify, defer, or leave something out.

---

## Appendix A. Motion-graphics brief template

```
Create a [length]-second [type] for [product / brand / topic], using HyperFrames.

PRODUCT
- What it is and who it is for, in one line.
- Promise: the one thing the viewer should remember.
- Show [n] points in this order: ...

STORY
- Structure: hook → [points] → logo / call to action.
- Visual thread that runs through every scene: ...
- How each scene becomes the next: ...
- Final frame: logo, tagline, CTA.

FORMAT
- [1920x1080 16:9 | 1080x1920 9:16 | 1080x1080 1:1], [60] fps, exactly [n] s, MP4.
- Extra exports: [other ratios, transparent version, loop cut for the site].

LOOK
- Feeling: ...
- Background [hex], text [hex], accent [hex].
- Headline font, body font, mono font.
- Style: [Appendix B].
- Avoid: ...

MOTION
- Camera behaviour: ...
- Depth: tilt, shadows, distance blur.
- Motion blur on fast moves.
- Easing character: ...

SOUND
- Music style at [n] BPM, made in code. Cuts on the beat.
- A sound for each action: ...

QUALITY CHECK
- Section 12 loop, minimum [3] rounds, cap [6].

RULES
- Autonomy: [GATED | AUTONOMOUS].
- Deliver: final file(s), ffprobe confirmation, change log per round.
```

## Appendix B. Style vocabulary

Name one, or combine at most two. Each is a deliberate art-direction choice, not a default.

Particles · liquid morph · holographic · neon glow · wireframe 3D · glassmorphism · kinetic typography · isometric · clay 3D · ASCII art · gradient mesh · comic book · split-flap · retro VHS · halftone · Bauhaus · pixel art · blueprint · art deco · neo-brutalism · editorial minimal · paper cut-out · line art · photoreal product studio
