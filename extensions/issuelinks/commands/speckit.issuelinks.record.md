---
description: "Record which GitHub issues each user story in the current feature relates to, as an **Issues** line in spec.md and tasks.md. Runs automatically after /speckit-specify and /speckit-tasks, and can be run by hand to fix or add links."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). It may name more issues to link (`#31`, an issue URL), or pin an issue to a story (`US2=#31`).

## The link convention

This is the **single** convention for linking stories to GitHub issues. It's the same whichever way the link was made:

- **Issue → story**: the feature was specified from one or more GitHub issues. This skill records them.
- **Story → issue**: `/speckit-issuelinks-storiestoissues` created an issue for a story. That skill records it the same way.

The link is one line, with a blank line before and after it:

```
**Issues**: #22
**Issues**: #22, #31
```

- Same-repository issues are written `#N`. Issues in another repository are written `owner/repo#N`.
- Sort the numbers in ascending order, with no duplicates.
- **In spec.md**, the line goes directly under the story's `### User Story K - …` heading. **spec.md is the source of truth.**
- **In tasks.md**, the line goes directly under the story phase's `**Goal**:` paragraph. It mirrors spec.md and is rewritten from it.
- One issue can appear on several stories (an issue split into stories), and one story can list several issues (issues merged into a story).
- Feature-wide issues that belong to no single story go on the line `**Issues**:` directly under the `**Input**:` line at the top of spec.md.
- The Foundation issue that `/speckit-issuelinks-storiestoissues` may create is recorded under the `## Phase 2: Foundational …` heading in tasks.md only.

Never delete an issue reference from a line that already exists. Merge new references into it. References are only removed when the user explicitly asks.

## Outline

### 1. Locate the feature

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repo root and parse `FEATURE_DIR`, `FEATURE_SPEC` and `TASKS`. If spec.md doesn't exist, say so and stop. tasks.md is optional.

### 2. Resolve the repository

Run `git config --get remote.origin.url`. If the host contains `github.com` (SSH aliases such as `github.com-djs` count), take `OWNER/REPO` from the path, without `.git`. Pass `--repo OWNER/REPO` on every `gh` call. If the remote isn't on GitHub, or `gh auth status` fails, you can still record references, but you can't check them: say so in the report.

The only change this skill makes on GitHub is to claim the issues it newly links for the developer (step 5). It never creates, comments on, labels or otherwise edits issues.

### 3. Collect the issues the feature came from

Gather references from:

1. `$ARGUMENTS`.
2. spec.md's `**Input**:` block, including the quoted user description and any bullet list under it (e.g. `**Issue #22, Display version number**`).
3. Anywhere else in spec.md that ties a requirement or story to an issue, such as `(Issue #22)` in a requirement group heading, or `US1 = version display (#22)` in tasks.md's format legend.
4. Existing `**Issues**:` lines in spec.md and tasks.md, so links already recorded are kept.

Recognize `#N`, `issue N`, `issue #N`, `GH-N` and `https://github.com/OWNER/REPO/issues/N`. **Ignore** task IDs (`T001`), requirement IDs (`FR-003`), success criteria (`SC-001`), and `#` used as a markdown heading or anchor.

For each reference to this repository, run `gh issue view N --repo OWNER/REPO --json number,title,body,state,url,assignees`. Drop a reference that turns out to be a pull request or doesn't exist, and report it. Keep the title and body for the next step.

### 4. Map issues to stories

Read each `### User Story K` section of spec.md. Use the strongest evidence available:

1. An explicit pin in `$ARGUMENTS` (`US2=#31`).
2. An explicit tie in the docs: the requirement group named after the issue and the story covering those requirements, or the tasks.md legend.
3. Agreement between the issue's title and body and the story's narrative and acceptance scenarios.

If an issue covers several stories, list it on each. If an issue fits no story, it's feature-wide: put it on the line under `**Input**:`. If the mapping for an issue is genuinely ambiguous (two stories fit equally well, or it might be feature-wide), ask the user, giving the issue title and the candidate stories. Don't guess.

Every issue the feature came from must end up on at least one line, unless the developer won't take it over from someone else (step 5).

### 5. Claim the newly linked issues

An issue this run adds that isn't on any `**Issues**:` line yet is one the developer is taking on. Claim each one by following the rule and steps in `/speckit-issuelinks-claim`: assign it to the developer if it's unassigned, and if someone else is assigned, ask the developer before taking it over. An issue the developer won't take over is **not linked**: leave it off every line, and say in the report that the spec still covers it and needs revising.

Don't claim issues already on a line. They were claimed when they were linked, or have since been handed off by `/speckit-issuelinks-storiestoissues`, which clears their assignees; claiming them again on a re-run would take back a handoff.

Skip this step if the remote isn't on GitHub or `gh` isn't signed in, and say so in the report.

### 6. Write the links

1. **spec.md**: for each story, add or merge the `**Issues**:` line under its heading. Add or merge the feature-wide line under `**Input**:` if there is one.
2. **tasks.md**, if it exists: for each story phase (`## Phase N: User Story K - …`), set the `**Issues**:` line under `**Goal**:` to match spec.md's line for story K, plus any references already on the tasks.md line, such as a story issue created by `/speckit-issuelinks-storiestoissues` before this convention existed. If a reference is in tasks.md but not spec.md, also add it to spec.md, so spec.md stays complete.

Change nothing else in either file. Don't commit.

### 7. Report

Print a short table of each story and its issues (number, title, state and assignee), plus feature-wide issues, issues claimed in this run, issues left unlinked because someone else has them, references dropped and why, and any mapping you asked the user about. If you're running as a hook inside another speckit command, keep it to the table and return control.
