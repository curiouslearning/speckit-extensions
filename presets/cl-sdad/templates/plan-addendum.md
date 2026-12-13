
## Master spec impact *(mandatory, Curious Learning)*

<!--
  One row per section of docs/specs/ that this feature adds, changes or removes.
  /cl-sdad:sync works from this table after review passes, and its gate is that every row is done or
  explained. A plan that adds behaviour no row covers is incomplete.
  No row may name a section whose status is `Baseline` or `Not baselined`.
-->

| Spec | Section | Add / Change / Remove | Why | Section status today |
| --- | --- | --- | --- | --- |
| [PRD / DEVSPEC / UISPEC / TESTSPEC] | [§ number and title] | [Add / Change / Remove] | [One line] | [none / Approved] |

## Artifact lifecycle *(mandatory, Curious Learning)*

| Artifact | Written by | When | Lives in |
| --- | --- | --- | --- |
| `spec.md`, `plan.md`, `tasks.md` | Spec Kit | Steps 1 to 5 | `specs/<###-feature>/`, committed as `docs(<feature>): ...` before the first task commit |
| `handoff.md` | `/speckit-cl-omc-prepare` | Step 5 | `specs/<###-feature>/` |
| Master spec updates: requirements and intended behaviour | `cl-sdad` trace hook | After clarify (step 2) | `docs/specs/`, on the feature branch |
| Code and tests, one commit per task | OMC, through `/cl-omc:implement` | Step 6 | The source tree |
| Master spec updates: as built, TESTSPEC rows, change-log lines | `/cl-sdad:sync` | Step 8, once, after review passes | `docs/specs/` |

## Personal data touched *(mandatory, constitution Principle VI)*

<!-- Write "None" when the feature reads, stores or sends no personal data. -->

| Data | Whose | Purpose | Retention | Where it is stored or sent |
| --- | --- | --- | --- | --- |
| [field or category] | [child / parent / staff] | [the purpose the spec names] | [how long, and how it is deleted] | [store, service or third party] |

## Full regression suite *(mandatory, Curious Learning)*

During task and feature work, only the tests related to the change run. The full end-to-end suite runs
before a major change merges, or when the developer asks. A change with no code or infrastructure change runs no code tests; documentation checks still run.

A change is **major** when it crosses a kind limit or a size limit.

- **Kind limits (hard: the full suite must pass before merge).** Tick each that applies:
  - [ ] A new or changed requirement (R-ID)
  - [ ] A database or schema migration
  - [ ] A new dependency
  - [ ] Personal data, sign-in or permissions
  - [ ] A public API, or anything another repository depends on
- **Size limits (soft: the full suite runs by default; the developer can skip it with a one-line reason in
  the PR description).** More than 5 source files, 150 changed lines, 1 spec section, or 1 module or
  package. Tests, lockfiles, generated files and pure renames don't count.

**Full suite before merge:** [Required (kind limit) / By default (size limit) / Not needed]
