# AGENTS.md

A personal notebook of thoughts, discussions and deep dives, both technical and non-technical.
It is plain Markdown: no code, no build, no dependencies, no tooling required.
Everything an agent needs to use this repo is in this file and the `INDEX.md` files; nothing depends on a particular machine, tool or memory system.

## Finding things: navigate top-down, don't read everything

1. Pick an area from the map below.
2. Open that area's `INDEX.md`. It lists every sub-folder and note in that folder with a one-line summary.
3. Repeat down the tree until you reach the note you need.
4. Read the note's frontmatter first (`summary`, `status`, `applies-to`, `updated`) to decide whether to read the body.

For keyword lookups, search instead of browsing: `grep -ril "<term>" --include="*.md" .` or search the `tags:` lines.

## Map

| Path | What's there |
|---|---|
| `technical/` | Engineering topics: web, frameworks, architecture, tooling |
| `non-technical/` | Hiring, leadership, career, and anything else not technical |
| `inbox/` | Quick captures not filed yet |
| `templates/note.md` | Template to copy for new notes |

## Conventions

- **Every folder has an `INDEX.md`** listing its children as `- [Title](relative/path) — one-line summary`. Indexes contain no other content.
- **Every note starts with YAML frontmatter.** See `templates/note.md` for the fields:
  - `title`, `summary` (one line), `tags` (list), `created`, `updated` (ISO dates).
  - `type`: one of `deep-dive`, `guide`, `discussion`, `thought`, `reference`.
  - `status`: one of `draft`, `stable`, `stale`.
  - `applies-to` (optional): versions or context the note depends on, such as `React 18–19`.
- **Names:** kebab-case for files and folders.
- **Growth rule:** a single note on a topic is a file (`topic.md`). When a topic gets a second note, turn it into a folder (`topic/`) with its own `INDEX.md`. Keep to at most 3 folder levels below an area.
- **Notes stay focused:** one subject per note. If a note covers several separable subjects, split it so an agent can open only the part it needs.
- **Links:** relative Markdown links only. Never use absolute paths, machine-specific paths, or references to local tools.
- **Link, don't duplicate:** if a note is relevant to another area, add a link to it from that area's `INDEX.md` instead of copying it.

## Adding or changing notes

1. Copy `templates/note.md` and fill in the frontmatter.
2. Put the note in the most specific existing folder. If unsure where it goes, put it in `inbox/`.
3. Add a line for it in the parent `INDEX.md`. If you created folders, add their `INDEX.md` files and link each one from its parent's index.
4. When editing a note, update its `updated` date. If content is out of date, set `status: stale` instead of deleting it, unless the owner asks.
5. Don't create new top-level areas without asking the owner.

## Using notes to answer questions

- Notes capture the owner's understanding at a point in time. When answering from them, cite the note's path.
- Mention `status` and `applies-to` when the content may be out of date (for example, framework internals).
