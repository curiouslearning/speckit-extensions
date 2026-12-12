# cl-omc: a Spec Kit extension

Makes `tasks.md` safe to hand to parallel agents, and writes the handoff file an implementer builds from.

In the Curious Learning dev cycle, Spec Kit plans and [OMC (oh-my-claudecode)](https://github.com/Yeachan-Heo/oh-my-claudecode) implements. `/speckit-implement` is never run. This extension is the last planning step: it prepares the handoff. The `cl-omc` Claude plugin in [curiouslearning/claude-plugins](https://github.com/curiouslearning/claude-plugins) then starts OMC with it (`/cl-omc:implement`). The handoff file is agent-neutral, so another implementer can use it too.

> **First draft (0.1.0).** Installed against Spec Kit 1.5.1.dev0; not yet run through a full feature.

## What it adds

| Command | Runs | What it does |
| --- | --- | --- |
| `/speckit-cl-omc-prepare` | Offered after `/speckit-analyze` (optional hook), or by hand | Checks `tasks.md` against the real repository, fixes it, writes `specs/<feature>/handoff.md`, shows the diff and stops |

What `prepare` does:

1. Works out the files each task touches, including the ones Spec Kit can't see: route tables, lockfiles, migrations, generated files.
2. Removes `[P]` from tasks that share a file, configuration, a lockfile, a migration or shared state.
3. Adds `(depends on T###)` where order is a real dependency.
4. Writes `handoff.md`: the execution contract, the feature paths, the gate command, the SHA-256 of `tasks.md`, and a table of task → files → parallel group.

It never commits. A person or the orchestrator commits `tasks.md` and `handoff.md` with the other spec artifacts.

The handoff records the hash of `tasks.md`, not a time, so the implementer can tell whether `tasks.md` changed after the handoff was written. File times don't survive a git checkout.

## The execution contract

`handoff.md` carries six rules for the implementer: re-read the master specs before each task and stop on any conflict; run phases in order; run only `[P]` tasks together and never two on one file; write the test first and make one commit per task; turn later defects into new tasks; and never push, merge or deploy.

## Install

```
specify extension add --dev /path/to/speckit-extensions/extensions/cl-omc    # local
specify extension add cl-omc                                                  # from the catalog, once released
```

## Changelog

- 0.1.0: first draft.
