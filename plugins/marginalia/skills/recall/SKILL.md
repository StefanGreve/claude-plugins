---
name: recall
description: Answer questions from the current repository's marginalia vault folder, such as open tasks, earlier
  benchmark results, existing plans, notes and reviews.
when_to_use: When asked what is left to do, which tasks are open, what an earlier measurement showed, or what the
  project notes, plans or reviews say about a subject.
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash(git rev-parse:*)
model: haiku
effort: medium
---

# Recall from the vault

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first, then resolve the vault folder as it describes. When
the folder does not exist, say so and suggest `/marginalia:init`.

This skill only reads. To change an entry, use `marginalia:file`.

- Start with the `index.md` of the folder the question points to, and open a linked file only when the summary
  does not answer the question. For a question that names no folder, search the whole vault folder with Grep.
- "Which tasks are open" lists every entry of `tasks/index.md` under its heading, with the summary text of
  linked tasks.
- Quote what the vault says, and name the file each answer comes from as a wikilink. When the vault holds nothing
  on the subject, say so; never fill the gap from memory or from the repository.
