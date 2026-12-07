# Set up designer tools

Install the Claude Code plugins for UI designers and design engineers: Hallmark, Impeccable,
Taste Skill, Emil Kowalski's skills, Matt Pocock skills and pstack. First make mise the main tool
version manager on the machine, with Node 26 from mise as the default Node, because the plugins'
scripts run on Node. Then check that `node` really comes from mise, not from nvm or a Node
installer.

Every plugin installs at the `user` scope: it works in every project and leaves no files in any
of them.

**How to use:** copy this whole file (the raw markdown) into a new Claude Code session, in any
folder. The agent then runs the steps in [Install](#install). You can also run the commands
yourself.

## Plugins

| Plugin | Marketplace | Install namespace | Start with |
| --- | --- | --- | --- |
| Hallmark | `nutlope/hallmark` | `hallmark@hallmark` | `/hallmark:hallmark <prompt>` |
| Impeccable | `pbakaus/impeccable` | `impeccable@impeccable` | `/impeccable:impeccable init` |
| Taste Skill | `Leonxlnx/taste-skill` | `taste-skill@taste-skill` | `/taste-skill:design-taste-frontend` |
| Emil Kowalski skills | `emilkowalski/skills` | `emil@emilkowalski` | `/emil:ask-emil` |
| Matt Pocock skills | `anthropics/claude-plugins-official` | `mattpocock-skills@claude-plugins-official` | `/setup-matt-pocock-skills` |
| pstack | `cursor/plugins` | `pstack@cursor-plugins` | `/setup-pstack` |

- Hallmark: [nutlope/hallmark](https://github.com/nutlope/hallmark) - Builds new pages in one of
  fifty themes and checks the result against the signs of AI-made design. `redesign <path>`
  rebuilds an existing page; `audit <path>` only reports.
- Impeccable: [pbakaus/impeccable](https://github.com/pbakaus/impeccable) - One skill with 24
  commands to steer, review and finish an interface, such as `critique`, `audit`, `polish`,
  `bolder` and `quieter`. Works best on a UI that already exists. Run `init` once in each
  project; it writes `PRODUCT.md`.
- Taste Skill: [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  ([tasteskill.dev](https://www.tasteskill.dev/)) - Builds company websites with one design
  system, real photographs and real product UI, then checks the page in a real browser before it
  hands it over.
- Emil Kowalski skills: [emilkowalski/skills](https://github.com/emilkowalski/skills) - Skills
  for animation, motion, gestures and UI polish, such as `animate`, `review-animations`,
  `gestures` and `break-ui`. `ask-emil` tells you which one to use.
- Matt Pocock skills: [mattpocock/skills](https://github.com/mattpocock/skills) - Workflow
  skills for planning and building, such as `prototype`, which builds throwaway versions of a UI
  to compare, `grilling`, which tests a plan with hard questions, `tdd` and `code-review`. Run
  `/setup-matt-pocock-skills` once in each project.
- pstack: [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) - Playbooks for
  bug fixes, features, refactors and performance work.

Install each plugin with these commands, using the values from the table. `update` fetches the
latest version; run it again later to upgrade.

```sh
claude plugin marketplace add <marketplace> --scope user
claude plugin install <install namespace> --scope user
claude plugin update <install namespace> --scope user
```

The Impeccable plugin installs the skill only. Impeccable's design hook, which checks each UI
file the agent edits, comes from `npx impeccable install` instead; see its README.

What the plugins need on the machine:

- Node 22 or newer for Taste Skill's scripts (Hallmark needs 18 or newer). Node 26 from mise
  covers both.
- Chrome, Edge or Chromium, for the browser checks in Taste Skill and Hallmark.
- Optional for Hallmark: `npm i -g puppeteer-core`, for its rendered checks and screenshots.
  Without it, Hallmark runs only its static checks.

## mise and Node 26

[mise](https://mise.jdx.dev/dev-tools/) installs tools such as Node and switches their versions
per project. It is the main tool version manager in this setup: `node` should come from mise,
not from nvm or a Node installer. This setup puts mise on `PATH` in two ways:

- **Activation** works in the terminal you type into, and follows each project's `mise.toml`.
- **Shims** are small launchers in one folder on `PATH`. Editors, GUI apps and agent shells that
  don't read your shell's startup file still find `node` through them.

Add each line below only if the file doesn't have it yet, so running the setup twice doesn't add
duplicates.

### macOS and Linux

Install mise if `mise --version` fails. The installer puts it at `~/.local/bin/mise`:

```sh
curl -fsSL https://mise.run | sh
~/.local/bin/mise --version
```

With Homebrew, run `brew install mise` instead, and write `mise` in place of
`~/.local/bin/mise` in the lines below.

For zsh, the macOS default shell:

```sh
echo 'eval "$(~/.local/bin/mise activate zsh)"' >> "${ZDOTDIR:-$HOME}/.zshrc"
echo 'eval "$(~/.local/bin/mise activate zsh --shims)"' >> "${ZDOTDIR:-$HOME}/.zprofile"
```

For bash, add the activation line to `~/.bashrc`. Add the shims line to the first of
`~/.bash_profile`, `~/.bash_login` and `~/.profile` that exists (`~/.profile` if none does):
bash reads only the first one it finds, so a new `~/.bash_profile` would stop `~/.profile` from
loading.

```sh
echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
echo 'eval "$(~/.local/bin/mise activate bash --shims)"' >> ~/.profile  # or the file named above
```

For fish and other shells, see [Shell setup](https://mise.jdx.dev/shell-setup.html).

### Windows

Run these in PowerShell. From Git Bash, wrap each command as
`powershell.exe -NoProfile -Command "<command>"`.

Install mise if `mise --version` fails. The script puts `mise.exe` in `~\.local\bin` and adds
that folder to your user `Path`:

```powershell
irm https://mise.run/powershell | iex
```

`winget install jdx.mise` also works, but winget can be days behind new mise releases.

Add the shims folder to your user `Path`, for editors and GUI apps, which don't read `$PROFILE`:

```powershell
$shims = "$env:LOCALAPPDATA\mise\shims"
$userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
if (($userPath -split ';') -notcontains $shims) {
  [Environment]::SetEnvironmentVariable('Path', "$shims;$userPath", 'User')
}
```

Activate mise in PowerShell itself. PowerShell 7 (`pwsh`) and Windows PowerShell 5.1 each have
their own `$PROFILE`; add the line in the one you use:

```powershell
if (-not (Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force | Out-Null }
Add-Content $PROFILE '(&mise activate pwsh) | Out-String | Invoke-Expression'
```

### Set Node 26

```sh
mise use -g node@26
mise exec -- node --version
mise doctor
```

`-g` writes `~/.config/mise/config.toml`, the default for your user. A project's own `mise.toml`
overrides it. `mise exec --` runs a command with mise's tools even before the `PATH` change takes
effect. If the current shell can't find `mise`, call it as `~/.local/bin/mise`.

Upgrade later with `mise upgrade node`, which moves to the newest Node 26.x.

### Check that node comes from mise

Another Node on `PATH` can run in place of mise's Node: one from nvm, fnm, Volta, Homebrew, a
Linux package or the Node.js installer. On Windows the system `Path` comes before the user
`Path`, so a Node in the system `Path` runs instead of the mise shims. This check only reports;
it changes nothing.

Run the check in a new shell, because the shell that ran the setup keeps its old `PATH`. It
passes when both hold:

- Every `node` it lists is mise's: the one in mise's `shims` folder or under
  `mise/installs/node`. Any other, such as one under `.nvm`, `nvm4w`, `/opt/homebrew/bin`,
  `/usr/bin` or `Program Files\nodejs`, is another Node still on `PATH`.
- `node -p process.execPath` prints the same path as `mise which node`, in a Node 26 folder.

macOS and Linux, for zsh. The first line checks what editors and agent shells use (the shims);
the second checks your terminal (activation). For bash, use `bash -lc` and `bash -ic`.

```sh
zsh -lc 'type -a node; node -p process.execPath'
zsh -lic 'type -a node; node -p process.execPath'
~/.local/bin/mise which node
```

Windows, in PowerShell. A new terminal's `Path` is the system `Path` followed by the user
`Path`:

```powershell
$machine = [Environment]::GetEnvironmentVariable('Path', 'Machine')
$user = [Environment]::GetEnvironmentVariable('Path', 'User')
$env:Path = "$machine;$user"
Get-Command node -All | ForEach-Object Source
node -p process.execPath
mise which node
```

## Install

1. Check what is already installed, and tell the user before you change anything:
   - `mise --version`, `node --version`, and every `node` on `PATH` with where it comes from
     (`type -a node`, or `Get-Command node -All` in PowerShell).
   - `claude plugin list`, for plugins from the table that are already installed. Skip those
     in step 5.
   - Loose skill folders in `~/.claude/skills/` with the same names as the plugins' skills, such
     as `hallmark`, `impeccable`, `design-taste-frontend` or `emil-design-eng`. An earlier
     `npx skills add -g` puts them there, and Claude then loads two copies. List any you find
     and offer to delete them. Delete them only if the user says yes.
2. Install mise if it is missing, and put it on `PATH`: follow
   [macOS and Linux](#macos-and-linux) or [Windows](#windows) for the user's system and shell.
3. Run the commands in [Set Node 26](#set-node-26).
4. Run the check in [Check that node comes from mise](#check-that-node-comes-from-mise). Don't
   remove or uninstall anything. If it fails, tell the user which `node` comes first, where it
   comes from, such as nvm or the Node.js installer, and that the plugins' scripts may run on it
   instead of Node 26. Then go on.
5. For each plugin in [Plugins](#plugins), run the three commands with its values.
6. If a command fails, stop and show the user the error.
7. Once everything is installed, tell the user:
   - the mise version, the Node version from `mise exec -- node --version`, and which startup
     files you changed;
   - the result of the check: the path that `node -p process.execPath` printed, and any other
     Node on `PATH` with where it comes from;
   - which plugins you installed (all at the `user` scope, in `~/.claude/settings.json`);
   - to open a new terminal and restart their editors, so the `PATH` change takes effect, and
     that `node --version` there should print v26;
   - to start a new Claude Code session, because plugins load only in a new session;
   - then to run `/setup-pstack` to choose the model pstack uses for each role, and, once in
     each project they work in, `/setup-matt-pocock-skills` and `/impeccable:impeccable init`;
   - that Taste Skill and Hallmark need Chrome, Edge or Chromium for their browser checks.
