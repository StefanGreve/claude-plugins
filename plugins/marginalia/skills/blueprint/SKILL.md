---
name: blueprint
description: Write a plan for a feature to plan-<short-feature-name>.md in the shape of the bundled plan
  template.
when_to_use: When asked to plan a feature or to write a plan file for one.
argument-hint: "<feature description>"
disable-model-invocation: true
allowed-tools:
  - Bash(marginalia-sync push *)
model: opus
effort: max
---

# Blueprint

Write a plan for the feature described in the following input:

```text
$ARGUMENTS
```

When the input is empty, ask for a feature description and stop.

## Output

- **File name.** `plan-<short-feature-name>.md`, where `<short-feature-name>` names the feature in two to four
  lowercase words joined by hyphens, as in `plan-themes.md`. When a file with that name already exists, update
  it; do not create a second plan for the same feature.
- **Location.** The `plans/` folder of the repository's vault folder, as resolved by
  `${CLAUDE_SKILL_DIR}/../../references/layout.md`, with a one-line wikilink summary in `plans/index.md`. Create
  the folder with the plan when it does not exist yet. When the vault itself is missing, stop and ask the user to
  run `/marginalia:init`; never write the plan into the repository, where git would pick it up.
  Links to tasks and other notes in the plan are wikilinks, as the layout describes.
- **Shape.** Read `${CLAUDE_SKILL_DIR}/assets/plan-template.md` before writing. The plan has exactly the
  template's sections, in the template's order, and follows the instructions in its "How to use this template"
  comment. Do not copy that comment into the plan. Keep the `<!-- References -->` marker.
- **Sync.** In the vault, commit and push the plan and its index line as the layout's Sync section describes,
  with the message `<repo>: plan <short-feature-name>`, each time the plan is written or updated.
  The command is `marginalia-sync push "<message>"`, run in exactly this form,
  which `allowed-tools` pre-approves.
- **Reply.** After writing the file, reply with its path and the sync result.
