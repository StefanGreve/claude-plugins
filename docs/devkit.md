# Devkit

`devkit` bundles the skills that drive my day-to-day workflow with Claude. Most
of them run on a smaller model than the session, since their output is short and
follows fixed rules.

## Skills

| Skill            | Arguments                                                | Purpose                                             |
| ---------------- | -------------------------------------------------------- | --------------------------------------------------- |
| `commit-message` | `[atomic] [minimal\|normal\|verbose\|detailed]`          | Write a commit message for the staged changes       |
| `changelog`      |                                                          | Record user-facing changes in `CHANGELOG.md`        |
| `docs`           | `[path or topic]`                                        | Write or revise technical documentation             |
| `explain`        | `[tldr\|eli5\|beginner\|intermediate\|expert] <subject>` | Explain a subject at the chosen depth               |
| `propose`        | `<text>`                                                 | Propose 10 alternatives for a text or code fragment |
| `pwd`            |                                                          | Print the current working directory                 |

`explain`, `propose` and `pwd` run only as slash commands. Claude invokes
`commit-message`, `changelog` and `docs` on its own when a request matches.

## Commit messages

`/devkit:commit-message` describes the staged set only and never commits. It
reads the last ten subjects first, so a ticket prefix or a Conventional Commits
style that the history uses takes precedence over the defaults. It reads the
staged diff of every path before writing, and at least the first 40 lines of a
large one.

| Form       | Output                                                    |
| ---------- | --------------------------------------------------------- |
| `minimal`  | One summary line, the default                             |
| `normal`   | Summary line and bullets for the main parts               |
| `verbose`  | As `normal`, plus the secondary parts and causes          |
| `detailed` | As `verbose`, with longer bullets and an optional diagram |

`atomic` checks whether the staged set holds several unrelated changes and, if
so, proposes one commit per change with the commands to split the index.

The skill runs in a forked context, so it sees its own arguments and never the
form of an earlier invocation. A `Co-authored-by` trailer is added to multiline
messages when the repository's history already records coding agents that way,
and it repeats the most recent such trailer. A CLAUDE.md file or a note in the
repository's auto memory that rules the trailer out takes precedence.

## Docs

`docs` writes and revises documentation in any tech stack. The project's own
style guide, linter configuration and existing pages take precedence over its
defaults, which draw on the Google and Microsoft style guides and the Write the
Docs principles.

1. It sorts each page into one [Diataxis](https://diataxis.fr) type: tutorial,
   how-to guide, reference or explanation. It proposes a split when a page
   mixes types.
2. For a new page or a restructure, it presents an outline and waits for
   approval.
3. It checks every command, name and link against the source and runs the
   linters the project already configures.
4. For a new page or a restructure, it has a subagent that sees only the page
   answer the reader's likely questions, and fixes the gaps that come up.

A revision keeps the page's structure and every correct sentence.

## Changelog

`changelog` works only in a repository with a `CHANGELOG.md` at its root. It
follows [Keep a Changelog](https://keepachangelog.com), marks breaking changes,
and checks that the planned version number matches them.
