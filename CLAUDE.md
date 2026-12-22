# CLAUDE.md - nocturnation-docs

Agent-authoring conventions for this repository. These are instructions for any LLM agent writing or editing documentation here; they are not part of the published docs surface.

## Language

- **UK English throughout** (colour, behaviour, organise, etc.). Applies to body text, code comments, and commit messages.
- **Harvard referencing** for external citations; `file:line` form for code references.

## Typography

- **Minus signs `-`, not em dashes `—`.** ASCII hyphen-minus only. Applies to both new files and edits to existing ones.

## Where docs live

- **Public / implementer / operator-facing docs** live in this repo: the manuals, architecture spec, design notes, operator-workflow, protocol manual etc. If a reader outside the project needs it, it belongs here.
- **Working notes, per-Epic plans, design RFCs, meeting notes** live in the author's private Obsidian vault at `/Users/jasonratcliffe/Documents/jraDefault/Projects/Hobby Projects/NocturNation/`. Don't try to read or write to the vault directly from an agent session unless the user names a specific file; Obsidian uses the same `[[wikilink]]` syntax but the two name-spaces are separate.
- `notion_url` / `notion_id` / `notion_status` frontmatter on some files is historical. The project used Notion as the working master through 2026-10 before migrating to Obsidian; the frontmatter is kept for archaeology. Do NOT add new `notion_*` frontmatter to new files, and don't rewrite the historical values on edits.
- `[[wikilink]]` references inside docs may be MEMORY entries (handled by the agent's auto-memory system in `~/.claude/projects/.../memory/`) OR future Obsidian notes. Both work with the same syntax; it's fine to leave them unresolved - they're hints for a reader with access to either.
