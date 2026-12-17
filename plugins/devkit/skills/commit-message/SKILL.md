---
name: commit-message
description: Write a git commit message in Stefan's conventions, using the one-line `minimal` form by default
  and the bulleted `normal`, `verbose`, or `detailed` forms on request, with a Co-authored-by trailer on
  multiline messages when the repository's history already records coding agents that way and no memory of the
  repository rules it out.
when_to_use: After completing a task in a git repository, or whenever asked to suggest, write, reword, or
  review a commit message.
argument-hint: "[atomic] [minimal|normal|verbose|detailed]"
context: fork
model: sonnet
effort: medium
allowed-tools:
  - Bash(git status:*)
  - Bash(git diff:*)
  - Bash(head:*)
  - Bash(git log:*)
  - Bash(git branch:*)
  - Bash(git check-ignore:*)
  - Bash(git rev-parse:*)
  - Bash(grep:*)
---

# Commit message

Arguments of this invocation: `[$ARGUMENTS]`. Empty brackets mean that none were given.

Return the commit message and nothing else: a single fenced `text` block, with no preamble, explanation, or
follow-up. The invoker copies it as is, so anything around it is noise. That includes a sentence explaining the
form you chose or describing the staged set. Two cases are exempt: an empty index, which gets one sentence
instead, and `atomic`, which keeps the output described in its section.

Do not run `git commit` unless explicitly asked to; this skill produces the message, not the commit.

## Read the repository's conventions

Run `git branch --show-current` and `git log -10 --format=%s` before writing anything. The rules below are
defaults; the history shows what this repository actually does.

- Look for patterns the subjects share: ticket prefixes (`ABC-123: `, `[ABC-123] `, `#123 `), Conventional
  Commits `type(scope):` prefixes, capitalization, and language.
- When the history prefixes subjects with ticket references and the branch name carries one, as in
  `feature/ABC-123-export-csv`, prefix the summary with that ticket in the format the history uses. A ticket
  in the branch name alone is not a convention; without the matching history, leave it out.
- A pattern counts as a convention when most of the ten subjects follow it, not when a single one does. Where
  a convention is clear, it overrides the summary line rules below. Where the history is mixed or silent,
  apply those rules as written.

## Establish what the commit records

The invoker stages what they want committed, so the index defines the message. Run `git status --short` for
the shape of the tree and `git diff --staged --stat` for the list of staged paths. Describe the staged set and
nothing else.

Read the staged diff of every path in that list before writing. The stat names files, never the change, so a
path you have not read cannot go into the message, and a message written from the stat alone misses whatever
the largest files hold.

- Read small paths together, with `git diff --staged -- <path> <path>`.
- For a path that adds or changes more than about 150 lines, read its start with
  `git diff --staged -- <path> | head -n 40`. A file states its purpose at its top. Read further when those
  lines leave its role unclear.
- A binary path shows no content. Its name and its place in the tree describe it.

- When nothing is staged, reply with one sentence saying so and stop. Do not fall back to `git diff` and
  describe the working tree: with an empty index there is no commit to name, and a message written against
  unstaged work will not match what eventually lands.
- Unstaged and untracked paths stay out of the message, however relevant they look.
- A staged file you did not write is still part of the commit. Staging is the filter, not authorship.
- Skip git-ignored files.
- Personal notes live in the marginalia vault, outside the repository. A staged `todo.md`, `notes.md` or
  `plan-*.md` at the repository root is probably staged by mistake: point it out instead of describing it.
  `git check-ignore -v <path>` settles any doubt.
- When the staged set spans unrelated concerns, write one message that covers all of it. Splitting it is the
  case `atomic` below exists to handle.

## Choose the form

The arguments line at the top selects the form. Without a form argument, as with empty brackets, use `minimal`.

Do not switch to a longer form on your own judgment. The size of the diff has no bearing on the form, and
neither has a cause worth explaining or a decision worth recording: a `minimal` message names the intent and
leaves the reasons out, however much the change has to say.

| Form       | Body                                         | Bullets cover                       | Lines per bullet |
|------------|----------------------------------------------|-------------------------------------|------------------|
| `minimal`  | Summary line only                            | -                                   | -                |
| `normal`   | Summary line, blank line, bullets            | the main parts of the change        | 1-2              |
| `verbose`  | As `normal`                                  | also the secondary parts and causes | 2-3              |
| `detailed` | As `verbose`, plus an optional ASCII diagram | every part worth recording          | 3-5              |

No form sets a number of bullets. Each step up in verbosity covers more of the change, so it usually holds
more bullets, but the change decides how many: write one bullet for each part worth recording at that level.
Never pad the list or a bullet to look thorough, and never merge parts to look brief. A change with little to
say gets few bullets in the requested form, not a switch to another form.

**minimal** - a single-line summary. A large change still gets one line, which names the dominant intent of
the change rather than listing its parts.

```text
Strip comment
```

**normal** - a summary line, a blank line, then `*` bullets of one or two lines each for the main parts of the
change.

