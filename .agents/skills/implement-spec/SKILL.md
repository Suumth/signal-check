---
name: implement-spec
description: Use when executing an approved multi-task implementation plan or coordinated implementation wave with explicit dependencies.
disable-model-invocation: true
---

# Implement Spec v2

Preserve Matt Pocock's task-graph/frontier/worktree core and apply the repository standard in `AGENTS.override.md`.

## Roles

- Planning Authority: external ChatGPT GPT-5.6 Sol XHigh.
- Manager: Luna Max; owns graph/frontier/ledger/dispatch/review-fix-merge coordination and writes no product code.
- Implementer/fix/merger: Luna XHigh.
- Task reviewer: fresh Luna XHigh, read-only, never the implementer/fixer being reviewed.
- Coordinated-wave Release Authority: fresh Codex Sol XHigh `CODEX_SOL_RELEASE_ORCHESTRATOR`.

Read the override, existing `AGENTS.md` when present, governing issue/spec/ADR and approved plan before dispatch.

## Plan gate

Verify the plan exists, belongs to the work, covers every normative requirement/decision/acceptance/testing obligation, and leaves no material product/UX/domain/persistence/API/migration/security/architecture decision to the implementation agents.

Missing required plan → `BLOCKED: PLAN_REQUIRED`. Material planning gap → `BLOCKED: PLAN_INCOMPLETE` with the concrete gap. Do not create/rewrite the plan inside `implement-spec`. `PLAN_NOT_REQUIRED` is valid only when the external planning owner explicitly sets it for a small mechanical/isolated change.

## Safe frontier

Compute blocker-ready tasks, then remove unsafe write overlap. Parallelize only when blockers are integrated and write ownership is disjoint or explicitly partitioned. Shared schemas, central primitives/interfaces, project/config, migrations, generated assets and shared test harnesses are serialized unless the plan cleanly splits ownership.

Maintain a resumable ledger with task/status, approved base, branch/worktree, write-set, implementation head, verification, reviewer verdict/head, fix head and integration/merge state.

## Worker loop

Each Luna-XHigh worker gets one bounded task, exact plan section, allowed/non-owned write surfaces, exact base, integrated blocker commits, required tests and acceptance evidence. Newly unblocked workers start from the latest applicable integration HEAD after blockers are integrated, not a stale branch.

Implement only the owned slice, use TDD at applicable stable seams, run focused verification, commit, and report the exact head plus evidence.

After every implementation, Luna Max dispatches a **fresh read-only Luna XHigh reviewer** against that exact head. Critical/Important findings go to a Luna-XHigh fix worker, then verification and a **different fresh reviewer** of the new exact head. Repeat until blocking findings are gone or a plan gap is exposed. Independent fixes may run concurrently only with safely disjoint write-sets.

A Luna-XHigh merger integrates reviewed work **by intent** against the plan/spec and current integrated behavior. Run focused integration verification before marking the task integrated. Recompute the safe frontier immediately from the actual new integration HEAD.

## Workstream gate

Implementation-complete requires every plan task integrated, complete plan/spec coverage, truthful required checks, no unresolved Critical/Important fresh-Luna findings, satisfied acceptance evidence, and a recorded exact integration head. A coordinated wave does not become release-complete merely because each issue PR is individually ready.

## Closed wave release

When all coordinated workstreams are implementation-complete and Luna-reviewed, Luna Max MUST dispatch a **fresh Codex Sol XHigh** `CODEX_SOL_RELEASE_ORCHESTRATOR`; do not return to the user/external planning owner for routine final integration approval.

Sol independently reviews all final workstream heads and the combined integrated head, chooses integration strategy, delegates mechanical merges and product-code fixes to Luna XHigh, requires focused/full gates plus a fresh Luna whole-wave read-only review, and after every material fix requires verification → fresh Luna re-review → Sol re-review.

Product code remains Luna-XHigh work; Sol owns release judgment and coordination. Preferred target: `Critical 0 / Important 0 / Minor 0`. `SOL_RELEASE_APPROVED` requires at least Critical=0 and Important=0, explicit Minor disposition, and truthful handling of every non-PASS external gate.

Approval is exact-SHA-bound. Any commit, rebase, generated-file change, conflict resolution or target-head movement invalidates approval and requires review of the new head. Use an expected-head guard for mechanical merge where supported.

Never relabel unavailable/external CI or security evidence as PASS. If policy does not permit release with the recorded blocker, return `BLOCKED: EXTERNAL_GATE`.

After merge, verify the resulting target HEAD, update/close constituent work items, and make that merged HEAD the authority for the next planning cycle.

Routine validated code merge is not itself a Human Gate; genuine repository-specific gates for unresolved product/safety/legal/privacy/pricing decisions, destructive/irreversible actions, credentials/signing, production deployment, publishing/store submission and validation waivers remain binding.

## Upstream attribution

Derived from Matt Pocock's `mattpocock/skills` `implement-spec` workflow under the MIT license. See `.agents/skills/LICENSE.mattpocock`.
