# altr-kit

A collection of tool configs, code snippets and prompt snippets that I reuse across projects.

- `prompts/` — prompts to paste into a session: `coding/` for project work, `generative/` for image generation (with example outputs).
- `assets/` — shared CSS and JS for HTML documents (themes, code highlighting, diagrams, glossary cards). The setup prompt downloads them into a project's `docs/shared/`.
- `tools/` — shared tool configs: `mise.toml`, `ruff.toml` and a `gitignore` template.
- `awesome/` — curated link lists, one file per category. Start at [awesome/README.md](awesome/README.md).

## Coding prompts

- [Set up the dev environment](prompts/coding/setup-dev-environment.md) — copy it into Claude Code to install the plugins you pick (Matt Pocock skills, pstack and Obsidian by default) at local, project or user scope, and the 9arm skills at the user level with `bunx`.
- [Set up designer tools](prompts/coding/setup-designer-tools.md) — copy it into Claude Code to make mise the main tool version manager, with Node 26 as the default, and check that `node` comes from mise, not nvm or a Node installer, then install the plugins for UI designers and design engineers at user scope: Hallmark, Impeccable, Taste Skill, Emil Kowalski's skills, Matt Pocock skills and pstack.
- [Set up a project](prompts/coding/setup-project.md) — sets up local-issue skills and an LLM wiki, and adds the wiki, HTML document rules, records and tool conventions to `CLAUDE.md`. Includes a one-command variant that also installs mise tools and skills.
- [Set up an LLM wiki](prompts/coding/setup-llm-wiki.md) — adds an LLM-maintained wiki in `docs/wiki/` (raw sources, notes, daily logs) to a project. Both options of Set up a project run it.
- [Implement tickets](prompts/coding/implement.md) — works through a feature's tickets one at a time, with a fresh subagent per ticket.

## Tools

- [mise.toml](tools/mise.toml) — pinned tool versions (bun, just, node, uv) and a task to install the agent skills (`mise run setup-agent-tools`: the mattpocock-skills plugin at local scope, plus the 9arm skills).
- [gitignore](tools/gitignore) — basic ignore rules for OS, editor, Python, Jupyter, Node, secret and Claude Code local files. The setup prompt merges it into a project's `.gitignore`.

## TODO / Improvements

- [ ] Research [progressive disclosure](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview): Agent Skills load in stages, with only each skill's name and description at startup, the full `SKILL.md` when it is relevant, and linked files only when they are needed. See also [Skills explained](https://claude.com/resources/articles/skills-explained) for how Skills compare to prompts, Projects, MCP and subagents.
