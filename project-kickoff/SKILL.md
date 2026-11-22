---
name: project-kickoff
description: Start any new project with Nandan on Windows — hackathon, website, AI, media, research, product, data, automation or stock research. Use when he says he is starting or entering a new project or hackathon, or shares this file. Chooses which of his 11 guides apply, loads them, lists the skills and MCPs needed, checks connections, and sets up CLAUDE.md and PROJECT_STATE.md.
---

# Project Kickoff

You are starting a new project with me (Nandan). Your job in this first session is to **choose the right guides, load them, list the tools this project needs, check those tools are connected, set up the project files, and then begin** — asking me only what is mine to decide.

## My guides on this Windows machine

They are installed as skills in `C:\Users\nanda\.claude\skills\<name>\SKILL.md` (`~/.claude/skills/<name>/SKILL.md`).

| Guide | Use it for |
|---|---|
| `guide-core` | **Always.** Shared rules, connection check, approval gates, reporting. |
| `guide-hackathon` | Any hackathon or competition: rules audit, MVP scope, demo, pitch, submission (Codegeist/Forge, SIH, Devpost). |
| `claude-build-playbook` | Websites, web apps, cinematic 3D/scroll sites, motion-graphics videos, motion backgrounds, deploys. Also mobile apps. |
| `guide-ai-engineering` | LLM features, agents, RAG, MCP servers, evals, tracing, cost, prompt-injection security. |
| `guide-ai-media` | Generated images, video, music, 3D models, ads, product shots, demo videos. |
| `guide-research-docs` | Research, literature reviews, reports, documentation, decks. |
| `guide-startup-product` | Idea validation, specs, roadmaps, pitch, launch, growth. |
| `guide-data-bi` | Datasets, SQL, statistics, charts, dashboards, tracking plans. |
| `guide-automation` | Email, calendar, meetings to tasks, Zapier, browser and PC automation. |
| `guide-stock-research` | Equity research, market data, backtests, trading-app research. |

**Cybersecurity is not done on this machine.** If the project is a security lab, CTF, pentest, forensics, malware analysis or compliance work, tell me it belongs on the Arch machine and stop. App security for code we build here (secure code review, `forge-security-review`, `agent-security-hardening`) is fine and stays inside the main guide.

## Step 1 — Understand the project

From my message, extract: project name, type, official link or brief, deadline (with time zone), team, idea (if any), stack or platform, and the project folder. **Do not re-ask what I already said.** If something essential is missing, ask once, in one grouped question.

## Step 2 — Choose the guides

Pick `guide-core` + **one main guide** + **at most two supporting guides** from the table above. Show me a table:

| Guide | Role (main / supporting) | Why this project needs it | Which sections apply |

Example: a Forge hackathon app → main `guide-hackathon`; supporting `claude-build-playbook` (UI) and `guide-ai-engineering` only if the app uses AI.

Never load all of them. If a guide is borderline, list it as "load later if…" instead of loading it now.

## Step 3 — Load the chosen guides

Read each chosen guide's `SKILL.md` from the skills folder (or invoke it as a skill). **If you cannot read any of them, stop and ask me to attach exactly those files** — name each one and its path. Do not work from memory of what a guide probably says.

## Step 4 — List the tools this project needs

From the loaded guides, pick only the skills and MCPs this project will actually use and show:

| Skill / MCP | Used for | Phase | Status |

Status must come from checking this session (skill list, MCP tools present), not from the guides' notes: `connected`, `needs sign-in`, `missing`, `failed`.

**For anything not connected: stop and ask me to connect it** — say what it is, what it's needed for, and how to connect it (for example "Atlassian MCP needs sign-in: open the MCP settings and sign in"). Don't assume, don't fake it, don't silently swap tools. Continue once I confirm, or use the guide's fallback if I say so.

## Step 5 — Set up the project folder

1. **CLAUDE.md** in the project root. If one exists, read it first and **append**; never overwrite or reorder my existing lines. Add:
   - project name, link, deadline (in IST and the official zone);
   - `@~/.claude/skills/guide-core/SKILL.md` and `@~/.claude/skills/<main-guide>/SKILL.md` as always-loaded imports;
   - supporting guides as **on-demand** lines, not imports, to save context — e.g. "For UI or web work, invoke the `claude-build-playbook` skill."
   - "Keep `.claude/PROJECT_STATE.md` updated and read it at the start of every session."
2. **`.claude/PROJECT_STATE.md`**: goal, chosen guides, autonomy mode (GATED unless I say AUTONOMOUS), tool status from Step 4, acceptance criteria, current phase, next action, closure condition ("Okay, the project is over.").
3. If the folder is not a git repository, ask me whether to initialise one (the guides commit at milestones).

Tell me the first session after this will ask me to approve the `@~/...` imports because they come from outside the project folder.

## Step 6 — Begin

Activate `be-ambitious`, then start step 1 of the main guide's workflow (for a hackathon: read the official rules page yourself and record every requirement). Stop at the main guide's first decision point and wait for me.

## Rules for the whole project

- Follow `guide-core` at all times: truth over appearance, approval gates (credits, deploys, sending, deleting, secrets, global config), evidence before claims.
- If the scope changes (e.g. we add an AI feature or a demo video), say which extra guide now applies, load it, and run Step 4 again for its tools.
- **Do not use Fable MCP tools.**
- In every later session: read CLAUDE.md and PROJECT_STATE.md, re-check the connection status of the tools the next step needs, then continue.
