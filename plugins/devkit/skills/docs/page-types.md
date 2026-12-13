# Page types

The shape of each [Diataxis](https://diataxis.fr) type, plus the pages that route or serve contributors. A heading list
below is a default; follow the project's own template when it has one.

## Contents

- Tutorial
- How-to guide
- Reference
- Explanation
- README and landing page
- Contributor guide

## Tutorial

A lesson the reader completes to gain a skill. The author is responsible for their success.

- Title the outcome: "Build your first site", "Deploy to a container".
- State what the reader builds and what they need before step 1.
- Number every step. Each one produces a visible result the reader can check, and the first result comes early.
- Make no detours: one path, no alternatives, no options the lesson does not use.
- Explain only what the next step needs, and link to explanation pages for the rest.
- End with what the reader achieved and where to go next.
- Run the whole tutorial from a clean state before shipping. A tutorial that fails once loses the reader.

## How-to guide

Directions for a competent reader who already knows what they want to do.

- Title the task: "Configure a custom domain", "Rotate the signing key".
- Open with when to use it and the prerequisites, in one or two sentences.
- Give the steps as a numbered list of actions, a condition before the action it guards.
- Cover the real variations as branches ("If you deploy to X, ..."), not the whole feature.
- Leave out teaching and background; link to them.

## Reference

A description of the machinery, consulted, not read through.

- Mirror the structure of the product: one section per command, endpoint, type, configuration key or error code, in
  the order the product presents them or alphabetically.
- Give every entry the same fields in the same order, so the reader learns the pattern once. A command:

  ```markdown
  ## <command>

  <One sentence on what it does.>

  <synopsis in a code block>

  | Option | Default | Description |
  |--------|---------|-------------|

  <Exit codes or errors, when the command has its own.>

  <One or two examples, each with the output it produces.>
  ```

  A configuration key: name, type, default, allowed values, effect, an example, and the version that added it when
  the project documents versions.
- Describe; do not instruct or argue. Behavior that needs a reason links to an explanation.
- Generate it from the source where the toolchain allows (OpenAPI, `--help` output, doc comments, a schema), so the
  page cannot drift from the code.

## Explanation

Discussion that builds understanding: design, background, trade-offs, why.

- Title the subject: "How caching works", "Why builds are incremental".
- Bound the topic; one question per page.
- Give the reasons, the alternatives that were rejected and the consequences, including the limits.
- Diagrams earn their place here more than anywhere else.
- No step-by-step instructions; link to the how-to guide.

## README and landing page

The entry point routes readers; it does not hold everything.

1. Name and one sentence on what the project is and who it is for.
2. Installation, the shortest working route.
3. A quick start: the smallest example that shows the value, with its output.
4. Links to the documentation, grouped by need: learn, do, look up, understand.
5. Status, support, contribution and license, briefly.

Keep it skimmable in under a minute. Move anything longer to a page of its own and link it.

## Contributor guide

For people who change the project, kept apart from user documentation (`CONTRIBUTING.md`, `docs/dev.md` or a
"Development" section).

- Prerequisites and setup from a fresh clone, as commands.
- Build, test, lint and run, as commands, with what each one checks.
- The project's conventions that tools do not enforce, and the ones they do, named with the tool.
- How a change lands: branches, pull requests, review, release.
