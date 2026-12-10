---
name: changelog
description: Records end-user relevant changes of a project in the CHANGELOG.md at its repository root, following Keep
  a Changelog, marking breaking changes and checking the planned version against them.
when_to_use: Only in a repository with a CHANGELOG.md at its root. Use whenever a change adds, changes, deprecates,
  removes or fixes something a user of the released project notices - a command, tool or public API, its name,
  options, parameters, output or exit codes, configuration, installation or logging behavior, or a security fix - and
  especially for breaking changes. Also use when asked to update the changelog or cut a release.
context: fork
model: sonnet
effort: medium
---

# Changelog

`CHANGELOG.md` at the repository root follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and
describes the project as its users experience it. The repository's `CLAUDE.md` may refine the rules below, for example
with the surface its users see or the file that declares the version; its rules take precedence.

## Task

This skill runs as a subagent without the conversation history, so take the changes from the repository:

1. Check that the repository root holds a `CHANGELOG.md`, in any letter case. If it does not, stop and return that the
   project keeps no changelog; never create one.
2. Read the repository's `CLAUDE.md`, if there is one, for rules that refine this skill.
3. Read the introduction and the entries of `CHANGELOG.md`, and run `git tag --list`, to learn the release tag scheme,
   such as `v<version>` or `Release/<version>`, and how entries are written.
4. Run `git status --short`, `git diff HEAD` and, for untracked files, read them, to see what changed since the last
   commit; compare it with what `CHANGELOG.md` already records.
5. Record every end-user relevant change that is missing, following the sections below.
6. Return a short summary of the entries you added and their section, the version check alert, and any change to the
   project version; return that nothing was recorded if no change qualifies.

## What belongs in it

Record a change only if someone who installs and uses the released project notices it:

- commands, tools or public APIs added, renamed or removed, and changes to their options, parameters, output, results
  or exit codes
- configuration keys, installation, startup and logging behavior
- bug and security fixes that affect a user

Leave out build scripts such as a `Makefile` or MSBuild targets, CI changes, refactorings, tests and other developer
tooling. Mark a breaking change by starting its entry with `**Breaking:**`; until 1.0.0 ships, it still goes into a
minor or patch release.

## Where the entry goes

1. Read the first version section below the introduction.
2. If it is `## [Unreleased]`, add the entry there.
3. If it is `## [<version>] - <date>`, check for its release tag, for example `git tag --list Release/<version>`.
   - No tag: the version is still in progress, so add the entry to that section.
   - Tag exists: the version is released. Insert a new `## [Unreleased]` section above it, add the entry there, and
     add `[unreleased]` to the link references at the end, comparing the default branch with the newest tag in the
     same form as the existing links.

Never change the sections of a tagged version.

## How to write an entry

- File it under the matching heading - `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` or `Security` - and
  create the heading in Keep a Changelog order if it is missing. Do not add empty headings.
- Until the first release tag exists, `[Unreleased]` describes the initial feature set and holds only `Added`.
  A change to a feature that was never released updates or drops its `Added` entry instead of adding a `Changed` or
  `Fixed` entry, because no user has seen the earlier behavior.
- Keep one entry per command, tool or area. Options, parameters, exit codes, output formats and other details belong
  in the user documentation, not in the changelog.
- Start with the affected command, tool or setting in backticks, then state what changed for the user in one
  sentence, as the existing entries do; no trailing period.
- Use ASCII only and wrap lines at 120 characters, continuation lines indented by two spaces.
- Mention the entry in the reply, so the developer sees which section received it.

## Check the planned version

When the entry went into a version section rather than `[Unreleased]`, compare that version with the newest tagged
release (the highest version among the release tags) and with every entry the section now holds:

| Entries in the section            | Before 1.0.0 | From 1.0.0 |
|-----------------------------------|--------------|------------|
| `**Breaking:**` or `Removed`      | minor        | major      |
| `Added`, `Changed` or `Deprecated`| minor        | minor      |
| only `Fixed` or `Security`        | patch        | patch      |

The required bump is the highest one any entry calls for. Report the result in the reply as a warning alert, whether
the version matches or not, so it stands out:

```markdown
> [!WARNING]
> `0.2.0` is planned, and the section holds a breaking change since `Release/0.1.0`, which needs a minor bump: the
> planned version fits.
```

If it does not fit, name the version that would, for example `0.3.0` instead of `0.2.1`, and leave the decision to the
developer; do not rename the section yourself.

## Keep the project version in step

After the changelog is updated, compare the version of its first section with the version the project declares, for
example `<VersionPrefix>` in a project file or in `Directory.Build.props`. If the section names a newer version, set
the declared version to it, so local builds already carry the planned version; a suffix such as `<VersionSuffix>`
stays as it is. Leave the version alone when the first section is `[Unreleased]` or names the same or an older
version, or when the project derives its version from the tags, as MinVer does. Mention any change in the reply. A
build that versions from the release tag still takes the release version from there.
