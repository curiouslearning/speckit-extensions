# Issue Links: a Spec Kit extension

Links user stories to GitHub issues in both directions, using one convention, and turns unbuilt stories into GitHub issues that another developer can pick up.

Spec Kit already turns tasks into issues, one issue per task. This extension works per **user story**, the unit Spec Kit plans to be built and shipped on its own. It also records which issues a story relates to, whether the story came *from* an issue or an issue was made *from* the story.

## What it adds

| Command | What it does |
|---|---|
| `/speckit-issuelinks-claim` | Claims GitHub issues for the developer running the agent before any work starts. An unassigned issue is assigned to them (`@me`). An issue assigned to someone else is never taken without asking: the agent says who has it, and takes it over only if the developer confirms; otherwise the issue is left out. **Runs automatically** before `/speckit-specify`. Run it by hand to pick up an issue, e.g. `/speckit-issuelinks-claim #31`. |
| `/speckit-issuelinks-record` | Finds the GitHub issues a feature was specified from, works out which user story each belongs to, and writes an `**Issues**` line for each story in spec.md and tasks.md. **Runs automatically** after `/speckit-specify` and `/speckit-tasks`. Run it by hand to add or fix links, e.g. `/speckit-issuelinks-record US2=#31`. Claims each issue it newly links, by the same rules as `claim`. Makes no other change on GitHub. |
| `/speckit-issuelinks-storiestoissues` | For each user story that isn't built yet and has no linked issue, creates one GitHub issue with everything needed to start: goal, acceptance criteria, how to verify, the exact task checklist with file paths, dependencies, design-doc links and steps for picking it up. Then records the new issue with the same `**Issues**` line. Handing off a story clears the assignees of its linked open issues, so anyone can pick them up. It always shows a preview and asks before creating or unassigning anything. Options: `--dry-run`, `--update`, story IDs such as `US2`. |

Hooks registered in `.specify/extensions.yml`: `before_specify` runs `speckit.issuelinks.claim`; `after_specify` and `after_tasks` run `speckit.issuelinks.record`.

### The link convention

Each story records its issues on one line. In **spec.md**, the line goes directly under the story heading; spec.md is the source of truth. In **tasks.md**, it goes under the story phase's `**Goal**:` line, mirroring spec.md.

```markdown
### User Story 1 - See which version of the Hub is running (Priority: P1)

**Issues**: #22
```

- Several issues: `**Issues**: #22, #31`. An issue in another repository: `owner/repo#N`.
- An issue split into several stories appears on each of them.
- Issues that belong to no single story go on an `**Issues**` line under spec.md's `**Input**:` line.
- A story with an `**Issues**` line is never given a second, generated issue.
- References are added and never removed automatically.

### Who an issue is assigned to

- An issue is worked on only by the developer it's assigned to. An agent never takes an issue assigned to someone else unless its developer confirms; it then replaces the assignees with its developer.
- An issue handed off to GitHub is assigned to no one.

## Requirements

- Spec Kit (`specify` CLI) **0.12.17 or later**, in a project set up with `specify init` and the Claude integration.
- `git`, with an `origin` remote on GitHub (SSH host aliases such as `github.com-work` are fine).
- The GitHub CLI `gh`, signed in (`gh auth login`) with access to the repository's issues.

## Install

From the root of your Spec Kit project, install it from the Curious Learning catalog or from its release.

**From the catalog.** Add the `curiouslearning` catalog to the project's `.specify/extension-catalogs.yml`, as the
[speckit-extensions README](https://github.com/curiouslearning/speckit-extensions#use-the-catalog) shows, then:

```bash
specify extension add issuelinks
```

**From the release, without the catalog:**

```bash
specify extension add issuelinks --from https://github.com/curiouslearning/speckit-extensions/releases/download/issuelinks-v1.1.0/issuelinks.zip
```

Check it:

```bash
specify extension list                    # shows "issuelinks"
grep -A3 after_specify .specify/extensions.yml
ls .claude/skills | grep issuelinks       # the three commands
```

After installing, `specify` prints "Configuration may be required". You can ignore it: this extension has no settings.

To update to a newer version, run the same `add` command with `--force`. To remove it, run `specify extension remove issuelinks`.

### Projects with features specified before installing

Run `/speckit-issuelinks-record` once on each existing feature branch to record its issue links. If a story already has an issue made by hand, pin it, e.g. `/speckit-issuelinks-record US1=#22`.

## Typical use

1. `/speckit-specify Spec out GitHub issues #22 and #23`. The first hook assigns both issues to you, asking first if someone else has either one. The second records `#22` and `#23` on the stories they belong to.
2. `/speckit-plan`, then `/speckit-tasks`. The hook copies the links into tasks.md.
3. Build what you can. To hand off the rest: commit and push the `specs/` directory (so the issue links work), then run `/speckit-issuelinks-storiestoissues --dry-run`, check the preview, and run it without `--dry-run`. The handed-off stories' issues are left assigned to no one.
4. Whoever picks up an issue runs `/speckit-issuelinks-claim #N`, or follows the issue's **Picking this up** section, then ticks off tasks in both tasks.md and the issue.

## Maintaining this extension

This directory, `extensions/issuelinks/` in
[curiouslearning/speckit-extensions](https://github.com/curiouslearning/speckit-extensions), is the source. Don't edit
the installed copies under `.claude/skills/speckit-issuelinks-*` or `.specify/extensions/issuelinks/` in a project,
because reinstalling overwrites them. To make a change:

1. Edit `commands/*.md` (or `extension.yml` for commands and hooks).
2. Bump `version` in `extension.yml`, add a changelog entry below, and update the version and `download_url` of the
   `issuelinks` entry in the repo's `catalog.json`.
3. Try it in a Spec Kit project with
   `specify extension add --dev /path/to/speckit-extensions/extensions/issuelinks --force`.
4. Open a pull request. Once it's merged, push the tag `issuelinks-v<version>` to release it, and tell developers to
   update with `specify extension add issuelinks --force`.

## Changelog

### 1.1.0 (2026-12-03)

- New `speckit.issuelinks.claim`, run before `specify` and by hand: assigns issues to the developer running the agent before work starts, and won't take an issue assigned to someone else unless the developer confirms.
- `speckit.issuelinks.record`: claims the issues it newly links, by the same rules. An issue the developer won't take over is left unlinked.
- `speckit.issuelinks.storiestoissues`: handing off a story clears the assignees of its linked open issues. The **Picking this up** step in new issues says to check the assignees first and not take someone else's issue without confirming. Existing issues get the new wording with `--update`.

### 1.0.0 (2026-11-27)

- `speckit.issuelinks.record`: issue-to-story links in spec.md and tasks.md. Runs after `specify` and `tasks`.
- `speckit.issuelinks.storiestoissues`: one issue per unbuilt user story, recorded with the same link convention. Skips stories that are done or already linked, and never edits issues that people wrote.