```text
Pin pwsh to its absolute path in the reminder task

* Task Scheduler resolves actions against the service PATH, which cannot see
  the per-user WindowsApps alias
* Keep the working directory unset so relative paths fail loudly
```

**verbose** - as `normal`, but each bullet runs two to three lines, and the bullets also cover the secondary
parts of the change and the causes behind them.

```text
Harden Claude Code settings for macOS and Windows

* Drop CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC from the env block: the
  variable is read for presence only, so "0" still kept essential-traffic
  mode on and blocked /schedule. Unsetting it is the only way to turn it off
* Set disableBypassPermissionsMode to "disable" so bypassPermissions can no
  longer be selected
```

**detailed** - as `verbose`, but each bullet runs three to five lines, and the bullets cover every part of the
change worth recording. Add an ASCII diagram only when it shows structure that prose conveys poorly, such as a
data flow, a state transition, or a directory layout; most detailed messages need none. Place it after the
bullets, separated by a blank line, indent it by two spaces, and keep its lines within 80 characters.

```text
Route reminder output through the shared log writer

* Write task output through LogWriter instead of redirecting stdout, since
  Task Scheduler discards the redirect when the action runs without an
  interactive session, which left failed runs without any trace
* Send errors to both the log file and the Application event log, so a
  failure stays visible even when the log directory is missing or locked
  by another process

  Reminder.ps1 --> LogWriter --+--> %LOCALAPPDATA%\Reminder\reminder.log
                               |
                               +--> Application event log (errors only)
```

## Summary line

A convention read from the repository's history takes precedence over the rules in this section.

- The summary line summarizes the whole staged set in every form. It names the intent the parts share and never
  leads with one part or lists them, as `Fix the parser and correct stale docs` does. In a multiline message the
  bullets carry the parts.
- Imperative mood, capitalized, no trailing period.
- At most 72 characters, including any ticket prefix.
- No `type(scope):` prefix, unless the repository's history uses one.
- A `Subject: detail` prefix is available when it genuinely narrows the scope, as in
  `Update CLAUDE.md: refine language output`. Do not reach for it by default.

## Bullets

These rules apply to every form except `minimal`.

- One `* ` per bullet, continuation lines indented by two spaces.
- No blank line between bullets, no trailing period.
- Wrap body lines at roughly 80 characters.
- State the cause or the consequence alongside the change, not just the change. Make the subject, the action,
  and any temporal or causal relationship explicit:
  - `Name pwsh.exe by absolute path, since Task Scheduler resolves the action against the service PATH and
    cannot see the per-user WindowsApps alias`
  - `Write the start boundary as local time without a UTC offset, so the reminder keeps its wall clock time
    across daylight saving transitions`
- A bullet that only restates its diff carries no information. Explain why the change was needed, or what it
  now makes possible.

## Trailer

First check whether the repository records coding agents in its history. The command stops at the first match,
so it scans the whole history at little cost:

```text
git log -1 --format=%h -i -E --grep="^Co-authored-by:.*(claude|copilot|codex|cursor|gemini|noreply@anthropic\.com)"
```

If it prints nothing, the repository does not use the trailer, so omit it in every form. If it prints a hash,
the convention exists, and every multiline message ends with the trailer unless a note of the repository rules
it out. The threshold of most subjects does not apply here: the trailer appears only on commits an agent wrote,
so a single match establishes the convention. The `minimal` form takes no trailer.

A CLAUDE.md file that rules the trailer out is already in your context. The repository's auto memory is not,
because this skill runs without the conversation, so search it. Take the path that `git rev-parse
--show-toplevel` prints, replace every character other than a letter or a digit with `-`, and run:

```text
grep -ri -e co-author -e trailer "$HOME/.claude/projects/<that name>/memory"
```

A memory that rules the trailer out for this repository wins over the history. A missing directory or no match
leaves the history in charge.

This skill cannot know which model wrote the code, so the trailer repeats the most recent agent trailer of the
history. Take it from the first line that matches the pattern above in the output of:

```text
git log -1 --format=%(trailers:key=Co-authored-by) -i -E --grep="^Co-authored-by:.*(claude|copilot|codex|cursor|gemini|noreply@anthropic\.com)"
```

Copy that line as it is, separated from the bullets by a blank line:

```text
Co-authored-by: Claude Opus 5 <noreply@anthropic.com>
```

## Atomic commits

When the invocation includes `atomic`, judge whether the staged set is one change or several before writing
anything. Where it divides cleanly along lines of intent - a bug fix beside an unrelated rename, a dependency
bump beside the feature that needed it - propose one commit per concern rather than a single message. This
mode is exempt from the message-only rule and returns the output described here.

- Give each proposed commit its paths and its own message, written to the rules above and in the form the
  invocation selected.
- Order them so that every commit leaves the tree in a working state. A commit that only compiles once a
  later one lands is not atomic, merely split.
- Follow the proposals with the `git restore --staged` and `git add` commands that carve the present index
  down to the first commit. Suggest them; do not run them.

When the staged set is already one coherent change, say so and suggest the single message. Splitting a change
whose parts only make sense together is worse than leaving it whole.
