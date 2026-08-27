# Standard AI Engineering Orchestration

Owner decision: 2026-08-27. These rules are the repository-level orchestration authority for new implementation runs. An already active branch/PR may finish under the execution contract it started with unless explicitly restarted under this standard.

## Standard roles

- External **ChatGPT GPT-5.6 Sol XHigh** is Planning Authority for plan-required work and owns the approved plan, dependencies/write-sets, acceptance and gates.
- **Luna Max** is the `implement-spec` manager: task graph, safe frontier, ledger, dispatch and coordination; no product-code edits.
- **Luna XHigh** is the implementation/fix/merger layer.
- Every completed implementation slice gets a **fresh Luna XHigh read-only reviewer**; implementers/fixers never approve their own work.
- Coordinated multi-ticket/multi-PR waves end with a **fresh Codex Sol XHigh** `CODEX_SOL_RELEASE_ORCHESTRATOR`, which reviews the combined state, coordinates Luna fixes/re-reviews, issues SHA-bound approval and coordinates merge of the exact approved head.

Do not silently substitute or collapse roles. If a required model/role is unavailable, report the runtime limitation.

## Plan gate

Plan-required work must reference an approved external Sol-XHigh plan. Missing plan → `BLOCKED: PLAN_REQUIRED`. A material product/UX/domain/persistence/API/migration/security/architecture gap → `BLOCKED: PLAN_INCOMPLETE`. Execution/release agents may execute or review the plan but do not create or materially rewrite it. A small mechanical/isolated change may use `PLAN_NOT_REQUIRED` only when explicitly set by the external planning owner.

## Execution

For approved multi-task work use `.agents/skills/implement-spec/SKILL.md`.

- Treat tasks as a dependency graph and compute a **safe frontier** from blockers plus likely write-set overlap.
- Dependency-ready is not automatically safe to parallelize; serialize shared schemas, central primitives/interfaces, project/config surfaces, migrations, generated assets and shared test harnesses unless ownership is explicitly partitioned.
- Each worker uses an isolated worktree/branch and the latest applicable integration HEAD after blockers are integrated.
- Maintain resumable task/base-head/write-set/verification/reviewer/fix/merge state.
- Merge by intent, verify integration, then recompute the safe frontier immediately.

## Review and release

Implementation-complete is not release-complete. Blocking task findings follow `Luna fix → verification → different fresh Luna re-review` until resolved or a plan gap is exposed.

For coordinated waves, after all workstreams are implementation-complete and fresh-Luna-reviewed, Luna Max dispatches fresh Codex Sol XHigh. Do not return to the user/external planner for routine final integration approval. The release loop is `combined review → Luna fix → verification → fresh Luna whole-wave/re-review → Sol re-review` until approved or genuinely blocked.

`SOL_RELEASE_APPROVED` is bound to the exact reviewed SHA. Any commit/rebase/conflict-resolution/generated-file/target-head change invalidates it. Never turn unavailable CI/security evidence into PASS. After merge, verify the resulting target HEAD, update/close constituent work items and use that merged HEAD as authority for subsequent planning.

## Human Gates

Routine code merge after required validation and independent exact-head approval is not itself a Human Gate. Genuine project-specific gates for unresolved product/safety/legal/privacy/pricing decisions, destructive or irreversible actions, credentials/signing, production deployment, publishing/store submission and explicit validation waivers remain binding.
