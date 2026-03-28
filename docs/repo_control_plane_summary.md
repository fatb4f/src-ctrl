# Repo Control Plane Consolidated Proposal

Consolidated from the uploaded proposal artifact set and normalized against the current template, schema, and anchor catalog. fileciteturn0file0

## Executive Summary

A normalized, approval-first proposal for a repository control plane that keeps authority in contracts and legality rules, separates deterministic execution from exploratory work, treats token-burn reduction as a first-class concern, and uses structured artifacts to govern repo, diff, workflow, validation, and review flows.

## TOC Index

- `purpose` — **Purpose**
  - aliases: intent, why this exists, proposal purpose
  - keywords: purpose, baseline, approval-first, normalization
  - source_refs: problem_set.md, repo-control-plane.template.yaml
  - coverage_hint: Request intent, approval-first baseline, controller responsibility framing.
- `problem_statement` — **Problem Statement**
  - aliases: core problem, architectural friction, why normalization is needed
  - keywords: problem, friction, drift, heterogeneous notes, semantic anchors
  - source_refs: problem_set.md, parsed_corpus_index.json, project_thread_consolidation.md
  - coverage_hint: Distributed vocabulary, repeated reconstruction, drift risk, archive-to-architecture transition.
- `design_center` — **Design Center**
  - aliases: principles, core thesis, architectural direction
  - keywords: authority above adapters, deterministic outside, evidence before narrative, projection
  - source_refs: problem_set.md, Token-burn_Guardrail_Evaluation.md, integrated-architecture.md, semantic_anchor_summary.md
  - coverage_hint: Core operating principles and preferred normalized phrasing.
- `authority_model` — **Authority Model**
  - aliases: kernel authority, authority vs adapters, authority boundary
  - keywords: authority, contracts, legality, projection, drift control
  - source_refs: repo-control-plane.template.yaml, repo-control-plane-manifest.schema.json, semantic_anchor_catalog.json, hk_Repo_Analysis.md
  - coverage_hint: What is authoritative, what is constrained by authority, and what must not become authority.
- `execution_planes` — **Execution Planes**
  - aliases: plane split, public vs deterministic vs exploratory, runtime split
  - keywords: public control plane, deterministic task plane, exploratory workspace, marimo
  - source_refs: semantic_anchor_summary.md, integrated-architecture.md, marimo_control_plane_map.md
  - coverage_hint: Plane boundaries, command surfaces, and runtime placement.
- `git_realization_model` — **Git Realization Model**
  - aliases: git lane model, realization lanes, promotion model
  - keywords: contract lane, bounded batch lane, promotion lane, micro-commit checkpoints, main replay
  - source_refs: repo_workflow_control_plane.md, Token-burn_Guardrail_Evaluation.md, scm-eval.md, git.md
  - coverage_hint: Canonical repo facts, patch work in bounded branches/worktrees, promotion and replayed gates.
- `artifact_model` — **Artifact Model**
  - aliases: artifact inventory, artifact roles, structured artifacts
  - keywords: repo_state, diff_state, packet_plan, packet_run, workflow_state, evidence_bundle
  - source_refs: repo-control-plane.template.yaml, semantic_anchor_summary.md, repo_workflow_control_plane.md, marimo-artifacts.md
  - coverage_hint: Durable artifact roles, producer/consumer relationships, and evidence packaging.
- `workflow_model` — **Workflow Model**
  - aliases: workflow steps, packet-plan reconcile, reconciliation loop
  - keywords: capture repo facts, enrich diff, reconcile plan, run validation, assemble review
  - source_refs: repo-control-plane.template.yaml, repo_workflow_control_plane.md, semantic_anchor_catalog.json
  - coverage_hint: Desired-vs-observed reconciliation and step ordering.
- `token_burn_model` — **Token-Burn Model**
  - aliases: token burn, guardrails, cost reduction
  - keywords: recurring reconstruction, repo context, artifact-first, LLM-last, small deterministic surfaces
  - source_refs: Token-burn_Guardrail_Evaluation.md, repo_workflow_control_plane.md, scm-eval.md
  - coverage_hint: Why token burn happens and which architectural moves reduce it.
