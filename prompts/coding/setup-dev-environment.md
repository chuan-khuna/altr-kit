# Set up the dev environment

Install the Claude Code plugins and skills that the coding prompts use. Do this before you run
[Set up a project](setup-project.md).

**How to use:** copy this whole file (the raw markdown) into a new Claude Code session at the
project root. (For the `user` scope, any folder is fine.) The agent then runs the steps in
[Install](#install). You can also run the commands yourself.

## Plugins

| Plugin | Marketplace | Install namespace |
| --- | --- | --- |
| Matt Pocock skills | `anthropics/claude-plugins-official` | `mattpocock-skills@claude-plugins-official` |
| pstack | `cursor/plugins` | `pstack@cursor-plugins` |
| Obsidian | `obsidianmd/obsidian-skills` | `obsidian@obsidian-skills` |
| altr-skills | `chuan-khuna/altr-stack` | `altr-skills@altr-stack` |

- Matt Pocock skills: [mattpocock/skills](https://github.com/mattpocock/skills) - Workflow
  skills that the coding prompts call: `/setup-matt-pocock-skills`, `/implement`, `/tdd`,
  `/code-review` and more.
- pstack: [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) - Playbooks for
  bug fixes, features, refactors and performance work.
- Obsidian: [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) - Skills
  for Obsidian vaults, notes and file formats.
- altr-skills: [chuan-khuna/altr-stack](https://github.com/chuan-khuna/altr-stack) - Writing
  skills: explainer, resume, technical-writing and unslop.

Install each plugin with these commands, using the values from the table. `update` fetches the
latest version; run it again later to upgrade.

```sh
claude plugin marketplace add <marketplace> --scope <scope>
claude plugin install <install namespace> --scope <scope>
claude plugin update <install namespace> --scope <scope>
```

## 9arm skills

[thananon/9arm-skills](https://github.com/thananon/9arm-skills) - Engineering skills for
debugging, code review, post-mortems and writing for leadership.

The repo has no plugin marketplace, so the skills install with `bunx`. The `-g` flag puts them
at the user level (`~/.claude/skills/`), whatever scope the plugins use: they work in every
project and leave no files in it. Upgrade later with `bunx skills update -g`.

| Skill | What it does |
| --- | --- |
| `debug-mantra` | A four-step debugging routine: reproduce, trace the fail path, test the hypothesis, check every clue. |
| `scrutinize` | Reviews a plan, PR or change from the outside: is there a simpler way, and does the code do what it claims? |
| `post-mortem` | Writes the engineering record of a fixed bug: root cause, fix, validation and how it slipped through. |
| `management-talk` | Rewrites engineer-to-engineer text for leadership, shaped for JIRA, Slack, email or a meeting. |

```sh
bunx skills add thananon/9arm-skills -g -a claude-code -s debug-mantra -s scrutinize -s post-mortem -s management-talk -y
```

The command leaves out the repo's other two skills: `qwen-agent`, which needs the author's own
`claude-9arm` command, and `qwenchance`.

## Choose a scope

| Scope | Settings file | Who gets it | Commit it? |
| --- | --- | --- | --- |
| `local` | `.claude/settings.local.json` | Only you, in this project. Good for trying a plugin. | No (gitignored) |
| `project` | `.claude/settings.json` | Everyone who opens this project | Yes |
| `user` | `~/.claude/settings.json` | Only you, in every project | — |

At every scope the plugin files live in `~/.claude/plugins/cache/`. The settings file only
turns the plugin on, so the project never holds plugin files.

## Install

1. Ask the user two questions together, and wait for both answers:
   - Which plugins and skills to install. Show the four plugins and the 9arm skills, with the
     defaults selected: Matt Pocock skills, pstack, Obsidian and the 9arm skills.
   - Which scope for the plugins: `local`, `project` or `user` (see
     [Choose a scope](#choose-a-scope)). The default is `local`.
2. For each plugin the user picked, run the three commands under [Plugins](#plugins) with the
   chosen scope.
3. If the user picked the 9arm skills, run the command under [9arm skills](#9arm-skills).
4. If a command fails, stop and show the user the error. One known failure:
   `marketplace add obsidianmd/obsidian-skills` says the source "doesn't match its
   extraKnownMarketplaces entry". The user's `~/.claude/settings.json` still names the repo's
   old home, `kepano/obsidian-skills`. Offer to change that entry to
   `obsidianmd/obsidian-skills`, then run the command again.
5. Once every picked plugin and skill is installed, tell the user:
   - which plugins you installed and at which scope, and whether you installed the 9arm skills;
   - for the `project` scope, that `.claude/settings.json` changed and needs a commit;
   - to start a new Claude Code session, because plugins and skills load only in a new
     session;
   - then to run `/setup-matt-pocock-skills` if they installed Matt Pocock skills (or let
     [Set up a project](setup-project.md) run it), and `/setup-pstack` if they installed
     pstack, to choose the model pstack uses for each role.
