# Set up the dev environment

How to install the plugins that the coding prompts use. Do this before you run
[Set up a project](setup-project.md).

| Plugin | Marketplace | Used for |
| --- | --- | --- |
| [Matt Pocock skills](#matt-pocock-skills) | `claude-plugins-official` | `/setup-matt-pocock-skills`, `/implement`, `/tdd`, `/code-review` and the other skills the prompts call |
| [pstack](#pstack) | `cursor-plugins` | Playbooks for bug fixes, features, refactors and performance work |

## Choose a scope

| Scope | Settings file | Who gets it | Commit it? |
| --- | --- | --- | --- |
| `local` | `.claude/settings.local.json` | Only you, only in this project | No (gitignored) |
| `project` | `.claude/settings.json` | Everyone who opens this project | Yes |
| `user` | `~/.claude/settings.json` | Only you, in every project | — |

- Use `local` to try a plugin in one project without changing the project for others.
- Use `project` when the whole team uses the plugin in this project.
- Use `user` when you want the plugin everywhere.

Each plugin installs with three commands. The first adds the marketplace. The second installs
the plugin. The third updates the plugin to the latest version; run it again later to upgrade.

## Matt Pocock skills

[Matt Pocock's skills](https://github.com/mattpocock/skills) come as the `mattpocock-skills`
plugin in Anthropic's `claude-plugins-official` marketplace (`anthropics/claude-plugins-official`
on GitHub).

### Install

1. Go to the project root. (Skip this step for the `user` scope.)
2. Run the three commands for your scope.

**Local** (or run `mise run skills` with [`tools/mise.toml`](../../tools/mise.toml), which also
installs the 9arm skills)

```sh
claude plugin marketplace add anthropics/claude-plugins-official --scope local
claude plugin install mattpocock-skills@claude-plugins-official --scope local
claude plugin update mattpocock-skills@claude-plugins-official --scope local
```

**Project**

```sh
claude plugin marketplace add anthropics/claude-plugins-official --scope project
claude plugin install mattpocock-skills@claude-plugins-official --scope project
claude plugin update mattpocock-skills@claude-plugins-official --scope project
```

**User**

```sh
claude plugin marketplace add anthropics/claude-plugins-official --scope user
claude plugin install mattpocock-skills@claude-plugins-official --scope user
claude plugin update mattpocock-skills@claude-plugins-official --scope user
```

If you installed these skills before with `bunx skills add mattpocock/skills`, delete those
copies (in `.agents/skills/` and `.claude/skills/`, and their entries in `skills-lock.json`)
so that each skill exists only once.

### Configure

1. Start a new Claude Code session.
2. Run `/setup-matt-pocock-skills`, or use a prompt in [Set up a project](setup-project.md),
   which runs it for you.

## pstack

pstack is Cursor's plugin of agent skills and subagents. It comes from the `cursor-plugins`
marketplace (`cursor/plugins` on GitHub).

### Install

1. Go to the project root. (Skip this step for the `user` scope.)
2. Run the three commands for your scope.

**Local** (or run `mise run pstack` with [`tools/mise.toml`](../../tools/mise.toml))

```sh
claude plugin marketplace add cursor/plugins --scope local
claude plugin install pstack@cursor-plugins --scope local
claude plugin update pstack@cursor-plugins --scope local
```

**Project**

```sh
claude plugin marketplace add cursor/plugins --scope project
claude plugin install pstack@cursor-plugins --scope project
claude plugin update pstack@cursor-plugins --scope project
```

**User**

```sh
claude plugin marketplace add cursor/plugins --scope user
claude plugin install pstack@cursor-plugins --scope user
claude plugin update pstack@cursor-plugins --scope user
```

### Configure

1. Start a new Claude Code session.
2. Run `/setup-pstack` to choose which models pstack uses for each role.
