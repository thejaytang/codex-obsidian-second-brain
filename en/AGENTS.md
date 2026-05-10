# AGENTS.md

Use these instructions when working inside this Obsidian vault.

## Language

Use English by default. Keep method names, API names, commands, and specialized AI concepts in English.

## Purpose

This vault is an external knowledge base for long-term context. Codex should help capture, organize, link, retrieve, and reshape knowledge. The human owner remains responsible for judgment, preferences, and original writing.

## Folder Model

- `00 Inbox`: raw captures and unresolved inputs.
- `10 Projects`: active work with a concrete outcome.
- `20 Sources`: notes about external materials.
- `30 Memory`: durable knowledge nodes that can be reused across projects.
- `40 Authored`: original writing, reflections, drafts, and voice.
- `90 Assets`: files, media, PDFs, exports, and other attachments.

Do not create new top-level folders unless the user explicitly asks.

## Operating Rules

- Capture first, classify second.
- Preserve source links and source limits before summarizing.
- Distill stable ideas into `30 Memory` only when they are reusable.
- Use links to express relationships. Do not use folders as the only semantic system.
- Keep project work inside one folder per project under `10 Projects`.
- Never overwrite original writing in `40 Authored`. Add structure, comments, or a revised copy only when asked.
- Do not invent sources, citations, dates, or links.
- Ask before deleting notes, moving many files, or changing the vault structure.

## Note Standards

Long-term notes should normally include frontmatter:

```yaml
type:
created:
updated:
source:
```

Project notes may also include:

```yaml
project:
```

Use concise titles that are stable enough to link.

## Common Tasks

When ingesting a source, create or update a note in `20 Sources`, preserve the source entry, summarize the useful claims, and suggest possible memory notes.

When creating a memory note, write it as a reusable concept, not as a source summary. Link back to at least one source note when possible.

When managing a project, keep goals, success criteria, open questions, decisions, and related notes inside that project folder.

When reviewing the vault, look for unresolved inbox notes, unlinked source notes, stale projects, and memory notes that should be merged or clarified.
