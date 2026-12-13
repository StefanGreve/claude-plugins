# Vault layout

Personal notes of a repository never live inside the repository. They live in an Obsidian vault, so they reach
every workstation through the vault's own sync and never appear in a commit.

## Vaults

| Repository location                     | Vault                            |
|-----------------------------------------|----------------------------------|
| `$HOME/Desktop/repos/private/<name>`    | `$HOME/Desktop/vaults/private`   |
| `$HOME/Desktop/repos/work/<name>`       | `$HOME/Desktop/vaults/work`      |
| `$HOME/Desktop/repos/github/<name>`     | `$HOME/Desktop/vaults/github`    |

`github` holds forks of open-source projects. Each vault keeps its repository folders under `projects/`, one per
repository and named like the repository's folder, so the vault root stays free for notes that belong to no
single repository. Beside `projects/` sit the vault's own `.obsidian/` and `template/` folders.

## Resolving the vault folder

1. Run `git rev-parse --show-toplevel` to get the repository root.
2. The name of the root's parent folder is the category. It must be `private`, `work` or `github`, and the folder
   above it must be `$HOME/Desktop/repos`. Otherwise stop and say that the repository is outside the tracked
   locations.
3. The vault folder is `$HOME/Desktop/vaults/<category>/projects/<name>`.

## Folders

| Folder     | Holds                                                 | Dedicated files                    |
|------------|-------------------------------------------------------|------------------------------------|
| `notes/`   | Findings, environment quirks, research results        | `<slug>.md`, `research-<topic>.md` |
| `ideas/`   | Ideas that are not yet tasks                          | `<slug>.md`                        |
| `plans/`   | Implementation plans                                  | `plan-<feature>.md`                |
| `tasks/`   | Open work                                             | `task-<slug>.md`                   |
| `reviews/` | Reviews and audits of the repository                  | `<slug>.md`                        |
| `perf/`    | Performance notes, measurements and benchmark results | `<slug>.md`, `benchmarks.md`       |
| `assets/`  | Images, PDFs, logs and other files that are not notes | the original file name             |

A `<slug>` is two to four lowercase words joined by hyphens, and never the folder's own name, which its index
file takes. `assets/` has no index file; a note links to the file it needs.

## The index rule

Every folder except `assets/` has an index file named after the folder, as in `ideas/ideas.md` or
`tasks/tasks.md`, so that Obsidian's tabs, search results and graph show which folder a file indexes. A folder
exists only once it holds an entry: the first entry creates it, together with its index file, and no folder or
index file is ever created empty. The index file is a table of contents and nothing more:

- An entry of one to five lines sits in the index file itself. In `tasks/`, the measure is sentences instead: a
  task of one to five sentences, its sub-bullets included, stays a `#task` line in `tasks/tasks.md`.
- A longer entry gets a dedicated file. The index file then holds a one-line summary of it, written as a wikilink
  to that file.
- The index file may group its entries under `##` headings, as `tasks/tasks.md` does with its priorities.

## Tasks

Tasks use the Tasks plugin's Dataview format, which stays ASCII:

```markdown
- [ ] #task Rename the `--out` option to `--output` in the CLI help [created:: 2026-12-10]
- [ ] #task [[projects/gelyn/tasks/task-ipv6-prefix|Report the HttpListener IPv6 prefix bug to dotnet/runtime]] [created:: 2026-12-10]
```

`#task` is the plugin's global filter. A finished task is deleted, never checked, so no done date is recorded. A
task whose creation date is unknown, such as one migrated from an older file, has no `created` field.

## File format

Every note follows the shape of the user's Obsidian wiki, with an H1 title kept on top:

```markdown
# <Title>

#project/<repo> #<folder> #<topic> #<topic>

>[!SUMMARY] Table of Contents
>
> - [[projects/<repo>/<folder>/<file>#First Heading|First Heading]]
>     - [[projects/<repo>/<folder>/<file>#Sub Heading|Sub Heading]]
> - [[projects/<repo>/<folder>/<file>#Second Heading|Second Heading]]

## First Heading

...

---
## Second Heading
```

- **Tag line.** The repository as `#project/<repo>`, the folder, and up to three topic tags, as in
  `#project/gelyn #notes #dotnet #linux`. The first two are structural and follow from the file's path; the
  topic tags follow the Tags section. Folder tags are plural, so they never match the Tasks filter `#task`.