- `adapter_and_tool_roles` — **Adapter and Tool Roles**
  - aliases: tooling roles, adapters, runtime roles
  - keywords: bashly, just, mise, gix, sem, hk, python, just-mcp
  - source_refs: semantic_anchor_catalog.json, semantic_anchor_summary.md, integrated-architecture.md, hk_Repo_Analysis.md
  - coverage_hint: Preferred role for each major surface without elevating tools into authority.
- `policies` — **Policies**
  - aliases: rules, enforcement, LLM-last policy
  - keywords: facts first, read-first write-late, projection over manual sync, anti-patterns
  - source_refs: repo-control-plane.template.yaml, Token-burn_Guardrail_Evaluation.md, integrated-architecture.md
  - coverage_hint: Operating rules, enforcement intent, and anti-pattern avoidance.
- `projections` — **Projections**
  - aliases: generated config, projection targets, authority-derived config
  - keywords: hk.pkl, mise.toml, just/, authority-derived
  - source_refs: repo-control-plane.template.yaml, semantic_anchor_summary.md, hk_Repo_Analysis.md
  - coverage_hint: What is projected from authority and why manual sync is disallowed.
- `open_questions` — **Open Questions**
  - aliases: conflicts, unresolved tensions, decisions pending
  - keywords: bashly scope, semantic diff trigger, github staging, evidence gates, optional MCP surfaces
  - source_refs: integrated-architecture.md, repo_workflow_control_plane.md, Token-burn_Guardrail_Evaluation.md, marimo-artifacts.md
  - coverage_hint: Useful disagreements preserved instead of silently flattened.
- `non_goals` — **Non-Goals**
  - aliases: not in scope, deprioritized, anti-goals
  - keywords: do not mirror all git, do not flatten to many tools, do not make adapters authority
  - source_refs: repo-control-plane.template.yaml, integrated-architecture.md, Token-burn_Guardrail_Evaluation.md
  - coverage_hint: Explicit boundary conditions and first-slice exclusions.
- `glossary` — **Glossary**
  - aliases: terms, normalized vocabulary, canonical terminology
  - keywords: anchors, normalized terms, stable naming
  - source_refs: semantic_anchor_summary.md, semantic_anchor_catalog.json
  - coverage_hint: One preferred name per concept.
- `source_map` — **Source Map**
  - aliases: appendix, material contributors, traceability
  - keywords: source coverage, used_for, traceability
  - source_refs: problem_set.md, parsed_corpus_index.json, semantic_anchor_catalog.json
  - coverage_hint: Which sources materially contributed to which normalized sections.

## Purpose (`purpose`)

Establish an approval-first, normalized proposal baseline before repo-specific implementation pressure hardens ad hoc decisions.

This proposal exists to turn a heterogeneous archive of notes, living-document fragments, tool observations, and workflow sketches into one reviewable control-plane document. The intended result is not an implementation bundle. It is a stable architectural baseline that defines controller responsibility, authority placement, execution planes, artifact roles, and projection targets before deeper repo-specific work begins.

The controller is responsible for reconciling canonical repo facts, diff facts, validation outputs, desired workflow state, observed workflow state, and review artifacts through deterministic flows. It is explicitly not responsible for replacing Git wholesale, turning exploratory notebook work into the release plane, or allowing convenience tooling to become architectural authority.

### Approval-First Baseline (`approval_first_baseline`)

The first deliverable is a normalized proposal surface that can be approved as structure: semantic anchors, manifest shape, workflow model, artifact inventory, and authority boundary. Only after that baseline is accepted should implementation-specific controller work expand.

**source_refs:** problem_set.md, repo-control-plane.template.yaml

**normalized_terms:** authority.kernel, artifact.workflow_state, policy.llm_last

## Problem Statement (`problem_statement`)

The source archive repeats the same architectural concerns under different names, which invites drift and repeated conversational reconstruction.

The archive distributes core concerns across multiple files and formats: authority, orchestration, repo state, semantic diffing, validation, workflow state, review packaging, and narrative synthesis. Without normalization, the same concept is repeatedly restated with different wording, tool choices are mistaken for authority, and workflow logic is rebuilt conversationally instead of executed from durable artifacts.

The architectural problem is therefore not only fragmentation of notes. It is recurring semantic drift. Similar ideas are expressed through overlapping labels such as repo truth, repo state, diff state, packet state, task plane, notebook plane, hook config, and workflow control. A direct file-by-file summary would preserve that duplication. A control-plane proposal requires one stable vocabulary and one stable section ordering so the same meaning can be retrieved, reviewed, and implemented consistently.

