# Integrated Architecture: marimo, ACP/MCP, just, mise, uv, and Adapter Boundaries

## Core thesis

Use a strict split of responsibilities:

- **Kernel authority**: contracts, generated bindings, CUE legality/admission, Jsonnet projection
- **`just`**: public repo command API
- **`mise`**: toolchain/runtime/environment substrate
- **`uv`**: Python lane inside that substrate
- **`just-mcp`**: deterministic repo control plane
- **`code-mcp`**: exploratory, stateful, programmable escape hatch
- **optional `codex-delegate-mcp`**: coarse-grained higher-order delegation only
- **marimo**: exploratory notebook/runtime surface
- **ACP**: notebook mutation channel
- **MCP**: structured inspection/context surface

This preserves the key boundary from the adapter model: repo task surfaces and MCP adapters sit **around** the kernel, not inside it, and they do **not** become policy authority.

## Public control plane

Use **`just`** as the only top-level human/agent command surface.

That gives you:

- one stable place for public verbs
- one discoverable namespaced surface
- one operator-facing contract for humans and agents
- one place to document safe vs destructive actions

### `just` responsibilities

`just` should own:

- public verbs
- namespacing
- discoverability
- high-level workflow grouping
- safe/destructive command boundaries
- hat-oriented segmentation

Prefer **`mod`** over flat `import` for the public control plane.

## Substrate layer

Use **`mise`** underneath `just`.

`mise` should own:

- tool version pinning
- non-Python runtime setup
- task graph / task metadata
- execution context
- cached or incremental tasks
- lower-level task discovery

The important rule is:

> `mise` is the substrate, not a competing front door.

Do **not** make both `just` and `mise` first-class public entrypoints.

## Python lane

Use **`uv`** inside the substrate for Python-specific concerns.

`uv` should own:

- Python project initialization
- lockfile + virtual environment
- Python dependency sync
- `uv run` for scripts/apps/notebooks
- tool installation / ephemeral tool execution
- Python version install/pin in the Python lane

### Practical execution chain

```text
just
  -> mise task
     -> uv run / uv sync / tool runtime
        -> script / binary / marimo / app entrypoint
```

This gives you a clean layering:

- `just` = verbs
- `mise` = execution context
- `uv` = Python env/project/tooling
- implementation = scripts, Python, Rust, shell

## MCP factoring

### `just-mcp`

Expose a **small deterministic repo control plane**, not one MCP tool per recipe.

Recommended tools:

- `just_catalog(module?)`
- `just_describe(recipe)`
- `just_run(recipe, args, cwd?, env?)`
- optional `just_dry_run(recipe, args)`

This keeps the MCP surface:

- small
- introspectable
- allowlistable
- composable
- consistent with the kernel boundary

### `code-mcp`

Expose **one programmable exploratory surface** for awkward, stateful, or composition-heavy work.

Typical responsibilities:

- taming weird CLIs
- exploratory adapters
- stateful debugging sessions
- glue code for temporary transformations
- draft module generation
- session-local experimentation

Recommended shape:

- `code_session.start`
- `code_session.exec`
- `code_session.read_artifact`
- `code_session.close`

This belongs **beside** `just-mcp`, not instead of it.

### `codex-delegate-mcp` (optional)

Only add this if you truly need higher-order delegated reasoning.

Keep it coarse-grained:

- `codex_plan(...)`
- `codex_review(...)`
- `codex_delegate(...)`

Do **not** turn it into “Codex shell over MCP.”

## Operating rule

Use this decision rule:

- If a step should be **stable, reviewable, and policy-bounded**, put it behind `just`.
- If a step is **interactive, stateful, or composition-heavy**, put it behind `code-mcp`.
- If the exploratory step produces something durable, route it back into the deterministic lane.

Short form:

> deterministic outside, programmable inside

## marimo placement

marimo belongs in the **exploratory workspace layer**, not the repo control plane.

### marimo responsibilities

