# Playbook: `feature-delivery`

Optional parallel research → optional coordinator plan + `plan-reviewer` gate → bounded parallel implementation → `verifier` check (with fresh `code-reviewer` diagnosis loop on failure) → independent `code-reviewer` gate → accept and cleanup.

Follow the **Loop Engine Protocol** in `../SKILL.md` for `state.json`, `events.jsonl`, `--spec-file`/`--body-file`, worker lifecycle, and circuit breakers.

## State Machine

```text
INIT
  ├─ scope unclear ──────────────────────────────────────────> ORIENT (parallel researcher)
  │                                                              └─> PLAN_GATE
  ├─ scope clear, plan needs drafting/review ────────────────> PLAN_GATE (coordinator plan + fresh plan-reviewer)
  │                                                              ├─ high-risk / unresolved ambiguity ────> ESCALATED
  │                                                              └─ approved plan-r1.md ─────────────────> IMPLEMENT
  └─ finalized plan already exists in coordinator ───────────> IMPLEMENT (write plan-r1.md in INIT; reused workers, disjoint ownership)
                                                                 └─> VERIFY (reused verifier)
                                                                       ├─ FAIL + breaker ────────> ESCALATED
                                                                       ├─ FAIL (obvious surface) > PLAN ─> IMPLEMENT
                                                                       ├─ FAIL (unclear/repeat) ─> DIAGNOSE (fresh code-reviewer) ─> PLAN ─> IMPLEMENT
                                                                       └─ PASS ──────────────────> REVIEW (fresh code-reviewer; required if reviewed_once == false)
                                                                                                     ├─ no blockers ─────────────> ACCEPT_AND_CLEANUP
                                                                                                     ├─ blockers + breaker ──────> ESCALATED
                                                                                                     └─ blockers found ──────────> PLAN ─> IMPLEMENT
```

## Transition Table

| State | Actor | Worker Policy | Artifact | Next State |
| --- | --- | --- | --- | --- |
| `INIT` | Coordinator | Create run dir + Orca Run + `state.json` | `state.json` (+ `plan-r1.md` if skipping to `IMPLEMENT`) | `ORIENT`, `PLAN_GATE`, or `IMPLEMENT` |
| `ORIENT` | `researcher` (1..N) | Fresh parallel `worker-start`; auto-closes on settle | `orient-*.md` | `PLAN_GATE` |
| `PLAN_GATE` | Coordinator + `plan-reviewer` | Fresh `worker-start`; auto-closes on settle | `plan-r1.md`, `plan-review.md` | `IMPLEMENT` or `ESCALATED` |
| `PLAN` (Round 2+) | Coordinator | Coordinator only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `send --to dispatch:<id> --subject "..."` on Round 2+ | Worker reports | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `send --to dispatch:<id> --subject "..."` on Round 2+ | `verify-r<N>.md` | `REVIEW`, `PLAN`, `DIAGNOSE`, `ACCEPT_AND_CLEANUP`, or `ESCALATED` |
| `DIAGNOSE` | `code-reviewer` | Fresh `worker-start`; auto-closes on settle | `diag-r<N>.md` | `PLAN` |
| `REVIEW` | `code-reviewer` | Fresh `worker-start`; auto-closes on settle | `review-r<N>.md` | `ACCEPT_AND_CLEANUP`, `PLAN`, or `ESCALATED` |
| `ACCEPT_AND_CLEANUP` | Coordinator | Check `worker-list`, follow `next` (`worker-release`) | Final summary | Done (`status: "completed"`) |
| `ESCALATED` | Coordinator | Preserve artifacts; pause for user | `state.json` | Wait for user (`status: "escalated"`) |

## Step-by-Step Execution

Set `RUN_DIR=/tmp/orca-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>` and `REPO=/abs/path/to/repo`. Substitute your resolved `ORCA` executable in every command below.

### 0. `INIT`

1. Create `$RUN_DIR` and `$RUN_DIR/specs`.
2. Create an Orca Run and record `orca_run_id`:
   ```sh
   ORCA orchestration run-create --environment local --objective "feature-delivery: <feature>" --json
   ```
3. Choose the entry state based on what is already done in the coordinator:
   - `ORIENT`: scope or codebase needs parallel discovery first.
   - `PLAN_GATE`: discovery is complete, but the plan is not yet drafted or needs `plan-reviewer` validation.
   - `IMPLEMENT`: a concrete plan is already finalized in the coordinator (with no unresolved high-risk ambiguity). Materialize it into `$RUN_DIR/plan-r1.md`—including requirements, interfaces/contracts, strictly disjoint worker ownership (`backend-worker` vs `frontend-worker`), and verification commands—so downstream `IMPLEMENT` and `DIAGNOSE` steps read the same artifact path.
