# Marginalia

`marginalia` keeps the personal notes of a repository out of the repository. A
repository under `~/Desktop/repos/<category>/<name>` writes to the vault folder
`~/Desktop/vaults/<category>/projects/<name>`, where `<category>` is `private`,
`work` or `github`. Each vault is an Obsidian vault and its own git repository.

## Skills

| Skill        | Purpose                                                                 |
| ------------ | ----------------------------------------------------------------------- |
| `init`       | Set up the vault, record its location in memory, fold existing notes    |
| `file`       | Write notes, ideas, plans, tasks, reviews and benchmarks; retire tasks  |
| `recall`     | Answer questions from the vault, falling back to the other repositories |
| `blueprint`  | Write an implementation plan into `plans/`                              |
| `research`   | Collect research findings into `notes/`                                 |
| `weave`      | Link notes where it adds insight, normalize and extend topic tags       |
| `prune`      | Remove, reword or annotate notes that the code has made stale           |

## Setup

Run `/marginalia:init` once per repository. The first run in a vault writes the
Obsidian settings for the Tasks and Templater plugins and initializes the git
repository. Create a private remote for it and push once:

```sh
git -C ~/Desktop/vaults/private remote add origin <url>
git -C ~/Desktop/vaults/private push -u origin master
```

## Links and tags

`/marginalia:weave [project|vault]` works on the current repository's folder or
on every repository of its vault. It proposes a short list of links, each with
the reason it adds, and tag changes, and writes only what you confirm. Canonical
tags, their aliases and declined proposals live in `tags.md` at the vault root.

`/marginalia:prune` checks the current repository's notes against its source
code and history. Up to three Opus subagents check the notes in parallel, and every
proposed change comes with its evidence, a `path:line` or a commit. Reviews and
benchmarks stay as recorded and only get a note when the code has moved on.

## Sync

A `SessionStart` hook pulls the vault, and the writing skills commit and push
through `marginalia-sync`. To let that sync pass without a permission prompt in
auto mode, allow it in `settings.json`:

```json
"allow": ["Bash(marginalia-sync push *)"]
```
