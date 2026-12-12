---
description: "Fill or check the plan's Master spec impact table against the plan, and flag behaviour that no master spec section covers. Runs automatically after /speckit-plan."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Purpose

`plan.md` carries a **Master spec impact** table: one row per section of `docs/specs/` that the feature adds, changes or removes. `/cl-sdad:sync` works from this table after review, and the cycle's gate is that every row is done or explained. This command makes sure the table is complete and allowed.

## Outline

### 1. Locate the feature

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repository root and parse `FEATURE_DIR`, `FEATURE_SPEC` and `IMPL_PLAN`. If `plan.md` doesn't exist, say so and stop.

### 2. Build the expected table

Read `spec.md` (stories, Traceability, "Master spec sections this feature touches"), `plan.md` (technical context, data model, contracts, project structure) and the four master specs. Work out every section the plan affects:

- **PRD**: a new or changed requirement.
- **DEVSPEC**: stack or version changes, architecture, stored data (every key and its shape), start-up sequence, the feature's own section, anything outside systems depend on, error handling.
- **UISPEC**: each screen and state the feature adds or changes, on-screen wording, the visibility table.
- **TESTSPEC**: new test files and groups, hand checks on a device, the pass count.

### 3. Fill or check the table in `plan.md`

- If the table is empty or still holds the template row, fill it.
- If it has rows, compare them with step 2. Add missing rows. Report rows that nothing in the plan supports.
- Fill "Section status today" from each section's `**Section status:**` line. A section that doesn't exist yet has none.

### 4. Check what is allowed

- **Fail** if any row names a section whose status is `Baseline` or `Not baselined`. Name the sections to approve.
- **Flag** any behaviour in the plan that no row covers: the plan adds behaviour the master specs would not describe after sync. Add the row, or say why the behaviour is not product behaviour.
- Check the plan's **Full regression suite** section: tick the kind limits that apply, and set the "Full suite before merge" line. A new or changed requirement, a migration, a new dependency, personal data, sign-in or permissions, or a public API make it `Required`.
- Check the **Personal data touched** table is filled or says `None`.

### 5. Report

Print the final table, the sections that block the feature (if any), and the full-suite decision. Change only `plan.md`.
