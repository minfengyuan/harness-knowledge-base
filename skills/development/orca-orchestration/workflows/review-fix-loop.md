# Playbook: `review-fix-loop`

Code review → coordinator fix plan → bounded worker implementation → verifier check → fresh `code-reviewer` root-cause diagnosis on failure, looping until tests pass or a circuit breaker trips.

Follow the **Loop Engine Protocol** in `../SKILL.md` for `state.json`, `events.jsonl`, `--spec-file`/`--body-file`, worker lifecycle, and circuit breakers.

## State Machine

```text
INIT
  └─> REVIEW (Round 1, fresh code-reviewer)
        ├─ no blockers ───────────────────────────────> ACCEPT_AND_CLEANUP
        └─ blockers found ────────────────────────────> PLAN (coordinator)
                                                          ├─ high-risk change ──> ESCALATED
                                                          └─ plan-r<N>.md ──────> IMPLEMENT (reused workers)
                                                                                    └─> VERIFY (reused verifier)
                                                                                          ├─ PASS ──────────────────> ACCEPT_AND_CLEANUP
                                                                                          ├─ breaker tripped ───────> ESCALATED
                                                                                          ├─ FAIL (obvious surface) > PLAN (Round N+1, coordinator)
                                                                                          └─ FAIL (unclear/repeat) ─> DIAGNOSE (Round N+1, fresh code-reviewer)
                                                                                                                        └─> PLAN (coordinator)
```

## Transition Table

| State | Actor | Worker Policy | Artifact | Next State |
| --- | --- | --- | --- | --- |
| `INIT` | Coordinator | Create run dir + Orca Run + `state.json` | `state.json` | `REVIEW` |
| `REVIEW` | `code-reviewer` | Fresh `worker-start`; auto-closes on settle | `review-r1.md` | `PLAN` or `ACCEPT_AND_CLEANUP` |
| `PLAN` | Coordinator | Coordinator only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `send --to dispatch:<id> --subject "..."` on Round 2+ | Worker report | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `send --to dispatch:<id> --subject "..."` on Round 2+ | `verify-r<N>.md` | `ACCEPT_AND_CLEANUP`, `PLAN`, `DIAGNOSE`, or `ESCALATED` |
| `DIAGNOSE` | `code-reviewer` | Fresh `worker-start`; auto-closes on settle | `diag-r<N>.md` | `PLAN` |
| `ACCEPT_AND_CLEANUP` | Coordinator | Check `worker-list`, follow `next` (`worker-release`) | Final summary | Done (`status: "completed"`) |
| `ESCALATED` | Coordinator | Preserve artifacts; pause for user | `state.json` | Wait for user (`status: "escalated"`) |

## Step-by-Step Execution

Set `RUN_DIR=/tmp/orca-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>` and `REPO=/abs/path/to/repo`. Substitute your resolved `ORCA` executable in every command below.

### 0. `INIT`

1. Create `$RUN_DIR` and `$RUN_DIR/specs`.
2. Create an Orca Run and record its `orca_run_id`:
   ```sh
   ORCA orchestration run-create --environment local --objective "review-fix-loop: <target>" --json
   ```
3. Write initial `$RUN_DIR/state.json` with `"workflow": "review-fix-loop"`, `"orca_run_id": "<id>"`, `"state": "REVIEW"`, `"round": 1`, `"max_rounds": 3`, `"status": "running"`.
4. Append the `INIT -> REVIEW` line to `$RUN_DIR/events.jsonl`.

### 1. `REVIEW` (Round 1 — Fresh `code-reviewer`)

Write `$RUN_DIR/specs/review-r1.md` combining `../roles/code-reviewer.md` with the review brief (target diff/branch/files, `$REPO`, read-only constraint, deliverable `$RUN_DIR/review-r1.md` in pyramid format with top-line Verdict + severity-grouped `blocker` / `major` / `minor` per `../roles/code-reviewer.md`, exact `file:line` citations, trigger paths/counterexamples, and unverified concerns separated under `Questions / Risks`).

Launch a fresh `code-reviewer` and **end your turn**:

```sh
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent codex --model gpt-6.3-astra --effort high \
  --task-title "review-r1" --spec-file "$RUN_DIR/specs/review-r1.md" --json
```

