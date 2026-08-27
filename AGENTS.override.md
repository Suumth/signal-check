# Standard AI Engineering Orchestration

Owner decision: 2026-08-27. This is the repository-level orchestration authority for new implementation runs.

If `AGENTS.md` exists, read it immediately after this file and continue to apply all product, domain, architecture, safety, security, validation, platform, evidence and genuine Human-Gate rules from it. When an older rule conflicts specifically on model selection, delegation topology, review ownership, routine merge ownership, or `implement-spec` orchestration, **this override wins** for new runs. An already active branch/PR may finish under the execution contract it started with unless explicitly restarted under this standard.

## Standard roles

- External **ChatGPT GPT-5.6 Sol XHigh** is Planning Authority for plan-required work and owns the approved plan, dependencies/write-sets, acceptance and gates.
- **Luna Max** is the `implement-spec` manager: task graph, safe frontier, ledger, dispatch and coordination; no product-code edits.
- **Luna XHigh** is the implementation/fix/merger layer.
- Every completed implementation slice gets a **fresh Luna XHigh read-only reviewer**; implementers/fixers never approve their own work.
- Coordinated multi-ticket/multi-PR waves end with a **fresh Codex Sol XHigh** `CODEX_SOL_RELEASE_ORCHESTRATOR`, which reviews the combined state, coordinates Luna fixes/re-reviews, issues SHA-bound approval and coordinates merge of the exact approved head.

Do not silently substitute or collapse roles. If a required model/role is unavailable, report the runtime limitation.

## Plan gate

Plan-required work must reference an approved external Sol-XHigh plan. Missing plan → `BLOCKED: PLAN_REQUIRED`. A material product/UX/domain/persistence/API/migration/security/architecture gap → `BLOCKED: PLAN_INCOMPLETE`. Neither `implement-spec` nor Luna/Sol execution agents create a replacement plan. A small mechanical/isolated change may use `PLAN_NOT_REQUIRED` only when explicitly set by the external planning owner.

## Execution

For approved multi-task work use `.agents/skills/implement-spec/SKILL.md`.

- Treat tasks as a dependency graph and compute a **safe frontier** from blockers plus likely write-set overlap.
- Dependency-ready is not automatically safe to parallelize; serialize shared schemas, central primitives/interfaces, project/config surfaces, migrations, generated assets and shared test harnesses unless ownership is explicitly partitioned.
- Each worker uses an isolated worktree/branch and the latest applicable integration HEAD after blockers are integrated.
- Maintain a resumable ledger with task, base/head SHA, branch/worktree, write-set, verification, reviewer verdict, fix head and merge state.
- Merge by intent, verify integration, then recompute the safe frontier immediately.

## Review and release

Implementation-complete is not release-complete. Task findings follow `Luna fix → verification → different fresh Luna re-review` until no blocking finding remains.

For coordinated waves, after all workstreams are implementation-complete and fresh-Luna-reviewed, Luna Max dispatches fresh Codex Sol XHigh. Do not return to the user/external planner for routine final integration approval. The release loop is `combined review → Luna fix → verification → fresh Luna whole-wave/re-review → Sol re-review` until approved or genuinely blocked.

`SOL_RELEASE_APPROVED` is bound to the exact reviewed SHA. Any commit/rebase/conflict-resolution/generated-file/target-head change invalidates it. Never turn unavailable CI/security evidence into PASS.

After merge, verify the resulting target HEAD, update/close constituent work items, and use that merged HEAD as the authority for subsequent planning.

## Human Gates

For new runs, routine code merge after required validation and independent exact-head approval is not itself a Human Gate, even if an older rule required blanket manual merge approval. Continue to honor genuine project-specific gates for unresolved product/safety/legal/privacy/pricing decisions, destructive or irreversible data actions, credentials/signing, production deployment, publishing/store submission and explicit validation waivers.
