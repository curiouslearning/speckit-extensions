# cl-cycle: a Spec Kit bundle

Installs the Spec Kit side of the Curious Learning dev cycle in one command, at versions tested together.

**Role:** developers working in a Curious Learning repository.

> **First draft (0.1.0).** The manifest's structure is valid, but `specify bundle validate` can't resolve its components until the preset and extensions are released and listed in the catalogs. Until then, install the three components one by one with `--dev`.

## What it installs

| Component | Kind | Version |
| --- | --- | --- |
| [`cl-sdad`](../../presets/cl-sdad/) | Preset (priority 5) | 0.1.0 |
| [`cl-sdad`](../../extensions/cl-sdad/) | Extension | 0.1.0 |
| [`cl-omc`](../../extensions/cl-omc/) | Extension | 0.1.0 |
| `git` | Extension, from Spec Kit | 1.0.11 |

## Catalogs to register first

A bundle catalog doesn't add component catalogs. Register all three in the project:

```
specify extension catalog add https://raw.githubusercontent.com/curiouslearning/speckit-extensions/main/catalog.json --name curiouslearning --install-allowed
specify preset catalog add https://raw.githubusercontent.com/curiouslearning/speckit-extensions/main/presets/catalog.json --name curiouslearning --install-allowed
specify bundle catalog add https://raw.githubusercontent.com/curiouslearning/speckit-extensions/main/bundles/catalog.json --id curiouslearning --policy install-allowed
```

## Install

```
specify bundle install cl-cycle
```

This covers only Spec Kit. The Claude plugins (`cl-scaffold`, `cl-sdad`, `cl-omc`, `cl-review`) and OMC are set up by `/cl-scaffold:init`, from [curiouslearning/claude-plugins](https://github.com/curiouslearning/claude-plugins), which also runs the commands above.

## Changelog

- 0.1.0: first draft.
