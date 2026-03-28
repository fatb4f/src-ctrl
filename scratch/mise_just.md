## Repo control plane: `just` + `mise`

The cleanest hybrid is:

* **`mise` owns runtime reality**: tool versions, environment layering, trust, task invalidation, monorepo discovery, and machine-oriented task metadata. `mise.toml` files merge hierarchically up the directory tree, `MISE_ENV` enables profile-specific config, `mise trust` gates dangerous features, and tasks support `sources`, `outputs`, dependencies, wildcards, and parallel execution. ([mise-en-place][1])
* **`just` owns operator UX**: short commands, curated entrypoints, namespacing with modules, grouped menus, path control, and polyglot script wrappers. `just` supports groups, modules, per-recipe working directories, and script recipes, which makes it strong as the human-facing command surface. ([Just Systems][2])

That division avoids overlap and gives you a durable control plane.

---

## Recommended authority split

### 1. `mise` as the source of truth

Use `mise` for anything that affects reproducibility or execution semantics:

* tool versions
* env/profile selection
* trust/safety
* task dependency graph
* file-change invalidation
* monorepo task discovery
* generated task docs / machine-readable task inventory. ([mise-en-place][1])

### 2. `just` as the public command API

Use `just` for:

* stable user-facing commands like `build`, `test`, `lint`, `release`
* command grouping and discoverability
* ergonomic aliases
* thin wrappers around `mise run`
* glue code that should stay readable. ([Just Systems][2])

## Core pattern: **Just front door, Mise backplane**

This is the default pattern I would recommend for most repos.

### Shape

```text
repo/
├── mise.toml
├── justfile
├── mise-tasks/
│   ├── build
│   ├── test
│   └── release
└── services/
    ├── api/
    │   ├── mise.toml
    │   └── just/api.just
    └── web/
        ├── mise.toml
        └── just/web.just
```

### Behavior

* `just` is what humans type first.
* `just` recipes delegate to `mise run ...`.
* `mise` decides toolchain, env, dependency order, and whether work is stale based on `sources` / `outputs`. `mise` also exposes task metadata and can generate task docs. ([mise-en-place][3])

### Why it works

This preserves one canonical execution engine while still giving you a clean task menu.

### Example

```just
[group('dev')]
default:
  @just --list

[group('build')]
build *args:
  mise run build {{args}}

[group('test')]
test *args:
  mise run test {{args}}

[group('lint')]
lint *args:
  mise run lint {{args}}

[group('release')]
release *args:
  mise run release {{args}}
```

And in `mise.toml`:

```toml
[tools]
node = "20"
python = "3.12"
just = "latest"

[tasks.build]
description = "Build all primary artifacts"
run = "pnpm build && cargo build"
sources = ["package.json", "pnpm-lock.yaml", "Cargo.toml", "src/**"]
outputs = { auto = true }

[tasks.test]
run = "pnpm test && cargo test"
depends = ["build"]
```

The value here is that `just` stays thin and `mise` remains authoritative.

---

## Pattern: **Mise-native execution, Just as curated façade**

Use this when you want `mise` to be clearly primary, but you still want a nicer operator layer.

### Good fit

* teams already committed to `mise`
* polyglot monorepos
* repos where task docs and machine-readable task metadata matter
* environments where trust and profile layering are important. ([mise-en-place][1])

### Shape

* `README` and CI use `mise run ...`
* `just` exists mainly as shortcuts and task bundles
* `just` never contains business logic unless it is UI glue

Example:

```just
[group('meta')]
tasks:
  mise tasks ls

[group('meta')]
graph:
  mise tasks deps --dot

[group('meta')]
docs:
  mise generate task-docs --inject -o README.md
```

This works well because `mise tasks ls` has JSON output and `mise generate task-docs` can regenerate docs directly from task definitions. ([mise-en-place][4])

---

## Pattern: **Mise owns env and tools; Just never loads dotenv**

This is the most important anti-footgun pattern.

`just` can load dotenv files, but its dotenv lookup is tied to the working directory, and in submodules environment files are only loaded for the root justfile; submodule settings affecting env-file loading are ignored. `mise`, by contrast, has first-class hierarchical config and `MISE_ENV` profile loading. ([Just Systems][5])

### Recommendation

In a hybrid repo:

* **Do not make both tools own env loading**
* keep env truth in `mise`
* invoke `just` from inside `mise` context:

  * `mise run ...`
  * or `mise x -- just ...` when you want one-off tool resolution without shell activation. ([mise-en-place][1])

### Result

You avoid:

* split env behavior by cwd
* different dotenv semantics between root and modules
* accidental mismatch between local shell, CI, and submodule execution. ([Just Systems][6])

---

## Pattern: **Monorepo router with Just modules over Mise namespaces**

This is the strongest large-repo pattern.