### Why Semantic Normalization Is Required (`why_semantic_normalization_is_required`)

Semantic anchors are required because they collapse synonymous ideas into canonical concepts, separate authority from adapters and tools, distinguish durable artifacts from exploratory material, and map workflows to inputs, outputs, and enforcement points.

**source_refs:** problem_set.md, parsed_corpus_index.json, project_thread_consolidation.md

**normalized_terms:** authority.kernel, plane.control.deterministic, artifact.review_packet

## Design Center (`design_center`)

The proposal centers on authority-above-adapters, deterministic execution, artifact-first workflows, and explicit token-burn reduction.

The design center is stable across the normalized material:
1. Authority stays above adapters.
2. Deterministic outside, programmable inside.
3. Evidence before narrative.
4. Read-first and write-late.
5. Projection over manual sync.
6. LLM use remains last-mile only.
7. Token-burn reduction is a primary architectural objective, not an optimization pass.

In practice, this means the control plane prefers durable facts over repeated prose, thin local adapters over large integration boundaries, and small replayable surfaces over free-form tool exposure. The desired operating character is a thick domain core governed by contracts and legality rules, with bounded adapters and runtimes underneath.

### Evidence Before Narrative (`evidence_before_narrative`)

Repo state, diff state, packet state, validation state, and workflow state are captured as structured artifacts first. Narrative synthesis is permitted only after those facts exist and have passed normalization or gating.

### One Preferred Name per Concept (`one_preferred_name_per_concept`)

Historical wording such as repo truth is normalized to canonical repo facts: Git object, worktree, and revision facts captured through the preferred local adapter, gix.

**source_refs:** problem_set.md, Token-burn_Guardrail_Evaluation.md, integrated-architecture.md, semantic_anchor_summary.md

**normalized_terms:** authority.kernel, policy.llm_last, projection.config, adapter.git.gix, plane.control.deterministic

## Authority Model (`authority_model`)

Contracts, legality, projection, and drift control live in the kernel authority; tools and adapters operate under that authority and never replace it.

Authority is concentrated in the kernel. The authority surface governs contracts, legality rules, projection logic, and drift control. The manifest template and schema make that explicit: contracts define boundary objects, legality rules constrain multi-document or cross-artifact composition, projection material renders derived config and surfaces, and drift-control checks verify parity between authority and projected outputs.

Adapters, runtimes, MCP surfaces, notebooks, hook executors, and environment managers are not authority. They are bounded execution or inspection surfaces that consume authority-derived intent. Projected configuration such as hk.pkl or mise.toml is downstream of authority.kernel and projection.config. It is not hand-maintained as the source of truth.

### Authority vs Adapters (`authority_vs_adapters`)

The authority boundary separates normative control from operational access. The kernel decides what is legal, required, or projected. Adapters provide repo facts, diff enrichment, validation, or remote workflow state, but none of them decide policy.

### Drift Control (`drift_control`)

Drift control exists to prevent renamed, missing, or manually edited projected surfaces from quietly diverging from authority. Parity checks and projection verification are part of the authority model, not optional hygiene.

**source_refs:** repo-control-plane.template.yaml, repo-control-plane-manifest.schema.json, semantic_anchor_catalog.json, hk_Repo_Analysis.md

**normalized_terms:** authority.kernel, projection.config, tool.hk, tool.mise

## Execution Planes (`execution_planes`)

The architecture is split into a public control plane, a deterministic task plane, and an exploratory workspace plane with explicit handoff boundaries.

The public control plane is the stable human- and agent-facing entry surface for invoking repo workflows. The deterministic task plane is the repeatable, scriptable, reviewable, CI-friendly lane for repo automation and artifact generation. The exploratory workspace plane is the mutable lane for notebook work, inspection, and evidence development before promotion.

The key boundary is that exploratory work may inform deterministic execution, but it does not replace it. The notebook runtime belongs in the exploratory workspace plane. Deterministic repo verbs, repo state capture, validation, and reconciliation remain outside ACP-like mutation flows and outside broad MCP sprawl.

### Public Control Plane (`public_control_plane`)

