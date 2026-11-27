# my-notebook

A personal notebook for thoughts, discussions and deep dives, both technical and non-technical.
It's plain Markdown, organised so that both people and AI agents can find things quickly.

## Layout

```
my-notebook/
├── AGENTS.md          # instructions for AI agents (conventions, how to navigate and add notes)
├── CLAUDE.md          # imports AGENTS.md for Claude Code
├── templates/         # templates for new notes
├── inbox/             # quick captures waiting to be filed
├── technical/         # engineering topics
└── non-technical/     # hiring, leadership, career, everything else
```

Every folder has an `INDEX.md` listing what's inside, with a one-line summary per entry. Start at an area's index and follow links down.

## Adding a note

1. Copy `templates/note.md`.
2. Fill in the frontmatter (title, one-line summary, tags, type, status, dates).
3. Save it in the most specific folder, or in `inbox/` if unsure.
4. Add a line for it to that folder's `INDEX.md`.

The full conventions are in [AGENTS.md](AGENTS.md). They apply to people as well as agents.
