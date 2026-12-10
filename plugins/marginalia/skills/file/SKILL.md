---
name: file
description: Write a note, idea, plan, task, review or benchmark result for the current repository into its
  marginalia vault folder, and retire tasks once they are done.
when_to_use: When asked to save, add, note down or record something for this project, such as "save this as a
  plan", "add this to the project notes", "add a task", or "save the benchmark results", and whenever a task
  tracked in the vault is finished.
model: sonnet
effort: medium
---

# File into the vault

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first, then resolve the vault folder as it describes. When
the folder does not exist, stop and ask the user to run `/marginalia:init`. Never fall back to a file at the
repository root.

## Choose the target

| The request mentions                          | Target                               |
|-----------------------------------------------|--------------------------------------|
| a plan, steps for a feature                   | `plans/`                             |
| a note, a finding, something to remember      | `notes/`                             |
| an idea, something to consider later          | `ideas/`                             |
| a task, a todo, something left to do          | `tasks/`                             |
| a review, an audit                            | `reviews/`                           |
| benchmark results, measurements               | `perf/benchmarks.md`                 |
| other performance notes                       | `perf/`                              |

When the request fits none of these, or two equally, ask which folder before writing.

## Write the entry

- Apply the index rule: up to five lines go into the folder's `index.md`, anything longer into a dedicated file
  with a one-line wikilink summary in `index.md`. Write the file and its index line in the same step.
- When an entry on the same subject exists, update it instead of adding a second one.
- Benchmark results are appended to `perf/benchmarks.md` under a `## <yyyy-MM-dd> <short commit>` heading, with
  the command that produced them and the machine they ran on. Append; never rewrite earlier results.
- Reply with the path written and the index line, so the user sees where it went.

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
so the vault and the conversation agree.