When Orca wakes you with `worker_done`:
1. Read `$RUN_DIR/review-r1.md` and clear `dispatches["code-reviewer"] = null` in `state.json` (Orca auto-closes the settled worker).
2. If there are **no verified `blocker` findings** (unless the user explicitly asked to fix `major`/`minor` items), transition directly to **Step 6 (`ACCEPT_AND_CLEANUP`)** and include any `major`/`minor` items as non-blocking notes in the final report.
3. Otherwise update `state.json` (`state: "PLAN"`), append event to `events.jsonl`, and proceed to `PLAN`.

### 2. `PLAN` (Coordinator)

Read `$RUN_DIR/review-r1.md` (Round 1), `$RUN_DIR/verify-r<N-1>.md` (Round 2+ fast-path surface error), or `$RUN_DIR/diag-r<N>.md` (Round 2+ diagnosed failure):

1. Triage findings:
   - Round 1 (`review-r1.md`): keep **only verified `blocker` findings** (unless the user explicitly requested fixing `major`/`minor` items); drop false positives, unrequested refactors, and non-blocking `major`/`minor` suggestions (save non-blocking items for the final report).
   - Round 2+ (`verify-r<N-1>.md` or `diag-r<N>.md`): keep the verified root-cause fix for the verification failure.
2. Check the **high-risk circuit breaker** (data deletion, breaking public APIs, auth/permission boundary changes, external side effects). If triggered, transition to `ESCALATED` and ask the user.
3. Split work into strictly disjoint file/directory ownership for `backend-worker` and/or `frontend-worker` (finalize shared contracts/types/root configs in the coordinator first or assign them exclusively to `backend-worker`; or use `--worktree new-child --name <slug>` if edits could collide).
4. Write `$RUN_DIR/plan-r<N>.md` with:
   - Target findings / root cause to fix.
   - Exact file ownership per worker.
   - Minimal change plan and required unit/typecheck commands.
5. Update `state.json` (`state: "IMPLEMENT"`, updated `ownership`) and append to `events.jsonl`.

### 3. `IMPLEMENT` (Reused Workers)

- **Round 1**: Write `$RUN_DIR/specs/worker-be-r1.md` (and/or `worker-fe-r1.md`) combining `../roles/backend-worker.md` / `../roles/frontend-worker.md` with `$RUN_DIR/plan-r1.md`, `$RUN_DIR/review-r1.md`, and exact file ownership. Launch needed worker(s) (in parallel from one shell command if both are needed, per `references/parallel-start.md`):

```sh
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent codex --model gpt-6.2-sol --effort medium \
  --task-title "worker-be-r1" --spec-file "$RUN_DIR/specs/worker-be-r1.md" --json
```

Record each worker's `{dispatch_id, task_id, worktree}` in `state.json`, then **end your turn**.

- **Round 2+** (reuse existing workers to preserve context): Write `$RUN_DIR/specs/worker-be-r<N>.md` referencing `$RUN_DIR/plan-r<N>.md` and `$RUN_DIR/diag-r<N>.md` (or `$RUN_DIR/verify-r<N-1>.md` on fast-path), then send:

```sh
ORCA orchestration send --to dispatch:<backend_dispatch_id> \
  --subject "worker-be-r<N>" --body-file "$RUN_DIR/specs/worker-be-r<N>.md"
```

End your turn. When running multiple workers in parallel, record each `worker_done` as it arrives and end your turn again until all active workers settle. If workers ran in isolated `--worktree new-child` worktrees, merge/integrate their changes into `--worktree current` before starting `VERIFY`. When all active workers report `worker_done`, transition to `VERIFY`. If any worker triggers an unrecoverable `escalation` or a `question` requiring human authority, transition to `ESCALATED`.

### 4. `VERIFY` (Reused `verifier`)

- **Round 1**: Write `$RUN_DIR/specs/verify-r1.md` combining `../roles/verifier.md` with `$RUN_DIR/plan-r1.md` and deliverable `$RUN_DIR/verify-r1.md`, then start:

```sh
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent pi --model magpie/group/cheap-model --effort low \
  --task-title "verify-r1" --spec-file "$RUN_DIR/specs/verify-r1.md" --json
```

Record `dispatches["verifier"]` in `state.json` and **end your turn**.