`mise` monorepo mode can auto-discover descendant configs, namespace subdirectory tasks, layer parent tools/env into subprojects, and propagate trust from the trusted root. It requires `experimental_monorepo_root = true` and `MISE_EXPERIMENTAL=1`. ([mise-en-place][1])

`just` modules give you a clean human-facing namespace on top, with module-local recipes and grouped menus. Recipes in submodules run relative to the submodule source directory unless `[no-cd]` is used. ([Just Systems][2])

### Pattern

* subprojects define real work in `mise.toml`
* root `justfile` exposes curated commands like `api-build`, `web-test`, `all-lint`
* `just` maps these to `mise` namespaced tasks

Example:

```just
mod api 'services/api/just/api.just'
mod web 'services/web/just/web.just'

[group('repo')]
all-build:
  mise run '//services/*:build'

[group('repo')]
all-test:
  mise run '//services/*:test'
```

`mise` already supports wildcard task execution and namespaced monorepo tasks, so this pattern scales without inventing your own routing model. ([mise-en-place][7])

### Why this is better than pure `just mod`

Because `mise` brings:

* toolchain inheritance
* env inheritance
* trust propagation
* task graph execution
* machine-oriented task introspection. ([mise-en-place][1])

Use `just mod` for UI shape, not as the primary execution engine.

---

## Pattern: **Thin Just, thick Mise tasks**

This is the maintainability-first pattern.

### Rule

A `just` recipe should usually do one of three things:

1. call one `mise run <task>`
2. bundle a few `mise run` calls into a workflow
3. provide a human-friendly alias or grouped menu

Avoid putting long shell logic in `just` unless you use `[script]` or shebang/script recipes. `just` linewise semantics are easy to trip over otherwise. Script recipes exist precisely to avoid those shell gotchas. ([Just Systems][8])

### Good

```just
[group('bootstrap')]
bootstrap:
  mise install
  mise run setup
```

### Less good

```just
# many lines of fragile shell logic here
```

If workflow logic is substantial, put it in:

* a file task under `mise-tasks/`
* a real script invoked by a `mise` task
* or a `[script]` recipe only when it is truly UI-layer glue. ([mise-en-place][9])

---

## Pattern: **Machine API from Mise, human API from Just**

This is the best pattern for automation, editor integrations, and agents.

`mise` has:

* `mise tasks ls --json`
* `mise tasks info`
* `mise tasks validate`
* `mise generate task-docs`. ([mise-en-place][4])

`just` has:

* grouped recipe listing
* modules
* readable command names
* global/user justfiles for personal overlays. ([Just Systems][2])

### Recommended split

* external automation queries `mise`
* humans mostly use `just`
* documentation can mention both:

  * `just build`
  * canonical backend: `mise run build`

That gives you a stable ergonomic façade without losing structured metadata.

---

## Pattern: **Generated entrypoints for non-Mise users**

`mise generate task-stubs` can create executable shims such as `./bin/<task>`, and those can be paired with `mise generate bootstrap` so contributors can run project tasks without a system-wide `mise` install. ([mise-en-place][10])

### Useful hybrid

* `just` for normal contributors
* `./bin/<task>` for portable entrypoints
* `mise` remains the engine underneath

This is especially good when you want:

* low-friction onboarding
* CI-friendly explicit entrypoints
* wrapper scripts that are checked into the repo

A practical arrangement is:

```text
bin/build
bin/test
bin/lint
```

and your `justfile` still calls either `mise run ...` directly or those stubs if you want hermetic repo-local entrypoints.

---

## Pattern: **Global Justfile for personal ops, local Mise for repo truth**

`just` supports a global justfile searched in standard config/home locations, which is useful for personal commands across projects. `mise` has its own global config under `~/.config/mise/config.toml`, but project `mise.toml` files override/merge hierarchically. ([Just Systems][11])

### Good usage

* global `just`: personal helpers like `repo-sync`, `gh-prune`, `notes-open`
* repo-local `mise`: authoritative repo tools/env/tasks
* repo-local `just`: repo UX layer

That gives you a personal operator surface without polluting the project’s execution model.

---

## Pattern: **Use Mise for invalidation and watch, not Just**

If you care about “only run when inputs changed,” `mise` is the right place. Its task config supports `sources` and `outputs`, including `outputs = { auto = true }`, and that same metadata is used by `mise watch`. ([mise-en-place][3])

### Practical rule

* freshness/incrementality → `mise`
* user ergonomics → `just`

So:

```toml
[tasks.codegen]
run = "python scripts/codegen.py"
sources = ["schemas/**/*.json", "scripts/codegen.py"]
outputs = ["generated/"]
```

Then expose it as:

```just
[group('generate')]
codegen:
  mise run codegen
```

This is cleaner than trying to simulate invalidation in `just`.

---

## Pattern: **Trust boundary at Mise, not Just**

