---
name: guide-startup-product
description: Operating manual for startup and product work — idea validation, product specs, roadmaps, sprint plans, competitor and market analysis, pitch and investor material, pricing, launch, content and growth plans, product analytics, and YouTube channel strategy (ideas, scripts, titles/thumbnails, post-upload SEO, launch analysis, monetization). Use for StudioVerse AI, the AI trading-app idea, pitch competitions, and growing a YouTube channel.
---

# Startup and Product Guide

Builds on `guide-core`. Building the product follows `claude-build-playbook`; AI features follow `guide-ai-engineering`; analytics follow `guide-data-bi`.

## 1. Purpose and scope

Decide **what to build, for whom, and how to prove it works**, then turn that into specs, plans, pitches and launch material. Judge every idea on expected upside, probability of success, risk, time, opportunity cost, skill growth, scalability and ethics. Not covered: legal, tax or investment advice — flag when a professional is needed.

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Ideas and problem space | `product-brainstorming`, `be-ambitious`, `product-lens`, `where-the-revenue-is` | — |
| Market and competitors | `market-research`, `competitive-brief`, `competitive-intelligence`, `competitive-platform-analysis`, `deep-research` | Web search, Opera |
| Users | `user-research`, `synthesize-research`, `customer-voice` | Wispr Flow (interview notes), Google Docs |
| Product definition | `write-spec`, `product-manager`, `product-capability`, `ux-copy` | Figma |
| Planning | `roadmap-update`, `sprint-planning`, `cto`, `engineering-manager`, `capacity-plan` | Sheets |
| Metrics | `metrics-review`, `product-tracking-model-product`, `product-tracking-design-tracking-plan`, `product-tracking-business-case` | PostHog (needs sign-in) |
| Money | `roi-calculator`, `cash-flow-snapshot`, `two-columns` | Sheets |
| Pitch | `pitch-psychologist`, `investor-materials`, `investor-outreach`, `frontend-slides` | Google Slides |
| Fundraising (seed bundle) | `seed-plan`, `seed-deck`, `seed-market`, `seed-model`, `seed-investors`, `seed-scout`, `seed-closer`, `seed-dataroom`, `seed-terms`, `seed-updates`, `seed-coach` | Each has a local Python script; web search for `seed-investors`/`seed-scout` |
| Go-to-market | `campaign-plan`, `content-strategy`, `social-content-engine`, `email-sequence`, `seo-audit`, `seo-ai-visibility`, `brand-voice` | Gmail (drafts only) |
| YouTube channel (CGE bundle) | `lite-cge-video-idea-finder`, `lite-cge-scriptwriter`, `lite-cge-holy-trifecta`, `lite-cge-launch-optimization`, `lite-cge-settings`, `lite-cge-monetization` | YouTube (manual — no API connected); `guide-ai-media` to produce the video |
| Growth review | `growth-pulse`, `performance-report`, `win-loss-review` | — |
| Funding and programmes | `grant-rfp-writer`, `proposal-builder` | — |
| Stakeholders | `stakeholder-update`, `stakeholder-map` | Gmail, Docs |

## 3. What each contributes

