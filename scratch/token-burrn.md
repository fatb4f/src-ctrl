## Thread summary

### 1. Primary direction

The thread converged on a **token-burn guardrail stack** built around:

* **`vfox-bashly`** for the public CLI
* **`just mod`** for internal orchestration topology
* **`mise`** as substrate for tools, tasks, and runtime setup
* **deterministic local tools** underneath, instead of repeated model-driven reconstruction

The design intent is to turn recurring repo and diff workflows into **explicit local commands** rather than re-solving them through prompts.

Bashly is proposed specifically to reduce token burn around shell-centric workflows by turning ad hoc scripts and remembered flag conventions into a stable, inspectable CLI surface.

---

## 2. Control-plane split

### Chosen split

* **Bashly** = the only human-facing entrypoint
* **`just mod`** = internal modular control plane
* **`mise`** = installs tools and runs tasks
* **policy/authority** = stays outside adapters

The thread consistently avoided making low-level tools into their own public surfaces. `hk` in particular was placed **under `just`**, not beside it, and `just-mcp` was kept intentionally small and verb-oriented rather than exposing raw adapter internals. 

### Implication

The stack is meant to look like:

```text
human
  -> Bashly CLI
    -> just modules
      -> mise tasks
        -> gix adapter / sem / hk / python validators
```

---

## 3. Git and repo-state direction

### Accepted direction

A **Python-first controller** should use a **thin Rust adapter** built with:

* **PyO3 + maturin**
* **`gix`** as the preferred local Git/state access adapter

The intended shape is a **thin-extension / thick-domain-core** design with a narrow Python API and no attempt to mirror all of Git. The recommended first functions were small primitives like `head`, `status`, `changed_files`, and revision resolution.

Git object state, worktree state, and revision state remain the canonical repo facts. `gix` is the adapter used to read them efficiently and deterministically.

### Inclusion decision

Include this as an **internal backend dependency**, not as a top-level pillar of the CLI. The thread treated it as the preferred repo-fact access layer that feeds higher-level flows, not as a standalone user-facing product.

---

## 4. Semantic diff direction

### Accepted direction

`sem` was adopted as the **semantic diff lens**.

### Role

* **Git object/worktree state** = canonical repo fact
* **`gix` adapter** = preferred local repo-fact access layer
* **`sem`** = semantic/entity-level diff enrichment

The thread explicitly avoided giving `sem` ownership over repository truth. Its value is in compacting diffs into higher-signal structures for exploration, review prep, and artifact generation.

Marimo was derived from the "code MCPs" direction and belongs in this same execution/analysis category: a programmable analysis surface, not an authority surface.

### Net effect

Instead of sending raw patch hunks downstream, the system should prefer semantic outputs such as changed entities, types, names, paths, and impact metadata.

---

## 5. `mise` + `hk` direction

### Accepted direction

`hk` fits as a **deterministic local execution adapter**, not as control-plane authority.

That role was described very clearly in the uploaded review:

* `hk` sits under `just`
* `mise` owns the tool graph and execution substrate
* `hk.pkl` should be **projected/generated**, not treated as authority
* `just-mcp` should expose small repo verbs, not raw `hk` internals
* `code-mcp` is only for debugging, generation, or migration work 

### Architectural value extracted from `hk`

The high-signal patterns the thread pulled out were:

* **read-first / write-late**
* **file-scoped safe concurrency**
* **typed, explainable configuration**
* **two converging entrypaths**:

  * operator path via `just`
  * git-native path via installed hooks
* **structured report artifacts** for later analysis 

### Key caution

`hk` is useful only if it remains an **adapter**, not a second authority. The thread flagged drift risk between `hk.pkl` and `mise.toml`, so both should be generated from the authoritative kernel/policy layer. 

---

## 6. Scenario model for diffs

The thread settled on a small, reusable set of scenarios.

### Local owned repo

#### Pre-patch exploratory

Use:

* `gix` for repo-fact access
* `sem` for semantic exploration
* `mise` as runner

