# Playbook: `bug-fix-loop`

Evidence-backed reproduction and localization → coordinator fix plan → bounded worker fix + regression test → verifier check → fresh `code-reviewer` root-cause diagnosis on failure, looping until tests pass or a circuit breaker trips.

Follow the **Loop Engine Protocol** in `../SKILL.md` for `state.json`, `events.jsonl`, `--spec-file`/`--body-file`, worker lifecycle, and circuit breakers.

## State Machine

```text
INIT
  └─> REPRODUCE (verifier + optional researcher)
        ├─ cannot reproduce ──────────────────────────> ESCALATED
        └─ repro-r1.md ───────────────────────────────> PLAN (coordinator)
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
| `INIT` | Coordinator | Create run dir + Orca Run + `state.json` | `state.json` | `REPRODUCE` |
| `REPRODUCE` | `verifier` (+ optional `researcher`) | Save `verifier` dispatch for reuse; `researcher` auto-closes | `repro-r1.md` (+ `locate-r1.md`) | `PLAN` or `ESCALATED` |
| `PLAN` | Coordinator | Coordinator only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `send --to dispatch:<id> --subject "..."` on Round 2+ | Worker report | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `send --to dispatch:<id> --subject "..."` | `verify-r<N>.md` | `ACCEPT_AND_CLEANUP`, `PLAN`, `DIAGNOSE`, or `ESCALATED` |
| `DIAGNOSE` | `code-reviewer` | Fresh `worker-start`; auto-closes on settle | `diag-r<N>.md` | `PLAN` |
| `ACCEPT_AND_CLEANUP` | Coordinator | Check `worker-list`, follow `next` (`worker-release`) | Final summary | Done (`status: "completed"`) |
| `ESCALATED` | Coordinator | Preserve artifacts; pause for user | `state.json` | Wait for user (`status: "escalated"`) |

## Step-by-Step Execution

Set `RUN_DIR=/tmp/orca-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>` and `REPO=/abs/path/to/repo`. Substitute your resolved `ORCA` executable in every command below.

### 0. `INIT`

1. Create `$RUN_DIR` and `$RUN_DIR/specs`.
2. Create an Orca Run and record `orca_run_id`:
   ```sh
   ORCA orchestration run-create --environment local --objective "bug-fix-loop: <bug summary>" --json
   ```
3. Write initial `$RUN_DIR/state.json` with `"workflow": "bug-fix-loop"`, `"orca_run_id": "<id>"`, `"state": "REPRODUCE"`, `"round": 1`, `"max_rounds": 3`, `"status": "running"`.
4. Append `INIT -> REPRODUCE` to `$RUN_DIR/events.jsonl`.

### 1. `REPRODUCE` (Evidence First)

Write `$RUN_DIR/specs/repro-r1.md` combining `../roles/verifier.md` with the exact reproduction command or failing test and deliverable `$RUN_DIR/repro-r1.md` when a concrete reproduction command/test is known. If only a symptom is reported with no reproduction command yet (or the failing code path is unfamiliar), also write `$RUN_DIR/specs/locate-r1.md` combining `../roles/researcher.md` with deliverable `$RUN_DIR/locate-r1.md` to locate the code path and identify or specify a failing reproduction test before concluding it cannot be reproduced.

Start `verifier` (and optional `researcher` in parallel from one shell command per `references/parallel-start.md`):

```sh
d=$(mktemp -d)
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent pi --model magpie/group/cheap-model --effort low \
  --task-title "repro-r1" --spec-file "$RUN_DIR/specs/repro-r1.md" --json >"$d/repro.out" 2>"$d/repro.err" & p1=$!