`mise trust` is explicit and matters because trusted configs can enable environment variables, templates, and `path:` plugin versions. It also stores trust state locally, and in monorepo mode root trust can propagate to descendants. ([mise-en-place][12])

### Recommendation

Treat `mise` as the security boundary:

* review `mise.toml`
* trust intentionally
* keep dangerous behavior out of ad hoc `just` wrappers where possible

This keeps the execution trust model legible.

---

## A concrete repo-control-plane layout

### `mise.toml`

```toml
experimental_monorepo_root = true

[tools]
just = "latest"
node = "20"
python = "3.12"
cargo-binstall = "latest"

[tasks.bootstrap]
description = "Install tools and prepare repo"
run = "pnpm install && cargo fetch"
sources = ["package.json", "pnpm-lock.yaml", "Cargo.toml", "Cargo.lock"]
outputs = { auto = true }

[tasks.lint]
description = "Run all lint checks"
depends = ["lint:web", "lint:rust"]

[tasks."lint:web"]
run = "pnpm lint"

[tasks."lint:rust"]
run = "cargo clippy --all-targets --all-features -- -D warnings"
```

### `justfile`

```just
set shell := ["bash", "-euo", "pipefail", "-c"]

[group('meta')]
default:
  @just --list

[group('bootstrap')]
bootstrap:
  mise install
  mise run bootstrap

[group('check')]
lint:
  mise run lint

[group('check')]
test:
  mise run test

[group('build')]
build:
  mise run build

[group('docs')]
tasks:
  mise tasks ls

[group('docs')]
task-docs:
  mise generate task-docs --inject -o README.md
```

### Why this layout is strong

* one tool owns reproducibility
* one tool owns human-facing command UX
* no duplicated env semantics
* no duplicated task graph semantics
* scalable to monorepos
* still easy for contributors. ([mise-en-place][1])

---

## Anti-patterns

### 1. Dual authority for env

Do not have both:

* `mise` env/profile logic
* and `just` dotenv/root-module env behavior

That creates path-sensitive drift. ([Just Systems][6])

### 2. Heavy business logic in Just

Use `just` for command UX, not as a replacement for real scripts unless you intentionally use script recipes. ([Just Systems][8])

### 3. Re-implementing invalidation in Just

If file freshness matters, keep it in `mise` with `sources`/`outputs`. ([mise-en-place][3])

### 4. Making Just the monorepo discovery engine

Use `mise` monorepo task discovery and namespacing; let `just` only curate. ([mise-en-place][13])

---

## Final recommendation

For a serious repo control plane, use this hierarchy:

### Best default

**`just` = front-door UX**
**`mise` = execution, env, tools, trust, metadata**

### Concretely

* Contributors type `just build`
* CI runs `mise run build`
* `mise.toml` is the authority
* `justfile` is the menu

That is the pattern with the least overlap and the best long-term scaling.

I can turn this into a **concrete skeleton** for a polyglot monorepo next, including `mise.toml`, `justfile`, module layout, and naming conventions.

[1]: https://mise.jdx.dev/configuration.html?utm_source=chatgpt.com "Configuration | mise-en-place - jdx"
[2]: https://just.systems/man/en/groups.html?utm_source=chatgpt.com "Groups - Just Programmer's Manual"
[3]: https://mise.jdx.dev/tasks/task-configuration.html?utm_source=chatgpt.com "Task Configuration | mise-en-place"
[4]: https://mise.jdx.dev/cli/generate/task-docs.html?utm_source=chatgpt.com "mise generate task-docs - mise-en-place"
[5]: https://just.systems/man/en/settings.html?utm_source=chatgpt.com "Settings - Just Programmer's Manual"
[6]: https://just.systems/man/en/modules1190.html?utm_source=chatgpt.com "Modules1.19.0 - Just Programmer's Manual"
[7]: https://mise.jdx.dev/tasks/running-tasks.html?utm_source=chatgpt.com "Running Tasks | mise-en-place"
[8]: https://just.systems/man/en/changing-the-working-directory-in-a-recipe.html?utm_source=chatgpt.com "Changing the Working Directory in a Recipe - Just ..."
[9]: https://mise.jdx.dev/tasks/?utm_source=chatgpt.com "Tasks | mise-en-place"
[10]: https://mise.jdx.dev/cli/generate/task-stubs.html?utm_source=chatgpt.com "mise generate task-stubs - mise-en-place"
[11]: https://just.systems/man/en/global-and-user-justfiles.html?utm_source=chatgpt.com "Global and User justfiles - Just Programmer's Manual"
[12]: https://mise.jdx.dev/cli/trust.html?utm_source=chatgpt.com "mise trust | mise-en-place"
[13]: https://mise.jdx.dev/tasks/monorepo.html?utm_source=chatgpt.com "Monorepo Tasks | mise-en-place"
