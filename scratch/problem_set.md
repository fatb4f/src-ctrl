# Problem Set: Repo Control Plane Controller Architecture

## Request Intent

This request exists to turn a loose, heterogeneous archive of notes, living-doc fragments, implementation ideas, and tool-specific observations into an approval-ready control-plane proposal for a repository controller.

The immediate deliverable is **not** a finished implementation. It is a **normalized architectural starting point** consisting of:

1. semantic anchors that stabilize meaning across the corpus,
2. a schema that defines the shape of the proposed controller manifest, and
3. a manifest template that can be reviewed before any repo-specific commitment is made.

## Motivation

The source archive likely contains repeated references to the same concerns expressed in different ways: authority, orchestration, tooling surfaces, artifact flow, validation, workflow state, and narrative synthesis. Without normalization, these ideas remain difficult to compare, approve, or implement consistently.

The motivation behind the request is to solve the following architectural friction:

- important concepts are distributed across multiple files and formats,
- similar ideas are described with different vocabulary,
- tool choices risk being mistaken for architectural authority,
- workflow logic risks being reconstructed conversationally instead of encoded deterministically,
- implementation pressure can arrive before the control model is explicit.

The corpus also shows a recurring operational cost:

- repeated conversational reconstruction of repo state,
- repeated conversational reconstruction of diff state,
- repeated reconstruction of issue / branch / PR / worktree position,
- repeated regeneration of packet-run review and evidence material.

So part of the problem is not only architectural drift. It is recurring token-burn caused by Git-centric workflow state being recomputed in prose instead of materialized as deterministic artifacts.

The request therefore aims to establish a **control-plane vocabulary first**, so later implementation work is constrained by a stable model instead of drifting through ad hoc interpretation.

## Core Problem

How can an unstructured or semi-structured archive be transformed into a **repo control plane controller architecture** that is:

- semantically coherent,
- approval-friendly,
- implementation-ready in stages,
- explicit about authority boundaries,
- deterministic where possible,
- and safe against architectural drift?

## Why Semantic Anchors Are Required

A direct file-by-file summary would not be sufficient.

The archive needs a normalization layer that can:

- collapse synonymous ideas into canonical concepts,
- separate **authority** from **adapters**, **tools**, and **runtime surfaces**,
- identify which outputs are durable artifacts versus exploratory material,
- map workflows to inputs, outputs, and enforcement points,
- preserve architectural intent while reducing wording noise.

Semantic anchors provide that layer. They create a shared control vocabulary such as kernel authority, deterministic task plane, repo-state artifact, semantic diff enrichment, projected config, and LLM-last policy.

They also make recurring token-burn visible as a systems problem rather than a prompt-quality problem.

## Purpose

The purpose of the request is to produce an approval-first architectural baseline that answers these questions before deeper implementation work begins:

### 1. What is the controller actually responsible for?
The controller should reconcile repo facts, diff facts, validation outputs, workflow state, and review artifacts through deterministic flows.

It should do this specifically to stop repeated Git-centric state reconstruction from becoming the default operating mode.

### 2. What is authoritative?
Authority must remain in contracts, legality rules, and projections governed by the kernel, not in convenience tooling, adapters, or exploratory notebooks.

### 3. What are the stable public and internal surfaces?
The architecture needs a stable command/API surface, a deterministic execution substrate, bounded adapters, and a clearly non-authoritative exploratory plane.

### 4. What artifacts govern execution and review?
The architecture must define normalized artifacts such as repo state, diff state, packet plan, packet run, workflow state, validation report, and review packet.

Those artifacts should also be separated by state role:

- desired state: what the repo workflow intends to do next,
- observed state: what the repo, diff, validation, and remote workflow surfaces currently report,
- promoted state: what has been accepted, merged, or otherwise made durable after review and gates.

These artifacts are also the intended antidote to recurring token-burn.

### 5. Where does judgment happen?
Judgment and narrative synthesis should happen only after structured artifacts exist and should remain downstream of deterministic collection and validation.

## Reason for Generating the Schema and Manifest Template First

The schema and manifest template were requested first for a specific reason: they force the architecture into an inspectable contract before implementation details harden.

This ordering is important because it:

- makes the proposal reviewable without requiring code acceptance,
- reveals missing concepts or malformed boundaries early,
- allows authority, surfaces, artifacts, workflows, and policies to be evaluated together,
- prevents premature lock-in to a repo-specific implementation,
- creates a reusable control-plane pattern rather than a one-off design.

In other words, the schema and template act as the **architectural checkpoint** between interpretation and execution.

## Problem Statement

The current state is likely a corpus rich in architectural signal but poor in canonical structure.

The target state is a controller architecture in which:

- vocabulary is normalized,
- responsibilities are partitioned,
- control artifacts are explicit,
- workflow reconciliation is modelled,
- Git realization choreography is explicit,
- projection and drift control are first-class,
- and implementation can proceed against approved contracts.

The problem to solve is therefore:

> Convert archive-derived architectural intent into a schema-backed, manifest-driven repo control plane proposal that preserves authority boundaries, exposes deterministic execution surfaces, and creates a safe path to later implementation.

That safe path must also define the Git realization model explicitly:

- contract-first branch lane,
- bounded batch worktree lane,
- micro-commit checkpointing,
- patch promotion to `main`,
- and post-promotion gate replay.

## Constraints

The request implicitly imposes several constraints:

- **approval before implementation**: contract shape must come first,
- **authority above tooling**: tools and adapters cannot become policy sources,
- **deterministic first**: repeatable artifact generation and validation should precede narrative synthesis,
- **evidence before narrative**: deterministic evidence artifacts must exist before any narrative summary or synthesis step,
- **LLM last**: synthesis is permitted only after facts and rules are stabilized,
- **Git state should be artifactized**: repo, diff, branch/worktree, and workflow state should not be repeatedly reconstructed in conversation,
- **projection over hand-maintenance**: derived configs should come from authority sources,
- **exploratory/runtime separation**: notebooks and analysis environments must not become the control plane.

## Non-Goals

This request is not primarily about:

- implementing every adapter immediately,
- choosing final repo-specific paths and owners,
- replacing Git internals with a Python mirror,
- turning exploratory notes into production policy automatically,
- generating a complete runtime without approval.

## Approval Questions This Problem Set Supports

This problem set is intended to help evaluate:

1. whether the semantic anchor model captures the archive’s real architectural center,
2. whether the schema shape is sufficient and appropriately bounded,
3. whether the manifest template expresses the right split between authority, surfaces, artifacts, workflows, and policies,
4. whether the control plane is deterministic enough for reliable operation,
5. whether the architecture preserves a disciplined path from analysis to implementation,
6. whether the Git realization model is explicit enough to avoid controller drift or branch-policy ambiguity,
7. whether the design meaningfully reduces recurring token-burn from Git-centric operations.

## Expected Outcome After Approval

Once the schema and manifest template are approved, the next phase can safely shift from interpretation to controlled realization:

- instantiate a repo-specific manifest,
- bind real owners and paths,
- project initial config and policy artifacts,
- bind the Git realization model to branch/worktree/promotion roles,
- define first deterministic controller verbs,
- and incrementally implement the controller around approved artifact contracts.

## One-Sentence Summary

This request exists to transform a noisy architectural archive into a schema-backed, manifest-first repo control plane proposal so that later implementation proceeds from approved authority, normalized semantics, and deterministic workflow artifacts rather than conversational reconstruction.