4. Write initial `$RUN_DIR/state.json` with `"workflow": "feature-delivery"`, `"orca_run_id": "<id>"`, `"state": "<ORIENT|PLAN_GATE|IMPLEMENT>"`, `"round": 1`, `"max_rounds": 4`, `"reviewed_once": false`, `"status": "running"`.
5. Append the initial transition event (`INIT -> <entry state>`) to `$RUN_DIR/events.jsonl`. If entering `IMPLEMENT`, jump directly to **Step 3 (`IMPLEMENT`)**.

### 1. `ORIENT` (Parallel Read-Only Discovery)

Write 1..N spec files in `$RUN_DIR/specs/orient-<topic>.md` combining `../roles/researcher.md` with non-overlapping discovery targets and deliverables `$RUN_DIR/orient-<topic>.md`. Launch them in parallel from one shell command (per `references/parallel-start.md`), then **end your turn**:

```sh
d=$(mktemp -d)
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent pi --model magpie/group/cheap-model --effort high \
  --task-title "orient-code" --spec-file "$RUN_DIR/specs/orient-code.md" --json >"$d/code.out" 2>"$d/code.err" & p1=$!
s=0; wait "$p1" || s=$?; echo "orient-code exit $s"
for f in "$d"/*; do echo "== $f"; cat "$f"; done
```

When all `researcher` workers report `worker_done` (record each partial wake and end your turn again until all settle), read their `$RUN_DIR/orient-*.md` outputs, clear `dispatches["researcher"] = []`, and transition to `PLAN_GATE`.

### 2. `PLAN_GATE` (Coordinator + `plan-reviewer`)

1. Draft `$RUN_DIR/plan-r1.md` in the coordinator using a **Dependency-First MECE Decomposition Gate** before dispatching workers:
   - Map dependencies first (shared contracts, schemas, APIs, root configs, upstream steps) and separate sequential prerequisites from independent parallel waves.
   - Break the feature into mutually exclusive, collectively exhaustive subtasks where every subtask has explicit input, output, ownership boundary, acceptance criterion, and verification command.
   - Assign strictly disjoint file/module write ownership (`backend-worker` vs `frontend-worker`); finalize shared contracts/types/root configs in the coordinator first or assign them exclusively to `backend-worker` so parallel workers cannot collide.
   - Document requirements, dependency order, interfaces/contracts, ownership map, and verification commands.
2. Write `$RUN_DIR/specs/plan-review.md` combining `../roles/plan-reviewer.md` with `$RUN_DIR/plan-r1.md`, `$RUN_DIR/orient-*.md`, and deliverable `$RUN_DIR/plan-review.md`. Launch `plan-reviewer` (`--effort high` by default; raise to `--effort xhigh` for high-risk or cross-system architecture) and **end your turn**:

```sh
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent codex --model gpt-6.3-astra --effort high \
  --task-title "plan-review" --spec-file "$RUN_DIR/specs/plan-review.md" --json
```

3. When Orca wakes you with `worker_done`, read `$RUN_DIR/plan-review.md` and clear `dispatches["plan-reviewer"] = null`.
4. Incorporate valid feedback into `$RUN_DIR/plan-r1.md`. If unresolved ambiguity or a high-risk decision requires user authority, transition to `ESCALATED`. Otherwise transition to `IMPLEMENT`.

### 3. `IMPLEMENT` (Bounded Parallel Workers)

- **Round 1**: Write `$RUN_DIR/specs/worker-be-r1.md` and/or `$RUN_DIR/specs/worker-fe-r1.md` combining the matching role file with `$RUN_DIR/plan-r1.md` and strictly disjoint ownership (or separate `--worktree new-child --name <slug>`). Launch them in parallel from one shell command, record their `{dispatch_id, task_id, worktree}` and `ownership` in `state.json`, and **end your turn**.
- **Round 2+**: Write `$RUN_DIR/specs/worker-<role>-r<N>.md` referencing `$RUN_DIR/plan-r<N>.md` and the latest `$RUN_DIR/diag-r<N>.md`, `$RUN_DIR/verify-r<N-1>.md` (on fast-path), or `$RUN_DIR/review-r<N-1>.md`. Reuse existing workers via `ORCA orchestration send --to dispatch:<dispatch_id> --subject "worker-<role>-r<N>" --body-file "$RUN_DIR/specs/worker-<role>-r<N>.md"`, then **end your turn**.
- When running multiple workers in parallel, record each `worker_done` as it arrives and end your turn again until all active workers settle. If workers ran in isolated `--worktree new-child` worktrees, merge/integrate their changes into `--worktree current` before starting `VERIFY`. When all active workers report `worker_done`, transition to `VERIFY`. If any worker triggers an unrecoverable `escalation` or human-authority `question`, transition to `ESCALATED`.

### 4. `VERIFY` (Reused `verifier`)