The public plane exposes stable repo verbs. The normalized material converges on just as the repo verb layer, with bashly optionally above it as a human-facing CLI front door.

### Deterministic Task Plane (`deterministic_task_plane`)

This plane contains repeatable repo-state capture, diff enrichment, validation, plan reconciliation, review-packet assembly, and replayable automation. If a capability must be repeatable, scriptable, reviewable, and CI-friendly, it belongs here.

### Exploratory Workspace Plane (`exploratory_workspace_plane`)

This plane supports marimo-style runtime exploration, notebook analysis, context development, and human-readable evidence generation. It is not the build, release, or policy plane.

**source_refs:** semantic_anchor_summary.md, integrated-architecture.md, marimo_control_plane_map.md

**normalized_terms:** plane.control.public, plane.control.deterministic, plane.workspace.exploratory, runtime.marimo

## Git Realization Model (`git_realization_model`)

Git realization is explicit: authority defines constraints, bounded execution realizes change in packet-scoped branches/worktrees, and promotion replays gates on main.

Canonical repo facts are Git object, worktree, and revision facts obtained through the preferred local adapter, gix. The control plane does not mirror all Git. It reads a narrow set of primitives—head, status, changed files, branches, revision resolution—and uses those facts as the base for all higher artifact construction.

Realization proceeds through three lanes. The contract lane defines legality, workflow rules, and projected surfaces. The bounded batch lane performs packet-bound change realization in a worktree or branch with deterministic checks and micro-commit checkpoints. The promotion lane promotes the resulting patch to main, replays required gates on main, and then closes the loop by reconciling packet-run, workflow-state, and review artifacts.

### Contract Lane (`contract_lane`)

Authority defines admissibility, desired workflow state, projection targets, and gating rules. This lane changes slowly and governs the rest of realization.

### Bounded Batch Lane (`bounded_batch_lane`)

Patch work happens in a packet-bound branch or worktree. The batch is intentionally bounded, checked by deterministic tools, and punctuated by micro-commit checkpoints so state is captured incrementally instead of reconstructed after the fact.

### Promotion Lane (`promotion_lane`)

Promotion moves accepted change to main through the expected branch, PR, or merge path. Gates are replayed on main so promotion is validated in the canonical target context rather than trusted solely because an isolated worktree passed earlier checks.

### Diff Scenarios (`diff_scenarios`)

For a local owned repo, pre-patch exploration may stay lightweight and exploratory, while post-patch validation produces canonical diff-state plus semantic enrichment. For remote or non-owned contexts, semantic diff may remain exploratory and should not claim local authority.

**source_refs:** repo_workflow_control_plane.md, Token-burn_Guardrail_Evaluation.md, scm-eval.md, git.md

**normalized_terms:** adapter.git.gix, artifact.repo_state, artifact.diff_state, artifact.packet_run, artifact.workflow_state

## Artifact Model (`artifact_model`)

Structured artifacts carry desired state, observed state, validation, review, and promoted evidence so recurring workflow meaning is not rebuilt conversationally.

The artifact model is the center of the proposal. Each recurring concern gets a durable artifact with a clear producer and consumer role. Repo facts and diff facts are separate. Desired workflow intent and observed execution state are separate. Validation output is separate from review packaging. Evidence bundling is separate from narrative rendering.

This separation prevents conversational collapse where a single free-form summary tries to stand in for repo status, changed files, validation results, plan state, and human-readable review all at once.

### Artifact Roles (`artifact_roles`)

repo_state captures canonical repo facts. diff_state combines canonical changed-file truth with semantic enrichment. packet_plan is desired-state workflow intent. packet_run is observed execution state subordinate to the plan. workflow_state captures controller and GitHub transition state. validation_report captures deterministic checks. review_packet assembles facts for review. evidence_bundle packages promoted machine-readable and human-readable outputs.

### Evidence Bundle Role (`evidence_bundle_role`)

The evidence bundle is the promoted package for review and traceability. It may include exploratory notebook material, but only as bundled evidence alongside machine-readable promoted artifacts and required environment or verification material.

**source_refs:** repo-control-plane.template.yaml, semantic_anchor_summary.md, repo_workflow_control_plane.md, marimo-artifacts.md