# Optional parallel researcher:
# ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
#   --agent pi --model magpie/group/cheap-model --effort high \
#   --task-title "locate-r1" --spec-file "$RUN_DIR/specs/locate-r1.md" --json >"$d/locate.out" 2>"$d/locate.err" & p2=$!
s=0; wait "$p1" || s=$?; echo "repro exit $s"
# s=0; wait "$p2" || s=$?; echo "locate exit $s"
for f in "$d"/*; do echo "== $f"; cat "$f"; done
```

Save `verifier`'s `{dispatch_id, task_id, worktree}` in `state.json` for reuse in `VERIFY`, then **end your turn**.

When all launched workers report `worker_done`:
- Clear `dispatches["researcher"] = []` if launched (Orca auto-closes settled workers).
- If `$RUN_DIR/repro-r1.md` shows the bug cannot be reproduced, transition to `ESCALATED` and ask the user for reproduction details.
- Otherwise update `state.json` (`state: "PLAN"`) and proceed to `PLAN`.

### 2. `PLAN` (Coordinator)

Read `$RUN_DIR/repro-r1.md` (+ `locate-r1.md` in Round 1), `$RUN_DIR/verify-r<N-1>.md` (Round 2+ fast-path surface error), or `$RUN_DIR/diag-r<N>.md` (Round 2+ diagnosed failure):

1. Maintain a **Hypothesis Ledger** in `$RUN_DIR/plan-r<N>.md` (top 1–3 hypotheses with status `confirmed` / `untested` / `disproved` and cheapest falsification check). On Round 2+, mark failed prior hypotheses `disproved` and prune them before choosing the next branch so the loop does not repeat disproved fixes.
2. Identify the confirmed root cause (or highest-probability untested hypothesis) and design the smallest fix that resolves it without masking the failure.
3. Specify a concrete regression test that fails before the fix and passes after.
4. Check the **high-risk circuit breaker**; if triggered, transition to `ESCALATED`.
5. Assign strictly disjoint write ownership for `backend-worker` and/or `frontend-worker` (finalize shared contracts/types/root configs in the coordinator first or assign them exclusively to `backend-worker`; or use separate `--worktree new-child --name <slug>`) and write `$RUN_DIR/plan-r<N>.md`.
6. Update `state.json` (`state: "IMPLEMENT"`) and append to `events.jsonl`.

### 3. `IMPLEMENT` (Reused Workers)

- **Round 1**: Write `$RUN_DIR/specs/worker-<role>-r1.md` combining the role file with `$RUN_DIR/plan-r1.md`, `$RUN_DIR/repro-r1.md`, exact ownership, and local test expectations. Instruct the worker to confirm the new regression test **fails before the fix** (or reuse the failing case from `repro-r1.md`) and passes after, reporting that fail→pass evidence. Launch needed worker(s) via `worker-start`, save their `{dispatch_id, task_id, worktree}` in `state.json`, and **end your turn**.
- **Round 2+**: Write `$RUN_DIR/specs/worker-<role>-r<N>.md` referencing `$RUN_DIR/plan-r<N>.md` and `$RUN_DIR/diag-r<N>.md` (or `$RUN_DIR/verify-r<N-1>.md` on fast-path), reuse existing worker(s) via `ORCA orchestration send --to dispatch:<dispatch_id> --subject "worker-<role>-r<N>" --body-file "$RUN_DIR/specs/worker-<role>-r<N>.md"`, and **end your turn**.
- When running multiple workers in parallel, record each `worker_done` as it arrives and end your turn again until all active workers settle. If workers ran in isolated `--worktree new-child` worktrees, merge/integrate their changes into `--worktree current` before starting `VERIFY`. When all active workers settle with `worker_done`, transition to `VERIFY`. If any worker triggers an unrecoverable `escalation` or human-authority `question`, transition to `ESCALATED`.

### 4. `VERIFY` (Reused `verifier`)

Write `$RUN_DIR/specs/verify-r<N>.md` instructing `verifier` to re-run the reproduction test from `$RUN_DIR/repro-r1.md`, the new regression test from `$RUN_DIR/plan-r<N>.md`, and the relevant typecheck/test suite, writing full results to `$RUN_DIR/verify-r<N>.md`.

Reuse the existing `verifier` dispatch and **end your turn**:

```sh
ORCA orchestration send --to dispatch:<verifier_dispatch_id> \
  --subject "verify-r<N>" --body-file "$RUN_DIR/specs/verify-r<N>.md"
```

When Orca wakes you with `worker_done`, evaluate `$RUN_DIR/verify-r<N>.md`:
- **PASS** (exit code 0, regression test passes, no skipped/masked failures) → reset `last_error_fingerprint = null` and `same_error_streak = 0` in `state.json`, then transition to **Step 6 (`ACCEPT_AND_CLEANUP`)**.
- **FAIL**:
  1. Compute normalized `error_fingerprint` and update `same_error_streak` in `state.json`.
  2. If `round >= max_rounds` OR `same_error_streak >= 2` → transition to `ESCALATED`.
  3. Otherwise increment `round` and route by failure type:
     - **Obvious surface error on Round 1** (clear compile/typecheck/lint error, missing import, or single-file test assertion mismatch): skip `DIAGNOSE`, update `state.json` (`state: "PLAN"`), append event, and loop to **Step 2 (`PLAN`)** using `$RUN_DIR/verify-r<N-1>.md`.
     - **Unclear root cause, cross-module regression, or repeat failure**: update `state.json` (`state: "DIAGNOSE"`), append event, and proceed to **Step 5 (`DIAGNOSE`)**.

### 5. `DIAGNOSE` (Round 2+ — Fresh `code-reviewer` in DIAGNOSE Mode)

Write `$RUN_DIR/specs/diag-r<N>.md` combining `../roles/code-reviewer.md` with explicit `[DIAGNOSE mode]` instructions: read `$RUN_DIR/repro-r1.md`, `$RUN_DIR/plan-r<N-1>.md`, `$RUN_DIR/verify-r<N-1>.md`, and current `git diff` in `$REPO` (read-only diagnostic commands allowed), and write `$RUN_DIR/diag-r<N>.md` using DIAGNOSE format (`Root Cause`, `Disproved vs New Hypothesis` based on `plan-r<N-1>.md`, `Evidence` with `file:line` + trace, `Smallest Repair Guidance`; skip `blocker`/`major`/`minor` review ratings).

Launch a **fresh** `code-reviewer` and **end your turn**:

```sh
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent codex --model gpt-6.3-astra --effort high \
  --task-title "diag-r<N>" --spec-file "$RUN_DIR/specs/diag-r<N>.md" --json
```

When Orca wakes you with `worker_done`, read `$RUN_DIR/diag-r<N>.md`, set `dispatches["code-reviewer"] = null`, update `state.json` (`state: "PLAN"`), and loop back to **Step 2 (`PLAN`)**.

### 6. `ACCEPT_AND_CLEANUP`

1. Inspect the final `git diff` and `$RUN_DIR/verify-r<N>.md` in the coordinator.
2. *(Optional)* Run one final fresh `code-reviewer` only if the fix touched high-risk logic.
3. Check `ORCA orchestration worker-list --environment local --run "$ORCA_RUN_ID"` and follow any `next` cleanup actions (`worker-release` / `worker-stop`).
4. Set `status: "completed"` in `state.json`, append the final event to `events.jsonl`, and report the root cause, fix, regression test, verification results, the `$RUN_DIR` path, and—if `DIAGNOSE` or repeat failures occurred—concrete suggestions to codify recurring errors into automated checks, scripts, templates, or skills.
