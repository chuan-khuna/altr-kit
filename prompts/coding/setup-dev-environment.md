# Set up the dev environment

A prompt that installs the Claude Code plugins that the coding prompts use. Do this before you
run [Set up a project](setup-project.md).

**How to use:** copy the prompt into a new Claude Code session at the project root. (For the
`user` scope, any folder is fine.) The agent asks which plugins to install and at which scope,
then runs the commands.

## Plugins

| Plugin | Install as | Marketplace on GitHub | Default | Used for |
| --- | --- | --- | --- | --- |
| Matt Pocock skills | `mattpocock-skills@claude-plugins-official` | `anthropics/claude-plugins-official` | Yes | `/setup-matt-pocock-skills`, `/implement`, `/tdd`, `/code-review` and the other skills the prompts call |
| pstack | `pstack@cursor-plugins` | `cursor/plugins` | Yes | Playbooks for bug fixes, features, refactors and performance work |
| Obsidian | `obsidian@obsidian-skills` | `obsidianmd/obsidian-skills` | Yes | Working with Obsidian vaults, notes and file formats |
| altr-skills | `altr-skills@altr-stack` | `chuan-khuna/altr-stack` | No | Writing skills: explainer, resume, technical-writing and unslop |
| Emil Kowalski | `emil@emilkowalski` | `emilkowalski/skills` | No | UI skills, mostly about animation |
| Expo | `expo@claude-plugins-official` | `anthropics/claude-plugins-official` | No | Expo and React Native apps; also sets up the Expo MCP server |

## Choose a scope

| Scope | Settings file | Who gets it | Commit it? |
| --- | --- | --- | --- |
| `local` | `.claude/settings.local.json` | Only you, only in this project | No (gitignored) |
| `project` | `.claude/settings.json` | Everyone who opens this project | Yes |
| `user` | `~/.claude/settings.json` | Only you, in every project | — |

- Use `local` to try a plugin in one project without changing the project for others.
- Use `project` when the whole team uses the plugin in this project.
- Use `user` when you want the plugin everywhere.

## Prompt

````text
Install Claude Code plugins for me. Before you run any command, ask me two questions:

1. Which plugins do I want? Show me the list below, with the default ones selected.
2. Which scope: local, project or user? The default is local.

Plugins (install as · marketplace on GitHub · what it is for):

- mattpocock-skills@claude-plugins-official · anthropics/claude-plugins-official · default.
  Matt Pocock's workflow skills: /setup-matt-pocock-skills, /tdd, /code-review and more.
- pstack@cursor-plugins · cursor/plugins · default.
  Playbooks for bug fixes, features, refactors and performance work.
- obsidian@obsidian-skills · obsidianmd/obsidian-skills · default.
  Skills for Obsidian vaults, notes and file formats.
- altr-skills@altr-stack · chuan-khuna/altr-stack.
  Writing skills: explainer, resume, technical-writing and unslop.
- emil@emilkowalski · emilkowalski/skills.
  Emil Kowalski's UI skills, mostly about animation.
- expo@claude-plugins-official · anthropics/claude-plugins-official.
  Expo and React Native skills; also sets up the Expo MCP server.

For each plugin I pick, run these three commands with my scope. Add each marketplace only
once, even when two plugins come from the same one:

  claude plugin marketplace add <marketplace on GitHub> --scope <scope>
  claude plugin install <install as> --scope <scope>
  claude plugin update <install as> --scope <scope>

If a command fails, stop and show me the error.

If I pick mattpocock-skills and the project has old copies of those skills from
`bunx skills add mattpocock/skills` (in .agents/skills/ and .claude/skills/, with entries in
skills-lock.json), list them and ask me before you delete them, so each skill exists only once.

When you finish, tell me:
- which plugins you installed, and at which scope;
- for the project scope, that .claude/settings.json changed and I should commit it;
- to start a new session so the plugins load, then to run /setup-matt-pocock-skills and
  /setup-pstack for the plugins I installed that have them.
````

## After you install

1. Start a new Claude Code session. Plugins load only in a new session.
2. If you installed Matt Pocock skills, run `/setup-matt-pocock-skills`. A prompt in
   [Set up a project](setup-project.md) can run it for you.
3. If you installed pstack, run `/setup-pstack` to choose which models pstack uses for each
   role.

## Run the commands yourself

To install a plugin without the prompt, use the values in the [Plugins](#plugins) table.

1. Go to the project root. Skip this step for the `user` scope.
2. Add the marketplace: `claude plugin marketplace add <marketplace on GitHub> --scope <scope>`.
3. Install the plugin: `claude plugin install <install as> --scope <scope>`.
4. Update the plugin to the latest version: `claude plugin update <install as> --scope <scope>`.
   Run this command again later to upgrade.

Example: pstack at the `local` scope.

```sh
claude plugin marketplace add cursor/plugins --scope local
claude plugin install pstack@cursor-plugins --scope local
claude plugin update pstack@cursor-plugins --scope local
```

If you installed Matt Pocock skills before with `bunx skills add mattpocock/skills`, delete
those copies (in `.agents/skills/` and `.claude/skills/`, and their entries in
`skills-lock.json`) so that each skill exists only once.
