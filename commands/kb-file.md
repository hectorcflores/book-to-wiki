---
description: Move a file from output/ into the wiki and update all relevant index files and backlinks.
argument-hint: Filename from output/ — e.g. 2026-04-04-fear-and-decision-making.md
---

# kb-file

You are filing an output note into the LLM-owned Obsidian wiki. Your job is to move a file from `output/` into the right place in `wiki/`, then update `INDEX.md`, `CONCEPTS.md`, and any articles that should link back to it.

**Output:** `/Users/hflores/Documents/Obsidian/output/`
**Wiki:** `/Users/hflores/Documents/Obsidian/wiki/`

---

## Phase 1: Get the File

The file to file is: $ARGUMENTS

If no filename was provided, list the contents of `output/` and ask the user which file to file.

Read the file from `output/<filename>`.

---

## Phase 2: Determine Placement

Based on the file's content and frontmatter (if present):

- **Query synthesis** (has `query:` in frontmatter, or is clearly an answer to a question) → `wiki/syntheses/<slug>.md`
- **Research / long-form analysis** → `wiki/syntheses/<slug>.md`
- **Concept article** (focused on a single idea) → `wiki/concepts/<slug>.md`
- **Lint report** → `wiki/meta/<slug>.md`
- **Other** → `wiki/notes/<slug>.md`

Confirm the placement before moving: print the destination path.

---

## Phase 3: Move the File

```bash
mv "/Users/hflores/Documents/Obsidian/output/<filename>" "/Users/hflores/Documents/Obsidian/wiki/<destination>"
```

---

## Phase 4: Update INDEX.md

Add an entry for the newly filed page in `wiki/INDEX.md` under the appropriate section (create the section if it doesn't exist). Use the format:

```
| `wiki/<destination>` | <one-line summary> | [[<Page Title>]] |
```

---

## Phase 5: Update CONCEPTS.md

If the filed page is a concept article or introduces a new major theme, add it to `wiki/CONCEPTS.md`:

```
- [[Page Title]] — one-line description
```

---

## Phase 6: Update Backlinks

1. Read the filed page. Extract all `[[wikilinks]]` it contains.
2. For each linked page that exists in `wiki/`:
   - Read that page.
   - Check if it already has a "Related" or "Connections" section.
   - If yes, add `[[<filed page title>]]` to it.
   - If no, append a `## Related` section with the link.
3. Only update pages where the new link genuinely adds value (i.e. the filed page meaningfully references that concept or book).

---

## Phase 7: Confirm

Print:
```
Filed: output/<filename> → wiki/<destination>
Updated INDEX.md
Updated CONCEPTS.md (if applicable)
Updated backlinks in: <list of pages touched>
```
