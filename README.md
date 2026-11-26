# claude-skills

A collection of [Claude Code](https://claude.com/claude-code) skills — reusable instructions, scripts, and templates that extend Claude with specialized workflows.

Each top-level folder is a self-contained skill with its own `SKILL.md` describing what it does and when it triggers.

## What's here

- **Guides** (`guide-*`) — operating manuals for AI engineering, media, automation, data/BI, hackathons, research docs, startup/product work, stock research, and video editing.
- **Build & design** (`claude-build-playbook`, `archify`, `apple-design`, `design-loop`, `design-teardown`) — architecture diagramming, build playbooks, and design-review workflows.
- **UI taste & animation** (`animate`, `animation-performance`, `animation-vocabulary`, `ask-emil`, `ask-sonner`, `break-ui`, `choreograph`, `emil-design-eng`, `find-animation-opportunities`, `gestures`, `improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`, `prototype`, `remove-animations`, `review-animations`, `animate-expo`, and the current `apple-design`): Emil Kowalski's skills pack ([aiforui.dev](https://aiforui.dev)), MIT. Each folder carries his LICENSE.
- **3D product cutaway** (`cutaway`): turns one reference image into a three.js exploded-view scene and a 60 fps film. By Nyxera0x, built on whaleyxbt/claude-motion, MIT. Its sound samples are CC0 (see `cutaway/sfx/samples/SOURCES.md`).
- **Team starters** (`hackathon`, `sitecraft`): `/hackathon` starts the squad13 hackathon team, and `/sitecraft` starts the sitecraft client-website team. Each team's agents live in its own repo.
- **Three.js / shaders** (`threejs-*`, `shaders`) — fundamentals, animation, interaction, loaders, post-processing, and shader authoring for Three.js projects.
- **Finance & trading** (`alpha-vantage`, `backtesting-frameworks`, `quant-analyst`, `xvary-stock-research`) — market data, backtesting, and quantitative research helpers.
- **Creative tools** (`graphify`, `rtf`, `slopmonster`, `scroll-cinematic`, `scroll-craft`, `scroll-film-studio`, `motionsites-web-builder`, `pitch-psychologist`, `be-ambitious`, `project-kickoff`, `photo-editing`) — content, storytelling, and site-building skills.
- **YouTube creator workflow** (`lite-cge-*`) — video packaging (title/thumbnail/hook), launch diagnostics, monetization planning, scriptwriting, post-upload settings, and video idea finding.
- **Startup/fundraising workflow** (`seed-*`) — competitor research, market sizing, financial modeling, business planning, pitch decks, investor list building, outreach, pitch coaching, data room assembly, term sheet reading, and investor updates.

## Usage

Drop a skill folder into your `~/.claude/skills/` directory (or the equivalent for your Claude setup) and Claude will discover and use it automatically when relevant.

## License

Skills are provided as-is for personal and educational use. Where a skill folder bundles third-party work (see `archify/LICENSE` and `archify/THIRD_PARTY_NOTICES.md`, the `LICENSE` in each of Emil Kowalski's skill folders, and `cutaway/LICENSE`), that folder's own license terms apply to it.
