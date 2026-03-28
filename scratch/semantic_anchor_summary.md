# Semantic Anchor Summary

## Anchor Groups

### adapter
- `adapter.git.gix` — Preferred Local Git Access Adapter: Thin local-first Git adapter exposing canonical repo fact through a small API surface without becoming authority.
- `adapter.diff.sem` — Semantic Diff Enrichment: Semantic diff lens that enriches canonical repo facts with changed entities, types, names, and impact metadata.
- `adapter.github` — GitHub Workflow Adapter: Adapter layer for issue, branch, PR, and workflow state reconciliation as deterministic workflows.

### artifact
- `artifact.repo_state` — Repo State Artifact: Structured capture of head, status, branches, changed files, and revision resolution.
- `artifact.diff_state` — Diff State Artifact: Structured diff output combining canonical changed-file truth with semantic delta enrichment.
- `artifact.packet_plan` — Packet Plan: Desired-state workflow plan that governs packet-runs and reconciles issue/branch/PR state.
- `artifact.packet_run` — Packet Run: Observed execution state subordinate to a packet plan, including branch/worktree/PR lifecycle and validation outputs.
- `artifact.workflow_state` — Workflow State Artifact: Reconciled observed workflow position across repo, GitHub, and controller transitions.
- `artifact.review_packet` — Review Packet: Deterministic review artifact built from repo, diff, workflow, and validation facts before narrative synthesis.
- `artifact.validation_report` — Validation Report: Structured output from deterministic checks, hooks, and changed-file validation.
- `artifact.evidence_bundle` — Evidence Bundle: Deterministic evidence bundle assembled from stable structured artifacts before any narrative edge step.

### authority
- `authority.kernel` — Kernel Authority: Canonical source of normative contracts and legality. Projection, execution, and drift checks remain downstream control machinery. Adapters must not become policy authority.

### bridge
- `bridge.python_rust.pyo3_maturin` — PyO3 + maturin Bridge: Python-first native bridge used to expose narrow repo-state operations from Rust to Python.

### interface
- `interface.just_mcp` — just-mcp Interface: Small MCP surface exposing deterministic repo verbs rather than one tool per recipe.

### plane
- `plane.control.authority` — Authority Plane: Normative contract and legality plane above all adapters and projections.
- `plane.control.public` — Public Control Plane: Stable human- and agent-facing control surface for invoking repo workflows.
- `plane.control.deterministic` — Deterministic Task Plane: Repeatable, scriptable, reviewable, CI-friendly plane for repo automation and artifact generation.
- `plane.control.promotion` — Promotion Plane: Durable acceptance, merge, and realization plane after review and gates.
- `plane.workspace.exploratory` — Exploratory Workspace Plane: Interactive exploratory workspace where mutable session work happens before promotion into deterministic artifacts.

### policy
- `policy.llm_last` — LLM Last Policy: Policy that structured facts and rules precede rendering, with LLM use limited to residual synthesis and ambiguity handling.

### projection
- `projection.config` — Projected Adapter Config: Generated configuration for adapters such as hk and mise, derived from kernel authority rather than hand-maintained.

### runtime
- `runtime.marimo` — marimo Runtime: Notebook runtime for exploratory execution, evidence development, and human-readable analysis; not the repo control plane.
- `runtime.python` — Python Orchestrator Runtime: Primary orchestration runtime above deterministic adapters and schema-validated artifacts.

### tool
- `tool.bashly` — Bashly CLI Front Door: Stable human-facing CLI front door above just modules.
- `tool.just` — just mod Orchestration: Single public repo command API and internal orchestration graph for deterministic verbs.
- `tool.mise` — mise Substrate: Execution substrate for tools, tasks, runtime setup, and environment handling underneath just.
- `tool.hk` — hk Validation Executor: File-aware hook and changed-file validation executor under just and mise. Projected config, never authority.
