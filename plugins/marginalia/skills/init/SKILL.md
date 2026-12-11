---
name: init
description: Create the vault folder that holds a repository's personal notes, record it in Claude's memory, and
  fold existing note files from the repository root into it.
when_to_use: When asked to set up notes, a vault, or marginalia for the current repository.
disable-model-invocation: true
allowed-tools:
  - Bash(marginalia-sync push *)
model: sonnet
effort: medium
---

# Initialize the vault folder

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first. It defines the vaults, the folders, the index rule and
the memory pointer that the steps below refer to.

The templates are in `${CLAUDE_SKILL_DIR}/../../templates/`. The sync command is
`marginalia-sync push "<message>"`. Run it in exactly this form, which `allowed-tools`
pre-approves.

## 1. Set up the vault

Configure the vault, `$HOME/Desktop/vaults/<category>`, by writing each of these files that is missing:

| Template in `templates/obsidian/` | Target in the vault                                  |
|-----------------------------------|------------------------------------------------------|
| `community-plugins.json`          | `.obsidian/community-plugins.json`                   |
| `templates.json`                  | `.obsidian/templates.json`                           |
| `templater-data.json`             | `.obsidian/plugins/templater-obsidian/data.json`     |
| `tasks-data.json`                 | `.obsidian/plugins/obsidian-tasks-plugin/data.json`  |
| `ToC.md`                          | `template/ToC.md`                                    |
| `gitignore`                       | `.gitignore`                                         |

When the vault is not a git repository yet, run `git init -b master` in it, then set the identity of the
layout's Sync section with `git config user.name` and `git config user.email`, without `--global`. Never change
the global git config. When the current repository sets `core.sshCommand` locally, set the same value in the
vault, so the vault reaches the same SSH agent. Tell the user to create a private remote repository and connect it with
`git remote add origin <url>` and `git push -u origin master`; until then, commits stay local.

Never overwrite a file that exists, because Obsidian keeps the user's own settings there. Only the settings are
written, not the plugin code. When any file was written, tell the user to reopen the vault in Obsidian, turn off
restricted mode, and install Tasks and Templater from the community plugins, which then pick up these settings.

## 2. Create the folder

Resolve the vault folder as the layout describes. Create every folder of the layout in it. Each folder except
`assets/` gets an `index.md`: `tasks/` from `tasks-index.md`, every other folder from `index.md`, with the
folder's name as title and a one-sentence description of what it holds. Never overwrite a file that exists; a
second run completes a folder and changes nothing else.

## 3. Record it in memory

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

## 4. Fold existing notes

Personal notes often sit at the repository root, git-ignored or untracked. List them:

- `git status --short --ignored` and keep the `!!` and `??` entries that are Markdown files at the root.
- Drop repository boilerplate: `README`, `CHANGELOG`, `LICENSE`, `LICENCE`, `CONTRIBUTING`, `CODE_OF_CONDUCT`,
  `SECURITY`, `AUTHORS` and `NOTICE`, in any letter case.

When nothing is left, report the vault folder and stop. Otherwise propose a mapping table of source file to
target, following the layout, and wait for confirmation. A file can map to several targets, for example a
`todo.md` whose ideas section belongs in `ideas/`. Once confirmed:

1. Copy every source into `$HOME/Desktop/vaults/.migration-backup/<name>-<yyyy-MM-dd>/` unchanged.
2. Write the targets. Content moves unchanged, except that it takes the file format of the layout (tag line,
   table of contents in place of a `## Contents` list, `---` rules, `#task` lines without a `created` field,
   hard-wrapped paragraphs joined into one line each),
   entries are split by the index rule, and references to the old file names become wikilinks to their new
   location.
3. Verify that every heading and every task line of each source appears in a target.
4. Delete the sources, and update memory files of the repository that name an old path.

Commit and push the vault folder as the layout's Sync section describes, with the message
`<repo>: initialize`. Reply with the vault folder, the files written, the location of the backup, and the sync
result.
