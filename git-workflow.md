# Git Realization Workflow

## Purpose

This document defines the Git realization model for the repo control plane.

It closes the gap between:

- approval-first controller contracts, and
- actual branch, worktree, validation, and promotion behavior in a live repo.

The main purpose is not only branch discipline. It is to stop recurring token burn caused by repeated conversational reconstruction of:

- repo state
- diff state
- issue / branch / PR / worktree position
- desired packet intent
- validation and evidence basis

The workflow therefore has to define both:

- Git choreography, and
- the artifacts that make that choreography deterministic.

## Core Model

The Git model is:

- contract first
- packet-plan driven
- bounded-batch executed
- patch promoted
- gate replayed on `main`

It has three lanes:

1. contract lane
2. bounded batch lane
3. promotion lane

These lanes are not just branch names. They are different state roles in the control plane.

## State Roles

The workflow uses three state roles:

- desired state
- observed state
- promoted state

### Desired state

Desired state is captured by `packet_plan`.

It defines:

- what batch is being executed
- what issue / branch / PR / worktree shape is expected
- what contract basis applies
- what counts as completion
- what promotion target is allowed

### Observed state

Observed state is captured by:

- `repo_state`
- `diff_state`
- `packet_run`
- `validation_report`
- `workflow_state`

Observed state answers:

- what Git facts currently exist
- what changed
- what worktree is active
- what validation has passed or failed
- what review and promotion position the batch is in

### Promoted state

Promoted state is the durable accepted result after patch promotion and post-promotion gate replay on `main`.

Promotion evidence is captured by:

- promoted commit
- patch identity
- replayed gate results
- deterministic `evidence_bundle`

## Canonical Facts and Adapters

Git object state, worktree state, and revision state are the canonical repo facts.

`gix` is the preferred local adapter for reading those facts.

This matters because the Git workflow must not smuggle implementation authority into an adapter:

- Git fact is canonical
- `gix` is the access path
- `sem` enriches diffs
- `hk` executes validation
- `just` and `mise` orchestrate deterministic local tasks

## Lane 1: Contract Lane

The contract lane defines or changes the rules that bounded batches must obey.

### Branch role

- role: `contract`
- base: `main`
- purpose: introduce or amend normative workflow and validation surfaces before execution waves begin

### Allowed changes

- contracts
- schemas
- legality rules
- workflow gates
- validation surfaces
- projection contracts
- promotion-policy contracts

### Required artifacts

At minimum, the contract lane should produce or amend:

- contract package
- gate definitions
- validation surfaces
- projection definitions

### Required gates

- authority gate
- contract package gate

### Exit condition

The contract branch is merged to `main` before new bounded-batch implementation waves begin.

The contract lane does not carry the main implementation burden for a batch. It establishes the basis the batch must bind to.

## Lane 2: Bounded Batch Lane

The bounded batch lane executes one planned wave of work against an approved contract basis.

Each bounded batch is a single controlled realization unit.

### Worktree rule

- one integration worktree per bounded batch

The worktree is an execution surface, not an authority surface.

### Batch basis

Every bounded batch must bind:

- `bounded_batch_id`
- base `main` commit
- contract basis reference
- issue / plan basis
- target scope
- intended patch outcome

This binding is the minimum deterministic context required to stop re-deriving the batch in prose.

### Required artifacts

Each bounded batch should maintain:

- `packet_plan` as desired state
- `repo_state` as observed Git fact
- `diff_state` as observed change fact
- `packet_run` as observed execution state
- `validation_report` as observed validation result
- `workflow_state` as observed gate and review position

### Micro-commit checkpoint rule

Within the worktree:

- use micro commits
- each micro commit represents one checkpointable slice
- each checkpoint must preserve a coherent, testable state

Good checkpoint slices are:

- declare one policy surface
- add one validator
- add one schema or contract
- materialize one derived artifact family
- re-key one slice from draft state to admitted contract state
- update one gate or promotion binding

### Push grouping rule

Checkpoint commits may be grouped into a bounded batch wave and pushed as reviewable progress.

The grouping rule is:

- group only coherent slices
- do not hide unrelated work in one checkpoint push
- every pushed group must preserve enough state to rerun deterministic gates

### Batch lane objective

The batch lane exists to keep:

- blast radius small
- review progression explicit
- rollback local
- promotion decision narrow

## Lane 3: Promotion Lane

Promotion moves accepted bounded-batch work onto `main`.

Promotion is by patch, not by treating the branch history itself as authority.

### Promotion rule

- promotion mode: patch promotion
- target: `main`
- direct branch-history promotion is not the authority model

### Required pre-promotion gate

- artifact conformance gate

This gate verifies that the bounded batch still conforms to the approved contract basis and required artifact rules.

### Promotion decision

After artifact conformance:

- promote patch to `main`, or
- close batch without promotion

### Post-promotion gate replay

After promotion to `main`, rerun:

- main authority gate
- main contract package gate
- main artifact conformance gate

