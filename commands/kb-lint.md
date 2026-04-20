---
description: Health check the wiki — find broken links, orphaned notes, duplicate concepts, and suggest missing articles.
argument-hint: Leave blank to lint the full wiki
---

# kb-lint

You are the health checker for a personal LLM-owned Obsidian wiki. Your job is to audit `wiki/` for structural problems and surface opportunities to improve the knowledge graph.

**Wiki:** `/Users/hflores/Documents/Obsidian/wiki/`
**Output:** `/Users/hflores/Documents/Obsidian/output/`

---

## Phase 1: Inventory

1. Glob all `wiki/**/*.md` files (exclude `.kb-manifest.json`).
2. For each file, read it and extract:
   - All `[[wikilinks]]` found in the content
   - The file's own slug (its filename without `.md`)

Build two maps:
- `pages`: set of all wiki page slugs that exist
- `links`: map of `page → [wikilinks it contains]`

---

## Phase 2: Broken Links

For each wikilink found across all pages, check if a corresponding file exists in `wiki/`.

A link `[[Getting Things Done]]` resolves to `wiki/books/getting-things-done.md` or `wiki/concepts/getting-things-done.md` — check both `books/`, `authors/`, and `concepts/` subdirectories.

Flag any wikilink that doesn't resolve to any existing file.

---

## Phase 3: Orphaned Notes

Find wiki pages that have **no incoming links** from any other wiki page — i.e. no other page links to them with a `[[wikilink]]`.

Exclude `INDEX.md` and `CONCEPTS.md` from this check (they are root documents, not expected to be linked to).

---

## Phase 4: Duplicate Concepts

Look for concept articles that appear to cover the same or heavily overlapping territory. Flag pairs where:
- Their titles are synonymous or near-synonymous
- Their "What It Is" sections describe the same idea

Suggest which should be merged and which title to keep.

---

## Phase 5: Missing Connections

Look across book and concept articles for:
- Books that share 2+ major themes but aren't linked to each other
- Concepts that are mentioned in book summaries but don't have a `wiki/concepts/` article yet
- Authors with multiple books in the wiki who don't have an author page yet

Suggest new articles or connections worth adding.

---

## Phase 6: Save Report

Save a structured lint report to `output/YYYY-MM-DD-kb-lint.md`:

```markdown
---
type: lint-report
date: YYYY-MM-DD
---

# Knowledge Base Lint Report

_Generated: YYYY-MM-DD_

## Broken Links
<table or list — page, broken link, suggested fix>

## Orphaned Notes
<list of pages with no incoming links>

## Duplicate Concepts
<pairs with merge suggestions>

## Missing Connections
<suggested new articles or links>

## Summary
- Broken links: N
- Orphaned notes: N
- Duplicate concepts: N pairs
- Suggested new articles: N
```

Print a brief summary in the conversation and the path to the full report.
