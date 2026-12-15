<!--
Curious Learning constitution template (curiouslearning/speckit-extensions, preset `cl-sdad`)
=============================================================================================
Based on curiouslearning/claude templates/speckit/constitution.md, with the SDAD + Spec Kit + OMC dev
cycle added. Spec Kit resolves this file as the constitution template. Run `/speckit-constitution` to
fill it: that command replaces every `[PLACEHOLDER]` and writes the Sync Impact Report at the top of
the file. `/cl-sdad:new-product` (new repo) or `/cl-scaffold:init` (existing repo) supplies the stack
and the commands.

- The principles below don't depend on a tech stack. Each one says WHAT must hold. The project chooses HOW
  (tools, commands, thresholds) through the placeholders and the Technology Stack table.
- Keep NON-NEGOTIABLE principles as they are. Others may be tightened freely. Loosening one is an amendment
  with a written reason (see Governance).
- Delete a principle only when it cannot apply (for example, VII for a project with no user interface). Say so
  in the Sync Impact Report.
- Companion templates: `templates/security/claude-security-guidance.md` (Principle VI, step 9) and
  `templates/review/REVIEW.md` + `templates/review/code-reviewer.md` (step 8). See `templates/README.md`.

Placeholders:
  [PROJECT_NAME]          repository or product name
  [PROJECT_PURPOSE]       one sentence: what it is and who uses it
  [LINT_CMD]              e.g. `npm run lint`, `ruff check .`, `cargo clippy -- -D warnings`
  [FORMAT_CHECK_CMD]      e.g. `npm run format:check`, `ruff format --check .`, `gofmt -l .`
  [TYPECHECK_CMD]         e.g. `npm run typecheck`, `mypy --strict .`, or "n/a (compiled)": then the build covers it
  [TEST_CMD]              e.g. `npm test`, `pytest`, `go test ./...`
  [COVERAGE_CMD]          command that enforces the coverage threshold
  [COVERAGE_THRESHOLD]    default 80 (%)
  [BUILD_CMD]             e.g. `npm run build`, `cargo build --release`
  [AUDIT_CMD]             dependency vulnerability scan, e.g. `npm audit --audit-level=high`, `pip-audit`
  [VERIFY_CMD]            one command that runs every gate in order, e.g. `npm run verify`, `make verify`
  [E2E_CMD]               the full end-to-end regression suite, separate from [VERIFY_CMD], or "n/a"
  [DEV_DEPLOY_CMD]        deploys the working copy to the dev environment, or "n/a (local only)"
  [PROTECTED_BRANCHES]    default `main`; add any other long-lived branch
  [SOURCE_ROOT]           e.g. `src/`
  [STACK_ROWS]            the Technology Stack table rows
  [RATIFICATION_DATE]     YYYY-MM-DD
  [LAST_AMENDED_DATE]     YYYY-MM-DD
  [CONSTITUTION_VERSION]  start at 1.0.0
-->

# [PROJECT_NAME] Constitution

[PROJECT_PURPOSE]

Curious Learning builds literacy apps for children and the tools that publish their content. Every principle
below assumes that the end users may be young children, often on low-end shared devices with poor connectivity,
and that their privacy and safety come before any feature.

## Core Principles

### I. Spec-Driven, AI-Assisted Development (NON-NEGOTIABLE)

- The SDAD master specs in `docs/specs/` (`PRD.md`, `DEVSPEC.md`, `UISPEC.md`, `TESTSPEC.md`) are the source of
  truth for product behaviour. Every behaviour change updates them in the same pull request.
- Every feature goes through the cycle: **specify → clarify → plan → tasks → analyze → hand off → implement →
  review → sync**. Spec Kit plans with the `/speckit-*` skills. OMC implements through `/cl-omc:implement`
  only, and `/speckit-implement` is never run. Code without a spec, plan and task list MUST NOT be merged.
- Bug fixes and small changes take the light path, `/cl-sdad:fix`, within its kind and size limits. They still
  get a test, the independent review, a human merge and a CHANGELOG entry.