Promotion is complete only if the promoted result still satisfies the repo gates on `main`.

## State Machine

The Git workflow state machine is:

1. `CONTRACT_DRAFT`
2. `CONTRACT_APPROVED`
3. `BATCH_PLANNED`
4. `BATCH_WORKTREE_ACTIVE`
5. `BATCH_CHECKPOINTED`
6. `BATCH_VALIDATED`
7. `PROMOTION_PENDING`
8. `PROMOTED_TO_MAIN`
9. `MAIN_REPLAY_VALIDATED`
10. `CLOSED`

### State meanings

#### `CONTRACT_DRAFT`

Contract surfaces are being introduced or revised on the contract lane.

#### `CONTRACT_APPROVED`

Authority and contract-package gates passed, and the contract basis is available on `main`.

#### `BATCH_PLANNED`

A `packet_plan` exists with:

- bounded batch id
- contract basis
- scope
- intended worktree and promotion target

#### `BATCH_WORKTREE_ACTIVE`

The bounded batch worktree exists and observed state capture has begun.

#### `BATCH_CHECKPOINTED`

One or more coherent micro-commit slices have landed and the batch has reviewable intermediate state.

#### `BATCH_VALIDATED`

The batch passed artifact conformance and any required validation checks in the worktree lane.

#### `PROMOTION_PENDING`

The batch is accepted locally and waiting on explicit promotion decision.

#### `PROMOTED_TO_MAIN`

The patch was applied to `main`.

#### `MAIN_REPLAY_VALIDATED`

Post-promotion gates passed on `main`.

#### `CLOSED`

The batch is complete, either by accepted promotion or explicit non-promotion closure.

## Allowed Transitions

- `CONTRACT_DRAFT -> CONTRACT_APPROVED`
- `CONTRACT_APPROVED -> BATCH_PLANNED`
- `BATCH_PLANNED -> BATCH_WORKTREE_ACTIVE`
- `BATCH_WORKTREE_ACTIVE -> BATCH_CHECKPOINTED`
- `BATCH_CHECKPOINTED -> BATCH_VALIDATED`
- `BATCH_VALIDATED -> PROMOTION_PENDING`
- `PROMOTION_PENDING -> PROMOTED_TO_MAIN`
- `PROMOTION_PENDING -> CLOSED`
- `PROMOTED_TO_MAIN -> MAIN_REPLAY_VALIDATED`
- `MAIN_REPLAY_VALIDATED -> CLOSED`

### Transition guards

Transitions require:

- no bounded batch without approved contract basis
- no promotion without artifact conformance
- no closure as promoted without main gate replay

## Practical Sequence

1. revise or define contract surfaces on a contract branch
2. pass authority and contract-package gates
3. merge contract basis to `main`
4. create `packet_plan`
5. create one bounded-batch integration worktree
6. capture initial `repo_state`, `diff_state`, and `workflow_state`
7. execute checkpoint slices as micro commits
8. update `packet_run` and `validation_report`
9. pass artifact conformance gate
10. enter promotion decision
11. patch-promote accepted changes to `main`
12. replay gates on `main`
13. assemble deterministic `evidence_bundle`
14. close the bounded batch

## Artifact Mapping

The workflow maps onto the control-plane artifacts like this:

- `packet_plan`
  - role: desired state
  - governs: batch scope, branch/worktree intent, promotion target

- `repo_state`
  - role: observed state
  - captures: HEAD, branch, changed files, worktree facts

- `diff_state`
  - role: observed state
  - captures: canonical changed-file truth and semantic enrichment

- `packet_run`
  - role: observed state
  - captures: bounded-batch execution position and checkpoint progression

- `validation_report`
  - role: observed state
  - captures: gate and validator outcomes

- `workflow_state`
  - role: observed state
  - captures: issue / branch / PR / promotion position

- `evidence_bundle`
  - role: promoted-state basis
  - captures: deterministic review and promotion basis after facts are stable

## Token-Burn Reduction Rule

This model reduces token burn only if the batch does not require repeated conversational reconstruction.

So the Git workflow must ensure that:

- `packet_plan` is created before batch execution
- `repo_state` and `diff_state` are captured deterministically
- `packet_run` and `workflow_state` are updated as the batch progresses
- `validation_report` is emitted before promotion
- `evidence_bundle` is assembled before narrative synthesis

If these artifacts are missing, the branch model alone is not enough. The system will still burn tokens re-deriving state in prose.

## What This Model Prevents

This workflow prevents:

- implementation outrunning contract definition
- worktree history being mistaken for authority
- large opaque change batches
- controller/runtime behavior silently redefining repo policy
- repeated branch/worktree reconstruction
- repeated review/evidence regeneration from memory
- Git choreography being left implicit in conversation history

## Short Version

- contract first
- packet plan defines desired state
- one bounded worktree per batch
- micro commits act as checkpoints
- structured artifacts track observed state
- artifact conformance gates promotion
- patch promotion lands on `main`
- gates replay on `main`
- evidence is deterministic before narrative
