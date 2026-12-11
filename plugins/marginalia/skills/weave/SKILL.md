---
name: weave
description: Link notes of a marginalia vault where the connection gives new insight, and normalize and extend
  their topic tags, within the current repository's folder or across every repository folder of its vault.
when_to_use: When asked to link, connect or cross-reference the vault notes, to find relations between them, or
  to clean up, unify or add topic tags.
argument-hint: "[project|vault]"
disable-model-invocation: true
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash(git rev-parse:*)
  - Bash(marginalia-sync push *)
model: opus
effort: high
---

# Weave the vault

Read `${CLAUDE_SKILL_DIR}/../../references/layout.md` first, then resolve the vault folder as it describes. When
the vault itself is missing, stop and ask the user to run `/marginalia:init`.

| Argument            | Scope                                                         |
|---------------------|---------------------------------------------------------------|
| `project` (default) | The current repository's folder, `projects/<repo>/`           |
| `vault`             | Every folder under `projects/` of the current repository's vault |

Never link into another vault. Obsidian cannot resolve such a link, and the vaults sync to different hosts.

Few changes that each carry weight are the goal. A run that proposes nothing is a valid result; say so, and
never lower the bar to have something to show.

## 1. Survey

- Read `tags.md` at the vault root when it exists: the canonical topic tags, their aliases, and what the user
  declined. Never propose a declined link or tag again.
- Read every file of the current repository's folder.
- In `vault` scope, start one `Explore` subagent per other repository folder, in parallel. Each returns, for every
  file: its path, H1, `##` headings, tag line, and the five to ten terms that carry its subject, such as APIs,
  tools, error names, decisions and measured quantities. Read a file in full only once it is a candidate.
- Collect the wikilinks that exist, so that pairs already linked in either direction are skipped.

## 2. Find links

A link is worth proposing only when it tells the reader something that neither document says on its own:

- the same root cause, limitation or workaround appears in both;
- a decision or finding in one constrains, refines or contradicts the other;
- a measurement in one confirms or refutes a claim in the other;
- a plan or idea would resolve an open task, or a task carries out an idea.

Sharing a topic, a technology or a repository is not enough. Find candidates by searching the vault for the
distinctive terms of the survey, then read both passages before proposing. Write the reason as one sentence
that names the shared fact, as in "same case-sensitive path lookup that breaks on Linux runners". When the
sentence cannot be written, drop the candidate.

Propose at most ten links per run, the strongest first. Link in both directions only when the reason holds from
both sides.

**Placement.** Put the link inline when a sentence of the source makes the claim that the target supports,
refines or contradicts: turn the matching words into the link, or add a short clause such as "(see
[[projects/gelyn/notes/relative-link-case|relative link case]])", and keep the sentence's wording otherwise.
Everywhere else, add the link to a `## Related` section at the end of the source:

```markdown
---
## Related

- [[projects/gelyn/notes/relative-link-case|Relative link case]]: same case-sensitive path lookup that breaks on Linux runners
```

Index files and `#task` lines get no links from this skill; link the dedicated file instead.

## 3. Tend the tags

**Normalize.** Find topic tags that name the same thing, such as `#net` and `#dotnet` or `#cpp` and
`#cplusplus`, in tag lines and body text outside code blocks. The canonical form is the one `tags.md` names;
for a new pair, the form used most, and on a tie the spelling the ecosystem itself uses. Structural tags
(`#project/<repo>` and the folder tag) and `#task` are never renamed.

**Add.** Propose a new topic tag only when it groups at least three documents and in `vault` scope spans at
least two repositories, and only when it names something the user would filter by. A document carries at most
three topic tags; prefer the tags that exist over new ones. Nest a tag with `/` only once a group has three
members. Follow the Tags section of the layout for the form.

## 4. Propose

Present two tables, and wait for the user to confirm, select or reject entries:

| # | Source | Target | Placement | Reason |
|---|--------|--------|-----------|--------|

| # | Change | Tag | Files |
|---|--------|-----|-------|

`Change` is `rename <alias>`, `add` or `nest under <group>`.

## 5. Apply

- Write the confirmed changes in the file format of the layout. A new `## Related` section gets its `---` rule
  and its entry in the table of contents; a new topic tag goes at the end of the tag line.
- Update `tags.md`, creating it on first use:

  ```markdown
  # Tags

  ## Canonical

  | Tag       | Aliases       | Meaning                                  |
  |-----------|---------------|------------------------------------------|
  | `dotnet`  | `net`, `.net` | .NET runtime, SDK and libraries          |

  ---
  ## Declined

  - [[projects/a/notes/x]] to [[projects/b/notes/y]]: <reason given> (yyyy-MM-dd)
  - `#tag`: <reason given> (yyyy-MM-dd)
  ```

  Write tags in the registry in backticks and without `#`, so the registry itself never shows up under a tag.
  Record every rejected entry under Declined.
- Check that every new link resolves to a file and, with a heading part, to a heading.
- Sync with `marginalia-sync push "<repo>: weave"` in `project` scope, or
  `marginalia-sync push --vault "<category>: weave"` in `vault` scope. Run it in exactly this form, which
  `allowed-tools` pre-approves.

Reply with the number of links and tag changes written, the files touched, and the sync result.