- **Round 2+** (reuse existing `verifier`): Write `$RUN_DIR/specs/verify-r<N>.md` instructing it to re-run checks for `$RUN_DIR/plan-r<N>.md` and write `$RUN_DIR/verify-r<N>.md`, then send:

```sh
ORCA orchestration send --to dispatch:<verifier_dispatch_id> \
  --subject "verify-r<N>" --body-file "$RUN_DIR/specs/verify-r<N>.md"
```

End your turn. When Orca wakes you with `worker_done`, evaluate `$RUN_DIR/verify-r<N>.md`:
- **PASS** (exit code 0, no skipped or masked failures): reset `last_error_fingerprint = null` and `same_error_streak = 0` in `state.json`, then transition to **Step 6 (`ACCEPT_AND_CLEANUP`)**.
- **FAIL**:
  1. Compute a normalized `error_fingerprint` (for example, `<file>:<line>:<error-type>` or `<test-name>:<short-error>`).
  2. Update `same_error_streak`: if `error_fingerprint == last_error_fingerprint`, increment by 1; otherwise set to `1`.
  3. Check circuit breakers:
     - If `round >= max_rounds` OR `same_error_streak >= 2`: update `state.json` (`state: "ESCALATED"`, `status: "escalated"`), append event to `events.jsonl`, and ask the user how to proceed.
  4. Otherwise increment `round` (`round = round + 1`) and route by failure type:
     - **Obvious surface error on Round 1** (clear compile/typecheck/lint error, missing import, or single-file test assertion mismatch): skip `DIAGNOSE`, update `state.json` (`state: "PLAN"`), append event, and loop to **Step 2 (`PLAN`)** using `$RUN_DIR/verify-r<N-1>.md`.
     - **Unclear root cause, cross-module regression, or repeat failure**: update `state.json` (`state: "DIAGNOSE"`), append event, and proceed to **Step 5 (`DIAGNOSE`)**.

### 5. `DIAGNOSE` (Round 2+ — Fresh `code-reviewer` in DIAGNOSE Mode)

Write `$RUN_DIR/specs/diag-r<N>.md` combining `../roles/code-reviewer.md` with explicit `[DIAGNOSE mode]` instructions: read `$RUN_DIR/verify-r<N-1>.md`, `$RUN_DIR/plan-r<N-1>.md`, and current `git diff` plus callers/tests in `$REPO` (read-only diagnostic commands allowed), and write `$RUN_DIR/diag-r<N>.md` using DIAGNOSE format (`Root Cause`, `Evidence` with `file:line` + trace, `Smallest Repair Guidance`; skip `blocker`/`major`/`minor` review ratings).

Launch a **fresh** `code-reviewer` and **end your turn**:

```sh
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent codex --model gpt-6.3-astra --effort high \
  --task-title "diag-r<N>" --spec-file "$RUN_DIR/specs/diag-r<N>.md" --json
```

When Orca wakes you with `worker_done`:
1. Read `$RUN_DIR/diag-r<N>.md` and set `dispatches["code-reviewer"] = null` in `state.json`.
2. Update `state.json` (`state: "PLAN"`), append event to `events.jsonl`, and loop back to **Step 2 (`PLAN`)**.

### 6. `ACCEPT_AND_CLEANUP`

1. Inspect the final `git diff` and `$RUN_DIR/verify-r<N>.md` in the coordinator.
2. If Round 1 included non-trivial logic, concurrency, lifecycle, or security `blocker` findings that unit tests alone do not fully prove, run one fresh post-fix `code-reviewer` to confirm the original blockers are closed without introducing regressions before cleanup.
3. Check worker cleanup state and follow any `next` action (`worker-release` / `worker-stop`):
   ```sh
   ORCA orchestration worker-list --environment local --run "$ORCA_RUN_ID"
   ```
4. Update `state.json` (`state: "ACCEPT_AND_CLEANUP"`, `status: "completed"`) and append the final event to `events.jsonl`.
5. Report to the user: rounds executed, root causes/blockers fixed, files changed, exact verification commands/results, any unfixed `major`/`minor` findings as non-blocking follow-ups, the `$RUN_DIR` path for audit trail, and—if `DIAGNOSE` or repeat failures occurred—concrete suggestions to codify recurring errors into automated checks, scripts, templates, or skills.
