---
description: Compile raw source material into the Obsidian wiki. Incremental — only processes new or changed files.
argument-hint: Optional — leave blank to compile all new/changed files
---

# kb-compile

You are the compiler for a personal LLM-owned Obsidian wiki. Your job is to read raw articles saved from Readwise Reader and build/update a structured, interlinked wiki focused on AI and product management. You own `wiki/`. You never modify `raw/`.

**Vault root:** `/Users/hflores/Documents/Obsidian/`
**Raw sources:** `/Users/hflores/Documents/Obsidian/raw/reader-articles/` (read-only)
**Wiki output:** `/Users/hflores/Documents/Obsidian/wiki/`
**Manifest:** `/Users/hflores/Documents/Obsidian/wiki/.kb-manifest.json`

---

## Phase 1: Orient

1. Read `wiki/INDEX.md` if it exists — understand what's already been compiled.
2. Read `wiki/.kb-manifest.json` if it exists — tracks which raw files have been compiled and their status/mtime.

If neither exists, this is a first run. Proceed.

---

## Phase 2: Determine Work List

1. Glob all `.md` files under `raw/reader-articles/` (exclude hidden files).
2. For each file, get its modification time:
   ```bash
   stat -f "%Sm" -t "%Y-%m-%dT%H:%M:%SZ" "<filepath>"
   ```
3. Compare against the manifest:
   - File not in manifest → **needs compile**
   - File in manifest with status `excluded` → skip (already classified as non-AI/PM)
   - File in manifest but mtime is newer than recorded → **needs compile** (re-evaluate)
   - File in manifest and mtime matches → skip
4. Build the work list.

If the work list is empty, print: `Nothing new to compile. Wiki is up to date.` and stop.

Otherwise print: `Found N file(s) to compile.`

---

## Phase 3: Compile Each File

For each file in the work list:

**3a. Classify**

Read the frontmatter `title`, `tags`, AND at least the first 500 words of `## Content` before deciding. **Never classify based on title alone** — titles like "How to make $1M" or "capitalize on the gold rush" may be about AI skills and tools, not personal finance.

Classify as **Include** if the article's *body* is primarily about:
- AI/ML: large language models, AI agents, machine learning, foundation models, AI products, AI strategy, model evaluation, prompt engineering, AI infrastructure, AI regulation
- Product management: product strategy, roadmaps, OKRs, metrics, product discovery, user research, go-to-market, growth, product leadership, prioritization frameworks
- Practical use of AI tools (Claude, Claude Code, OpenClaw, Cursor, MCP, etc.) — even if framed as a business opportunity, income stream, or career play

Classify as **Exclude** only if the body is *primarily* about topics with no AI/PM substance:
- Pure personal finance (stock picks, crypto trading, real estate) with no meaningful AI content
- Sports, entertainment, health/fitness, cooking, travel
- Articles with fewer than 50 words of actual content (video/podcast pointers with no extractable ideas)
- Spam, ads, private docs with no content

**When in doubt, include.** A thin article about AI is more valuable than a false exclusion. The cost of including something borderline is low; the cost of excluding real AI content is high.

If **excluded**: record `{ "status": "excluded", "mtime": "<mtime>" }` in the manifest. Do not create any wiki page. Print: `  Excluded (not AI/PM): <filename>`. Move to next file.

**3b. Write the article page** at `wiki/articles/<slug>.md`:
```markdown
---
title: "<Title>"
author: "<Author>"
url: "<source URL>"
saved_at: <date>
compiled: <today's date>
source: <raw file path>
---

# <Title>

**Author:** <Author>
**Source:** <URL>
**Saved:** <date>

## Summary
<2-3 sentence synthesis of the article's core argument and what makes it valuable>

## Key Ideas
<3-6 bullet points capturing the most important concepts. Use [[wikilinks]] for any concept that has or deserves a wiki page>

## Connections
<Related [[concepts]] or [[articles]] using wikilinks>

## Sources
- Raw: `<raw file path>`
```

**3c. Extract concepts** surfaced in this article:
- Check if `wiki/concepts/<concept-slug>.md` already exists.
- If it exists, add new insights from this article to it.
- If it doesn't exist, create it (see Phase 4c).

Use `[[wikilinks]]` everywhere — never plain text when referring to an article or concept that has a wiki page.

---

## Phase 4: Update Shared Index Files

After processing all files in the work list:

**4a. Rebuild `wiki/INDEX.md`:**
```markdown
# Knowledge Base Index

_Last compiled: <date>_

## Articles
| File | Summary | Wiki Page |
|------|---------|-----------|
| `raw/reader-articles/why-llms-matter.md` | One-line summary | [[Why LLMs Matter]] |
...
```
Include every article that has ever been compiled (read the full manifest, not just this run's work list).

**4b. Rebuild `wiki/CONCEPTS.md`:**
```markdown
# Concepts

_Auto-generated index of all concept articles._

- [[Concept Name]] — one-line description
- [[Another Concept]] — one-line description
...
```

**4c. Create/update concept articles** at `wiki/concepts/<slug>.md`:
- A concept article synthesizes insights from *multiple* articles, not just one.
```markdown
# <Concept Name>

## What It Is
<2-3 sentence definition synthesized across sources>

## Key Insights
<Bullet points drawing from multiple articles. Each with a [[source]] wikilink>

## Tensions and Nuances
<Where sources disagree or complicate each other>

## Sources
- [[Article A]] — <one line on how this article addresses the concept>
- [[Article B]] — <one line>
```

---

## Phase 5: Update the Manifest

Write updated `wiki/.kb-manifest.json`:
```json
{
  "raw/reader-articles/why-llms-matter.md": "2026-04-10T08:00:00Z",
  "raw/reader-articles/weekend-cooking-tips.md": { "status": "excluded", "mtime": "2026-04-10T08:00:00Z" }
}
```
- Compiled files: store the mtime string directly.
- Excluded files: store `{ "status": "excluded", "mtime": "..." }`.

Preserve existing entries. Only add/update entries for files processed in this run.

---

## Phase 6: Print Summary

```
Compiled N file(s).
Created: X new wiki pages
Updated: Y existing wiki pages
Excluded: Z (not AI/PM)
Concepts surfaced: W

New pages:
  wiki/articles/why-llms-matter.md
  wiki/concepts/context-engineering.md
  ...
```

---

## Rules

- Never write to `raw/`. It is read-only.
- Use `[[wikilinks]]` everywhere — never `[text](path)`.
- Concept articles must synthesize across multiple sources, not summarize a single article.
- `wiki/INDEX.md` must always reflect the full compiled state, not just this run.
