# Awesome Agent Skills

## mise.toml

```toml
[tools]
bun = "1.4.4"

[tasks.setup-agent-tools]
description = "Install the agent skills"
run = [
  "claude plugin marketplace add anthropics/claude-plugins-official --scope local",
  "claude plugin install mattpocock-skills@claude-plugins-official --scope local",
  "bunx skills add thananon/9arm-skills --skill debug-mantra --skill scrutinize --skill post-mortem --skill management-talk",
]
```

## Coding

- [mattpocock/skills](https://github.com/mattpocock/skills) — Workflow skills such as grill-me, grill-with-docs and handoff. Install in Claude Code as a plugin with `claude plugin install mattpocock-skills@claude-plugins-official`.
- [thananon/9arm-skills](https://github.com/thananon/9arm-skills) — Engineering skills for debugging, post-mortems, code review and delegating simple tasks.
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — A CLAUDE.md with four coding rules: think first, keep it simple, make surgical changes, work to a goal.
- [github/awesome-copilot](https://github.com/github/awesome-copilot) — Community collection of agent instructions and skills, including git-commit.
- [cursor/plugins — pstack](https://github.com/cursor/plugins/tree/main/pstack) — Playbooks for bug fixes, features, refactors and performance work, started with `/poteto-mode`.

## Documentation

- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official skills, including doc-coauthoring and frontend-design.
- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) — Skills for working with Obsidian vaults, notes and formats. Install in Claude Code as a plugin with `claude plugin marketplace add obsidianmd/obsidian-skills`, then `claude plugin install obsidian@obsidian-skills`.
- [Karpathy — LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · [post](https://x.com/karpathy/status/2040470801506541998) — An idea file, not a skill: paste it into your agent and it builds a markdown wiki from your sources with you. You keep the raw sources; the agent writes and links summary, entity and concept pages, keeps an `index.md` and `log.md`, answers questions from the wiki, and checks it for contradictions and gaps. Suggests Obsidian for viewing it.
- [narze — LLM wiki extended](https://gist.github.com/narze/2b963e5db600a52a394a9c965c21ac5b) — Fork of Karpathy's LLM wiki, also an idea file. Adds PARA folders (Projects, Areas, Resources, Archives), a `_tasks.md` in each project and area, an `inbox.md` for ideas, and a SessionEnd hook that saves agent session logs from other projects into the wiki. Keeps the rules in `AGENTS.md`, with a one-line `CLAUDE.md` that imports it. Has no ready-made templates or commands; you set it up with your agent.
- [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) · [GitHub](https://github.com/GoogleCloudPlatform/open-knowledge-format) — Google Cloud's open spec that turns the LLM wiki idea into a portable format. A bundle is a folder of markdown files, one per concept (table, metric, runbook and so on), each with YAML frontmatter where only `type` is required; files link to each other, with optional `index.md` and `log.md`. Comes with a proof-of-concept Python agent that builds a bundle from a BigQuery dataset with Gemini, and an HTML viewer. Free (Apache 2.0). The Google repo is deprecated; newer versions of the spec are at [open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format).
- [tw93/kami](https://github.com/tw93/kami) · [site](https://kami.tw93.fun) — Typesets documents from templates: one-pagers, long docs, letters, resumes, portfolios, slides, equity reports, changelogs, social cards and landing pages. Outputs PDF by default, plus PNG and editable PPTX. Install with `npx skills add tw93/kami -a claude-code codex cursor -g -y`. On Windows, run it in WSL. Code is MIT; one bundled font is free for personal use only.

## Frontend & Design

- [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · [site](https://impeccable.style/) — Design vocabulary and commands that improve the look of frontend output.
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — Builds polished websites with a consistent design system, real images and browser checks.
- [nutlope/hallmark](https://github.com/nutlope/hallmark) · [site](https://www.usehallmark.com/) — Builds web pages with a non-generic look and lints them for common AI design patterns.
- [emilkowalski/skills](https://github.com/emilkowalski/skills) · [site](https://aiforui.dev/skills) — Emil Kowalski's UI skills, mostly about animation: build, review, choreograph or remove animations, fix dropped frames and build gestures. Others cover Apple's design principles, layout shift, worst-case data and picking a UI library; learn-taste saves your design corrections as rules in `DESIGN.md`. Install in Claude Code with `/plugin marketplace add emilkowalski/skills`, then `/plugin install emil@emilkowalski`.
- [jakubkrehel/skills](https://github.com/jakubkrehel/skills) · [site](https://interfaces.dev/skills) — Jakub Krehel's interface skills, from his design engineering magazine Interfaces. better-interface reviews a screen or flow across accessibility, layout, writing, typography, color, UI polish and motion, and returns one ranked report. better-ui, better-motion, better-typography, better-colors, better-accessibility (against WCAG 2.2), better-layout and better-writing each go deep on one of those. You start the rest yourself. interface-review checks a branch or pull request for interface problems it adds. explain-interface works out how a site or animation was built from a URL or screenshot. break and state-machine render a component in every scenario or state, and variant builds versions of one to pick from. viewport-audit fixes what breaks at every width from phone to desktop. build-design builds UI from a Figma file or image. afk works on the project while you're away, and upskill suggests skills and hooks based on your past sessions. Install with `npx skills add jakubkrehel/skills`. Free (MIT).
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — Vercel skills, including react-best-practices and web-design-guidelines.
- [vercel/components.build](https://github.com/vercel/components.build) — Guidelines for building reusable UI components.
- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — Browser automation for agents.
- [Vercel agent skills docs](https://vercel.com/docs/agent-resources/skills) — Vercel's documentation for its agent skills.
- [Müller-Brockmann grid systems](https://github.com/alex-hyperagent/hyperagent-public-skills/blob/main/skill-muller-brockmann-grid-systems.json) — Builds editorial pages on a Müller-Brockmann modular grid and checks the alignment.
- [nexu-io/open-design](https://github.com/nexu-io/open-design) — Local-first workspace where people and agents make prototypes, sites, decks, images and videos.
- [Elyx](https://elyx.design/) · [GitHub](https://github.com/elyx-design/agents) — Design tool built for agents. Designs are plain-text `.elyx` files kept in the repo next to the code, so they diff in Git and any agent can open them without an MCP server. A native canvas editor for macOS, Windows and Linux, with built-in agents on your own Anthropic, OpenAI or xAI account; an `elyx` CLI that lints, renders PNGs, exports CSS and tokens, and converts Figma files; and skills and plugins for Claude Code, Codex and Cursor. Install the CLI with `npm install --global @elyx-design/cli`, then the Claude Code plugin with `claude plugin marketplace add elyx-design/agents` and `claude plugin install elyx@elyx`. Left beta on 17 December 2026. The editor, CLI and plugins are free; Pro is €20 per seat a month for multiple agents on one canvas, share links and comments. The skills repo is MIT; no licence is given for the editor.

### Visual explainers

- [MrBongoC/ai-iso-skill](https://github.com/MrBongoC/ai-iso-skill) — Draws an object as an interactive isometric line drawing in a single HTML file, with parts you can press.
- [iso-glow](https://isoglow.dev/) — Builds on ai-iso-skill: draws an object, device or building as an isometric line drawing whose switched-on parts glow.
- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) · [site](https://skills.wheresryan.sh/anatomy) — Turns a one-line idea into an interactive isometric machine that shows how the idea works.
- [colorfigures](https://april-zhu.com/colorfigures) — Builds on ai-iso-skill and anatomy: draws an everyday machine as a hand-inked isometric figure in one HTML file. You can turn it, press its buttons and see inside. The skill is free (MIT); a ready-made illustration pack is paid.
- [tinycharts](https://april-zhu.com/tinycharts) — Turns a plain-language description into a hand-drawn, clickable chart whose buttons follow the rules of the real process. Free tier with 9 chart types; Pro is paid.
- [kevintngo/statechart-art](https://github.com/kevintngo/statechart-art) — Example project, not a skill: four statecharts about a boba shop, checked in TLA+ and drawn as code-made art with a `/statechart` skill.
- [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) · [site](https://hairline.lucasmarkes.com/skills) — A free (MIT) library of isometric line-drawing figures for the web, with two skills: hairline-create draws a new interactive figure from an idea as one HTML file, and hairline-adopt turns an SVG you already have into a similar interactive page.
- [Smintfy/skills — isometric-technical-drawing](https://github.com/Smintfy/skills) — Draws technical subjects such as servers, devices, enclosures and machines as isometric line drawings in SVG. A bundled JavaScript projection kernel computes every point from world coordinates, with helpers for boxes, cylinders, open enclosures, extruded outlines, labels and exploded views. It brings no colours of its own: it uses your project's tokens, or stays greyscale. Parts can follow data, such as one raised drive for each drive in use, and animate between states. Install with `npx skills add Smintfy/skills`. The repo has no licence file.

## Mobile

- [expo/skills](https://github.com/expo/skills) · [docs](https://docs.expo.dev/skills/) — The Expo team's official skills for building, upgrading, deploying and debugging Expo and React Native apps: Expo Router, animations, native UI, data fetching, native modules and SDK upgrades. A second group covers the paid EAS services: app store builds, hosting, over-the-air updates and CI workflows. Install in Claude Code with `claude plugin install expo@claude-plugins-official`, which also sets up the Expo MCP server. MIT.
- [Appllama/appllama-skills](https://github.com/Appllama/appllama-skills) · [site](https://appllama.io) — Two skills for building mobile app screens. appllama-usage studies the screens and flows of top-grossing apps through the Appllama MCP; appllama-app-design-skill builds native-feeling Expo / React Native screens and checks whole flows in a simulator. The design skill works without the MCP. The skills are MIT; the MCP needs a paid Pro plan.

## Data visualization

- [holtzy/dataviz-skills](https://github.com/holtzy/dataviz-skills) — Skills for chart code and design in d3, ggplot2 and Matplotlib, plus roast-my-chart, which reviews a finished chart and lists fixes.
- [Iris](https://jlsteenwyk.com/iris/) · [GitHub](https://github.com/JLSteenwyk/iris) — Jacob L. Steenwyk's 17 skills for scientific figures, for Claude Code and Codex. The main skill builds a figure from your data; specialists draw original anatomy or apparatus, make graphical abstracts and infographics, check colour-blind readability, fit panels to the print width, critique a draft and trace a printed value back to its counts. Rendering uses Python 3.12, with R starters. Install with `npx skills@latest add JLSteenwyk/iris`, or in Claude Code as a plugin (`/plugin marketplace add JLSteenwyk/iris`, then `/plugin install iris@iris`). The examples use simulated data, and the journal checks cover only technical properties, not venue rules or AI disclosure. Formerly Scientific Visualization Skills. Free (MIT); third-party datasets keep their own terms.

## Other

- [different-ai/openwork](https://github.com/different-ai/openwork) — Open-source desktop app, built on OpenCode, that lets agents work on your local files.
- [virattt/dexter](https://github.com/virattt/dexter) — AI agent that does multi-step financial research with live market data.
- [himself65/finance-skills](https://github.com/himself65/finance-skills) — Skills for financial analysis and trading, such as stock valuation and earnings analysis.
