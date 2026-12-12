---
description: "Check that the repository is up to spec before a feature starts: the four SDAD master specs, a filled constitution, and a green gate. Runs automatically before /speckit-specify and stops the feature when a required item fails."
---

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). It may be the feature description that `/speckit-specify` is about to use.

## Purpose

A feature may only start in a repository that is **up to spec**. This command runs the readiness check and reports each item as `pass`, `fail` or `not applicable`. It changes nothing.

Spec Kit's hook conditions aren't evaluated by today's command templates, so this command does all its own checking.

**If any required item fails, tell the user which ones, give the fix for each, and say plainly: do not continue with `/speckit-specify`.** In Claude Code, `/cl-scaffold:status` prints the same check with the command that fixes each failure.

## The readiness check

Work from the repository root. Check each item and record the evidence (the file and line, or the command output).

| # | Item | Required | How to check |
| --- | --- | --- | --- |
| 1 | `docs/specs/` holds `PRD.md`, `DEVSPEC.md`, `UISPEC.md` and `TESTSPEC.md` | Yes. UISPEC may say it is not applicable when the product has no UI | The files exist. Each has a `**Status:**` line with a version and a `**Last updated:**` date at the top, and a `## Change log` at the bottom |
| 2 | Every written section has a status | Yes | Each numbered section that has content carries a `**Section status:**` line: `Approved`, `Baseline` or `Not baselined`. Sections that are still empty carry none. That is allowed in DEVSPEC, UISPEC and TESTSPEC |
| 3 | PRD requirements are numbered | Yes | Requirements are `R-01`, `R-02`…, and DEVSPEC, UISPEC and TESTSPEC cite them |
| 4 | Spec Kit is set up with the CL components | Yes | `.specify/` exists. The `cl-sdad` preset and the `cl-sdad` and `cl-omc` extensions are installed (`specify preset list`, `specify extension list`, or the registries under `.specify/presets/` and `.specify/extensions/`) |
| 5 | The constitution is filled | Yes | `.specify/memory/constitution.md` has no `[PLACEHOLDER]` left and names `docs/specs/` as the source of truth |
| 6 | `CLAUDE.md` or `AGENTS.md` has the SDAD section and the CL cycle rules | Yes when the agent is Claude Code | The marked block between `<!-- CL START -->` and `<!-- CL END -->` |
| 7 | Review and security files are in place | Yes | `REVIEW.md` at the root; `.claude/claude-security-guidance.md` |
| 8 | The gate command runs green | Yes, with one exception (below) | Read the gate command from the constitution (Principle VIII) and run it without the end-to-end suite. TESTSPEC states the pass count |
| 9 | `.cl/scaffold.json` records the installed versions | No (warn) | The file exists |

Never run the full end-to-end suite here.

## The setup feature exception

In a **new repository** the gate cannot pass until the project skeleton exists. One feature may start without item 8: the setup feature, whose branch and folder are named `000-project-setup`.

Let the feature start when **all** of these hold:

- Item 8 is the **only** failing required item.
- The repository has no source code yet (no source files outside `docs/`, `.specify/`, `.claude/` and configuration).
- No folder under `specs/` exists other than `000-project-setup`.
- The feature being specified is the setup feature. If the user input describes a different feature, stop and say that `000-project-setup` must come first.

## Report

Print one table: item, result, evidence, fix. Then one line:

- `READY: the repository is up to spec.`
- `READY (setup feature only): the gate is not green yet; only 000-project-setup may start.`
- `NOT READY: <n> required item(s) failed. Do not start a feature. Fix them, then run this check again.`

Per-section status is checked for the sections a feature touches after `/speckit-specify`, by `/speckit-cl-sdad-trace`. A repository may be ready while some sections are still `Baseline`.
