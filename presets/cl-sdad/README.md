# cl-sdad: a Spec Kit preset

Ties Spec Kit's own templates to the SDAD master specs in `docs/specs/` (`PRD.md`, `DEVSPEC.md`, `UISPEC.md`, `TESTSPEC.md`), and ships the Curious Learning constitution.

It is one part of the Curious Learning dev cycle, in which SDAD is the foundation, Spec Kit plans, and OMC implements. The other parts are the [`cl-sdad`](../../extensions/cl-sdad/) and [`cl-omc`](../../extensions/cl-omc/) extensions here, and the `cl-scaffold`, `cl-sdad`, `cl-omc` and `cl-review` plugins in [curiouslearning/claude-plugins](https://github.com/curiouslearning/claude-plugins). The preset works with any agent Spec Kit supports.

> **First draft (0.1.0).** Installed by name from the catalog, and through the [`cl-cycle` bundle](../../bundles/cl-cycle/), on Spec Kit 1.5.1.dev0, and its templates resolved. Not yet run through a real feature.

## What it changes

| Template | Strategy | What it adds |
| --- | --- | --- |
| `spec-template` | append | A Traceability section: the PRD requirement IDs each story serves, new requirements proposed, the master spec sections the feature touches and their status, existing modules touched. "Tests: required" |
| `plan-template` | append | The Master spec impact table, the artifact lifecycle table, personal data touched (constitution Principle VI), and the full regression suite decision with the kind and size limits |
| `tasks-template` | append | The task rules the implementer reads: every task carries its test and is one commit, `[P]` and `(depends on T###)`, never two parallel tasks on one file, and the mandatory final phase |
| `constitution-template` | replace | The Curious Learning constitution |

The first three use `append`, so Spec Kit's own templates keep improving underneath.

## The constitution

The template is the constitution from `curiouslearning/claude`, with the dev cycle added:

- `docs/specs/` is the source of truth for behaviour, and a feature's `spec.md` governs only its own change.
- OMC implements through `/cl-omc:implement`; `/speckit-implement` is never run.
- Each task carries its test in one commit. Sync runs once, after review, with at most three review rounds.
- Test scope: related tests during task and feature work; the full end-to-end suite only for a major change or on request. Spec-only changes on merged code run no code tests; documentation checks still run.
- Agents may push feature branches, open draft PRs and deploy to dev. Only a human merges, pushes to a protected branch or deploys beyond dev.
- New placeholders: `[E2E_CMD]`, `[DEV_DEPLOY_CMD]`, `[PROTECTED_BRANCHES]`.

**Spec Kit does not copy this template into an existing project by itself.** `specify init` writes `.specify/memory/constitution.md` from Spec Kit's core template, before the preset is installed, and installing the preset leaves that file alone. `/speckit-constitution` resolves the preset's template when it runs. `/cl-scaffold:init` handles this: it replaces a constitution that is still the untouched core template, and proposes a merge for one that has been edited.

## Install

```
specify preset add cl-sdad                                                 # from the catalog
specify preset add --dev /path/to/speckit-extensions/presets/cl-sdad      # from a local checkout
```

To install by name, add the preset catalog to `.specify/preset-catalogs.yml` (see the [repo README](../../README.md)). To install it together with both extensions, use the [`cl-cycle` bundle](../../bundles/cl-cycle/).

Check what each template resolves to:

```
specify preset resolve spec-template
specify preset resolve constitution-template
```

## Changelog

- 0.1.0: first draft.