#### Post-patch validation

Use:

* `hk` for changed-file-aware validation
* `mise` for tool/task execution
* optional `sem` artifact for semantic review output

### Remote repo

#### Exploratory

Use:

* `sem`
* optionally a temp clone/worktree or before/after content pipeline
* generally **not `hk`** by default

### Pattern behind this

The thread identified these flows as **constant, repeatable candidates** for codification into stable CLI verbs and tasks.

They are also recurring token-burn traps when left conversational:

* re-reading repo state
* re-deriving diff state
* re-establishing branch/worktree state
* re-deriving intended packet/plan state
* reassembling validation, review, and evidence state

---

## 7. What was explicitly deprioritized

### Not chosen as first-class

* **`bpkg`** as a central component
* making `hk` the public interface
* making `sem` the Git authority
* mirroring all of Git through Python bindings
* packaging/distribution polish before workflow proof

### Deferred

* broader PyO3 packaging concerns
* richer Git API surface
* anything that introduces a second competing control plane

---

## 8. Core architectural principles that emerged

### Deterministic outside, programmable inside

The repeated pattern was:

* make the boundary explicit
* keep public verbs small and stable
* push work into local deterministic tools
* only escalate to the model where necessary

The recurring cost was not just tool setup. It was repeated conversational reconstruction of repo facts, diff facts, branch/worktree lifecycle, desired packet state, and evidence/review state.

### Read-first / write-late

This became a repo-wide rule, not just an `hk` insight:
inspect early, narrow the mutation set, minimize write windows. 

### Projection over manual sync

Generated/projection-based config was preferred over hand-maintained parallel files:

* `mise.toml`
* `hk.pkl`
* task surfaces
* adapter configs

### Explainability surfaces matter

Config and execution layers should be inspectable and debuggable, not opaque. That principle was explicitly called out as transferable beyond `hk`. 

### Artifacts that eliminate reconstruction

The control-plane answer is to artifactize the state that was otherwise being rebuilt in-thread:

* `packet_plan` = desired state
* `packet_run` = bounded execution instance under a plan
* `repo_state` = observed Git object/worktree facts
* `diff_state` = observed patch/change facts
* `workflow_state` = observed gate/progression facts
* `evidence_bundle` = deterministic validation and review evidence

These artifacts are what actually drive token burn down. Tool choices only matter insofar as they help produce and maintain them cheaply and deterministically.

---

## 9. Final direction in one block

```text
authority plane
  -> contracts / legality / policy boundaries

deterministic execution plane
  -> vfox-bashly public CLI contract
  -> just mod internal orchestration topology
  -> mise tool/task/runtime substrate
  -> gix via PyO3+maturin as preferred local repo-fact adapter
  -> sem semantic diff and review-context enrichment
  -> hk local changed-file hygiene / post-patch validation / hook execution
  -> marimo programmable analysis / judgment aid

promotion plane
  -> packet plan / packet run / evidence bundle / review progression

```

### Git workflow gap

This still does **not** define the Git realization choreography. It names the tool and control layers that should support it.

The missing workflow spec still needs to define:

* contract lane
* bounded batch/worktree lane
* checkpoint micro-commit rule
* patch-promotion rule
* gates before `main`

---

## 10. Concise conclusion

The thread moved toward a **layered local-first guardrail architecture** that should reduce token burn by artifactizing recurring repo and review state.

* **Bashly + just mod** define the stable command surface
* **mise** owns execution substrate
* **Git state** remains canonical repo fact
* **gix** provides preferred local access to that fact set
* **sem** adds semantic diff intelligence
* **hk** handles local validation and hook execution
* **marimo** is a programmable analysis aid, not authority
* **authority remains separate from execution and promotion**
* **packet/evidence artifacts** are the mechanism for reducing reconstruction cost

This note captures the conceptual guardrail stack and recurring token-burn patterns. It is still scratch input to the formal Git workflow definition, not the Git workflow definition itself.