**normalized_terms:** artifact.repo_state, artifact.diff_state, artifact.packet_plan, artifact.packet_run, artifact.workflow_state, artifact.validation_report, artifact.review_packet, artifact.evidence_bundle

## Workflow Model (`workflow_model`)

The normalized workflow is packet-plan-driven reconciliation from repo fact capture through review-packet assembly and LLM-last narrative synthesis.

The main workflow pattern is desired-state reconciliation. A packet_plan defines what should exist or be true. The system then captures repo facts, enriches diff facts, reconciles desired and observed workflow state, runs deterministic validation, assembles a review packet, and only then permits narrative edge rendering.

Packet-runs are subordinate to packet-plans. They are not free-floating session summaries. They record the observed execution state of a governed batch: branch or worktree lifecycle, validation outputs, review status, and workflow reconciliation.

### Core Steps (`core_steps`)

The manifest template already suggests the stable step order: capture repo facts, enrich diff, reconcile plan, run validation, assemble review, and perform residual narrative synthesis at the edge.

### Desired vs Observed (`desired_vs_observed`)

Desired-state artifacts define intent. Observed-state artifacts record what actually happened. The controller reconciles the two rather than inferring desired state from observed state after the fact.

**source_refs:** repo-control-plane.template.yaml, repo_workflow_control_plane.md, semantic_anchor_catalog.json

**normalized_terms:** artifact.packet_plan, artifact.packet_run, artifact.workflow_state, artifact.review_packet, policy.llm_last

## Token-Burn Model (`token_burn_model`)

Token burn is treated as a control-plane failure mode caused by repeated reconstruction of known state and by overexposed tool surfaces.

The proposal makes token-burn reduction a first-class architectural concern because the same repo and workflow facts were repeatedly being reconstructed in prose. High-cost repetition appears when a system must restate repo status, re-explain changed files, re-derive workflow stage, reinterpret validation results, or repeatedly recall which tool owns which responsibility.

The control plane reduces that burn by keeping a small public command surface, capturing canonical repo and diff artifacts once, separating desired from observed state, projecting config instead of hand-syncing it, and deferring LLM usage until only residual synthesis remains.

### Primary Token Burners (`primary_token_burners`)

Primary burners include recurring repo-context restatement, conversational reconstruction of packet-run state, repeated diff interpretation, manual workflow reconciliation across repo and GitHub, and tool-boundary confusion caused by too many overlapping surfaces.

### Reduction Moves (`reduction_moves`)

The main reduction moves are artifact-first flows, LLM-last ordering, narrow adapter APIs, deterministic replay, projection over manual sync, and promotion of evidence bundles instead of session-only narratives.

**source_refs:** Token-burn_Guardrail_Evaluation.md, repo_workflow_control_plane.md, scm-eval.md

**normalized_terms:** policy.llm_last, artifact.repo_state, artifact.packet_run, plane.control.deterministic

## Adapter and Tool Roles (`adapter_and_tool_roles`)

Each tool or adapter has a bounded role; the architecture depends on keeping those roles narrow and non-authoritative.

The role model is explicit. bashly is the stable human-facing CLI front door when present. just is the repo verb layer and orchestration graph. mise is the execution substrate for tools, tasks, and runtime setup. runtime.python is the primary orchestration runtime. gix is the preferred local access adapter for canonical repo facts. sem is the diff enrichment lens. hk is the changed-file validation executor under just and mise. adapter.github handles remote workflow and PR or issue reconciliation. just-mcp, where used, exposes a small deterministic verb surface rather than one MCP tool per recipe.

### Preferred Tool Roles (`preferred_tool_roles`)

The preferred normalization is authority above tools, just above mise, hk under just and mise, gix as canonical repo-fact access, sem as enrichment rather than source of truth, and marimo as exploratory runtime rather than controller.

### Bridge Role (`bridge_role`)

PyO3 plus maturin is the preferred bridge for a Python-first controller because it exposes a small native API to canonical repo operations without turning the controller boundary into a copy of Git.

**source_refs:** semantic_anchor_catalog.json, semantic_anchor_summary.md, integrated-architecture.md, hk_Repo_Analysis.md

**normalized_terms:** tool.bashly, tool.just, tool.mise, tool.hk, runtime.python, runtime.marimo, adapter.git.gix, adapter.diff.sem, adapter.github, interface.just_mcp, bridge.python_rust.pyo3_maturin

