
## Curious Learning task rules *(mandatory; these override anything above that disagrees)*

These rules are read by the implementer (OMC, through `/cl-omc:implement`) and checked by
`/speckit-cl-sdad-test-map` and `/speckit-cl-omc-prepare`.

### Every task carries its test

- Each task names its **test file** and the **acceptance criterion or R-ID** it covers, on the task line or
  the line under it: `Test: path/to/test_file` and `Covers: US1-AC2, R-07`.
- There are no separate "write the test" tasks. Inside a task the implementer writes the test, sees it
  fail, then implements. The task report records the failing run.
- One task is exactly one commit, holding the test, the code and the `[X]` mark. The gate's static checks
  and the task's own tests are green at every task commit.
- Tasks that change no behaviour (setup, configuration, documentation) say `Test: none (no behaviour)`.

### Dependencies and parallel work

- `[P]` marks a task that may run at the same time as other `[P]` tasks **in the same phase**.
- **Never two parallel tasks on one file.** That includes shared configuration, lockfiles, migrations,
  generated files and shared state. When in doubt, leave `[P]` off.
- Where order is a real dependency, not just ID order, end the task line with `(depends on T###)`. It is a
  hard rule for the implementer.
- Phases run in order: Setup → Foundational → user stories by priority → Polish. The next phase starts only
  when the previous one is done and green.
- A defect found after a task is committed becomes a **new** task with the next free ID, whose description
  names the task it fixes.

### Mandatory final phase

The last phase of every `tasks.md` ends with these tasks, in this order:

- [ ] T[NNN] Update `CHANGELOG.md` under `[Unreleased]`, linking `specs/<###-feature>/`. Test: none (no behaviour)
- [ ] T[NNN] Run the gate command and confirm it is green. Test: none (no behaviour)

**Spec sync is not a task.** `/cl-omc:implement` runs `/cl-sdad:sync` once, after review and QA pass. The
implementer never edits `docs/specs/`, `spec.md` or `plan.md` during the build.