- Spec artifacts live in `specs/<###-feature>/` and are committed with the code.
- **A feature's `spec.md` governs only its own change until it is folded into `docs/specs/`.** Nothing is
  written to `docs/specs/` while specify and clarify are still in progress. If implementation shows the spec is wrong, fix the spec (and plan/tasks)
  first, then the code. An agent MUST stop and ask a human when it finds a real gap, a contradiction, or a product
  decision the spec does not settle. It MUST NOT invent product behaviour to avoid stopping. Anything the spec
  settles is not a reason to stop.
- Agents MAY run the whole flow without a routine human stop between steps, with one exception: an agent asks
  the developer before changing `Approved` content in `docs/specs/`. Reviewability comes from per-task
  commits (IX), independent QA, AI code and security review, and the human merge review (see Workflow).
- The agent that wrote the code never verifies or reviews it alone.

**Rationale**: specs make AI-generated work traceable and reproducible, and independent checks keep it honest.

### II. Modular, Feature-Oriented Architecture

- Code is organised by business capability (feature/domain), not by technical layer. A feature owns its entry
  points, business rules, data access, types and tests in one place under `[SOURCE_ROOT]`.
- Each module exposes one public interface. Other modules import only that interface, never its internals.
- Dependencies point one way: entry points (UI, routes, CLI) → business rules → data access. Business rules do
  not depend on transport or framework objects. Shared code holds no feature-specific logic and does not import
  from features.
- Code moves to shared only once a second consumer exists.
- Dependencies are passed in explicitly (factories, constructors, parameters). No hidden global singletons or
  mutable module-level state.

**Rationale**: a feature can be understood, tested, changed or deleted as one unit, and specs map onto modules.

### III. Type & Contract Safety (NON-NEGOTIABLE)

- Use the strictest static checking the language offers (compiler strict mode, type checker, or schema
  validation for dynamic languages). Strictness settings MUST NOT be relaxed.
- Escape hatches (untyped values, suppressed checker errors, unchecked casts, non-null assertions, `noqa`-style
  lint suppressions) need an inline justification comment and reviewer approval.
- Every shape has one source of truth: persisted types come from the schema, request types from the validation
  schema, client types from the published contract (for example OpenAPI or JSON Schema). Hand-copied duplicates
  of the same shape are not allowed.
- Union and state types are handled exhaustively.
- A contract shared between projects (an API, a content schema, an event) is versioned. A breaking change needs a
  new version or a migration plan that both sides agreed to.

**Rationale**: the compiler and validators are the cheapest tests, and a single source of truth stops drift
between storage, contract and code.

### IV. Behaviour-Focused, Test-First Development (NON-NEGOTIABLE)

- Every acceptance criterion in a spec maps to at least one automated test, and the test names read as the
  behaviour they cover.
- Red → Green → Refactor: write the test, see it fail, make it pass. Red is observed locally inside a task. A
  task commits its tests together with the code that makes them pass.
- Tests assert observable behaviour through public interfaces (HTTP boundary, rendered UI by role and label, a
  module's public functions), not implementation details. Mock only at external boundaries (network, clock,
  randomness, storage), never the domain logic under test.
- Tests are deterministic and isolated: no shared state between tests, no real network, no real clock or
  randomness in assertions. A flaky test is a defect and is fixed or quarantined with a tracked task, never retried
  until green.
- Coverage stays at or above [COVERAGE_THRESHOLD]% for lines, branches, functions and statements, enforced by
  `[COVERAGE_CMD]`. No skipped or focused tests are merged.
- Groom the suite at the end of each feature, or when test runs get slow: look for redundant or outdated tests.
  A check belongs in the end-to-end suite only when no cheaper test can make it. Every removed or merged test
  leaves its check covered by another test, TESTSPEC rows are updated to match, and the PR description lists the
  covering tests. The developer approves the list before anything changes.
- A very slow test is first sped up. A speed-up keeps the test's assertions and goes through review like any
  other change. If it can't be sped up, the developer decides whether to keep or drop it.

**Rationale**: tests written from acceptance criteria keep spec, tests and code aligned and prove behaviour
users rely on.

