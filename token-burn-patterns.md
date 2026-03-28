# Recurring Token-Burn Patterns

## Purpose

This note records the recurring token-burn patterns that show up in the scratchpad corpus and conversation-derived semantic anchors.

The point is to distinguish:

- generic architectural cleanup, from
- the specific recurring Git-centric operations that keep forcing expensive conversational reconstruction.

## Confirmed Pattern

The repeated problem is not “Git is hard.”

It is that Git-centric operational state is being re-derived in conversation instead of being captured once as deterministic structured artifacts.

The recurring burn pattern is:

1. reconstruct repo state
2. reconstruct diff state
3. reconstruct issue / branch / PR / worktree state
4. reconstruct desired packet/workflow intent
5. reconstruct review/evidence outputs
6. only then attempt a decision

That is the expensive loop.

## Confirmed Recurring Burners

### 1. Repo-state re-derivation

Canonical facts such as:

- HEAD
- branch
- changed files
- revision resolution
- worktree status

keep getting re-explained in prompts rather than emitted as a stable `repo_state` artifact.

### 2. Diff-state re-derivation

Changed-file truth and semantic delta interpretation keep being recomputed conversationally instead of once through:

- canonical changed-file capture
- semantic diff enrichment
- normalized diff-state output

### 3. Desired-state drift

Without an explicit desired-state packet or plan artifact, each turn re-derives:

- what the branch/worktree should look like
- what issue/PR state is required
- what batch is being executed
- what counts as completion

This is where branch-policy ambiguity turns directly into token burn.

### 4. Branch/worktree lifecycle reconstruction

The corpus repeatedly points at:

- issue state
- branch state
- PR state
- local worktree state

as observed runtime state that should be reconciled against a plan.

When that is not explicit, the branch/worktree lifecycle is re-inferred every time.

### 5. Post-run review regeneration

Review and validation outputs keep being regenerated from prose memory rather than from packet-run and validation artifacts.

That causes repeated synthesis over already-known facts.

### 6. Evidence assembled too late

If evidence is not assembled deterministically before narrative synthesis, the system burns tokens repeatedly assembling the same factual basis through discussion.

## Confirmed Control Direction

The normalized corpus direction is:

- packet-plan = desired state
- packet-run = observed execution state
- repo state, diff state, workflow state, and validation outputs become structured artifacts
- review/evidence artifacts are assembled deterministically
- LLM use is residual only

In short:

- structured artifacts replace repeated prose
- deterministic reconciliation replaces repeated Git/context narration

## Git-Centric Operations That Need First-Class Artifacts

These are the recurring Git-centric operations that should stop being conversational:

- repo status capture
- revision resolution
- branch/worktree lifecycle capture
- issue/PR reconciliation
- changed-file capture
- semantic diff enrichment
- bounded-batch execution status
- validation output capture
- review packet assembly
- evidence bundle assembly

## Operational Consequence

The Git workflow should not just define branch roles and promotion rules.

It should also explicitly name which Git-centric states become artifacts, because that is the actual mechanism that drives token burn down.

Without that, even a formally correct branch model will still force expensive repo-context reconstruction.

## Short Version

The recurring token-burn pattern is:

- repeated conversational reconstruction of repo, diff, branch/worktree, and packet-run state

The control-plane fix is:

- deterministic artifacts first
- reconciliation second
- narrative last
