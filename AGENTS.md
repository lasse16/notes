# Agent Instructions

This repository is a personal knowledge base managed with [zk](https://github.com/zk-org/zk).
It follows the OpenKnowledge format:
every note is a Markdown file with a YAML frontmatter block followed by a Markdown body.

## Format & Guardrails

- **Frontmatter required:** Every note must begin with `---` delimited YAML frontmatter.
- **Strict `type` contract:** Only use existing note types (`Note`, `Reference`, `GlossaryEntry`, `Website`).
  Never invent new `type` values.
- **Template compliance:** Before creating any note, read the matching template in `.zk/templates/` (`note.md`, `reference.md`, `glossary.md`, `website.md`) or invoke the corresponding `just` recipe so required keys (`date`, `tags`, `type`) match the schema.
- **Linking:** Use `[[wikilink]]` syntax for internal links (e.g., `[[references/llm-wiki-github]]`, `[[glossary/term]]`, or `[[top-level-note]]`).

## Tooling (`just` + `zk`)

- The `justfile` at the repository root defines all approved `zk` recipes.
- **Always prefer `just <recipe>`** over raw `zk` flags or ad-hoc shell pipelines for searching, listing orphans, checking broken links, and scaffolding notes.
- Navigation and link graph queries are handled by `zk` (`notebook.db`).
  Do not maintain a manual `index.md`.

## Structure

1. **Raw sources (`references/`)** — Structured notes about external sources (`Reference`, `Website`).
   Write-once during ingest; **never modify or delete** existing files in `references/` during `query` or `housekeep`.
2. **The wiki (root `*.md` & `glossary/`)** — Synthesis notes (`Note`) at the repository root and entity/concept pages (`GlossaryEntry`) in `glossary/`.
   This is the primary agent-maintained layer.
3. **Audit trail (`log.md`)** — Append-only chronological record of `ingest` and `housekeep` runs (`YYYY-MM-DD HH:MM — [SKILL] summary`).
4. **Schema (`AGENTS.md`)** — Conventions and skill contracts.

---

## Skills (Strict Scope)

### 1. `ingest`

- **Allowed writes:** Create new files in `references/`, create/update synthesis notes at root (`*.md`) and `glossary/*.md`, append to `log.md`.
- **Forbidden:** Modifying or deleting existing `references/*.md` files.
- **Procedure:**
  1. Read `.zk/templates/` (or run the `just` creation recipe) to scaffold a `Reference` or `Website` note in `references/`.
  2. Query existing related notes via `just` / `zk`.
  3. Update relevant root `Note` pages and `glossary/` entries with `[[wikilink]]` cross-references and revised synthesis.
  4. Append a one-line summary to `log.md`.

### 2. `query`

- **Allowed writes:** None by default (strictly read-only).
  Only write a new root `Note` if `--save` is explicitly passed.
- **Forbidden:** Modifying `references/`, `glossary/`, or existing root notes.
- **Procedure:**
  1. Run `just` search recipes to locate relevant root notes, `glossary/` entries, and `references/`.
  2. Read matching files and synthesize a direct answer citing sources with `[[wikilink]]`.
  3. If `--save` is enabled and the synthesis is reusable, create a new root `Note` using `.zk/templates/` and link its sources.

### 3. `housekeep` (Lint & Maintain)

- **Allowed writes:** Root `*.md`, `glossary/*.md`, and `log.md`.
- **Forbidden:** Modifying or deleting `references/*.md`.
- **Procedure:**
  1. Run `just` diagnostic recipes (orphans, broken links, backlinks, frontmatter validation).
  2. Fix broken `[[wikilink]]` targets and missing reciprocal links.
  3. Extract recurring unlinked concepts into `glossary/` (`GlossaryEntry`) or merge duplicate root notes.
  4. Flag contradictory claims across notes in the final report (and `log.md`) rather than silently deleting conflicting facts.
