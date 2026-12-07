# Set up the dev environment

Install the Claude Code plugins and skills that the coding prompts use. Do this before you run
[Set up a project](setup-project.md).

**How to use:** copy this whole file (the raw markdown) into a new Claude Code session at the
project root. (For the `user` scope, any folder is fine.) The agent follows [Install](#install):
it asks which plugins and skills you want and at which scope, then runs the commands. You can
also run the commands yourself.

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

Matt Pocock skills, pstack and Obsidian are installed by default. Each plugin installs with two
commands, using the values from the table:

```sh
claude plugin marketplace add <marketplace> --scope <scope>
claude plugin install <install namespace> --scope <scope>
```

## 9arm skills

[thananon/9arm-skills](https://github.com/thananon/9arm-skills) - Engineering skills for
debugging, code review, post-mortems and writing for leadership.

This repo is not a plugin marketplace, so you install the skills with `bunx`. They go in at
the user level (`~/.claude/skills/`), so you get them in every project. They are installed by
default.

| Skill | What it does |
| --- | --- |
| `debug-mantra` | A four-step debugging routine: reproduce, trace the fail path, test the hypothesis, check every clue. |
| `scrutinize` | Reviews a plan, PR or change from the outside: is there a simpler way, and does the code do what it claims? |
| `post-mortem` | Writes the engineering record of a fixed bug: root cause, fix, validation and how it slipped through. |
| `management-talk` | Rewrites engineer-to-engineer text for leadership, shaped for JIRA, Slack, email or a meeting. |

```sh
bunx skills add thananon/9arm-skills -g -a claude-code -s debug-mantra -s scrutinize -s post-mortem -s management-talk -y
```

The repo has two more skills, `qwen-agent` and `qwenchance`. The command leaves them out.
`qwen-agent` needs the author's own `claude-9arm` command.

## Choose a scope

The scope applies to plugins. The 9arm skills always install at the user level.

| Scope | Settings file | Who gets it | Commit it? |
| --- | --- | --- | --- |
| `local` | `.claude/settings.local.json` | Only you, only in this project | No (gitignored) |
| `project` | `.claude/settings.json` | Everyone who opens this project | Yes |
| `user` | `~/.claude/settings.json` | Only you, in every project | — |

- Use `local` to try a plugin in one project without changing the project for others.
- Use `project` when the whole team uses the plugin in this project.
- Use `user` when you want the plugin everywhere.

## Install

If you are an agent following this file, ask the user steps 1 and 2 before you run any
command.

1. Pick the plugins and skills. The defaults are Matt Pocock skills, pstack, Obsidian and the
   9arm skills.
2. Pick a scope for the plugins: `local`, `project` or `user`. The default is `local`.
3. For each plugin, run the two commands under [Plugins](#plugins) with your scope, then
   `claude plugin update <install namespace> --scope <scope>` to get the latest version. Run
   them from the project root, except for the `user` scope. Run `update` again later to
   upgrade.
4. For the 9arm skills, run the `bunx` command under [9arm skills](#9arm-skills) from any
   folder. To upgrade them later, run `bunx skills update -g`.
5. If a command fails, stop and read the error.
6. For the `project` scope, commit `.claude/settings.json`.
7. Start a new Claude Code session. Plugins and skills load only in a new session.
8. If you installed Matt Pocock skills, run `/setup-matt-pocock-skills`. A prompt in
   [Set up a project](setup-project.md) can run it for you.
9. If you installed pstack, run `/setup-pstack` to choose which models pstack uses for each
   role.

Example: pstack at the `local` scope.

```sh
claude plugin marketplace add cursor/plugins --scope local
claude plugin install pstack@cursor-plugins --scope local
claude plugin update pstack@cursor-plugins --scope local
```
