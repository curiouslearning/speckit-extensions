# cl-sdad: a Spec Kit extension

Keeps every Spec Kit feature tied to the SDAD master specs in `docs/specs/` (`PRD.md`, `DEVSPEC.md`, `UISPEC.md`, `TESTSPEC.md`).

It is one part of the Curious Learning dev cycle. It expects the [`cl-sdad` preset](../../presets/cl-sdad/), whose templates add the sections these commands read.

> **First draft (0.1.0).** Installed by name from the catalog, and through the [`cl-cycle` bundle](../../bundles/cl-cycle/), on Spec Kit 1.5.1.dev0; the commands have not yet been run through a real feature. A required Spec Kit hook is an instruction to the agent, not an enforced stop: how reliably agents follow it is still to be tested.

## What it adds

| Command | Runs automatically | What it does |
| --- | --- | --- |
| `/speckit-cl-sdad-check` | Before `/speckit-specify` | Runs the readiness check and stops a feature from starting in a repository that is not up to spec. In a new repository it lets the setup feature, `000-project-setup`, start when the gate is the only failing item |
| `/speckit-cl-sdad-trace` | After `/speckit-specify` and `/speckit-clarify` | Checks every story cites a PRD requirement ID. Fails when a section the feature touches is `Baseline` or `Not baselined`. Once clarify is done, updates `docs/specs/` on the feature branch |
| `/speckit-cl-sdad-impact` | After `/speckit-plan` | Fills or checks the plan's Master spec impact table, flags behaviour no section covers, and sets the full regression suite decision |
| `/speckit-cl-sdad-test-map` | After `/speckit-tasks` | Checks each acceptance criterion and R-ID has a task that carries its test, and drafts the TESTSPEC rows in `specs/<feature>/testspec-rows.md` |

## When a feature updates `docs/specs/`

Nothing is written to `docs/specs/` while the feature spec is in flux. After clarify, `trace` updates them on the feature branch, so spec and code merge in one pull request.

| The section the feature touches | What happens |
| --- | --- |
| New, or still empty | It is written |
| Has `Approved` content | The agent asks the developer whether it needs updating, and changes it only on a yes |
| `Baseline` or `Not baselined` | The feature stops. The section is approved first |

After review, `/cl-sdad:sync` (in the `cl-sdad` Claude plugin) brings the docs in line with what was built and adds the TESTSPEC rows. Spec sync and drift audits are not in this extension, because they run outside Spec Kit's lifecycle.

## Section status

Each numbered section of a master spec that has content carries one line under its heading:

```markdown
## 4. Sign-in

**Section status:** Approved
```

The values are `Approved`, `Baseline` (written from the code, not yet reviewed by the owner) and `Not baselined` (skipped by a partial baseline). Empty sections carry none.

## Install

```
specify extension add cl-sdad                                                 # from the catalog
specify extension add --dev /path/to/speckit-extensions/extensions/cl-sdad    # from a local checkout
```

To install by name, add the extension catalog to `.specify/extension-catalogs.yml` (see the [repo README](../../README.md)). To install it together with the preset and the other extension, use the [`cl-cycle` bundle](../../bundles/cl-cycle/).

## Changelog

- 0.1.0: first draft.