## Policies (`policies`)

Operating policies keep structured facts ahead of narrative and prevent tool convenience from becoming architecture.

The governing policy is facts first, rules second, render third, LLM last. That policy is reinforced by read-first and write-late behavior, projection over manual sync, and explicit anti-pattern rejection.

Enforcement intent is straightforward: require structured repo, diff, workflow, and validation artifacts before narrative generation; block adapters and MCP surfaces from becoming policy authority; prefer replayable deterministic tasks for repeatable work; and reject manual maintenance of surfaces that can be projected from authority.

### Anti-Patterns (`anti_patterns`)

Anti-patterns include flattening the repo into dozens of MCP tools, making just, mise, hk, or code-mcp the policy authority, using the exploratory runtime as the build or release plane, mirroring all Git inside the controller boundary, and maintaining projected config by hand.

**source_refs:** repo-control-plane.template.yaml, Token-burn_Guardrail_Evaluation.md, integrated-architecture.md

**normalized_terms:** policy.llm_last, projection.config, authority.kernel

## Projections (`projections`)

Projected surfaces are authority-derived outputs that keep adapters and execution substrates synchronized without granting them authority.

The normalized projection targets are hk.pkl, mise.toml, and just/. Their shared property is that they are derived surfaces. They are generated or verified from authority-controlled structure rather than hand-edited as primary sources.

Projection serves two functions. First, it keeps operator and execution surfaces synchronized with the kernel. Second, it prevents accidental drift where runtime or hook configuration silently overrides policy intent.

### Projection Targets (`projection_targets`)

hk.pkl is projected adapter configuration. mise.toml is projected substrate configuration with explicit task and runtime bindings. just/ is the command-surface or module catalog generated or verified from authority-controlled workflow definitions.

**source_refs:** repo-control-plane.template.yaml, semantic_anchor_summary.md, hk_Repo_Analysis.md

**normalized_terms:** projection.config, tool.hk, tool.mise, tool.just

## Open Questions (`open_questions`)

The normalized document preserves a small set of useful unresolved tensions that still affect first-slice design.

Most duplication collapses cleanly, but several tensions remain useful enough to preserve explicitly. They mainly concern front-door scope, optional surfaces, staging depth, and promotion criteria.

### Front-Door Scope (`front_door_scope`)

Some material frames just as the only top-level public command API, while other material places bashly above just as the stable human-facing front door. The normalized position is that just is the stable repo verb layer; whether bashly is mandatory in the first slice remains open.

### Semantic Diff Trigger Policy (`semantic_diff_trigger_policy`)

The corpus clearly distinguishes canonical repo facts from semantic enrichment, but still leaves open exactly when sem must run versus when it is optional, especially across pre-patch exploratory, post-patch validation, and remote exploratory scenarios.

### GitHub First-Slice Depth (`github_first_slice_depth`)

GitHub orchestration is treated as first-class in the long-term model, but the minimum initial slice could stage it behind local artifact and validation flows.

### Evidence Bundle Promotion Gates (`evidence_bundle_promotion_gates`)

The evidence-bundle pattern is clear, but the exact promotion criteria for exploratory notebook material—especially how much environment capture or verification is required—remain to be fixed.

### Optional MCP Surfaces (`optional_mcp_surfaces`)

The normalized direction favors a small just-mcp surface and treats broader code-mcp or delegate surfaces as optional escape hatches. The precise boundary between essential and optional surfaces should remain explicit.

**source_refs:** integrated-architecture.md, repo_workflow_control_plane.md, Token-burn_Guardrail_Evaluation.md, marimo-artifacts.md

**normalized_terms:** tool.bashly, tool.just, adapter.diff.sem, adapter.github, artifact.evidence_bundle

## Non-Goals (`non_goals`)

The proposal is intentionally narrow in what it refuses to do.

The control plane does not attempt to mirror all of Git in Python or across MCP surfaces. It does not treat adapters, runtimes, projected config, or convenience tooling as policy authority. It does not turn the exploratory workspace plane into the build or release plane. It does not flatten the repo into dozens of tiny tool surfaces. It does not rely on conversational reconstruction where durable artifacts should exist instead.

### First-Slice Exclusions (`first_slice_exclusions`)

