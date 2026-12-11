---
name: recall
description: Answer questions from the current repository's marginalia vault folder, such as open tasks, earlier
  benchmark results, existing plans, notes and reviews, falling back to the other repositories' vault folders
  when the current one has no answer.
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

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first, then resolve the vault folder as it describes. A missing
folder means the repository has no notes of that kind yet; say so, and widen the search as described below.

This skill only reads. To change an entry, use `marginalia:file`.

- Start with the index file of the folder the question points to, such as `plans/plans.md`, and open a linked
  file only when the summary does not answer the question. For a question that names no folder, search the
  whole vault folder with Grep.
- "Which tasks are open" lists every `#task` line of `tasks/tasks.md` under its heading, without the tag and the
  `created` field, and with the summary text of linked tasks.
- Quote what the vault says, and name the file each answer comes from as a wikilink.

## When the repository's folder has no answer

Say first that the current repository's notes hold nothing on the subject. Then widen the search in this order,
and stop at the first level that answers the question:

1. The other repository folders of the same vault, such as `$HOME/Desktop/vaults/private/projects/*/`.
2. The `projects/` folders of the other two vaults under `$HOME/Desktop/vaults/`.

Skip `.obsidian/`, `template/` and `.migration-backup/`. Label every answer from this search with its vault and
repository, as in `private/askdb`, because a note about another code base may not apply here. When no vault holds
anything, say so; never fill the gap from memory or from the repository.
