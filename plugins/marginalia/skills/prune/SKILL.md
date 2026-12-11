---
name: prune
description: Check the current repository's marginalia vault folder against its source code and git history, and
  remove, reword or annotate notes, tasks, plans and ideas that the code has made stale, finished or wrong.
when_to_use: When asked to clean up, prune, tidy or bring the project notes up to date, or to find notes and
  tasks that are outdated.
disable-model-invocation: true
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash(git rev-parse:*)
  - Bash(git log:*)
  - Bash(git ls-files:*)
  - Bash(git show:*)
  - Bash(marginalia-sync push *)
model: opus
effort: high
---

# Prune the vault folder

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first, then resolve the vault folder as it describes. When
the vault itself or the repository's folder is missing, say so and stop: there is nothing to prune.

This skill works on the current repository's folder only. Judging a note means reading the code it talks about,
and that does not scale to several repositories in one run.

## 1. Split the work

Read every index file of the folder to see its size. Divide the entries into at most three batches of similar
weight, along folder lines where possible, such as `tasks/` with `plans/`, `notes/` with `ideas/`, and `reviews/`
with `perf/`. A folder with only a handful of entries needs no batch of its own; for a small vault folder, one
batch is enough and you check it yourself.

## 2. Dispatch the checks

Start one `general-purpose` subagent per batch, all in the same response so they run in parallel, each with
`model: "opus"` and `effort: "high"`. Give each one the repository root, the vault folder, the layout path, its
batch, and these instructions:

- Read only; never edit, move or delete a file, in the vault or the repository.
- For every entry of the batch, check each concrete claim against the current code and history: file paths,
  symbols, options, commands, versions, measured numbers, open questions. Use Grep and Read in the repository,
  `git log -S<term>` and `git log --follow` to find when something changed, and `git show` to read that change.
- Return one row per entry with a verdict from the table below, the evidence for it as `path:line` or a commit
  hash with its subject, and for `reword` the exact replacement text. An entry without evidence is `keep`.

| Verdict    | Meaning                                                                       |
|------------|-------------------------------------------------------------------------------|
| `keep`     | Still accurate and still useful                                               |
| `reword`   | Still useful, but a path, name, number or claim no longer matches the code    |
| `done`     | A task or plan step the code has carried out                                  |
| `remove`   | Obsolete: about code that no longer exists, or a question the code has settled |
| `merge`    | Says the same as another entry; name the entry that keeps the content         |
| `annotate` | A historical record whose subject has changed; see below                      |

## 3. What may change

The folders differ in what an entry is:

- **`tasks/`, `ideas/`, `notes/`, `plans/`** describe the present and are kept current. `done` tasks follow the
  retire rules of `marginalia:file`. A plan whose steps are all `done` is removed along with its index line. A
  partly done plan keeps its open steps and loses the finished ones.
- **`reviews/` and `perf/`** are records of a moment: what a review found then, what a benchmark measured then.
  They are never reworded or trimmed. A finding the code has resolved or a number it has made obsolete gets an
  `annotate` verdict: a callout below it, `> [!note] Resolved` or `> [!note] Superseded`, with one line naming
  the commit. A whole review or benchmark file is removed only when the code it describes is gone.

Whatever the verdict, never remove a reason, a decision or a measurement that no other entry or commit records.
When in doubt, `keep` is the verdict.

## 4. Propose

Merge the batches into one table, ordered by folder, with every verdict other than `keep`:

| # | Entry | Verdict | Evidence | Change |
|---|-------|---------|----------|--------|

Below it, give the count of `keep` entries. Wait for the user to confirm, select or reject rows.

## 5. Apply

- Write the confirmed changes in the file format of the layout: update the table of contents when a heading
  changes, keep the `---` rules, and write without hard wrapping.
- When an entry or file goes, update its index line, and fix every wikilink in the vault that pointed to it:
  point it at the entry that absorbed the content, or remove the link and keep its display text.
- Check that every remaining link into the repository's folder resolves.
- Sync with `marginalia-sync push "<repo>: prune"`. Run it in exactly this form, which `allowed-tools`
  pre-approves. The vault's history keeps every removed entry recoverable.

Reply with the number of entries per verdict, the files removed, and the sync result.
