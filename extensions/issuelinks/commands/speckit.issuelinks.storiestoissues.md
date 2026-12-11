---
description: "Turn each not-yet-implemented user story in the current feature into one self-contained GitHub issue another developer can pick up. Skips stories that are done or already linked to an issue."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). It may contain:

- **Story IDs** (`US1`, `US2`, …): only process these stories. Default: all stories.
- `--dry-run`: build and show the preview, then stop. Create, edit or label nothing.
- `--update`: for stories that already have an **open** issue, rewrite that issue's body from the current tasks.md and spec.md (refreshes the checklist). Without it, existing issues are left alone.

## Why this exists

The core `/speckit-taskstoissues` makes one issue per task. This skill makes **one issue per user story**, because a story is the unit spec-kit designs to be built, tested and shipped on its own (each story phase ends with a Checkpoint). Each issue must give a developer who has never seen this feature everything needed to start: the goal, acceptance criteria, the task checklist with file paths, dependencies, how to test, and links to the design docs.

## Outline

### 1. Locate the feature

Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` from the repo root and parse `FEATURE_DIR` and `AVAILABLE_DOCS`. All paths must be absolute. Derive:

- `FEATURE` = the basename of `FEATURE_DIR` (e.g. `002-version-and-feedback`)
- `FEATURE_NUM` = its leading digits (e.g. `002`)

Read `tasks.md` and `spec.md`. Note which of `plan.md`, `data-model.md`, `contracts/`, `quickstart.md` and `research.md` exist. If `.specify/memory/constitution.md` exists, read it so you can name the principles that the story's tasks invoke.

### 2. Resolve the repository (safety gate)

```bash
git config --get remote.origin.url
```

The host part must contain `github.com`. SSH host aliases such as `github.com-djs` count. Extract `OWNER/REPO` from the path, without `.git`. Use `--repo OWNER/REPO` on **every** `gh` call. Do not rely on `gh` resolving the remote itself, because it can't resolve host aliases.

> [!CAUTION]
> If the remote is not on GitHub, stop. Never create, edit or label issues in any repository other than `OWNER/REPO` from the origin remote.

Run `gh auth status`. If it fails, stop and tell the user to run `gh auth login`.

### 3. Parse the stories

Split `tasks.md` into phases on its `## Phase N: …` headings.

- **Story phases**: headings of the form `## Phase N: User Story K - <Title> (Priority: Pn)`. For each, capture:
  - `US` = `US<K>`, `TITLE`, `PRIORITY`, and whether the heading carries 🎯 MVP
  - the `**Goal**:` and `**Independent Test**:` paragraphs
  - every task line (`- [ ]` or `- [x]`/`- [X]`) with its ID, `[P]` marker and description, **keeping the `###` sub-headings** (Tests / Implementation / Infrastructure …) they sit under
  - the closing `**Checkpoint**:` line
- **Foundation**: the Setup and Foundational phases combined. Every story depends on them.
- **Polish**: the final cross-cutting phase. Don't turn it into an issue; mention it in the report.

From `spec.md`, take the matching `### User Story K` section: its narrative, **Why this priority**, **Independent Test** and the full **Acceptance Scenarios** list. Also read its `**Issues**:` line, and the one under the story's `**Goal**:` in tasks.md (see the link convention in `/speckit-issuelinks-record`). Read the `## Dependencies & Execution Order` section of tasks.md for dependencies between stories, and between stories and the foundation.

Classify each story (and the foundation):

| Tasks in the phase | Status | Action |
|---|---|---|
| all checked | **done** | skip, and report it as implemented |
| some checked | **in progress** | make an issue, flagged as partly done |
| none checked | **not started** | make an issue |

Checkboxes can be stale. If a story is "not started" but `git log --oneline -- <files named in its tasks>` shows commits on this branch, call that out in the preview so the user can decide.

Only make a **Foundation** issue if the foundation is not done, because then every story issue is blocked on it.

### 4. Find existing story issues (dedupe)

**A story whose `**Issues**:` line is not empty already has its issue(s).** That's true whether the story came from those issues (recorded by `/speckit-issuelinks-record`) or a previous run of this skill created them. Don't create another. In the preview, list the linked issues with their state and assignees (`gh issue view N --repo OWNER/REPO --json state,title,assignees`), and add `no new issue: linked to #N`. With `--update`, rewrite the body only of linked issues whose body carries this skill's marker. Never edit the body of an issue a person wrote.

**Handing off clears the assignment.** A story that isn't done is being handed off to GitHub for anyone to pick up, so each of its linked **open** issues must end up assigned to no one. That includes an issue a person wrote, and an issue `/speckit-issuelinks-record` assigned to this developer when the feature was specified from it. In the preview, add `unassign <logins>` for each linked issue that has assignees. If any of them is someone other than the developer running this skill (`gh api user --jq .login`), flag it: that developer may be working on it.

For stories with no `**Issues**:` line, fall back to the marker. Each issue this skill creates carries a hidden marker on the first line of its body:

```
<!-- speckit-story: {FEATURE}/{US} -->      (Foundation: {FEATURE}/FOUNDATION)
```

List the candidates, open and closed:

```bash
gh issue list --repo OWNER/REPO --state all --label speckit-story --limit 500 \
  --json number,title,state,url,body
```

Match each story by its marker. Never match by title, because titles get edited. Then:

- **closed** issue exists → skip, and report it ("closed as #N; not reopening")
- **open** issue exists → skip, or rewrite its body if `--update` was passed
- no issue → create one

When the marker finds an issue that the story's `**Issues**:` line is missing, restore the line (step 9).

### 5. Check that the design-doc links will work

Links point at `https://github.com/OWNER/REPO/blob/{REF}/specs/{FEATURE}/…`. Choose `REF`:

