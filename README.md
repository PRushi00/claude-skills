# claude-skills

A collection of [Claude Code](https://claude.com/claude-code) skills — reusable instructions, scripts, and templates that extend Claude with specialized workflows.

Each top-level folder is a self-contained skill with its own `SKILL.md` describing what it does and when it triggers.

## What's here

- **Guides** (`guide-*`) — operating manuals for AI engineering, media, automation, data/BI, hackathons, research docs, startup/product work, stock research, and video editing.
- **Build & design** (`claude-build-playbook`, `archify`, `apple-design`, `design-loop`, `design-teardown`) — architecture diagramming, build playbooks, and design-review workflows.
- **Three.js / shaders** (`threejs-*`, `shaders`) — fundamentals, animation, interaction, loaders, post-processing, and shader authoring for Three.js projects.
- **Finance & trading** (`alpha-vantage`, `backtesting-frameworks`, `quant-analyst`, `xvary-stock-research`) — market data, backtesting, and quantitative research helpers.
- **Creative tools** (`graphify`, `rtf`, `slopmonster`, `scroll-cinematic`, `scroll-craft`, `scroll-film-studio`, `motionsites-web-builder`, `pitch-psychologist`, `be-ambitious`, `project-kickoff`, `photo-editing`) — content, storytelling, and site-building skills.
- **YouTube creator workflow** (`lite-cge-*`) — video packaging (title/thumbnail/hook), launch diagnostics, monetization planning, scriptwriting, post-upload settings, and video idea finding.
- **Startup/fundraising workflow** (`seed-*`) — competitor research, market sizing, financial modeling, business planning, pitch decks, investor list building, outreach, pitch coaching, data room assembly, term sheet reading, and investor updates.

## Usage

Drop a skill folder into your `~/.claude/skills/` directory (or the equivalent for your Claude setup) and Claude will discover and use it automatically when relevant.

## License

Skills are provided as-is for personal and educational use. Where a skill folder bundles third-party work (see `archify/LICENSE` and `archify/THIRD_PARTY_NOTICES.md`, the `LICENSE` in each of Emil Kowalski's skill folders, and `cutaway/LICENSE`), that folder's own license terms apply to it.
