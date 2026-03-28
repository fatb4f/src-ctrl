# marimo control-plane map

## Recommended split

### 1. Notebook runtime plane — marimo owns this

Put these here:

- reactive execution and stale-state handling
- notebook state, variables, outputs, dependency graph
- UI interactions and dataflow
- package resolution inside the active environment or notebook sandbox
- direct notebook execution semantics

This is marimo’s native strength: notebooks are reactive, execution is deterministic and designed to avoid hidden state, and notebooks use the active virtual environment rather than Jupyter-style kernels. For per-notebook isolation, `marimo edit --sandbox ...` starts the notebook in an isolated environment and tracks dependencies inline; marimo also supports package management for `pip`, `uv`, `poetry`, `pixi`, and `rye`.

**Rule:** if a capability depends on the notebook’s live state graph, current variables, or cell reactivity, keep it in the runtime plane.

### 2. ACP plane — mutable agent workflow

Put these here:

- conversational coding inside the marimo chat panel
- read/write notebook edits
- multi-step exploratory refactors
- inspect → change cells → rerun stale cells loops
- human-reviewed agent-assisted notebook authoring

marimo’s Agents feature is experimental and uses ACP. Agents can read and write marimo notebooks from the chat panel. In practice, this is the right mutation channel because the editing tools `edit_notebook` and `run_stale_cells` are explicitly agent-mode only and not exposed through the MCP server. The chat panel modes also make the boundary clear: Ask is read-only context gathering, while Agent adds notebook editing and stale-cell execution.

**Rule:** if the agent is going to change notebook structure or code, use ACP/agent mode, not MCP.

**Operational note:** marimo currently documents one session per agent for optimal performance, and agent edits default to marking cells stale unless you enable:

```toml
[tool.marimo.runtime]
watcher_on_save = "autorun"
```

### 3. MCP plane — external inspection and structured context

Put these here:

- notebook discovery from outside marimo
- read-only inspection of notebook/session/runtime state
- error summaries and notebook diagnostics
- external AI application access to notebook context
- access to other MCP servers from Ask mode for non-notebook context

marimo can expose an MCP server endpoint with `--mcp`, and external MCP-compatible apps can connect to it. The docs show built-in prompts like `active_notebooks` and `errors_summary`, and the AI tools docs make clear that MCP is for the non-editing tool surface. Separately, marimo’s Ask mode can use read-only AI tools plus tools from added MCP client servers for context gathering.

**Rule:** if a capability is about observability, discovery, diagnostics, or bringing in external context, put it in MCP.

**Good MCP examples**

- Which notebooks are active?
- Summarize errors across open notebooks.
- Inspect variables, tables, schema, dependency graph.
- Pull in context from another MCP server while staying read-only in marimo.

**Do not put here**

- notebook mutation
- autonomous rerun decisions
- project build/publish flows
- side-effecting repo automation

Those are better owned elsewhere.

### 4. Deterministic local task plane — repo/app automation

Put these here:

- `uv` bootstrap and environment sync
- tests, lint, formatting, type-checking
- notebook-to-artifact export
- app serving, script execution, publish steps
- CI/CD and scheduled automation
- side-effecting actions like writing files, shipping artifacts, or publishing previews

marimo notebooks can run as ordinary Python scripts with `python notebook.py`, can be served as apps with `marimo run`, and can be exported through `marimo export`, including WASM HTML. The CLI docs also show `--sandbox` support on export commands, and the export docs position the CLI as the main entry point for running, converting, and exporting notebooks.

**Rule:** if a capability must be repeatable, scriptable, reviewable, and CI-friendly, keep it out of ACP/MCP and put it in deterministic tasks.

**Good deterministic-task examples**

- `uv run notebook.py`
- `python notebook.py`
- `marimo run notebook.py`
- `marimo export ...`
- repo-level `just`, `make`, or CI workflows that call marimo and uv commands

## The operating model

Use this default flow:

1. **Open notebook in marimo runtime**  
   The notebook runs in the active env or a per-notebook sandbox, and marimo owns live state, reactivity, and package UX.

2. **Use Ask mode first**  
   Let the assistant inspect notebook state and optionally use added MCP client servers for external context.

3. **Escalate to Agent mode only for edits**  
   This is where ACP should handle code changes, cell creation/removal, and stale-cell execution.

4. **Hand off repeatable work to deterministic tasks**  
   Exports, app serving, script runs, publishing, and CI should be plain commands, not chat actions.

That keeps the mutation surface small and the automation surface reproducible.

## Concrete capability map

### Keep in runtime

- reactive cell execution
- UI-bound values and state propagation
- variable/output graph
- package installs into the active env or notebook sandbox
- notebook-local debugging/lint visibility

### Keep in ACP

- rewrite this cell
- add a new analysis section
- refactor these cells into reusable functions
- apply the change and rerun stale cells

### Keep in MCP

- show active notebooks
- summarize notebook errors
- inspect current notebook structure
- query notebook state from an external MCP-compatible tool
- bring in external context from other MCP servers while staying read-only in marimo

### Keep in deterministic local tasks

- `uv run notebook.py`
- `python notebook.py`
- `marimo run notebook.py`
- `marimo export ...`
- CI jobs, publishing flows, snapshot/export pipelines, repo automation

## Anti-patterns to avoid

### Do not use MCP for notebook mutation

The docs are explicit that editing tools are agent-mode only and not exposed through the MCP server.

### Do not use ACP as your build/release plane

ACP is best for interactive notebook edits, not for repeatable publishing or CI. marimo already has direct script, app, and export command surfaces for that.

### Do not collapse runtime and env policy

marimo uses the active virtual environment by default and can manage per-notebook sandboxes, but environment policy still belongs to your project tooling and task layer.

## Bottom line

The cleanest design is:

- **marimo runtime** for live notebook semantics
- **ACP** for human-supervised notebook mutation
- **MCP** for structured inspection and external context
- **deterministic local tasks** for anything repeatable, side-effecting, or CI-worthy
