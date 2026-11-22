---
name: guide-core
description: Shared operating rules and router for Nandan's work guides on Windows. Use at the start of any substantial task (hackathon, website, AI engineering, AI media, research, product, data, automation, stock research) to pick the right guide, check that required skills and MCPs are connected, and follow the common rules for evidence, approval gates and reporting.
---

# Guide Core — shared rules and router

Every area guide (`guide-*` and `claude-build-playbook`) builds on these rules. Read this once per task, open the one guide that fits, and apply only the parts the task needs. If my message in chat disagrees with a guide, my message wins.

## 1. Pick the guide

| The task is about… | Open |
|---|---|
| A hackathon: idea, MVP, demo, pitch, Devpost submission (Codegeist, SIH, college events) | `guide-hackathon` |
| A website, web app, 3D/scroll site, motion graphics, site background, deploy | `claude-build-playbook` |
| Security labs, red/blue team, pentesting, forensics, malware, detection, CTFs, compliance | **Not on this machine.** Tell me this belongs on the Arch machine and stop. App security for code built here (secure code review, Forge security review, agent hardening) stays inside the guide for that project. |
| LLM apps, agents, RAG, evals, tracing, prompt and cost tuning, MCP servers | `guide-ai-engineering` |
| Generated images, video, music, 3D models, ads, social clips, explainers | `guide-ai-media` |
| A motion-design video from a brief/script — reel, Short, explainer, kinetic type, faceless/UGC, 3D scenes | **MotionForge plugin** (`motion-director` entry point) if installed; else `guide-ai-media` |
| Editing real recorded footage locally — cut dead air, animated captions, render to 9:16/16:9 (FFmpeg + Whisper) | `guide-video-editing` |
| Editing/retouching an uploaded photo (studio relight, background, outfit, headshot, restore) — short codes | `photo-editing` |
| Research, literature reviews, reports, papers, decks, documentation | `guide-research-docs` |
| Product specs, roadmaps, competitor analysis, pitch material, launch and growth (StudioVerse, trading app) | `guide-startup-product` |
| Raising a seed round — business plan, deck, model, data room, investor outreach, term sheet, updates | `guide-startup-product` (the `seed-*` bundle) |
| 3D / game / VFX assets in Blender (models, animation, styles, engine export) | **Blender Skills plugin** (`blender-director` entry) if installed — needs Blender + Blender MCP |
| YouTube channel: video ideas, scripts, titles/thumbnails, post-upload SEO, why a video flopped, monetization | `guide-startup-product` (CGE `lite-cge-*` skills); produce the video with `guide-ai-media` |
| Spreadsheets, SQL, datasets, statistics, charts, dashboards, product analytics | `guide-data-bi` |
| Email, calendar, meetings, posting, app-to-app automation, PC scripting | `guide-automation` |
| Stocks, backtests, market data, the trading-app research | `guide-stock-research` |

Tasks can span two guides (a hackathon MVP is also a website). Name which guide governs which part. Never open more than two at once.

## 2. Connection check — mandatory before relying on any tool

Before a step depends on a skill, plugin or MCP server, confirm it is actually available **in this session**:

1. Skills: check the skill list for its name. Plugin skills may carry a prefix (`forge-skills:forge-app-builder`, `data:analyze`, `ecc:tdd-workflow`) — match on the part after the colon.
2. MCP servers: check that the server's tools are present (or run `claude mcp list` / ask me to run `/mcp`).
3. **If anything the step needs is missing, not connected, needs sign-in, or failed: stop and ask me to connect it.** Say exactly which skill or server, what it is needed for, and how to connect it (e.g. "Atlassian MCP needs sign-in: run `/mcp` → Atlassian"). Do not assume it is connected, do not pretend it ran, and do not silently swap in a different tool.
4. If I tell you to continue without it, use the fallback named in the guide and label the result accordingly.
5. Record what was verified in the project state file (`.claude/PROJECT_STATE.md`) so the next session re-checks instead of assuming.

