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

## Setup

Run `/marginalia:init` once per repository. The first run in a vault writes the
Obsidian settings for the Tasks and Templater plugins and initializes the git
repository. Create a private remote for it and push once:

```sh
git -C ~/Desktop/vaults/private remote add origin <url>
git -C ~/Desktop/vaults/private push -u origin master
```

## Sync

A `SessionStart` hook pulls the vault, and the writing skills commit and push
through `marginalia-sync`. To let that sync pass without a permission prompt in
auto mode, allow it in `settings.json`:

```json
"allow": ["Bash(marginalia-sync push *)"]
```