- **product-lens / product-brainstorming** — sharpen the problem, user and wedge before solutions.
- **market-research / competitive-brief** — market size logic, alternatives, positioning; always with sources.
- **write-spec** — a buildable spec: problem, users, scope, non-goals, flows, acceptance criteria, metrics.
- **roadmap-update / sprint-planning** — sequencing with dependencies and capacity.
- **product-tracking-*** — events and properties tied to the questions the business must answer.
- **pitch-psychologist / investor-materials** — narrative built around the audience's decision; deck and one-pager.
- **campaign-plan / content-strategy** — launch plan, channels, calendar, success measures.
- **roi-calculator / two-columns** — honest numbers: claimed vs real savings or revenue.
- **Seed fundraising bundle** (11 skills, use when actually raising — not before there's traction to raise on): `seed-plan` (9-section business plan) → `seed-deck` (10-slide investor deck) → `seed-market` (TAM top-down / SAM bottom-up / SOM) → `seed-model` (36-month model: customers, GMV, revenue, payroll, runway) → `seed-investors` (finds investors from public sources only) → `seed-scout` (competitor weaknesses from their App Store reviews) → `seed-closer` (outreach emails and follow-up) → `seed-dataroom` (the 9 standard folders investors ask for) → `seed-terms` (reads a SAFE / term sheet, does the dilution math, flags clauses for a lawyer) → `seed-updates` (monthly investor update) → `seed-coach` (rehearses the hard investor questions). These go deeper than `investor-materials` / `investor-outreach`; use those for a quick one-off, the seed bundle for a real raise.
- **CGE YouTube bundle** (Shane Hummus method; free Lite versions that upsell a paid full system — ignore the upsell): `lite-cge-video-idea-finder` finds proven, low-risk ideas (Icahn Method, run by hand in YouTube search); `lite-cge-scriptwriter` writes a 500–800-word teleprompter script; `lite-cge-holy-trifecta` builds the title + thumbnail concept + intro as one matched package; `lite-cge-launch-optimization` reads a published video's real numbers and names the single fix for the next upload; `lite-cge-settings` runs the 5-step post-upload workflow (hook audit, SEO description, pinned comment, poll, mid-roll); `lite-cge-monetization` builds a layered income plan with realistic ranges.

## 4. When to activate them

| Stage | Activate |
|---|---|
| New idea | `product-lens`, `market-research`, `competitive-brief`; ask: is this a distraction from current priorities? |
| Before building | `write-spec`, `product-tracking-design-tracking-plan` |
| Planning a cycle | `roadmap-update`, `sprint-planning` |
| Before a pitch or competition | `pitch-psychologist`, `investor-materials` |
| Actually raising a seed round | the `seed-*` bundle, in the order above |
| Rehearsing investor Q&A | `seed-coach` |
| Reading a SAFE or term sheet | `seed-terms` (then a real lawyer for anything binding) |
| Before launch | `campaign-plan`, `content-strategy`, `seo-audit` |
| Planning a YouTube video | `lite-cge-video-idea-finder` → `lite-cge-scriptwriter` → `lite-cge-holy-trifecta` |
| Just uploaded a video | `lite-cge-settings` |
| A video underperformed | `lite-cge-launch-optimization` |
| Making a channel pay | `lite-cge-monetization` |
| After launch | `growth-pulse`, `metrics-review` |

**Connection check first:** PostHog, Notion, Linear, Slack, Stripe and similar need sign-in; if a step needs one, stop and ask me to connect it. Gmail and Docs are connected but **sending, posting and publishing are always gated**.

## 5. How they work together

**Idea to decision:** `product-lens` → `market-research` + `competitive-brief` (sourced) → `user-research` (5 conversations plan) → decision matrix (upside, probability, risk, time, opportunity cost, skill growth, scalability, ethics) → go / park / kill.

**Spec to sprint:** `write-spec` → `product-tracking-design-tracking-plan` → `cto` review (build vs buy) → `roadmap-update` → `sprint-planning` → build (Playbook).

**Launch:** `brand-voice` → `campaign-plan` → `content-strategy` → `social-content-engine` (calendar) → assets (`guide-ai-media`) → `seo-audit` → launch → `growth-pulse` after 2 weeks.

**YouTube video, end to end:** `lite-cge-video-idea-finder` (proven idea) → `lite-cge-scriptwriter` (script) → `lite-cge-holy-trifecta` (title + thumbnail concept + intro) → **produce the video with `guide-ai-media`** (and `claude-build-playbook` for the YouTube export specs) → upload → `lite-cge-settings` (post-upload SEO and workflow) → after a few days `lite-cge-launch-optimization` (one fix for next time). Run `lite-cge-monetization` once per channel, separately, to plan income. This guide owns the strategy and packaging; `guide-ai-media` owns making and editing the footage.

## 6. End-to-end workflow

1. **State the bet:** user, problem, why now, why me, what success looks like in numbers.
2. **Check fit with my priorities** (current hackathon deadlines, studies, CISO path). If it conflicts, say so and recommend what to cut or defer.
3. **Evidence:** competitors and alternatives with sources; 3–5 real user signals.
4. **Smallest test** that could prove or kill the idea (landing page, demo, concierge test).
5. **Spec and plan** only for what the test needs.
6. **Build, measure, review** against the success numbers.
7. **Decide** with a matrix; record the decision and reasons.

## 7. Quality checks and validation

- Market numbers sourced and dated; bottom-up estimates shown with formulas.
- Specs have non-goals and acceptance criteria.
- Every metric has an event that produces it.
- Pitch claims are true today; traction is real, not projected.
- Pricing and revenue models tested against real competitor prices.
- Ethics check: no dark patterns, no misleading claims, no fake reviews or testimonials.

## 8. Common mistakes and limits

- Building before testing demand.
- TAM-from-the-sky numbers.
- Too many ideas at once — force a choice and park the rest.
- Copying a competitor's positioning instead of finding a wedge.
- Trading app: research and paper trading are fine; anything that handles other people's money or gives advice triggers regulation (SEBI in India) — flag and get professional advice before building that.
- Sales and SMB plugins (CRM, payroll, invoicing) exist but are not part of my current work; don't activate them by default.

## 9. Reports and deliverables

- **Opportunity memo** (Doc): bet, evidence, matrix, decision.
- **Spec** (Doc) and **roadmap** (Sheet or Tasks artifact).
- **Pitch deck** (Slides) and one-pager.
- **Launch plan** with calendar and metrics.
- **Growth review**: what moved, why, three actions for next period.