Large plugin systems, deep runtime inference, full Git surface replication, and policy encoded inside notebook or hook tooling are outside the initial architectural slice.

**source_refs:** repo-control-plane.template.yaml, integrated-architecture.md, Token-burn_Guardrail_Evaluation.md

**normalized_terms:** authority.kernel, runtime.marimo, tool.hk, interface.just_mcp

## Glossary (`glossary`)

- **authority_kernel** — The canonical authority surface for contracts, legality, projection, and drift control. Aliases: authority.kernel, kernel authority.
- **public_control_plane** — The stable human- and agent-facing command surface for invoking repo workflows. Aliases: plane.control.public, public repo command API.
- **deterministic_task_plane** — The repeatable, scriptable, reviewable lane for repo automation and artifact generation. Aliases: plane.control.deterministic, deterministic local task plane.
- **exploratory_workspace_plane** — The mutable notebook and analysis lane where evidence can be developed before promotion. Aliases: plane.workspace.exploratory, exploratory workspace.
- **canonical_repo_facts** — Git object, worktree, and revision facts treated as the canonical base for repo-state artifacts. Aliases: repo facts, canonical repo truth.
- **gix_adapter** — The preferred thin local adapter for canonical repo facts. Aliases: adapter.git.gix, gix.
- **sem_diff_enrichment** — Semantic enrichment layered on top of canonical changed-file truth. Aliases: adapter.diff.sem, sem.
- **packet_plan** — The desired-state workflow artifact that governs packet-runs and remote workflow reconciliation. Aliases: artifact.packet_plan, packet-plan.
- **packet_run** — The observed execution-state artifact subordinate to a packet plan. Aliases: artifact.packet_run, packet-run.
- **workflow_state** — The structured artifact representing workflow status across controller, repo, and remote workflow surfaces. Aliases: artifact.workflow_state, workflow-state.
- **validation_report** — Structured output from deterministic checks and changed-file validation. Aliases: artifact.validation_report, validation-report.
- **review_packet** — The assembled review artifact built from repo, diff, workflow, and validation facts. Aliases: artifact.review_packet, review-packet.
- **evidence_bundle** — The promoted package containing review material plus machine-readable supporting artifacts and optional exploratory evidence. Aliases: artifact.evidence_bundle, evidence bundle.
- **projection_config** — Authority-derived configuration for adapters and deterministic surfaces. Aliases: projection.config, projected adapter config.
- **llm_last** — The policy that structured facts and rules must exist before residual narrative synthesis uses an LLM. Aliases: policy.llm_last, LLM-last.
- **micro_commit_checkpoint** — A bounded realization checkpoint inside packet-scoped change work used to preserve intermediate state and reduce reconstruction. Aliases: micro-commit checkpoint, checkpoint commit.

## Source Map (`source_map`)

- **problem_set.md** — used_for: purpose, problem_statement, design_center
- **semantic_anchor_summary.md** — used_for: design_center, execution_planes, artifact_model, glossary
- **semantic_anchor_catalog.json** — used_for: authority_model, workflow_model, adapter_and_tool_roles, glossary
- **repo-control-plane.template.yaml** — used_for: purpose, authority_model, artifact_model, workflow_model, policies, projections, non_goals
- **repo-control-plane-manifest.schema.json** — used_for: authority_model, design_center
- **Token-burn_Guardrail_Evaluation.md** — used_for: design_center, git_realization_model, token_burn_model, policies, open_questions, non_goals
- **repo_workflow_control_plane.md** — used_for: git_realization_model, artifact_model, workflow_model, token_burn_model, open_questions
- **scm-eval.md** — used_for: git_realization_model, token_burn_model
- **hk_Repo_Analysis.md** — used_for: authority_model, adapter_and_tool_roles, projections
- **integrated-architecture.md** — used_for: design_center, execution_planes, adapter_and_tool_roles, policies, open_questions, non_goals
- **marimo_control_plane_map.md** — used_for: execution_planes
- **marimo-artifacts.md** — used_for: artifact_model, open_questions
- **git.md** — used_for: git_realization_model, adapter_and_tool_roles
- **project_thread_consolidation.md** — used_for: problem_statement
- **project_thread_consolidation.json** — used_for: problem_statement
- **parsed_corpus_index.json** — used_for: problem_statement, source_map