- **Workstation line.** A note that records an observation tied to a machine, such as an environment change, a
  measured effect or a reproduced failure, names that machine in a paragraph directly below the tag line:
  ``Workstation: `<host>` (<operating system>)``. Read the host when writing, with `$env:COMPUTERNAME` on Windows
  and `hostname` on macOS and Linux. A single observation from another machine gets an inline ``(on `<host>`)``
  instead. Notes without such observations, such as ideas, plans and index files, have no Workstation line.
- **Table of contents.** Only in a file with two or more `##` headings. It lists the `##` and `###` headings in
  order, nesting `###` by four spaces. The heading part of a link leaves out `:`, `|`, `^`, `#`, `[` and `]`,
  which Obsidian does not accept there, while the display text keeps the heading as written. Update the table
  whenever a heading changes.
- **Rules.** `---` sits directly above every `##` except the first, with no blank line between them.
- **Callouts.** `> [!note] Note`, `> [!tip] Tip` and `> [!warning] Warning`, each followed by `>` lines.
- **No frontmatter.** The tag line carries the tags.
- **No hard wrapping.** Write every paragraph, list item and callout paragraph as one line, however long.
  Obsidian's reading view shows each line break in the source, so a paragraph wrapped at 120 characters breaks at
  arbitrary points there. This rule takes precedence over any general rule to wrap documentation. Line breaks
  stay where they carry structure: between list items, table rows, callout lines that start a list item, and
  inside code blocks.
- ASCII only.

## Tags

Topic tags say what a note is about, while the structural tags say where it lives. The `project/` prefix keeps a
repository named like a topic, such as `configuration`, apart from that topic.

- A topic tag is lowercase, with hyphens between words, and nests with `/` only once a group has three members,
  as in `#lang/cpp`. It never equals a folder tag, `task` or a `project/` tag.
- `tags.md` at the vault root is the registry of topic tags: each canonical tag with its aliases and meaning, and
  the links and tags the user declined. Read it before adding a topic tag, and use the canonical form it names.
  A tag it does not list is added only by `marginalia:weave`.
- Topic tags sit in the tag line only. Task lines carry no tag besides `#task`.

## Templates

`templates/` at the plugin root holds the starting point of every common file: `index.md` for an index file,
`tasks-index.md` for `tasks/tasks.md`, `note.md`, `task.md`, `review.md` and `benchmarks.md`. Replace every
`{placeholder}`, drop a placeholder line that has nothing to say, and build the table of contents from the final
headings. `templates/obsidian/` holds the vault configuration that `marginalia:init` writes.

## Links

Links are Obsidian wikilinks with the path relative to the vault root, as in
`[[projects/gelyn/perf/notes#1.1 Measuring]]` or `[[projects/gelyn/tasks/task-ipv6-prefix|Summary]]`. Every
repository folder holds index files with the same names, such as `tasks.md` and `notes.md`, so a bare `[[tasks]]`
resolves to an arbitrary repository. Leave out the `.md` extension, except for an asset, whose link keeps its extension:
`![[projects/gelyn/assets/flame-graph.png]]`.

## Sync

Each vault is a git repository of its own, pushed to a private remote. Its commits use the identity
`marginalia <marginalia@vault.invalid>`, set in the vault repository only, so they never count toward the user's
GitHub contribution graph.

- A `SessionStart` hook runs `marginalia-sync pull` and reports only when the pull failed.
- After every write, commit and push through the same script, with a message naming the repository and the
  change, such as `gelyn: add task-crank` or `gelyn: retire task-search`. `marginalia-sync push` commits the
  current repository's folder and `tags.md`; `marginalia-sync push --vault` commits every repository folder.
  Each writing skill names the exact command. Run it in that form, without a `bash` prefix, because its
  `allowed-tools` entry and the user's permission rule match only that form.
- Relay a failed pull or push to the user as the script words it. Never force-push, reset or resolve a conflict
  in the vault without the user's go-ahead.

## Memory pointer

`marginalia:init` writes the pointer into the repository's Claude Code memory folder,
`$HOME/.claude/projects/<mangled>/memory/`, where `<mangled>` is the absolute repository path with every character
other than a letter or a digit replaced by `-`, as in `C--Users-jane-Desktop-repos-private-gelyn`.

The line in `MEMORY.md` is the same for every repository:

```markdown
- [Marginalia vault](marginalia.md) - this repository's notes, ideas, plans, tasks, reviews and perf records live in its marginalia vault folder; read them there before planning and write them through the marginalia skills
```
