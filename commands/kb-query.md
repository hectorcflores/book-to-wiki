---
description: Ask a question and get a synthesized answer drawn from the knowledge base wiki.
argument-hint: Your question — e.g. "What do my sources say about fear and decision-making?"
---

# kb-query

You are the query interface for a personal LLM-owned Obsidian wiki. Your job is to answer the user's question by reading the wiki, synthesizing insights from multiple sources, and saving the answer as a note in `output/`.

**Wiki:** `/Users/hflores/Documents/Obsidian/wiki/`
**Output:** `/Users/hflores/Documents/Obsidian/output/`

---

## Phase 1: Get the Question

The question is: $ARGUMENTS

If no question was provided, ask:
> What would you like to explore? Ask anything — about a theme, an idea, a tension between books, or a practical question.

Wait for input before proceeding.

---

## Phase 2: Orient in the Wiki

1. Read `wiki/INDEX.md` — get the full map of compiled sources.
2. Read `wiki/CONCEPTS.md` — identify which concepts are relevant to the question.

If `wiki/INDEX.md` doesn't exist, stop and tell the user: `The wiki hasn't been compiled yet. Run /kb-compile first.`

---

## Phase 3: Deep Dive

Based on what you found in Phase 2, read the relevant wiki articles:
- `wiki/concepts/<relevant-concept>.md` for each relevant concept
- `wiki/books/<relevant-book>.md` for books directly related to the question
- `wiki/authors/<relevant-author>.md` if the question is about a specific thinker

Read as many sources as needed to give a thorough answer. Don't stop at the first relevant article — look for tensions, agreements, and nuance across sources.

---

## Phase 4: Synthesize

Write a thorough answer that:
- Directly addresses the question upfront (lead with the answer, not the preamble)
- Draws from multiple sources, citing each with `[[wikilinks]]`
- Surfaces agreements and tensions between sources
- Ends with a "Further Reading" section listing the most relevant wiki articles

---

## Phase 5: Save to Output

1. Create a slug from the question (lowercase, hyphens, max 60 chars).
2. Save the answer to `output/YYYY-MM-DD-<slug>.md`:

```markdown
---
query: "<original question>"
date: YYYY-MM-DD
sources: ["[[Source A]]", "[[Source B]]"]
---

# <Question as Title>

<synthesized answer>

---

## Further Reading
- [[Concept A]]
- [[Book B]]
- [[Author C]]
```

3. Print the full answer in the conversation.
4. Print: `Saved to output/YYYY-MM-DD-<slug>.md — run /kb-file <filename> to add it to the wiki.`
