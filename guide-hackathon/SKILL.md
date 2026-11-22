---
name: guide-hackathon
description: Operating manual for hackathons — Atlassian Codegeist (Forge apps), Smart India Hackathon, college and Devpost events. Use when choosing an idea, scoping an MVP, building fast, preparing the demo video, pitch deck and submission write-up, or checking a submission against the rules.
---

# Hackathon Development Guide

Builds on `guide-core` (connection check, approval gates, reporting). Product and website parts also follow `claude-build-playbook`.

## 1. Purpose and scope

Win or place in time-boxed competitions by shipping **one working, demonstrable core flow** that judges understand in under a minute, backed by a clean repo, a demo video and a submission that matches every rule. Covers: idea selection, rules analysis, MVP scope, build, platform-specific work (Atlassian Forge for Codegeist), demo, pitch and submission. Not covered: long-term product strategy (`guide-startup-product`).

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Framing and ambition | `be-ambitious`, `product-brainstorming` | — |
| Rules, judging criteria, past winners | `deep-research`, `search-first`, `competitive-brief` | Web search/fetch, Opera (open Devpost pages) |
| Scope and plan | `write-spec`, `product-manager`, `cto`, `principal-architect`, `sprint-planning` | — |
| Team-style execution | `10x-team` (switches CTO → architect → SDE → QA → security roles), `orch-build-mvp` | GitKraken (branches, commits, PRs) |
| Atlassian Forge (Codegeist) | `forge-app-builder`, `forge-debugger`, `forge-app-review`, `forge-security-review`, `forge-cost-optimizer`, `forge-connector` | **forge** MCP (Forge docs, modules, manifest), **Atlassian** MCP (Jira/Confluence test data — needs sign-in) |
| Web front end / full stack | `nextjs`, `react-best-practices`, `shadcn`, `ai-sdk`, `api-design` | Vercel, Neon, Floot |
| Code quality under time pressure | `tdd-workflow` (core logic only), `verification-loop`, `code-review`, `ponytail` | chrome-devtools |
| Architecture diagram | `archify` | Figma (FigJam) |
| Pitch and deck | `pitch-psychologist`, `frontend-slides` or `pptx`, `investor-materials` (for business framing) | Google Slides, Claude Docs |
| Demo video | `hyperframes` (motion intro/outro), `video-editing`, `remotion-video-creation`, `adobe-edit-quick-cut` | Higgsfield/Runway only for B-roll, with approval |
| Write-up | `article-writing`, `slopmonster` (de-slop the Devpost text) | Google Docs, Claude Docs |

## 3. What each contributes

