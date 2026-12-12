---
description: "Make tasks.md safe to hand to parallel agents: remove [P] where tasks share files or state, add real dependencies, and write specs/<feature>/handoff.md with the execution contract. Run after /speckit-analyze is clean, before implementation."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty).

## Purpose

Spec Kit marks tasks `[P]` when they touch "different files", but it judges that without knowing the codebase. Parallel agents that share a file, a lockfile, a migration or generated output corrupt each other's work. This command checks `tasks.md` against the real repository and writes the handoff file the implementer builds from.

The handoff file is agent-neutral: OMC reads it through `/cl-omc:implement`, and any other implementer can use it too.

This command changes `tasks.md` and writes `handoff.md`. It never changes `spec.md`, `plan.md`, `docs/specs/` or code, and it never commits.

## Outline

### 1. Locate the feature and check it is ready

Run `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks` from the repository root and parse `FEATURE_DIR` and the available documents. Read `tasks.md`, `plan.md`, `spec.md` and the repository tree (`git ls-files`).

Stop if `/speckit-analyze` has not run or left a CRITICAL finding open. Say which.

### 2. Work out what each task touches

For every task, list the files it will create or change. Use the path on the task line, the plan's project structure, and the codebase: a task that adds a route also touches the router's registration file; a task that adds a dependency touches the manifest and the lockfile; a task that adds a table touches the migrations folder and any generated types.

### 3. Remove unsafe `[P]` markers

Remove `[P]` from a task when it shares any of these with another `[P]` task in the same phase:

- A file, including one it only appends to (an index, a barrel file, a route table, a translation file).
- Shared configuration, the dependency manifest or a lockfile.
- A migration sequence, a schema, or generated files.
- Shared mutable state: a fixture, a seed, a port, a database, an environment file.

When two tasks conflict, keep `[P]` on neither. Never leave two parallel tasks on one file.

### 4. Add real dependencies

Where a task needs another task's output (a type, a table, a function, a fixture), end its line with `(depends on T###)`. Add it only for a real dependency, not for plain ID order. Spec Kit's template shows this suffix but doesn't require it; here it is a hard rule for the implementer.

### 5. Check the Curious Learning task rules

- Every behaviour-changing task has `Test:` and `Covers:`. There are no separate test-only tasks.
- The final phase ends with "Update `CHANGELOG.md`" and "Run the gate command", and has no spec-sync task.

Report anything that fails. `/speckit-cl-sdad-test-map` fixes these.

### 6. Write `FEATURE_DIR/handoff.md`

Compute the SHA-256 of the final `tasks.md` (`sha256sum` or `shasum -a 256`) and record it, so the implementer can tell whether `tasks.md` changed after the handoff was written. File times are not reliable across git checkouts.

Read the gate command and the dev deploy command from `.specify/memory/constitution.md`.

```markdown
# Handoff: <###-feature>

- **Feature folder:** specs/<###-feature>/
- **Branch:** <###-feature>
- **Spec, plan, tasks:** spec.md · plan.md · tasks.md
- **tasks.md sha256:** <hash>
- **Written:** YYYY-MM-DD
- **Gate command:** <from the constitution>. It takes a test selection. Never run the end-to-end suite.
- **Master specs:** docs/specs/ (read-only during the build)

## Execution contract

1. Before each task, re-read the sections of `docs/specs/` and the constitution that the task touches. If
   code and spec disagree, or the spec does not settle a product decision, **stop and report**. Never edit
   `docs/specs/`, `spec.md` or `plan.md` during the build, and never re-plan.
2. Phases run in order: Setup → Foundational → user stories by priority → Polish. The next phase starts only
   when the previous one is done and green.
3. Only `[P]` tasks run at the same time, and only with `[P]` tasks in the same phase. Never two tasks on one
   file. `(depends on T###)` is a hard rule.
4. Within a task: write the test and see it fail, then implement. The task report records the failing run.
   One commit per task, holding its code, its test and its `[X]` mark, in the constitution's commit format.
   The gate's static checks and the task's own tests are green at every commit. Never run the full
   end-to-end suite.
5. A defect found after a task is committed becomes a new task with the next free ID that names the task it
   fixes.
6. Do not push, merge, open a pull request or deploy. Stop when every task is ticked, and report.

## Tasks

| Task | Phase | Files | Parallel group | Depends on | Test | Covers |
| --- | --- | --- | --- | --- | --- | --- |
| T001 | Setup | path/a, path/b | none | none | none (no behaviour) | none |
| T012 | US1 | src/x.ts, tests/x.test.ts | US1-A | T005 | tests/x.test.ts | US1-AC2, R-07 |

Tasks in the same parallel group may run together. `none` means the task runs alone.
```

### 7. Show the diff and stop

Show `git diff -- FEATURE_DIR/tasks.md` and a summary: how many `[P]` markers were removed and why, which dependencies were added, the parallel groups, and whether the tasks have any parallel groups at all (the implementer uses that to choose between a team of agents and a single executor).

Then stop. A person or the orchestrator commits `tasks.md` and `handoff.md` with the other spec artifacts as `docs(<feature>): ...`.
