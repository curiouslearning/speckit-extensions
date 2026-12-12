---
description: "Check that every user story cites a PRD requirement ID and that the master spec sections the feature touches may be changed. Once clarify is done, update docs/specs/ on the feature branch. Runs automatically after /speckit-specify and /speckit-clarify."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). `--check-only` stops after step 4 and writes nothing to `docs/specs/`.

## Rules this command enforces

- `docs/specs/` (`PRD.md`, `DEVSPEC.md`, `UISPEC.md`, `TESTSPEC.md`) is the source of truth for product behaviour. The feature's `spec.md` is a proposed change to it.
- **Nothing is written to `docs/specs/` while the feature spec is in flux.** The spec has settled when `/speckit-clarify` is done and no open question blocks a story.
- What a feature may do to a section of a master spec:

  | The section | What you do |
  | --- | --- |
  | Is new, or exists but is still empty | Write it |
  | Has `Approved` content | **Ask the developer** whether it needs updating. Change it only on a yes |
  | Is `Baseline` or `Not baselined` | **Stop.** Name the section. It must be approved first |

## Outline

### 1. Locate the feature

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repository root and parse `FEATURE_DIR` and `FEATURE_SPEC`. If `spec.md` doesn't exist, say so and stop.

### 2. Check requirement IDs

Read the `## Traceability` section of `spec.md` and every `### User Story` section.

- Every story must cite at least one PRD requirement ID that exists in `docs/specs/PRD.md`, or propose a new requirement.
- If a story cites nothing, work out the requirement it serves from the PRD and fill the Traceability table. If none fits, record a proposed new requirement there, in the PRD's wording style. Do not assign its R-ID yet.
- Report any cited R-ID that the PRD does not contain.

### 3. Check the sections the feature touches

Read the "Master spec sections this feature touches" table in `spec.md`. Compare it with what the stories actually change, and add any missing row. For each row, read the section's `**Section status:**` line in the master spec and fill the status column.

- If any section is `Baseline` or `Not baselined`: **fail.** List those sections and say that the repository owner must review and approve them first (a pull request that sets the section's status to `Approved`). Stop here.

### 4. Decide whether the spec has settled

The spec has settled when `/speckit-clarify` has run for this feature (spec.md has a `## Clarifications` section, or the user says clarify is done) **and** spec.md has no `[NEEDS CLARIFICATION]` marker left.

- If it has **not** settled (this is the `after_specify` run, or questions remain): report the results of steps 2 and 3, say that `docs/specs/` will be updated after clarify, and stop. Write nothing to `docs/specs/`.
- If `--check-only` was given: stop here.

### 5. Update `docs/specs/` on the feature branch

Confirm the current branch is the feature branch, not a protected branch. Then, for each row of the table:

1. **New or empty section**: write it. For the PRD, assign each proposed requirement the next free R-ID, add it, and replace the proposal in spec.md's Traceability table with the new R-ID. For UISPEC, write the screens, states and wording the feature intends. For DEVSPEC, write the intended behaviour, and copy each settled product decision into "Resolved Decisions" with the date, the reason and the author.
2. **`Approved` section**: show the developer the section's current text and the change the feature needs, and ask: "Does this section need updating?" Change it only on a yes. On a no, record in spec.md's table that the section stays as it is, and check that the feature still fits the approved text. If it doesn't, stop and say so.
3. Give each section you wrote or changed `**Section status:** Approved`. The pull request review is the approval.
4. Write intended behaviour only. What was actually built, the TESTSPEC rows and the pass count are written later by `/cl-sdad:sync`, after review.
5. For every master spec you changed: bump the `**Status:**` version, set `**Last updated:**`, and append one change-log line: `- YYYY-MM-DD — <author> — <one-sentence description> (specs/<###-feature>)`.

Commit the result as `docs(<feature>): update master specs for <feature>`.

### 6. Report

List, per master spec: sections written, sections changed with the developer's yes, sections left as they are, and new R-IDs assigned. If nothing in `docs/specs/` needed to change, say so.