- reactive notebook/runtime surface
- exploratory Python workspace
- session state and notebook-local execution semantics
- human-facing analysis/debug environment

### ACP responsibilities

ACP should own:

- notebook mutation
- conversational edit loops
- cell-level refactors
- write-capable interactive authoring
- stale-cell rerun workflows

### MCP responsibilities around marimo

MCP should own:

- notebook discovery
- structured inspection
- diagnostics
- read-only context export
- external system access for inspection workflows

### marimo stack

```text
marimo runtime
  + ACP for edits
  + MCP for inspection/context
  + uv-backed project/sandbox envs
  + just-owned repo verbs around it
```

So:

- **marimo** stays the workspace
- **ACP** stays the mutation channel
- **MCP** stays the inspection channel
- **`just`** stays the repo verb layer
- **`mise`** and **`uv`** stay underneath as substrate

## Hat model

Use the following abstraction:

> hat = skill + allowed deterministic tasks + allowed external tools + optional code session

That yields a clean per-hat budget.

### Planner hat

- planning skill
- `just_catalog(planner)`
- `just_run(plan-*)`
- read-only docs/search
- usually no write-capable code session

### Implementer hat

- implementation skill
- `just_run(build-*)`
- `just_run(test-*)`
- code session allowed
- limited external tools

### Reviewer hat

- verification/review skill
- `just_run(verify-*)`
- `just_run(cue-*)`
- `just_run(render-check-*)`
- preferably no write-capable code session

This keeps tool menus narrow and responsibilities legible.

## Recommended repo shape

```text
repo/
  justfile
  just/
    mod.just
    build.just
    test.just
    review.just
    nb.just
    hats/
      mod.just
      planner.just
      implementer.just
      reviewer.just

  mise.toml
  pyproject.toml
  uv.lock

  notebooks/
  scripts/
  bin/

  .agents/
    skills/
      planner/
        SKILL.md
        agents/openai.yaml
      implementer/
        SKILL.md
        agents/openai.yaml
      reviewer/
        SKILL.md
        agents/openai.yaml

  tools/
    just-mcp/
    code-mcp/
    codex-delegate-mcp/
```

## Concrete command flow

A user or agent should ideally run:

```bash
just nb::edit
```

which resolves to something like:

```bash
mise run nb.edit
```

which resolves to something like:

```bash
uv run marimo edit notebooks/
```

That keeps:

- the public surface small
- the substrate machine-readable
- the Python lane coherent
- the notebook runtime cleanly scoped

## Anti-patterns

### 1. Do not flatten the repo into dozens of MCP tools

Keep MCP surfaces small and typed.

### 2. Do not let `just` or `code-mcp` become policy authority

Authority remains with:

- contracts
- generated bindings
- CUE legality/admission
- Jsonnet projection

### 3. Do not make `mise` a competing front door

It should stay underneath `just`.

### 4. Do not use ACP as the build/release plane

ACP is for interactive notebook mutation, not durable repo automation.

### 5. Do not collapse runtime semantics and environment policy

marimo runtime, `uv` environments, and repo policy should stay distinct.

## Final recommendation

Use the following stack:

- **Kernel authority** remains in contracts/bindings/CUE/Jsonnet
- **`just`** remains the single public command API
- **`mise`** remains the execution substrate
- **`uv`** remains the Python env/project/tooling layer
- **`just-mcp`** exposes a tiny deterministic repo control plane
- **`code-mcp`** handles stateful exploratory composition
- **`codex-delegate-mcp`** stays optional and coarse-grained
- **marimo + ACP + MCP** handle the exploratory notebook workspace

## Short version

- **`just`** on top
- **`mise`** underneath
- **`uv`** inside the Python lane
- **`just-mcp`** for deterministic repo workflows
- **`code-mcp`** for exploratory stateful work
- **marimo + ACP + MCP** for the notebook workspace
- **kernel authority stays elsewhere**

That is the cleanest integrated version of the system so far.