### V. Validated Boundaries & Consistent Errors

- All external input (request bodies, params, headers, files, environment variables, CMS/remote content,
  messages, URL parameters) is parsed and validated against a schema before use. Unvalidated input never reaches
  business rules.
- Configuration is loaded once at start-up and fails fast on invalid or missing values.
- Errors are typed, translated in one place into one documented error shape, and use correct status semantics.
  Stack traces, internal identifiers, SQL and secrets never leak to clients or end users.
- User-facing failures degrade gracefully: a child sees a friendly, non-text-dependent recovery path (retry,
  go back), never a raw error.

**Rationale**: one predictable contract for success and failure keeps clients simple and sensitive details
server-side.

### VI. Security & Child Privacy by Design (NON-NEGOTIABLE)

- The project follows the security baseline in `.claude/claude-security-guidance.md` (from the
  curiouslearning/claude templates). Every branch gets a security review (Workflow step 9), and its HIGH findings
  block merge.
- **Data minimisation**: collect only the data the spec names, for the purpose it names. Children's data is
  pseudonymous by default: no names, emails, phone numbers, precise location, photos, voice recordings or device
  identifiers beyond what the spec justifies and the privacy policy covers.
- **No third-party tracking or advertising SDKs** in child-facing apps. Analytics are first-party or
  contractually limited, keyed by pseudonymous IDs, and listed in the plan.
- **Secrets** live only in a secret manager or environment variables. They are never committed, logged, or
  shipped in client bundles. `.env` is git-ignored and `.env.example` is committed.
- **Least privilege** for every service account, token, database role, app permission (camera, microphone,
  location, storage) and CI credential. Unused permissions are removed.
- **Secure by default**: authentication on every non-public endpoint, server-side authorisation on every action,
  HTTPS only, safe security headers, parameterised queries, output encoding.
- Anything a child can reach that leaves the learning experience (external links, purchases, sharing, settings)
  sits behind a parental gate.

**Rationale**: our users can't consent for themselves or judge risk, and laws protecting children (COPPA,
GDPR Art. 8, the UK Age Appropriate Design Code and local equivalents) put the burden on us.

### VII. Accessible, Inclusive & Low-Resource Experience

- Target WCAG 2.2 AA: keyboard/switch reachable controls with accessible names, visible focus, sufficient
  contrast, no information by colour alone, respect for reduced-motion settings. Accessibility checks are
  automated where tooling exists, and a disabled rule needs a written reason.
- Child-facing UI does not assume the user can read: instructions have audio or visual equivalents, touch targets
  are large, and errors are recoverable without text.
- All user-facing text and media are localisable and come from content or translation files, never hard-coded.
  Layouts support right-to-left scripts and complex scripts (font shaping, grapheme-aware text handling).
- Performance budgets are written down (start-up payload, time to interactive, memory) and checked in CI. The
  target device is low-end Android on a slow or intermittent connection, and core learning works offline when the
  product promises it.

**Rationale**: the children we serve speak many languages, are learning to read, and often use cheap, shared,
offline devices.

### VIII. Green Build Gate (NON-NEGOTIABLE)

A change is complete only when all of these pass locally and in CI:

1. `[LINT_CMD]` and `[FORMAT_CHECK_CMD]`: zero errors
2. `[TYPECHECK_CMD]`: zero errors
3. `[TEST_CMD]` with coverage (`[COVERAGE_CMD]`): all pass, threshold met
4. `[BUILD_CMD]`: the production artefact builds and starts without dev tooling
5. `[AUDIT_CMD]`: no known high or critical vulnerability in dependencies without a recorded, time-boxed exception

`[VERIFY_CMD]` runs them in order. Merging while a gate is red is forbidden, and a red gate is never "fixed later".
Lint, typecheck and the task's own tests pass at **every** task commit, not only at the branch tip.

