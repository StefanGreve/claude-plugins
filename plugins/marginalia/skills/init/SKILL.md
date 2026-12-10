---
name: init
description: Create the vault folder that holds a repository's personal notes, record it in Claude's memory, and
  fold existing note files from the repository root into it.
when_to_use: When asked to set up notes, a vault, or marginalia for the current repository.
disable-model-invocation: true
model: sonnet
effort: medium
---

# Initialize the vault folder

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first. It defines the vaults, the folders, the index rule and
the memory pointer that the steps below refer to.

## 1. Create the folder

Resolve the vault folder as the layout describes. Create every folder of the layout in it, each with an
`index.md` that holds only its heading, such as `# Tasks`. Never overwrite a file that exists; a second run
completes a folder and changes nothing else.

## 2. Record it in memory

In the repository's memory folder:

- Write `marginalia.md`:

  ```markdown
  ---
  name: marginalia
  description: Location of this repository's personal notes in the marginalia vault
  metadata:
    type: reference
  ---

  The notes of this repository live in `<vault folder>`, outside the repository: `notes/`, `ideas/`, `plans/`,
  `tasks/`, `reviews/` and `perf/`, each with an `index.md` table of contents. Open tasks are in
  `tasks/index.md`. Write there through `marginalia:file`, never into note files at the repository root.
  ```

- Add the pointer line from the layout to `MEMORY.md`, unless it is already there. Create `MEMORY.md` if it is
  missing. Leave every other line as it is.

## 3. Fold existing notes

Personal notes often sit at the repository root, git-ignored or untracked. List them:

- `git status --short --ignored` and keep the `!!` and `??` entries that are Markdown files at the root.
- Drop repository boilerplate: `README`, `CHANGELOG`, `LICENSE`, `LICENCE`, `CONTRIBUTING`, `CODE_OF_CONDUCT`,
  `SECURITY`, `AUTHORS` and `NOTICE`, in any letter case.

When nothing is left, report the vault folder and stop. Otherwise propose a mapping table of source file to
target, following the layout, and wait for confirmation. A file can map to several targets, for example a
`todo.md` whose ideas section belongs in `ideas/`. Once confirmed:

1. Copy every source into `$HOME/Desktop/vaults/.migration-backup/<name>-<yyyy-MM-dd>/` unchanged.
2. Write the targets. Content moves unchanged, except that entries are split by the index rule and references to
   the old file names become wikilinks to their new location.
3. Verify that every heading and every task line of each source appears in a target.
4. Delete the sources, and update memory files of the repository that name an old path.

Reply with the vault folder, the files written, and the location of the backup.
