# Style

Defaults drawn from the [Google developer documentation style guide](https://developers.google.com/style/highlights),
the [Microsoft Writing Style Guide](https://learn.microsoft.com/style-guide/top-10-tips-style-voice) and the
[Write the Docs principles](https://www.writethedocs.org/guide/writing/docs-principles/). The project's conventions
override any of them.

## Contents

- Voice and sentences
- Words
- Structure
- Code and commands
- Links, images and accessibility
- Keeping it current
- Self-check

## Voice and sentences

- Address the reader as "you". Write steps in the imperative: "Run `make test`", not "You should run".
- Use active voice and the present tense, so the reader sees who does what and when.
- Lead with the point. Put the reader's goal or the key term first in a sentence, a paragraph and a page.
- Put a condition before the instruction it guards: "If the build fails, delete `obj/`", not the reverse.
- One idea per sentence, short sentences, short paragraphs. Split a sentence that strings clauses together.
- State facts plainly. Drop hedges ("basically", "should probably") and filler ("in order to", "note that").

## Words

- Pick one term per concept and keep it across the whole documentation. Define a term at first use, or link it.
- Use the names the product uses, spelled and cased as the code spells them.
- Avoid "simply", "just", "easy" and "obviously": they say nothing, and they shame the reader who struggles.
- Avoid idioms, cultural references and humor that a non-native reader or a translation tool would miss.
- Spell out an abbreviation at first use unless every reader knows it.
- Avoid relative time ("new", "currently", "soon", "recently"); it goes stale unnoticed. Name the version instead.
- Do not pre-announce ("This section explains..."); explain.

## Structure

- Headings in sentence case unless the project uses title case. A heading names the task or the subject; no period.
- Keep heading levels sequential, one H1 per page, and headings short enough to scan in a table of contents.
- Numbered lists for sequences, bulleted lists for sets, tables for items that share fields (options, settings,
  error codes). Lists of three or more items take parallel grammar.
- Admonitions (note, tip, warning) are for what the reader must not miss. Use them rarely, or they stop working.
- Prefer a short page that links over a long page that scrolls. Give every section an anchor that can be linked.

## Code and commands

- Put code, commands, file names, paths, options, keys and values in code font. Put UI labels in bold.
- Tag every code block with its language, and keep commands copy-pasteable: no prompt characters (`$`, `>`) inside a
  block that the reader copies, unless the project's convention shows them.
- Show the command and its output in separate blocks, or mark the output clearly.
- Write placeholders as `<name>` and say what to put there. Prefer a realistic example value over a placeholder.
- Make samples complete enough to run, and minimal enough to show one thing.
- When the platform matters, give each platform's command, labeled.

## Links, images and accessibility

- Write descriptive link text that makes sense out of context: "see the configuration reference", not "click here".
- Link to the source of a claim about a third-party tool, preferably its official documentation.
- Give every image alt text that conveys its content. Never put text that the reader must copy in an image.
- Prefer vector or text diagrams (Mermaid, PlantUML) that the project can update over screenshots.
- Use unambiguous dates, such as 2026-01-31, and state units.

## Keeping it current

- Store documentation next to the code it describes, and change both in the same commit.
- Date measurements, benchmarks and support statements, and name the version they apply to.
- When behavior changes, search the documentation for every mention of the old behavior, not just the page at hand.
- Delete documentation for removed features; do not leave it with a "deprecated" note forever.

## Self-check

Before step 5 of the workflow, read the page as its reader and confirm:

- [ ] The page has one type, and its title says what the reader gets.
- [ ] The first paragraph tells the reader whether they are on the right page.
- [ ] Every step is an action, in order, with its condition first.
- [ ] Every term is used consistently and matches the product.
- [ ] Every code block is tagged, copyable and minimal.
- [ ] No sentence restates a fact that another page owns.
- [ ] Nothing is phrased relative to today.
