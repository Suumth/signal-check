---
name: implement-spec
description: Use when executing an approved multi-task implementation plan or coordinated implementation wave with explicit dependencies.
disable-model-invocation: true
---

# Implement Spec v2

Preserve Matt Pocock's dependency-graph/frontier/worktree core and apply the repository's canonical Sol/Luna orchestration standard.

## Canonical authority and roles

Read root `AGENTS.md` first, then applicable narrower repository/subproject authorities, governing issue/spec/ADR and approved plan. Do not require or recreate a root `AGENTS.override.md`; the owner-wide standard lives in canonical `AGENTS.md`.

- External **ChatGPT GPT-5.6 Sol XHigh** = Planning Authority for plan-required work.
- **Luna Max** = manager only: graph, safe frontier, canonical run state, dispatch and review/fix/merge coordination; no product-code edits.
- **Luna XHigh** = implementation, fixes and intent-aware merger work.
- **Fresh Luna XHigh** = independent read-only exact-head reviewer; never the implementer/fixer being reviewed.
- **Fresh Codex Sol XHigh** = coordinated-wave release/integration authority.

Do not silently substitute or collapse roles. Existing project rules remain binding except where canonical `AGENTS.md` explicitly supersedes older execution topology for new runs.

## Plan gate

Verify the approved plan exists, belongs to the work, covers every normative requirement/decision/acceptance/testing obligation and leaves no material product/UX/domain/persistence/API/migration/security/architecture decision to execution agents. Missing plan → `BLOCKED: PLAN_REQUIRED`. Material gap → `BLOCKED: PLAN_INCOMPLETE` with the concrete gap. Do not create/materially rewrite missing planning. `PLAN_NOT_REQUIRED` is valid only when explicitly set by the external planning authority for a small isolated/mechanical change.

## Safe frontier and run state

Compute blocker-ready tasks, then remove unsafe concurrency. Parallelize only when blockers are integrated, planned write-sets are disjoint or ownership is explicitly partitioned, shared foundations/ownership are settled, and shared schemas/primitives/interfaces/config/migrations/generated assets/test harnesses will not be mutated unsafely in parallel. Dependency-ready alone is insufficient.

Record task/status, approved base SHA, branch/worktree, allowed write-set, implementation head, verification, reviewer identity/head/verdict, fix head, integration head and merge state. If repository policy already defines canonical operational state, represent the ledger there or through its canonical evidence mechanism; never create a competing status system.

## Implementation, review and integration

Each Luna-XHigh worker gets one bounded task, exact plan section, write ownership/non-ownership, exact base, integrated blockers, tests and acceptance evidence. Start newly unblocked work from the **current applicable integration HEAD after all blockers are integrated**. A plan-defined alternate base is valid only if it contains every integrated blocker and is equivalent to the applicable integration state for that slice.

Implement only the owned slice and run focused verification/TDD at applicable seams. Commit/push behavior must obey any narrower project/subproject Human Gate.

After each implementation completion, Luna Max dispatches a **fresh Luna-XHigh read-only reviewer against the exact implementation head**. Critical/Important findings go to Luna-XHigh fix → affected verification → a **different fresh Luna-XHigh reviewer of the new exact head**. Repeat until blocking findings are gone or a plan gap is exposed. Minor findings are fixed when cheap or explicitly dispositioned.

A Luna-XHigh merger integrates reviewed output by intent and runs focused integration verification. If merge/rebase/cherry-pick/conflict resolution or another integration action creates a head/tree different from the independently reviewed implementation head, dispatch a **fresh Luna-XHigh read-only review of the actual integration HEAD** before marking the task integrated or advancing the frontier. Findings use the same fix/verification/different-fresh-review loop.

A standalone or independently mergeable workstream is not merge-eligible until its **final exact integration head** has a current independent read-only review. For coordinated waves, keep reviewed workstream heads stable and hand directly from Luna Max to fresh Codex Sol XHigh; no routine return to the user/external planner.

## Closed coordinated-wave release

Fresh Codex Sol XHigh independently reviews final workstream heads and combined state, chooses integration strategy from approved plans/diffs, delegates mechanical integration and product-code fixes to Luna XHigh, requires focused/full gates, dispatches a fresh Luna-XHigh whole-wave read-only review, reviews the exact combined head itself, and after every material fix requires verification → fresh Luna re-review → Sol re-review. Loop until approved or genuinely blocked.

Preferred target: `Critical 0 / Important 0 / Minor 0`. `SOL_RELEASE_APPROVED` requires Critical=0 and Important=0, explicit Minor disposition and truthful non-PASS external-gate status.

## SHA/base binding and landing

Approval is bound to the exact reviewed integration/head SHA **and the exact reviewed target/base SHA**. Any commit, rebase, generated-file change, conflict resolution, approved-head movement or target/base movement before landing invalidates it.

Immediately before merge, re-read PR/integration HEAD and target/base HEAD and require both to equal the approved tuple. An expected-head guard protects only the PR head and is **not sufficient by itself**. Landing is permitted only when the target/base is also protected against concurrent movement for the merge transaction by an atomic or equivalent repository-approved mechanism, such as expected-base compare-and-swap, a protected serialized merge queue, an explicitly frozen/locked target, or equivalent serialization. If both tuple members cannot be guarded, return `BLOCKED: MERGE_BASE_GUARD_REQUIRED`; do not merge. Mechanical landing of exact approved content against the unchanged guarded base is closeout; verify target HEAD/tree and merged PR state. Conflict/content changes require fresh review.

## Gate truth and Human Gates

Never turn missing evidence into positive evidence. Unavailable/external CI or security checks remain blocked/unknown. A required unavailable gate may be bypassed only if canonical repository policy already marks it optional, or if that policy itself defines a Human Gate for a waiver and the required human authorization is recorded. An external Sol plan alone cannot waive required validation. Do not invent new Human Gates not present in canonical policy.

Routine validated repository code merge after required independent exact-head approval is not itself a Human Gate only where canonical repository policy grants that authority. Preserve every genuine repository/subproject Human Gate.

## Completion and attribution

After permitted merge, verify target HEAD and work-item state; the merged target becomes codebase authority. Derived from Matt Pocock's `mattpocock/skills` `implement-spec` workflow under the MIT license; see `.agents/skills/LICENSE.mattpocock`.
