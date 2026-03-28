# Repo Control Plane Proposal Artifacts

## Proposal Map

Use the proposal set in this order:

1. `problem_set.md`
   - request intent, motivation, constraints, approval questions
2. `semantic_anchor_summary.md`
   - normalized vocabulary and conceptual boundary map
3. `repo-control-plane.template.yaml`
   - proposed controller shape, planes, artifacts, workflows, and policies
4. `git-workflow.md`
   - explicit Git realization choreography and state machine
5. `token-burn-patterns.md`
   - recurring Git-centric token-burn patterns and why artifactization matters
6. `semantic_anchor_catalog.json`
   - detailed anchor definitions and evidence references
7. `repo-control-plane-manifest.schema.json`
   - schema shape for the manifest template

## Section Index

### `problem_set.md`

- Request Intent
- Motivation
- Core Problem
- Why Semantic Anchors Are Required
- Purpose
- Reason for Generating the Schema and Manifest Template First
- Problem Statement
- Constraints
- Non-Goals
- Approval Questions This Problem Set Supports
- Expected Outcome After Approval

### `semantic_anchor_summary.md`

- adapter
- artifact
- authority
- bridge
- interface
- plane
- policy
- projection
- runtime
- tool

### `repo-control-plane.template.yaml`

- controller
- semantic_anchor_refs
- authority
- execution_planes
- git_realization
- substrates
- surfaces
- artifacts
- workflows
- policies
- projections

### `git-workflow.md`

- Purpose
- Core Model
- State Roles
- Canonical Facts and Adapters
- Lane 1: Contract Lane
- Lane 2: Bounded Batch Lane
- Lane 3: Promotion Lane
- State Machine
- Allowed Transitions
- Practical Sequence
- Artifact Mapping
- Token-Burn Reduction Rule

### `token-burn-patterns.md`

- Purpose
- Confirmed Pattern
- Confirmed Recurring Burners
- Confirmed Control Direction
- Git-Centric Operations That Need First-Class Artifacts
- Operational Consequence

## What was done

1. Extracted `living_doc_conso.zip` into:
   - `/mnt/data/living_doc_conso_extracted`
2. Parsed the corpus into a machine-usable index:
   - `parsed_corpus_index.json`
3. Normalized recurring architecture concepts into semantic anchors:
   - `semantic_anchor_catalog.json`
4. Generated first-pass approval artifacts:
   - `repo-control-plane-manifest.schema.json`
   - `repo-control-plane.template.yaml`
5. Added workflow clarification artifacts:
   - `git-workflow.md`
   - `token-burn-patterns.md`
   - `semantic_anchor_summary.md`

## Design center

This proposal normalizes the corpus around a repo control plane with these recurring anchors:

- authority stays above adapters
- Bashly/just/mise define the public and deterministic control surfaces
- Git object/worktree state is canonical repo fact; gix is the preferred local access adapter
- sem is semantic diff enrichment
- hk is a projected validation executor, not authority
- packet-plan drives packet-run reconciliation
- structured artifacts precede narrative output
- LLM usage is last-mile only

## Suggested approval focus

Review the following first:

1. semantic anchor naming and scope
2. manifest top-level shape
3. authority / adapter split
4. artifact inventory
5. workflow step model
6. projection targets (`hk.pkl`, `mise.toml`, `just/`)

## Files

- `README.md`
- `problem_set.md`
- `semantic_anchor_summary.md`
- `git-workflow.md`
- `token-burn-patterns.md`
- `parsed_corpus_index.json`
- `semantic_anchor_catalog.json`
- `repo-control-plane-manifest.schema.json`
- `repo-control-plane.template.yaml`
