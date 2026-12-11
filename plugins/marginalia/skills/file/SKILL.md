---
name: file
description: Write a note, idea, plan, task, review or benchmark result for the current repository into its
  marginalia vault folder, move an existing file into it, and retire tasks once they are done.
when_to_use: When asked to save, add, note down or record something for this project, such as "save this as a
  plan", "add this to the project notes", "add a task", or "save the benchmark results"; when asked to put,
  move or file an existing file into the vault; and whenever a task tracked in the vault is finished.
allowed-tools:
  - Bash(marginalia-sync push *)
model: sonnet
effort: medium
---

# File into the vault

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first, then resolve the vault folder as it describes. When
the vault itself, `$HOME/Desktop/vaults/<category>`, does not exist, stop and ask the user to run
`/marginalia:init`. A missing repository folder or subfolder is no reason to stop: create it with the entry, as
the layout's index rule says. Never fall back to a file at the repository root. The templates are in
`${CLAUDE_SKILL_DIR}/../../templates/`. The sync command is `marginalia-sync push "<message>"`. Run it in exactly
this form, which `allowed-tools` pre-approves.

## Choose the target

| The request mentions                          | Target                               | Template        |
|-----------------------------------------------|--------------------------------------|-----------------|
| a plan, steps for a feature                   | `plans/`                             | `note.md`       |
| a note, a finding, something to remember      | `notes/`                             | `note.md`       |
| an idea, something to consider later          | `ideas/`                             | `note.md`       |
| a task, a todo, something left to do          | `tasks/`                             | `task.md`       |
| a review, an audit                            | `reviews/`                           | `review.md`     |
| benchmark results, measurements               | `perf/benchmarks.md`                 | `benchmarks.md` |
| other performance notes                       | `perf/`                              | `note.md`       |
| an image, a PDF, a log or another non-note    | `assets/`                            | -               |

When the request fits none of these, or two equally, ask which folder before writing. A plan for a feature that
needs research and steps is the job of `marginalia:blueprint`; suggest it instead of writing a short note.

## Write the entry

- Apply the index rule: up to five lines go into the folder's index file, such as `ideas/ideas.md`, anything
  longer into a dedicated file with a one-line wikilink summary in the index file. For a task, count sentences
  instead of lines: up to five sentences stay in `tasks/tasks.md`. Write the file and its index line in the same step.
- A dedicated file starts from its template and follows the file format of the layout: H1, tag line, table of
  contents once it has two `##` headings, `---` above every later `##`, and every paragraph and list item on one
  line, without hard wrapping.
- A task line is `- [ ] #task <text> [created:: <today as yyyy-MM-dd>]`, under the heading of `tasks/tasks.md`
  that matches its urgency. A long task links its file in place of `<text>`.
- When an entry on the same subject exists, update it instead of adding a second one.
- Benchmark results are appended to `perf/benchmarks.md` under a `## <yyyy-MM-dd> <short commit>` heading, with
  the command that produced them and the machine they ran on. Create the file from `benchmarks.md` on first use,
  and list it in `perf/perf.md`. Append; never rewrite earlier results.
- Commit and push as the layout's Sync section describes, once per request, after the entry and its index line
  are both written.
- Reply with the path written, the index line and the sync result, so the user sees where it went.

## Place an existing file

When asked to put a file into the vault, move it:

1. Run `git ls-files --error-unmatch <file>` from its repository. When git tracks the file, stop: moving it out
   would delete it from the repository. Suggest copying its content into a note instead.
2. Choose the target from the table above, by the file's content when its name does not settle it.
3. **A Markdown file** takes the file format of the layout: an H1 if it has none, the tag line, a table of contents
   in place of a `## Contents` list, `---` rules, hard-wrapped paragraphs joined into one line each, and wikilinks
   in place of references to files that are now in the vault. Give it a slug name and an index line.
4. **Any other file** goes to `assets/` under its own name. Link it with `![[projects/<repo>/assets/<name>]]`
   from the note the user names, or ask which note should link it.
5. Compare the written file with the original: for Markdown, every heading and every list item must be present;
   for any other file, the bytes must match. Delete the original only then, and report both paths.

## Retire a finished task

When a task is finished, delete its entry outright, including its dedicated file and every detail line. Never
mark it `- [x]`, and never ask permission first: the deletion is part of finishing the task, not a separate
decision.

Three cases need more than a plain deletion:

- **Partially finished.** When only some bullets of a multi-bullet entry are done, delete those and leave the
  rest.
- **Right goal, wrong approach.** When the entry's proposed approach turned out to be wrong but its goal was
  achieved anyway, delete the entry and explain in chat why the approach did not work.
- **Overtaken by other work.** When the entry turns out to be already resolved elsewhere, or not worth doing at
  all, delete it and say which of the two it was.

A deletion is reported, never silent. State in chat which entry was removed and under which of the cases above,
so the vault and the conversation agree. Commit and push it as the layout's Sync section describes, with a
message such as `<repo>: retire task-<slug>`; the history keeps the deleted entry recoverable.
