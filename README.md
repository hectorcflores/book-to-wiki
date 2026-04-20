# book-to-wiki

A set of Claude Code commands to build and maintain a personal LLM-owned knowledge base, inspired by [Andrej Karpathy's LLM Knowledge Bases pattern](https://x.com/karpathy/status/2039805659525644595).

The idea: raw source material goes into `raw/`, an LLM compiles it into an interlinked markdown wiki in `wiki/`. You read the wiki. The LLM writes it.

---

## Folder Structure

```
vault/
  raw/
    reader-articles/    ← Readwise Reader exports (read-only, never modified)
  wiki/
    articles/           ← one .md per compiled source article
    concepts/           ← one .md per extracted concept, synthesized across sources
    books/              ← one .md per book
    INDEX.md            ← master index of all compiled content
    CONCEPTS.md         ← directory of all concept articles
    .kb-manifest.json   ← tracks compiled files and their mtimes
  output/               ← staging area for query outputs before filing into wiki
```

---

## Commands

Install by placing the files from `commands/` into `~/.claude/commands/`.

### `/kb-compile`

Incrementally compiles new or changed articles from `raw/reader-articles/` into the wiki.

- Classifies each article as AI/PM-relevant or excluded (reads body, not just title)
- Writes `wiki/articles/<slug>.md` with summary, key ideas, and wikilinks
- Creates or updates `wiki/concepts/<slug>.md` for concepts surfaced
- Rebuilds `wiki/INDEX.md` and `wiki/CONCEPTS.md`
- Tracks processed files in `.kb-manifest.json` to avoid reprocessing

**Readwise setup:** Export articles from [Readwise Reader](https://readwise.io/read) as markdown files into `raw/reader-articles/`. The [Obsidian Web Clipper](https://obsidian.md/clipper) works well for capturing web articles with images intact.

### `/kb-query [question]`

Asks a question against the compiled wiki and saves the answer to `output/`.

- Reads `INDEX.md` and `CONCEPTS.md` to orient
- Reads relevant concept and article pages
- Synthesizes an answer with wikilinks and source citations
- Saves to `output/YYYY-MM-DD-<slug>.md`

### `/kb-file [filename]`

Moves a file from `output/` into the appropriate place in `wiki/` and updates backlinks.

- Routes to `wiki/syntheses/`, `wiki/concepts/`, `wiki/meta/`, or `wiki/notes/` based on content
- Updates `INDEX.md` and `CONCEPTS.md`
- Adds reverse wikilinks to pages referenced by the filed note

### `/kb-lint`

Health check for the wiki. Finds structural problems and surfaces improvement opportunities.

- Broken wikilinks
- Orphaned notes (no incoming links)
- Duplicate or overlapping concept articles
- Missing connections (books sharing themes not linked, concepts mentioned but no article)
- Saves a structured report to `output/YYYY-MM-DD-kb-lint.md`

---

## Status

This is the v1 Readwise-focused implementation. A simpler `create-wiki` skill (book PDF → wiki) is being built on top of the same folder structure, more closely following Karpathy's minimal `raw/` + `wiki/` pattern.
