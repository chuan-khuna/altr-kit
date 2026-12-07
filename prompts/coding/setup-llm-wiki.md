# Set up an LLM wiki

A prompt that adds an LLM-maintained wiki to a project, in `docs/wiki/`. It follows
[Karpathy's LLM wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
you collect the sources and ask the questions; the agent writes and maintains the notes.

Both options in [Set up a project](setup-project.md) run this prompt for you. To add a wiki to
a project that is already set up, paste the prompt yourself.

## Wiki layout

| Path | Contents |
| --- | --- |
| `docs/wiki/raw/` | Raw sources (articles, papers, data, images). The agent reads them and never edits them. |
| `docs/wiki/notes/` | Distilled notes, one topic per file, linked to each other. |
| `docs/wiki/notes/index.md` | A catalog of every note, grouped by category. |
| `docs/wiki/logs/yyyy-mm-dd.md` | One append-only log per day. |

The agent works on the wiki in three ways: it *ingests* a new source into the notes, answers
*queries* from the notes, and *lints* the wiki for contradictions, stale claims and missing
links. Every wiki action adds one line to today's log.

**How to use:** copy the block below into a session at the project root.

---

## Prompt

````text
Set up an LLM-maintained wiki in docs/wiki/:

  mkdir -p docs/wiki/notes docs/wiki/raw docs/wiki/logs
  touch docs/wiki/notes/index.md docs/wiki/raw/.gitkeep

Edit CLAUDE.md (create it if it's missing) and add the Wiki section below as the first
subsection of `## Project docs` (create that heading if it's missing). Then write the first
log entry in docs/wiki/logs/<today>.md, saying the wiki structure was created.

### Wiki

`docs/wiki/` is an LLM-maintained wiki (pattern:
https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). You write and maintain
it; the human sources material and asks questions.

- `docs/wiki/raw/`: raw sources (articles, papers, data, images). Immutable. Read, never edit.
- `docs/wiki/notes/`: distilled notes, one topic per file, `<slug>.md` (or `.html`).
  Interlink them.
- `docs/wiki/notes/index.md`: catalog of every note as one bullet,
  `- [Title](slug.md) — one-line summary`, grouped by category.
- `docs/wiki/logs/yyyy-mm-dd.md`: one append-only log per day.

Operations:

- **Ingest**: read the new source in `raw/`, write or update the relevant notes (one source
  may touch many), update `index.md`, append a log entry.
- **Query**: read `index.md` first, then the relevant notes, and answer with citations. File
  good answers back as new notes.
- **Lint**: when asked, check for contradictions, stale claims, orphan notes, missing
  cross-references and concepts without a note. Fix them and log the pass.

Rules:

- Read the index before working on an area, and open the notes relevant to it.
- When you add, rename or remove a note, update `index.md` in the same change.
- Keep notes in step with the code they describe: if a change makes a note wrong, fix it in
  the same change.
- After every wiki action, append one line to today's log, creating the file if it is
  missing. Format: `- hh:mm - <summary of the wiki action, about 50 words>`
````