1. Run `git ls-files --error-unmatch specs/{FEATURE}/spec.md` and `git ls-remote --heads origin <current branch>`. If the spec directory is committed **and** the current branch exists on origin with no unpushed commits under `specs/{FEATURE}` (`git log origin/<branch>..HEAD -- specs/{FEATURE}` is empty), use the current branch.
2. Otherwise, if `specs/{FEATURE}` exists on `origin/main`, use `main`.
3. Otherwise the links would 404. Say so in the preview, and recommend committing and pushing `specs/{FEATURE}` first. If the user goes ahead anyway, leave the links out. The issue bodies still stand on their own.

### 6. Build each issue

**Title**: `[{FEATURE_NUM}] {US}: {TITLE} ({PRIORITY})`, for example `[002] US1: See which version of the Hub is running (P1)`. Foundation: `[{FEATURE_NUM}] Foundation: setup and blocking prerequisites`.

**Labels**: `speckit-story`, `feature:{FEATURE}`, `priority:{PRIORITY}` (stories only), and `mvp` if the heading carries 🎯 MVP.

**Body**: write it to a temp file in the scratchpad and pass it with `--body-file`. Use this template, leaving out sections whose source is empty:

```markdown
<!-- speckit-story: {FEATURE}/{US} -->
> Generated from [`specs/{FEATURE}/tasks.md`]({link}) by `/speckit-issuelinks-storiestoissues`. The spec is the source of truth. If the spec and this issue disagree, the spec wins.

**Status**: Not started | In progress: {done}/{total} tasks done (see the checked boxes)
**Blocked by**: #{foundation issue} (if open) · #{other story issues this one depends on}

## Goal
{Goal paragraph from tasks.md}

## User story
{narrative from spec.md}

**Why this priority**: {from spec.md}

## Acceptance criteria
{Acceptance Scenarios from spec.md, as a numbered list, verbatim}

## How to verify (independent test)
{Independent Test from tasks.md, falling back to spec.md}

## Tasks
{the phase's tasks as a checklist, grouped under their ### sub-headings, keeping
 IDs, [P] markers, file paths and each checkbox's state}

**Done when**: {Checkpoint line}

## Design docs
- Spec: {link} · Plan: {link} · Data model: {link} · Contracts: {link} · Quickstart: {link}
- Constitution principles this story touches: {e.g. Principle I: contract first}

## Picking this up
1. Check the assignees. If someone else is assigned, the issue is theirs: don't start unless you mean to take it over. An agent tells its developer who has it, and takes it over only if the developer confirms. Otherwise assign yourself and comment that you are starting. An agent assigns its developer with `gh issue edit <this issue's number> --repo {OWNER/REPO} --add-assignee @me` (taking over: add `--remove-assignee <their login>`), or runs `/speckit-issuelinks-claim`.
2. Work on the feature branch `{branch}`, or on a branch cut from it.
3. Do the tasks in order. Write the tests first where the tasks say to. Tasks marked `[P]` can run in parallel.
4. Tick each box in **both** `tasks.md` and this issue as you finish it.
5. When the checkpoint above holds, open a PR that references this issue (`Closes #N`).
```

The task checklist **must** be copied from tasks.md, not paraphrased. File paths and IDs are what a new developer needs.

### 7. Preview and confirm

Before writing anything to GitHub, show:

- the target repository `OWNER/REPO` and the link `REF`
- a table of each story: status, and action (create, update, or skip with the reason)
- the full title and labels of each issue to be created, and the body of the first one
- any labels that don't exist yet (check with `gh label list --repo OWNER/REPO --limit 500`)
- the issues to be unassigned, and whom from
- any warnings: stale checkboxes, links that would 404, a Polish phase left out, issues assigned to another developer that would be unassigned

If `--dry-run` was passed, stop here. Otherwise ask the user to confirm before creating anything. Issues notify watchers and are public to everyone with access to the repository.

### 8. Write to GitHub

In this order:

1. Create any missing labels: `gh label create <name> --repo OWNER/REPO --color <hex> --description "<text>"`. Don't pass `--force`, so existing labels are never changed.
2. Create the **Foundation** issue first, if one is needed, so the story issues can link to it in **Blocked by**.
3. Create the story issues in priority order: `gh issue create --repo OWNER/REPO --title … --body-file … --label …`. Don't assign anyone. Leaving issues unassigned is what lets another developer pick them up.
4. With `--update`, run `gh issue edit <N> --repo OWNER/REPO --body-file …` on the open issues that matched.
5. Clear the assignees of every linked open issue of a story being handed off: `gh issue edit <N> --repo OWNER/REPO --remove-assignee <login>,<login>`. Don't touch issues of stories that are done.

If a call fails, stop, report what was already created, and don't retry blindly. Rerunning the skill is safe, because the marker prevents duplicates.

### 9. Record the links in spec.md and tasks.md

Record each created or marker-found issue **exactly** as `/speckit-issuelinks-record` records an issue a story came from. Follow the link convention in `/speckit-issuelinks-record`:

- spec.md: merge `#N` into the `**Issues**:` line directly under the story's `### User Story K - …` heading. Add the line if it's missing.
- tasks.md: merge the same reference into the `**Issues**:` line directly under the story phase's `**Goal**:` paragraph.
- Foundation issue: tasks.md only, in an `**Issues**:` line directly under the `## Phase 2: Foundational …` heading.

Merge; never remove a reference that's already there. These lines are the only changes this skill makes to spec.md and tasks.md. Don't commit them; tell the user they're there.

### 10. Report

List the created, updated, unassigned and skipped issues with their URLs and reasons. Mention the Polish phase if it still has unchecked tasks. Mention the tasks.md edit.
