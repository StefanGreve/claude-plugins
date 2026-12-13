---
name: docs
description: Writes and revises technical documentation for any tech stack, such as READMEs, guides, tutorials,
  reference pages and explanations, by classifying each page with Diataxis, verifying every claim against the source,
  and testing new pages on a reader without context.
when_to_use: When asked to write, add, extend, restructure, clean up or polish user or developer documentation - a
  README, a docs/ page, a guide, a tutorial, a CLI or API reference, a configuration reference, or a contributor guide.
  Not for code comments, docstrings, commit messages or changelog entries.
argument-hint: "[path or topic]"
---

# Docs

Write or revise the documentation named in the following input, or in the request when it is empty:

```text
$ARGUMENTS
```

The project's own conventions win over everything below: its `CLAUDE.md`, a style guide such as `CONTRIBUTING.md`
or `STYLE.md`, a linter configuration such as `.vale.ini` or `.markdownlint*`, and the voice of the pages that exist.
The rules here fill the gaps those leave.

## Workflow

Copy this checklist and work through it in order:

```text
- [ ] 1. Survey the project and the page
- [ ] 2. Classify the page
- [ ] 3. Outline (new page or restructure: get the outline approved)
- [ ] 4. Write
- [ ] 5. Verify every claim
- [ ] 6. Lint
- [ ] 7. Reader test (new page or restructure)
- [ ] 8. Report
```

### 1. Survey

- Find the documentation toolchain and its conventions: the folder (`docs/`, `doc/`, `website/`), the generator
  (MkDocs, Sphinx, Docusaurus, DocFX, VitePress, Hugo, mdBook, rustdoc, Javadoc and the like), its navigation file,
  front matter, admonition syntax and link style. Match them; never introduce a second syntax.
- Read two or three existing pages for voice, heading case, list style and how they mark code and UI.
- Read the code the page describes: the commands, options, configuration keys, defaults, error messages and exit
  codes come from the source, never from memory or from older docs.
- Establish the reader and their goal. Ask when neither the request nor the project settles it.

### 2. Classify

Every page serves one need. Sort it with the two questions of the [Diataxis compass](https://diataxis.fr/compass/):
does it inform action or cognition, and does it serve acquiring a skill or applying one?

| Informs   | Serves      | Type          | The reader wants          |
|-----------|-------------|---------------|---------------------------|
| action    | acquisition | Tutorial      | to learn by doing         |
| action    | application | How-to guide  | to get a task done        |
| cognition | application | Reference     | to look up a fact         |
| cognition | acquisition | Explanation   | to understand why         |

A README and a landing page are the exception: they route the reader, so they hold a short overview, a quick start
and links to the pages of each type. When a page mixes types, as a long usage page often does, propose the split
instead of polishing the mix. Read [page-types.md](page-types.md) for the shape of each type.

### 3. Outline

For a new page or a restructure, present the title, the type, the reader and the headings, each with one line on its
content, and wait for approval before writing. A revision that keeps the structure skips this step.

### 4. Write

Follow [style.md](style.md). Two rules matter most:

- **Revise conservatively.** Keep the structure, the voice and every correct sentence. Change what is wrong, unclear,
  outdated or redundant, and say why in the report. Reorganizing a page is a restructure and goes through step 3.
- **One fact, one home.** Link to the page that owns a fact instead of restating it, so a change has one place to go.

### 5. Verify

Incorrect documentation is worse than missing documentation. Before finishing:

- Run every command and code sample that is safe to run, or trace it to the source when it is not. Copy output from a
  real run, never invent it.
- Check every name, option, default, path and version against the code and the project files.
- Check that every link and anchor resolves.
- List what could not be verified in the report, never present it as checked.

### 6. Lint

Run the documentation linters the project already configures, such as Vale, markdownlint, a link checker or the
generator's own strict build, and fix what they report on the lines you touched. Never install a linter or add its
configuration unasked.

### 7. Reader test

For a new page or a restructure, test it on a reader who knows nothing of this session:

1. Write three to five questions the target reader would bring to the page, such as "How do I install it?" or "What
   does `--force` do when the file exists?".
2. Start one subagent with only the page text and the questions, and ask it to answer each from the page alone and to
   name what it had to guess.
3. Fix every gap the answers expose, and repeat once when the fixes were substantial.

### 8. Report

Reply with the files changed, the page type, a short list of the substantive changes with their reasons, what was
verified and how, what could not be verified, and any split or follow-up the page needs.
