---
description: "Check that every acceptance criterion and PRD requirement ID in the feature has a task that carries its test, and draft the TESTSPEC rows that sync will add. Runs automatically after /speckit-tasks."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Rules this command enforces

- Every acceptance criterion maps to at least one automated test (constitution Principle IV).
- **Every task carries its test.** There are no separate "write the test" tasks. A task names its test file and what it covers (`Test:` and `Covers:`), and commits test and code together.
- TESTSPEC records which tests exist and which R-IDs they cover. It is updated by `/cl-sdad:sync` after review, not here.

## Outline

### 1. Locate the feature

Run `.specify/scripts/bash/check-prerequisites.sh --json --paths-only` from the repository root and parse `FEATURE_DIR`, `FEATURE_SPEC` and `TASKS`. If `tasks.md` doesn't exist, say so and stop.

### 2. Build the coverage map

List every acceptance criterion in `spec.md` (story and scenario number, such as `US1-AC2`) and every R-ID the feature cites. For each, find the tasks in `tasks.md` whose `Covers:` names it.

### 3. Fix `tasks.md`

- A criterion or R-ID with **no** task that carries its test: add `Test:` and `Covers:` to the task that implements it. If no task implements it, report it as a gap in the tasks; do not invent a task silently. Ask the user, or tell them to re-run `/speckit-tasks`.
- A separate test-only task that sits before its implementation task: merge it into the implementation task, keeping the lower task ID's position, so that one task writes the test, sees it fail and implements.
- A behaviour-changing task with no `Test:` line: add one. Tasks that change no behaviour say `Test: none (no behaviour)`.
- Check the final phase ends with "Update `CHANGELOG.md`" and "Run the gate command", and holds no "sync docs/specs" task. Spec sync is not a task.

Show the diff of `tasks.md`.

### 4. Draft the TESTSPEC rows

Write `FEATURE_DIR/testspec-rows.md`: the rows `/cl-sdad:sync` will add to `docs/specs/TESTSPEC.md` once the tests exist.

```markdown
# TESTSPEC rows for <###-feature> (draft)

| Test file | Test group | Covers (R-IDs, criteria) | Kind | Task |
| --- | --- | --- | --- | --- |
| path/to/test_file | <group name> | R-07, US1-AC2 | automated | T012 |
```

`Kind` is `automated`, `not automated`, or `by hand on a device`. Do not write to `docs/specs/TESTSPEC.md`.

### 5. Report

Print the coverage map with any gaps, the changes made to `tasks.md`, and the path of the draft rows.
