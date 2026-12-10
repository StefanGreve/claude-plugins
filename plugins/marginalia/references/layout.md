# Vault layout

Personal notes of a repository never live inside the repository. They live in an Obsidian vault, so they reach
every workstation through the vault's own sync and never appear in a commit.

## Vaults

| Repository location                     | Vault                            |
|-----------------------------------------|----------------------------------|
| `$HOME/Desktop/repos/private/<name>`    | `$HOME/Desktop/vaults/private`   |
| `$HOME/Desktop/repos/work/<name>`       | `$HOME/Desktop/vaults/work`      |
| `$HOME/Desktop/repos/github/<name>`     | `$HOME/Desktop/vaults/github`    |

`github` holds forks of open-source projects. Each vault holds one folder per repository, named like the
repository's folder.

## Resolving the vault folder

1. Run `git rev-parse --show-toplevel` to get the repository root.
2. The name of the root's parent folder is the category. It must be `private`, `work` or `github`, and the folder
   above it must be `$HOME/Desktop/repos`. Otherwise stop and say that the repository is outside the tracked
   locations.
3. The vault folder is `$HOME/Desktop/vaults/<category>/<name>`.

## Folders

| Folder     | Holds                                                         | Dedicated files       |
|------------|---------------------------------------------------------------|-----------------------|
| `notes/`   | Findings, environment quirks, research results                | `<slug>.md`, `research-<topic>.md` |
| `ideas/`   | Ideas that are not yet tasks                                  | `<slug>.md`           |
| `plans/`   | Implementation plans                                          | `plan-<feature>.md`   |
| `tasks/`   | Open work                                                     | `task-<slug>.md`      |
| `reviews/` | Reviews and audits of the repository                          | `<slug>.md`           |
| `perf/`    | Performance notes, measurements and benchmark results         | `<slug>.md`, `benchmarks.md` |

A `<slug>` is two to four lowercase words joined by hyphens.

## The index rule

Every folder has an `index.md`, which is a table of contents and nothing more:

- An entry of one to five lines sits in `index.md` itself.
- A longer entry gets a dedicated file. `index.md` then holds a one-line summary of it, written as a wikilink to
  that file.
- `index.md` may group its entries under `##` headings, as the tasks index does with its priorities.
- Task entries are checkbox items, `- [ ] <text>`. A finished task is deleted, never checked.

```markdown
# Tasks

## Now

- [ ] Rename the `--out` option to `--output` in the CLI help
- [ ] [[gelyn/tasks/task-ipv6-prefix|Report the HttpListener IPv6 prefix bug to dotnet/runtime]]
```

## Links

Links are Obsidian wikilinks with the path relative to the vault root, as in `[[gelyn/perf/notes#1.1 Measuring]]`
or `[[gelyn/tasks/task-ipv6-prefix|Summary]]`. Every repository folder holds files named `index.md` and
`notes.md`, so a bare `[[index]]` resolves to an arbitrary repository. Leave out the `.md` extension.

## Files

- ASCII only, lines wrapped at 120 characters.
- No YAML frontmatter, so the files read the same inside and outside Obsidian.

## Memory pointer

`marginalia:init` writes the pointer into the repository's Claude Code memory folder,
`$HOME/.claude/projects/<mangled>/memory/`, where `<mangled>` is the absolute repository path with every character
other than a letter or a digit replaced by `-`, as in `C--Users-jane-Desktop-repos-private-gelyn`.

The line in `MEMORY.md` is the same for every repository:

```markdown
- [Marginalia vault](marginalia.md) - this repository's notes, ideas, plans, tasks, reviews and perf records live in its marginalia vault folder; read them there before planning and write them through the marginalia skills
```