**Test scope.** During task and feature work, only the tests related to the change run: a task's own tests at
its commit, and the tests for the requirement IDs a feature cites at QA. `[VERIFY_CMD]` accepts a test
selection. A change with no code or infrastructure change runs no code tests: spec-only edits to `docs/specs/` made after the code they describe has merged. Tests means code tests that run the product: unit, feature, integration, regression and end-to-end. Documentation checks (spec consistency, traceability, drift and wording) are not tests, and they still run. Review still checks the edits against the code. Infrastructure means CI and deploy config, container and infrastructure-as-code files, and dependency manifests; a change that touches any of these counts as code. The full end-to-end regression suite, `[E2E_CMD]`, is a separate command. It runs before a major
change merges, or when the developer asks, and agents never start it on their own. A change is **major** when
it crosses a kind limit (a new or changed requirement, a schema migration, a new dependency, personal data,
sign-in or permissions, a public API) or a size limit (more than 5 source files, 150 changed lines, 1 spec
section, or 1 module or package). Kind limits are hard: the full suite must pass before merge. Past a size
limit the full suite runs by default, and the developer can skip it with a one-line reason in the pull request.

**Rationale**: a permanently releasable main branch makes delivery fast and safe.

### IX. Atomic, Revertable Task Commits

- Each task in `tasks.md` is exactly one commit, holding the task's code, its tests and its `[X]` mark. No
  bundling of tasks, no spreading one task over several commits, no unrelated drive-by changes.
- `git revert <sha>` undoes exactly that task and leaves the gates green.
- Task commits are not squashed, reordered or rewritten before review.
- A defect found after a task is committed is fixed as a **new** task with the next free ID, whose description
  names the task it fixes.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):

  ```text
  <type>(<feature>): <TaskID> <imperative summary>

  <optional body: what and why>

  Spec: specs/<###-feature>/tasks.md#<TaskID>
  ```

- Spec artifacts are committed as `docs(<feature>): ...` before the first task commit.

**Rationale**: one green commit per task makes history a readable map of the spec and lets any task be rolled
back without collateral.

### X. Simplicity & Dependency Discipline

- YAGNI: build only what the current spec requires. Prefer the platform and existing dependencies.
- A new dependency is justified in `plan.md` (Complexity Tracking): the problem, the alternatives considered
  (including "write it ourselves"), its size and runtime cost, maintenance health, licence compatibility and
  security posture. Two libraries doing the same job are not allowed.
- Lockfiles are committed and installs are reproducible (`ci`-style installs, pinned toolchain versions).
  Dependency updates are automated (for example Dependabot or Renovate) and reviewed like code.
- No dependency may need tools that are absent from the documented development setup.

**Rationale**: every dependency adds attack surface, weight and upgrade work.

### XI. Observable & Operable

- Logs are structured, levelled and free of personal data, secrets and tokens. Children's data is never logged.
- Services expose a health check, and failures are reported to an error-tracking tool with personal data
  scrubbed.
