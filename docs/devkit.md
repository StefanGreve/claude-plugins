# Devkit

`devkit` bundles the skills that drive my day-to-day workflow with Claude. Most
of them run on a smaller model than the session, since their output is short and
follows fixed rules.

## Skills

| Skill            | Arguments                                                | Purpose                                             |
| ---------------- | -------------------------------------------------------- | --------------------------------------------------- |
| `commit-message` | `[atomic] [minimal\|normal\|verbose\|detailed]`          | Write a commit message for the staged changes       |
| `changelog`      |                                                          | Record user-facing changes in `CHANGELOG.md`        |
| `explain`        | `[tldr\|eli5\|beginner\|intermediate\|expert] <subject>` | Explain a subject at the chosen depth               |
| `propose`        | `<text>`                                                 | Propose 10 alternatives for a text or code fragment |
| `pwd`            |                                                          | Print the current working directory                 |

`explain`, `propose` and `pwd` run only as slash commands. Claude invokes
`commit-message` and `changelog` on its own when a request matches.

## Commit messages

`/devkit:commit-message` describes the staged set only and never commits. It
reads the last ten subjects first, so a ticket prefix or a Conventional Commits
style that the history uses takes precedence over the defaults.

| Form       | Output                                                    |
| ---------- | --------------------------------------------------------- |
| `minimal`  | One summary line, the default                             |
| `normal`   | Summary line and bullets for the main parts               |
| `verbose`  | As `normal`, plus the secondary parts and causes          |
| `detailed` | As `verbose`, with longer bullets and an optional diagram |

`atomic` checks whether the staged set holds several unrelated changes and, if
so, proposes one commit per change with the commands to split the index.

A `Co-authored-by` trailer is added to multiline messages only when Claude wrote
most of the code and the repository's history already records coding agents
that way.

## Changelog

`changelog` works only in a repository with a `CHANGELOG.md` at its root. It
follows [Keep a Changelog](https://keepachangelog.com), marks breaking changes,
and checks that the planned version number matches them.