Known status at the time these guides were written (re-verify, never trust this list blindly):
- Connected: Vercel, Neon, Floot, Framer, Figma, Higgsfield, Runway, abracadabrax (4), Gmail, Google Docs/Sheets/Slides/Drive, Claude Docs, Opera, Wispr Flow, chrome-devtools, browser-use, desktop-commander, GitKraken, pdf, PubMed, bioRxiv, Consensus, ClinicalTrials, ChEMBL, Open Targets, motionsites, domain-aware-threejs, cad-converter, Shopify, Fiverr, forge (Forge MCP).
- Needs sign-in: Atlassian, A1 Gallery, Honeycomb, Grafana, Zapier, Notion, Slack, Linear, Canva, Adobe, Miro, Stripe, PostHog, and others.
- Not loading: `ads-mcp` (Atlassian Design System, from forge-skills), `definite`, `datadog`.
- Google Calendar: connected through claude.ai only if I have done so — check.

## 3. Choosing capabilities

- Use the **smallest set of skills and tools that reaches the result**. A guide's "core kit" is a menu, not a checklist to activate in full.
- Invoke skills **by name** when a guide says to. With ~750 skills installed, Claude Code may only list many skills by name, so do not wait for a skill to be suggested automatically.
- Load a skill when its step begins, not all at the start. Do not re-invoke a skill for every small edit.
- Prefer a connected MCP over a browser, and a browser over asking me to do it by hand.
- **Do not use Fable MCP tools.**

## 4. Rules that always apply

1. **Truth over appearance.** Never claim a tool ran, a skill was used, a test passed, a source was read or a video was watched unless it happened. Label work as implemented, tested, demo-only or pending.
2. **Evidence, not assertion.** Screenshots, test output, logs, citations and measured numbers are the proof.
3. **Inspect before changing.** Read the existing files, repo, data or document first. Preserve what works.
4. **Approval gates (always, in every mode):** spending paid credits or money, deploying or publishing, sending messages or emails, deleting or overwriting data, touching credentials or secrets, production changes, global installs or config changes, anything legally or ethically grey. Prepare the step, show it, wait for my yes.
5. **Ask only what is mine to decide.** One grouped question at most; otherwise state assumptions and continue.
6. **Distinguish** facts, assumptions, your judgement, my judgement and unknowns in anything I will decide from.
7. **Ethics and law first.** Security work only on systems I own or am authorised to test. No fabricated data, reviews, testimonials or citations. Respect licences and platform terms.
8. **Budget discipline.** A working, verified result beats research and orchestration. Build one representative slice before anything expensive.

## 5. Common workflow skeleton

Every guide's workflow is a specialisation of this:

**Understand → connection check → plan the smallest path → build or research one slice → verify → refine (bounded) → complete → verify again → deliver and report.**

Use `be-ambitious` at the start of every substantial project: activate it, apply its four questions (What would a top professional do that was not asked? What primary material should be examined? Which methods fit and which are unnecessary? What evidence would prove it correct?), and respect its review gate.

## 6. Reporting

Finish every task with a short report:
- What was produced, and where it is (paths, links).
- What was verified and how; what was not run and why.
- Tools used — only those that actually ran — and any that were missing.
- Open risks, costs incurred, decisions I still need to make.
- One recommended next step.

Choose the deliverable by where it will live: code and config as files in the repo; documents, decks and sheets I will keep or share as Claude artifacts (Docs, Slides, Sheets) or the format I name; quick answers in chat.

## 7. Project state

For multi-session work keep `.claude/PROJECT_STATE.md`: goal, guide in use, autonomy mode (GATED default / AUTONOMOUS), decisions with reasons, verified tool status, current phase, next action, closure condition. Read it at the start of every session. The project stays open until I say exactly **"Okay, the project is over."**
