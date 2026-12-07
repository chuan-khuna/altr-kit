# Set up a project

Prompts that set up the Matt Pocock skills with local issues and an LLM-maintained wiki
(`docs/wiki/`: raw sources, notes, daily logs). The wiki details are in
[Set up an LLM wiki](setup-llm-wiki.md). They also add a project-docs section to `CLAUDE.md`,
which covers the wiki, HTML document rules and discussion records, and a tools section for
Python (`uv`) and Node (`bun`). They download the shared ruff config and set up `.gitignore`
from the shared template.

**Before you start:** for option 1, install the plugins in
[Set up the dev environment](setup-dev-environment.md). Option 2 installs the skills it needs
with `mise run setup-agent-tools`.

HTML documents load `docs/shared/globals.css` and `docs/shared/doc.js`. The prompts download
them from this kit's `assets/` folder on GitHub (`chuan-khuna/altr-kit`, branch `main`).

Pick one:

1. [Set up with skills already installed](#1-set-up-with-skills-already-installed): use this
   when the Matt Pocock skills are already installed.
2. [Set up in one command](#2-set-up-in-one-command): also downloads this kit's `mise.toml`,
   installs the pinned tools (`bun`, `just`, `node`, `uv`) and runs its `setup-agent-tools`
   task first, which installs the agent skills: the `mattpocock-skills` plugin at local scope
   and the 9arm skills. You need `mise` installed.

**How to use:** copy the block you picked into a new session at the project root.

---

## 1. Set up with skills already installed

````text
/setup-matt-pocock-skills use local markdown (.scratch/) to store issues.

Edit CLAUDE.md (create it if it's missing) and add the sections below alongside the Agent
skills block. Then download the shared HTML assets and ruff config:

  mkdir -p docs/shared docs/records
  curl -fsSL -o docs/shared/globals.css https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/assets/globals.css
  curl -fsSL -o docs/shared/doc.js https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/assets/doc.js
  curl -fsSL -o ruff.toml https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/tools/ruff.toml

Set up the LLM wiki in docs/wiki/: fetch the wiki setup page and follow the prompt in it.

  curl -fsSL https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/prompts/coding/setup-llm-wiki.md

Set up .gitignore from the shared template. If .gitignore is missing, save the template as
.gitignore. If it exists, append only the template lines it lacks, under their section
comments, and keep every existing line:

  curl -fsSL https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/tools/gitignore

## Project docs

### HTML documents

When you write a note or other document in `docs/` as HTML, follow the page contract at the
top of `docs/shared/doc.js`. Linking `globals.css` and `doc.js` gives the page its themes,
Shiki highlighting, Pele diagrams, table of contents and glossary cards.

- Shared code: link `docs/shared/` files by relative path; add new shared CSS/JS there.
- Colour: write every colour in `oklch()`; derive with `color-mix(in oklch, …)`.
- Glossary: define each term once, in `<dl class="glossary">` or a table marked
  `data-glossary`, with id `term-<slug>`. Link its first use in each `h2` section with
  `<a class="term" href="#term-<slug>">`, only for terms that have an entry.
- Technical manuals (setup guides, runbooks, how-to, API guides): ASD-STE100 at about 60%.
  Numbered steps, one action each, starting with a verb; condition before action; active
  voice; 20 words or fewer; warnings before their step; the glossary term every time.
  Explanations may read naturally. Thai text follows the same principles.

### Records

Discussion records live at docs/records/yyyy-mm-dd-<slug>.md, dated the day the discussion
took place. Each record captures one discussion: what was discussed, what was decided, and
any open questions.

## Tools

### Python

Use `uv` for everything Python: `uv run <script>`, `uv add <pkg>`, `uv sync`. Run it
instead of calling `python`, `pip` or `venv` directly. Lint and format with ruff
(`uvx ruff check`, `uvx ruff format`), configured by `ruff.toml` at the project root.

### Node

Use `bun` as the package manager (`bun install`, `bun add`, `bun run`). Fall back to `npm`
only when bun can't do the job.

When you set up a Node project or add a package manager config, set a minimum release age
of 7 days for both tools, so freshly published (possibly compromised) versions are never
installed:

- `bunfig.toml`:
  ```toml
  [install]
  minimumReleaseAge = 604800 # 7 days, in seconds
  ```
- `.npmrc` (needs npm >= 11.10):
  ```ini
  min-release-age=7
  ```
````

---

## 2. Set up in one command

````text
First, set up mise. Download the shared mise.toml to the project root. If mise.toml already
exists, show me the differences and ask before you overwrite it:

  curl -fsSL -o mise.toml https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/tools/mise.toml

Then trust it, install the tools and install the agent skills:

  mise trust
  mise install
  mise run setup-agent-tools

Next, run /setup-matt-pocock-skills and use local markdown (.scratch/) to store issues. Keep
the default triage labels and single-context domain docs; don't ask about them. If the slash
command is not available yet in this session (a new plugin loads in the next session), find
setup-matt-pocock-skills/SKILL.md in the mattpocock-skills plugin that
`mise run setup-agent-tools` installed, under
~/.claude/plugins/cache/claude-plugins-official/mattpocock-skills/, and follow it.

Edit CLAUDE.md (create it if it's missing) and add the sections below alongside the Agent
skills block. Then download the shared HTML assets and ruff config:

  mkdir -p docs/shared docs/records
  curl -fsSL -o docs/shared/globals.css https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/assets/globals.css
  curl -fsSL -o docs/shared/doc.js https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/assets/doc.js
  curl -fsSL -o ruff.toml https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/tools/ruff.toml

Set up the LLM wiki in docs/wiki/: fetch the wiki setup page and follow the prompt in it.

  curl -fsSL https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/prompts/coding/setup-llm-wiki.md

Set up .gitignore from the shared template. If .gitignore is missing, save the template as
.gitignore. If it exists, append only the template lines it lacks, under their section
comments, and keep every existing line:

  curl -fsSL https://raw.githubusercontent.com/chuan-khuna/altr-kit/main/tools/gitignore

## Project docs

### HTML documents

When you write a note or other document in `docs/` as HTML, follow the page contract at the
top of `docs/shared/doc.js`. Linking `globals.css` and `doc.js` gives the page its themes,
Shiki highlighting, Pele diagrams, table of contents and glossary cards.

- Shared code: link `docs/shared/` files by relative path; add new shared CSS/JS there.
- Colour: write every colour in `oklch()`; derive with `color-mix(in oklch, …)`.
- Glossary: define each term once, in `<dl class="glossary">` or a table marked
  `data-glossary`, with id `term-<slug>`. Link its first use in each `h2` section with
  `<a class="term" href="#term-<slug>">`, only for terms that have an entry.
- Technical manuals (setup guides, runbooks, how-to, API guides): ASD-STE100 at about 60%.
  Numbered steps, one action each, starting with a verb; condition before action; active
  voice; 20 words or fewer; warnings before their step; the glossary term every time.
  Explanations may read naturally. Thai text follows the same principles.

### Records

Discussion records live at docs/records/yyyy-mm-dd-<slug>.md, dated the day the discussion
took place. Each record captures one discussion: what was discussed, what was decided, and
any open questions.

## Tools

### Python

Use `uv` for everything Python: `uv run <script>`, `uv add <pkg>`, `uv sync`. Run it
instead of calling `python`, `pip` or `venv` directly. Lint and format with ruff
(`uvx ruff check`, `uvx ruff format`), configured by `ruff.toml` at the project root.

### Node

Use `bun` as the package manager (`bun install`, `bun add`, `bun run`). Fall back to `npm`
only when bun can't do the job.

When you set up a Node project or add a package manager config, set a minimum release age
of 7 days for both tools, so freshly published (possibly compromised) versions are never
installed:

- `bunfig.toml`:
  ```toml
  [install]
  minimumReleaseAge = 604800 # 7 days, in seconds
  ```
- `.npmrc` (needs npm >= 11.10):
  ```ini
  min-release-age=7
  ```
````