- **Round 1**: Write `$RUN_DIR/specs/verify-r1.md` combining `../roles/verifier.md` with `$RUN_DIR/plan-r1.md` and deliverable `$RUN_DIR/verify-r1.md`. Launch `verifier` via `worker-start`, save `dispatches["verifier"]` in `state.json`, and **end your turn**.
- **Round 2+**: Write `$RUN_DIR/specs/verify-r<N>.md` and reuse via `ORCA orchestration send --to dispatch:<verifier_dispatch_id> --subject "verify-r<N>" --body-file "$RUN_DIR/specs/verify-r<N>.md"`, then **end your turn**.

When Orca wakes you with `worker_done`, evaluate `$RUN_DIR/verify-r<N>.md`:
- **PASS**:
  1. Reset `last_error_fingerprint = null` and `same_error_streak = 0` in `state.json`.
  2. If `reviewed_once` is `false` (even on Round 2+ after fixing an earlier `VERIFY` failure), OR if prior review blockers were just fixed and touched sensitive behavior: transition to **Step 6 (`REVIEW`)**.
  3. Only if `reviewed_once` is `true` and a small post-review fix passed verification with no high-risk logic changed: transition directly to **Step 7 (`ACCEPT_AND_CLEANUP`)**.
- **FAIL**:
  1. Compute normalized `error_fingerprint` and update `same_error_streak`.
  2. If `round >= max_rounds` OR `same_error_streak >= 2` → transition to `ESCALATED`.
  3. Otherwise increment `round` and route by failure type:
     - **Obvious surface error on Round 1** (clear compile/typecheck/lint error, missing import, or single-file test assertion mismatch): skip `DIAGNOSE`, draft `$RUN_DIR/plan-r<N>.md` in the coordinator (`PLAN`) from `$RUN_DIR/verify-r<N-1>.md`, and loop back to **Step 3 (`IMPLEMENT`)**.
     - **Unclear root cause, cross-module regression, or repeat failure**: update `state.json` (`state: "DIAGNOSE"`), and proceed to **Step 5 (`DIAGNOSE`)**.

### 5. `DIAGNOSE` (Fresh `code-reviewer` in DIAGNOSE Mode)

Write `$RUN_DIR/specs/diag-r<N>.md` combining `../roles/code-reviewer.md` with explicit `[DIAGNOSE mode]` instructions: diagnose `$RUN_DIR/verify-r<N-1>.md` against `$RUN_DIR/plan-r<N-1>.md` and current `git diff` (read-only diagnostic commands allowed), writing `$RUN_DIR/diag-r<N>.md` using DIAGNOSE format (`Root Cause`, `Evidence` with `file:line` + trace, `Smallest Repair Guidance`; skip `blocker`/`major`/`minor` review ratings).

Launch a **fresh** `code-reviewer` via `worker-start` and **end your turn**. When Orca wakes you with `worker_done`, read `$RUN_DIR/diag-r<N>.md`, clear `dispatches["code-reviewer"] = null`, draft `$RUN_DIR/plan-r<N>.md` in the coordinator (`PLAN`), and loop back to **Step 3 (`IMPLEMENT`)**.

### 6. `REVIEW` (Fresh `code-reviewer`)

Write `$RUN_DIR/specs/review-r<N>.md` combining `../roles/code-reviewer.md` with requirements, `$RUN_DIR/verify-r<N>.md` (passed), and current `git diff`, writing findings to `$RUN_DIR/review-r<N>.md` using the `blocker` / `major` / `minor` criteria in `../roles/code-reviewer.md`.

Launch a **fresh** `code-reviewer` via `worker-start` and **end your turn**. When Orca wakes you with `worker_done`, read `$RUN_DIR/review-r<N>.md`, clear `dispatches["code-reviewer"] = null`, and set `reviewed_once = true` in `state.json`:
- **No verified blockers** (even if `major`/`minor` suggestions exist, unless the user explicitly asked to fix them): transition to **Step 7 (`ACCEPT_AND_CLEANUP`)** and include non-blocking `major`/`minor` items in the final report.
- **Verified blockers found**:
  - If `round >= max_rounds`: transition to `ESCALATED`.
  - Otherwise increment `round`, draft `$RUN_DIR/plan-r<N>.md` in the coordinator (`PLAN`) targeting **only verified `blocker` findings** (exclude `major`/`minor` items and save them for the final report), and loop back to **Step 3 (`IMPLEMENT`)**.

### 7. `ACCEPT_AND_CLEANUP`

1. Inspect the final `git diff` and verification output in the coordinator.
2. Check `ORCA orchestration worker-list --environment local --run "$ORCA_RUN_ID"` and follow any `next` cleanup actions (`worker-release` / `worker-stop`).
3. Update `state.json` (`state: "ACCEPT_AND_CLEANUP"`, `status: "completed"`) and append the final event to `events.jsonl`.
4. Report the verified feature summary, files changed, checks run, any unfixed `major`/`minor` review notes as non-blocking follow-ups, the `$RUN_DIR` path, and—if recurring failures or durable project constraints surfaced—concrete suggestions to codify them as automated checks, scripts, docs, templates, or skills.