- **be-ambitious** — sets the bar: what a winning team would build, and what proof judges need.
- **forge-app-builder** — scaffolds Forge apps, picks modules, runs CLI workflows (`forge create`, `forge deploy`, `forge install`). **forge-debugger** — deploy, runtime, UI and permission errors. **forge-app-review / forge-security-review** — pre-deploy checks for scopes, egress, storage, triggers and security. **forge-cost-optimizer** — keeps invocations and storage low. **forge-connector** — bringing external data into Teamwork Graph for Rovo.
- **forge MCP** — current Forge documentation, module catalogue and manifest rules; use it instead of memory for any Forge API.
- **10x-team** — structured phase switching so planning, build, QA and security all happen without a large team.
- **pitch-psychologist** — orders the pitch around the judges' decision: problem, proof, ask.
- **archify** — a checked architecture diagram for the submission and the deck.
- **slopmonster** — removes AI-sounding phrasing from the write-up (it sends drafts to a second model; don't use it on anything under NDA).

## 4. When to activate them

| Phase | Activate | Skip when |
|---|---|---|
| Day 0: rules and idea | `be-ambitious`, `deep-research`, `product-brainstorming` | Idea is fixed and rules already analysed |
| Scope | `write-spec`, `cto`, `principal-architect` | Single-file prototype |
| Platform build (Forge) | `forge-app-builder` + forge MCP; `forge-debugger` on any error | Not a Forge event |
| Build (web) | Stack skills from the Playbook | — |
| Before every deploy / submission build | `forge-app-review`, `forge-security-review`, `verification-loop` | Never skip in the final 48 h |
| Last 3 days | `pitch-psychologist`, `archify`, `frontend-slides`, `hyperframes`, `article-writing`, `slopmonster` | — |

**Connection check first:** confirm the forge MCP tools are present and the Atlassian MCP is signed in before Forge work. If either is missing, stop and ask me to connect it (`/mcp` → Atlassian). The `ads-mcp` (Atlassian Design System) server did not load at install; if UI Kit component lookups are needed, tell me rather than guessing component APIs.

## 5. How they work together

**Codegeist chain:** `be-ambitious` → `deep-research` (official rules page, judging criteria, prize categories) → `product-brainstorming` (3 ideas scored against criteria) → `write-spec` (one core flow) → `forge-app-builder` + forge MCP (scaffold, manifest, modules) → build with `10x-team` / `sde` → `forge-debugger` as needed → `forge-app-review` + `forge-security-review` → install on a free Atlassian developer site and test with real Jira/Confluence data (Atlassian MCP) → `archify` diagram → `pitch-psychologist` + slides → `hyperframes` intro + screen recording edit → `article-writing` + `slopmonster` → submission checklist.

**Generic web hackathon chain:** same front half, then Playbook Track A, Vercel MCP deploy (approval), and the same back half.

## 6. End-to-end workflow

1. **Rules audit (hour 1).** Read the official rules page yourself, not a summary. Extract: eligibility, deadline with time zone, submission fields, required video length and hosting, licence/open-source terms, judging criteria and weights, platform requirements (e.g. "built on Forge"), what counts as pre-existing work. Put them in `.claude/PROJECT_STATE.md` as acceptance criteria.
2. **Idea selection.** Three candidates, scored 1–5 on: judging criteria fit, demo-ability in 2 minutes, buildable in the time left, uses the platform deeply, originality. Pick one; record why.
3. **Scope to one core flow.** The one thing a judge clicks through. Everything else is "next steps" in the write-up.
4. **Architecture.** Keep it boring: platform defaults, managed services, no custom auth. For Forge: correct modules, minimal scopes, no unnecessary egress.
5. **Build the core flow end-to-end first**, ugly but working. Then polish the path the demo follows. Commit at every working milestone.
6. **Verify.** Run it from a clean install as a judge would. Fix crashes before features.
7. **Demo assets.** Script (problem 15 s → solution 15 s → live flow 60–90 s → impact and next steps). Record the screen; add a short `hyperframes` title and end card. Check the event's maximum video length.
8. **Deck and write-up.** Problem, who it's for, how it works (diagram), what's technically interesting, what's next. Same story as the video.
9. **Submission check** against the step-1 list, field by field. Submit at least 12 hours before the deadline.

## 7. Quality checks and validation

- Core flow works from a fresh install on a clean account (Forge: `forge install` on a test site).
- `forge-app-review` and `forge-security-review` pass; scopes are minimal and justified.
- No secrets in the repo; `.env` git-ignored; README has setup steps that actually work.
- Video: under the limit, readable text at phone size, audio level sane, no dead air.
- Every claim in the write-up is true of the submitted build; "planned" features are labelled as planned.
- Deadline converted to IST and to the event's official zone; both written in the state file.

## 8. Common mistakes and limits

- Building breadth instead of one polished flow. Judges see 2 minutes.
- Using memory for Forge APIs — they change; use the forge MCP and the skills.
- Forgetting platform eligibility rules (e.g. Forge-only, new work only, team size).
- Demo that depends on live third-party data that may fail; keep a recorded fallback.
- Paid generation credits for B-roll nobody needs. Ask first.
- `ads-mcp` is not loaded; UI Kit details must come from forge MCP docs or official docs.
- Do not use real customer or university data in a public demo.

## 9. Reports and deliverables

- **Repo:** working code, README (what, why, setup, architecture diagram, licence), tagged release for the submitted version.
- **Demo video** (MP4, within limit) and its script.
- **Deck** (Slides artifact or `.pptx` if the event requires a file).
- **Submission text** in a Doc: every required field, ready to paste.
- **Status report** to me: what works, what's demo-only, what was tested, risks before deadline, the remaining checklist with owners and times.
