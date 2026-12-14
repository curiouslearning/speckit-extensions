# Curious Learning Spec Kit extensions

This repo holds Curious Learning's shared [Spec Kit](https://github.com/github/spec-kit) extensions, presets and
bundles, and the catalogs you can add to any Spec Kit project. Extensions add commands and hooks, presets change
how Spec Kit's own templates are written, and a bundle installs a tested set of both. All are installed with the
`specify` CLI.

Everything here is optional. Nothing reaches your project until you install it.

This repo is **public**. Anyone can read it and install from it without a GitHub account, but only Curious Learning
members with write access can change it. Don't put secrets, internal URLs, Jira project details, customer or
partner data, or personal machine details in it.

Claude plugins (skills, agents, commands and hooks) live in a separate repo,
[curiouslearning/claude-plugins](https://github.com/curiouslearning/claude-plugins). See
[Related repo](#related-repo).

## Repository layout

```
speckit-extensions/
├── catalog.json                      # the list of extensions and where to download each
├── extensions/
│   └── <extension-name>/
│       ├── extension.yml             # manifest: id, version, commands, hooks
│       ├── commands/
│       └── README.md                 # user guide and changelog
├── presets/
│   ├── catalog.json                  # the list of presets
│   └── <preset-name>/
│       ├── preset.yml                # manifest: id, version, template contributions
│       ├── templates/
│       └── README.md
├── bundles/
│   ├── catalog.json                  # the list of bundles
│   └── <bundle-name>/
│       ├── bundle.yml                # manifest: the components it installs, with pinned versions
│       └── README.md
├── .github/workflows/
│   └── release-extension.yml         # releases one extension, preset or bundle from a version tag
└── README.md                         # this file
```

## Using the extensions

You need Spec Kit (the `specify` CLI) in a project set up with `specify init`.

### Install one extension by URL

Each released extension has its own zip attached to a GitHub release:

```
specify extension add <extension-name> --from https://github.com/curiouslearning/speckit-extensions/releases/download/<extension-name>-v<version>/<extension-name>.zip
```

### Use the catalog

To install by name, add this catalog to the project's `.specify/extension-catalogs.yml`. Once that file exists,
Spec Kit uses only the catalogs listed in it, so list Spec Kit's own catalogs too. The lowest priority number wins
when two catalogs have an extension with the same id.

```yaml
catalogs:
  - name: "curiouslearning"
    url: "https://raw.githubusercontent.com/curiouslearning/speckit-extensions/main/catalog.json"
    priority: 1
    install_allowed: true
    description: "Curious Learning's shared extensions"
  - name: "default"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.json"
    priority: 2
    install_allowed: true
    description: "Spec Kit's built-in catalog"
  - name: "community"
    url: "https://raw.githubusercontent.com/github/spec-kit/main/extensions/catalog.community.json"
    priority: 3
    install_allowed: false
    description: "Community extensions (discovery only)"
```

Then:

```
specify extension add <extension-name>
specify extension list
```

Use the file, not the `SPECKIT_CATALOG_URL` environment variable, because the variable replaces every other catalog
with this one. See Spec Kit's [catalog documentation](https://github.com/github/spec-kit/blob/main/docs/extensions/catalogs.md)
for the full options.

To update an extension, run the same `add` command with `--force`. To remove it, run
`specify extension remove <extension-id>`.

A catalog fetch from `raw.githubusercontent.com` can fail with `HTTP Error 429: Too Many Requests`. This is
GitHub limiting requests, not a problem with the catalog: waiting under a minute and running the same
command again has worked.

### Presets and bundles

Presets and bundles have their own catalogs, kept apart from the extension catalog. Register the ones you need
in the project:

```
specify preset catalog add https://raw.githubusercontent.com/curiouslearning/speckit-extensions/main/presets/catalog.json --name curiouslearning --install-allowed
specify bundle catalog add https://raw.githubusercontent.com/curiouslearning/speckit-extensions/main/bundles/catalog.json --id curiouslearning --policy install-allowed
```

These write `.specify/preset-catalogs.yml` and `.specify/bundle-catalogs.yml`, alongside
`.specify/extension-catalogs.yml`. Then:

```
specify preset add <preset-name>
specify preset resolve spec-template      # shows which preset supplies each layer of a template
specify bundle install <bundle-name>
```

A bundle catalog doesn't add component catalogs: a bundle's README lists every catalog it needs. To try a
preset from a local checkout, use `specify preset add --dev /path/to/speckit-extensions/presets/<preset-name>`.

## Adding an extension

### Before you start

- **Is it for more than one repo?** Only shared extensions belong here. An extension for one repo can stay in that
  repo.
- **Does it already exist?** Check the catalog, and Spec Kit's own catalogs, first. Improve what's there rather than
  adding a near-copy.
- **Is it safe to be public?** No secrets, internal hostnames, Jira project details, partner names or personal paths.

### Steps

1. Create `extensions/<extension-name>/` with `extension.yml` at the top of that folder, its `commands/` and a
   README with a changelog. Spec Kit's
   [extension template](https://github.com/github/spec-kit/tree/main/extensions/template) is a good starting point.
2. Add an entry to `catalog.json`, keyed by the extension's id. Update `updated_at` at the top of the file.
3. Test it in a Spec Kit project: `specify extension add --dev /path/to/speckit-extensions/extensions/<extension-name>`.
4. Open a pull request. Someone else reviews and merges it.

A catalog entry looks like this:

```json
"my-extension": {
  "name": "My Extension",
  "id": "my-extension",
  "description": "What it does, in one sentence.",
  "author": "Curious Learning",
  "version": "1.0.0",
  "download_url": "https://github.com/curiouslearning/speckit-extensions/releases/download/my-extension-v1.0.0/my-extension.zip",
  "repository": "https://github.com/curiouslearning/speckit-extensions",
  "license": "MIT",
  "requires": {
    "speckit_version": ">=0.12.17",
    "tools": [{ "name": "git", "required": true }]
  },
  "provides": { "commands": 1, "hooks": 0 },
  "tags": ["workflow"]
}
```

### Releasing an extension

Spec Kit needs `extension.yml` at the top of the zip it downloads, so a zip of the whole repo won't work. Each
extension is released on its own:

1. Bump `version` in `extension.yml` and update the catalog entry's `version` and `download_url` to match.
2. After the pull request is merged, push a tag named `<extension-name>-v<version>`, such as `my-extension-v1.0.0`.
   A preset's tag is `preset-<preset-name>-v<version>` and a bundle's is `bundle-<bundle-name>-v<version>`, because
   a preset and an extension can share an id (`cl-sdad` is both). So don't name an extension `preset-*` or
   `bundle-*`.
3. The release workflow checks that the tag's version matches `extension.yml`, zips that extension's folder, and
   attaches the zip to a GitHub release for the tag. The release notes include the zip's sha256, which you can add
   to the catalog entry as `sha256`.

Presets are released the same way, from `preset.yml`, with their entry in `presets/catalog.json`. A bundle is only
a manifest: its entry in `bundles/catalog.json` points at `bundle.yml` as it stood at the tag
(`https://raw.githubusercontent.com/curiouslearning/speckit-extensions/<tag>/bundles/<bundle-name>/bundle.yml`).
Release a bundle only after every component it pins has been released.

## Versions and changes

- Extensions use semantic versions: patch for fixes, minor for new features, major for anything that changes how
  people use it.
- Every change goes through a pull request, reviewed by someone other than its author.
- Note breaking changes at the top of the extension's README, and announce them to developers.

## Extensions

| Name | What it does | Owner |
| --- | --- | --- |
| [issuelinks](extensions/issuelinks/) | Links user stories to GitHub issues in both directions, claims issues before work starts, and turns unbuilt stories into self-contained issues | David Sturman |
| [cl-sdad](extensions/cl-sdad/) | Keeps every feature tied to the SDAD master specs in `docs/specs/`: readiness check, requirement tracing, master spec impact and test mapping | David Sturman |
| [cl-omc](extensions/cl-omc/) | Makes `tasks.md` safe for parallel agents and writes the handoff file an implementer such as OMC builds from | David Sturman |

## Presets

| Name | What it does | Owner |
| --- | --- | --- |
| [cl-sdad](presets/cl-sdad/) | Adds traceability, master spec impact and task rules to Spec Kit's templates, and ships the Curious Learning constitution | David Sturman |

## Bundles

| Name | What it installs | Owner |
| --- | --- | --- |
| [cl-cycle](bundles/cl-cycle/) | The `cl-sdad` preset, the `cl-sdad` and `cl-omc` extensions, and Spec Kit's `git` extension, at tested versions | David Sturman |

## Related repo

[curiouslearning/claude-plugins](https://github.com/curiouslearning/claude-plugins) is Curious Learning's Claude
plugin marketplace: shared skills, agents, slash commands and hooks for Claude and Claude Code. It's connected to
Claude under Organization settings, so members add its plugins from inside Claude without a GitHub account. The repo
itself is private, because Claude's organization marketplace only syncs from private or internal repos, so the link
opens only for people with access.

The two repos are separate because Spec Kit reads this catalog without signing in, which needs a public repo.
The Spec Kit constitution template ships here, in the `cl-sdad` preset. Other files a project copies in, such as
`REVIEW.md` and the security guidance, ship in that repo's `cl-scaffold` plugin.

## Questions

Ask David Sturman, or open an issue in this repo.