- Configuration follows the [twelve-factor](https://12factor.net/config) model: one build, configured by
  environment. The same artefact is promoted from staging to production.
- Every deploy can be rolled back, and schema or data migrations are versioned, committed, reviewed and
  forward-compatible with the previous release.

**Rationale**: what we can't see or undo, we can't operate safely.

## Technology Stack & Constraints

| Concern | Choice |
|---|---|
[STACK_ROWS]

A change to a row in this table is a constitution amendment. Any other new dependency follows Principle X.

## Development Workflow & Quality Gates

Agents run these steps straight through. The one routine human stop is the question in step 2 about
`Approved` content.

1. `/speckit-specify`: prioritised user stories with Given/When/Then acceptance criteria. Each story cites a PRD
   requirement ID (R-01…) or proposes a new one.
2. `/speckit-clarify`: resolve ambiguity and write the answers into the spec. When clarify is done, the feature
   updates `docs/specs/` on its own branch: new and empty sections are written, and the agent asks the developer
   before changing `Approved` content. A section that is `Baseline` or `Not baselined` is approved first.
3. `/speckit-plan`: the Constitution Check confirms Principles I–XI, names the target module, justifies new
   dependencies, and lists any personal data the feature touches, with its purpose and retention (VI). The plan
   carries the Master spec impact table.
4. `/speckit-tasks`: each task names its test and acceptance criterion and is sized to be one green commit holding
   test and code (IX). The final phase includes "Update `CHANGELOG.md`" and "Run the gate command".
5. `/speckit-analyze`: fix CRITICAL findings in the artifacts before implementing. Then `/speckit-cl-omc-prepare`
   makes `tasks.md` safe for parallel agents and writes `handoff.md`.
6. Commit the spec artifacts as `docs(<feature>): ...`.
7. `/cl-omc:implement`: OMC builds from `tasks.md` and `handoff.md`, one revertable commit per task, Red before
   Green. It never re-plans, and it stops and reports when code and spec disagree.
8. **Code review** (`/code-review`, guided by `REVIEW.md` at the repo root): the orchestrator assigns a code
   reviewer agent, not the author, whose expertise matches the change (for example frontend accessibility, API
   design, database migrations, game rendering, child privacy). The reviewer reads `REVIEW.md` and this
   constitution, runs `/code-review` on the branch diff, and reports findings by severity. Findings ranked
   Important are fixed as new tasks. Nits are optional.
9. **Security review** (`/security-review` on the branch diff, then a check of the same diff against every item
   in `.claude/claude-security-guidance.md`, which `/security-review` does not read by itself). HIGH findings block
   merge and are fixed as new tasks. MEDIUM findings are fixed or recorded with a reason and owner in the PR.
10. **QA verification**: an independent QA agent checks every acceptance criterion against code and tests, runs
    the tests for the requirement IDs the feature cites, locally and then in the dev environment
    (`[DEV_DEPLOY_CMD]`) where the repository has one, and reports defects. Defects go back to the implementer as
    new tasks, and steps 8–10 repeat for at most three rounds. After a third failed round the run stops and
    reports to the developer.
11. `/cl-sdad:sync`: once, after review and QA pass, bring `docs/specs/` in line with what was built, add the
    TESTSPEC rows and the change-log lines, and write the Added / Removed / unchanged summary for the pull request.
12. **Human review** of the pull request before merge. This is the only mandatory human gate at the end of the
    cycle. Agents may push feature branches they created, open draft pull requests and deploy to the dev
    environment. Only a human merges, pushes to a protected branch ([PROTECTED_BRANCHES]) or deploys beyond dev.
    Agents never force-push, and never push to a branch they did not create.

Before merge, all gates in Principle VIII pass locally and in CI. Constitution deviations are recorded in the
plan's Complexity Tracking table with a justification.

## Delivery Artifacts

- **`CHANGELOG.md`** follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
  [Semantic Versioning](https://semver.org/). Each feature adds user-facing entries under `[Unreleased]`, grouped
  `Added / Changed / Deprecated / Removed / Fixed / Security`, linking its spec folder. Dependency changes and
  constitution amendments are always recorded.
- **Architecture Decision Records** in `docs/adr/NNNN-title.md` (context, decision, consequences) record
  cross-cutting decisions such as data stores, auth, deployment and contracts. An ADR is superseded, never
  edited after it is accepted.
- **`README.md`** covers purpose, setup, the gate commands and how to run locally, and stays accurate with every
  change that affects them.
- **Agent guidance** lives in `CLAUDE.md` (or `AGENTS.md`). It defers to this constitution.

## Governance

- This constitution supersedes other practices in this repository. Where guidance conflicts, it wins.
- Amendments go through `/speckit-constitution` in a pull request that states the change, its rationale and any
  migration for existing code, and updates the Sync Impact Report.
- Versioning follows SemVer: **MAJOR** removes or redefines a principle, **MINOR** adds a principle or section
  or materially expands guidance, **PATCH** clarifies wording.
- Every plan's Constitution Check and every review confirm compliance, and unjustified violations block merge.
- When the shared template (curiouslearning/speckit-extensions, preset `cl-sdad`) changes, adopting it here is an amendment like any other.

**Version**: [CONSTITUTION_VERSION] | **Ratified**: [RATIFICATION_DATE] | **Last Amended**: [LAST_AMENDED_DATE]
