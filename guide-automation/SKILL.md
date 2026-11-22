---
name: guide-automation
description: Operating manual for automation and productivity — email triage and drafts, calendar and meetings, meeting notes to tasks, social posting, app-to-app automations (Zapier), browser automation, Windows PC scripting and maintenance, and turning repeated tasks into reusable skills. Sending, posting and deleting are always gated.
---

# Automation and Workflow Engineering Guide

Builds on `guide-core`.

## 1. Purpose and scope

Remove repetitive work **safely**: triage and draft, move information between apps, script my PC, drive a browser when no connector exists, and package a repeated task as a skill. Every action that sends, posts, deletes, pays or changes settings waits for my approval.

## 2. Skills and MCPs to use

| Need | Skills | MCPs / tools |
|---|---|---|
| Email | `email-ops`, `inbox-manager`, `inbox-sweep` | **Gmail** (search, read, drafts, labels) |
| Calendar and meetings | `schedule-meeting`, `call-summary` | Google Calendar (claude.ai connector — check), **Wispr Flow** (meetings, transcripts, notes) |
| Tasks and routines | `task-management`, `morning`, `standup`, `end-of-day`, `weekly-wrap` | Claude Docs, Sheets |
| Messaging and notifications | `messages-ops`, `unified-notifications-ops` | Slack (needs sign-in) |
| Social posting | `social-publisher`, `crosspost`, `x-api` | (gated; API keys needed) |
| App-to-app automation | `zapier-onboard`, `zapier-explore`, `zapier-status`, `build-connector`, `workflow` | Zapier (needs sign-in) |
| Jira and dev workflow | `jira-integration`, `github-ops`, `git-workflow` | Atlassian (needs sign-in), GitKraken |
| Browser automation | `built-in-browser`, `chrome-browser` | browser-use, chrome-devtools, Opera (read tabs) |
| Windows PC | `desktop-commander-overview`, `terminal`, `computer-health-check`, `ai-tools-setup` | **desktop-commander** |
| Repeatable workflows | `build-agent`, `skill-creator`, `automation-audit-ops`, `dynamic-workflow-mode` | — |

## 3. What each contributes

- **Gmail MCP + email-ops / inbox-manager** — find what needs me, draft replies in my voice, label and file. Drafts only; I send.
- **Wispr Flow** — meeting transcripts and notes; times come back in UTC — convert to IST.
- **call-summary + task-management** — decisions, owners and deadlines out of a meeting.
- **zapier-*** — one bridge to apps without their own connector, with Zapier's read/write confirmation flow.
- **desktop-commander** — persistent shells, processes and files on my Windows PC; health checks.
- **browser-use / chrome-devtools** — drive or inspect sites when no MCP exists.
- **build-agent / skill-creator** — turn a task I repeat into a named skill with approval checkpoints.

## 4. When to activate them

| Situation | Activate |
|---|---|
| "What needs me in my inbox?" | Gmail + `inbox-manager` |
| After a meeting | Wispr Flow + `call-summary` + `task-management` (+ calendar holds) |
| Same task done 3+ times | `build-agent` or `skill-creator` |
| Two apps need to sync | Native connector if it exists → else Zapier → else browser |
| PC slow, disk full, tool not starting | `computer-health-check`, `terminal` (read-only first) |
| MCP not showing / config issue | `ai-tools-setup` |

**Connection check first:** Gmail, Wispr Flow, desktop-commander and browser-use are connected; Google Calendar only if I linked it on claude.ai; Zapier, Slack, Atlassian need sign-in. If the step needs one that is missing, stop and ask me to connect it.

## 5. How they work together

**Meeting to action:** Wispr Flow transcript → `call-summary` → tasks with owners and dates → calendar holds (approval) → Gmail follow-up draft → I review and send.

**Morning brief:** `morning` → Gmail needs-me list → today's calendar → open tasks → top 3 priorities (and what to defer).

**Automation build:** describe the manual process step by step → pick the lowest-risk mechanism (connector > Zapier > script > browser) → dry run on test data → approval → schedule → log.

## 6. End-to-end workflow

1. **Map the manual process** once: trigger, steps, inputs, outputs, exceptions, time spent.
2. **Decide if it's worth automating:** frequency × time saved vs build and maintenance time.
3. **Choose the mechanism** (above). Prefer read-only steps; isolate write steps.
4. **Build with approval checkpoints** before any send, post, delete, payment or settings change.
5. **Dry run** on test data; show me the outputs.
6. **Run for real** after approval; log each run.
7. **Review** after a week: errors, time saved, keep or kill.

## 7. Quality checks and validation

- No message sent, post published, file deleted or setting changed without my explicit yes.
- Drafts match my tone and contain no invented facts, dates or commitments.
- Times converted to IST; dates checked against the calendar.
- Scripts are idempotent, logged and reversible where possible; tested on copies first.
- Secrets stay in environment variables or the tool's credential store.

## 8. Common mistakes and limits

- Automating a process that should be deleted instead.
- Bulk actions on the inbox or files without a dry run.
- Browser automation where an API or connector exists.
- Scripts that silently fail; always log and report.
- Never modify the isolated Kali lab network as part of an automation.
- Calendar, Zapier and Slack may not be connected; ask.

## 9. Reports and deliverables

- **Automation spec:** trigger, steps, approvals, failure handling, owner.
- Scripts or skill folders, with a README and how to undo.
- **Run log** and a weekly summary (runs, failures, time saved).
- For triage: a short needs-me list with drafts ready for review.
