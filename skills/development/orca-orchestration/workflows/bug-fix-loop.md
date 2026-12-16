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
                                                                                          └─ FAIL ──────────────────> DIAGNOSE (Round N+1, fresh code-reviewer)
                                                                                                                        └─> PLAN (coordinator)
```

## Transition Table

| State | Actor | Worker Policy | Artifact | Next State |
| --- | --- | --- | --- | --- |
| `INIT` | Coordinator | Create run dir + Orca Run + `state.json` | `state.json` | `REPRODUCE` |
| `REPRODUCE` | `verifier` (+ optional `researcher`) | Save `verifier` dispatch for reuse; `researcher` auto-closes | `repro-r1.md` (+ `locate-r1.md`) | `PLAN` or `ESCALATED` |
| `PLAN` | Coordinator | Coordinator only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `send --to dispatch:<id>` on Round 2+ | Worker report | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `send --to dispatch:<id>` | `verify-r<N>.md` | `ACCEPT_AND_CLEANUP`, `DIAGNOSE`, or `ESCALATED` |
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

Write `$RUN_DIR/specs/repro-r1.md` combining `../roles/verifier.md` with the exact reproduction command or failing test and deliverable `$RUN_DIR/repro-r1.md`. If the failing code path is unfamiliar, also write `$RUN_DIR/specs/locate-r1.md` combining `../roles/researcher.md` with deliverable `$RUN_DIR/locate-r1.md`.

Start `verifier` (and optional `researcher` in parallel from one shell command per `references/parallel-start.md`):

```sh
d=$(mktemp -d)
ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
  --agent pi --model group/cheap-model --effort low \
  --task-title "repro-r1" --spec-file "$RUN_DIR/specs/repro-r1.md" --json >"$d/repro.out" 2>"$d/repro.err" & p1=$!
# Optional parallel researcher:
# ORCA orchestration worker-start --environment local --run "$ORCA_RUN_ID" --worktree current \
#   --agent pi --model group/cheap-model --effort high \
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

Read `$RUN_DIR/repro-r1.md` (+ `locate-r1.md` in Round 1, or `$RUN_DIR/diag-r<N>.md` in Round 2+):

1. Identify the root cause and design the smallest fix that resolves it without masking the failure.
2. Specify a concrete regression test that fails before the fix and passes after.
3. Check the **high-risk circuit breaker**; if triggered, transition to `ESCALATED`.
4. Assign strictly disjoint write ownership for `backend-worker` and/or `frontend-worker` (or separate `--worktree new-child --name <slug>`) and write `$RUN_DIR/plan-r<N>.md`.
5. Update `state.json` (`state: "IMPLEMENT"`) and append to `events.jsonl`.

### 3. `IMPLEMENT` (Reused Workers)

- **Round 1**: Write `$RUN_DIR/specs/worker-<role>-r1.md` combining the role file with `$RUN_DIR/plan-r1.md`, `$RUN_DIR/repro-r1.md`, exact ownership, and local test expectations. Launch needed worker(s) via `worker-start`, save their `{dispatch_id, task_id, worktree}` in `state.json`, and **end your turn**.
- **Round 2+**: Write `$RUN_DIR/specs/worker-<role>-r<N>.md` referencing `$RUN_DIR/plan-r<N>.md` and `$RUN_DIR/diag-r<N>.md`, reuse existing worker(s) via `ORCA orchestration send --to dispatch:<dispatch_id> --body-file "$RUN_DIR/specs/worker-<role>-r<N>.md"`, and **end your turn**.
- When all active workers settle with `worker_done`, transition to `VERIFY`. If any worker triggers an unrecoverable `escalation` or human-authority `question`, transition to `ESCALATED`.

### 4. `VERIFY` (Reused `verifier`)

Write `$RUN_DIR/specs/verify-r<N>.md` instructing `verifier` to re-run the reproduction test from `$RUN_DIR/repro-r1.md`, the new regression test from `$RUN_DIR/plan-r<N>.md`, and the relevant typecheck/test suite, writing full results to `$RUN_DIR/verify-r<N>.md`.

Reuse the existing `verifier` dispatch and **end your turn**:

```sh
ORCA orchestration send --to dispatch:<verifier_dispatch_id> --body-file "$RUN_DIR/specs/verify-r<N>.md"
```

When Orca wakes you with `worker_done`, evaluate `$RUN_DIR/verify-r<N>.md`:
- **PASS** (exit code 0, regression test passes, no skipped/masked failures) → transition to **Step 6 (`ACCEPT_AND_CLEANUP`)**.
- **FAIL**:
  1. Compute normalized `error_fingerprint` and update `same_error_streak` in `state.json`.
  2. If `round >= max_rounds` OR `same_error_streak >= 2` → transition to `ESCALATED`.
  3. Otherwise increment `round`, update `state.json` (`state: "DIAGNOSE"`), append event, and proceed to `DIAGNOSE`.

### 5. `DIAGNOSE` (Round 2+ — Fresh `code-reviewer`)

Write `$RUN_DIR/specs/diag-r<N>.md` combining `../roles/code-reviewer.md` with instructions to read `$RUN_DIR/repro-r1.md`, `$RUN_DIR/plan-r<N-1>.md`, `$RUN_DIR/verify-r<N-1>.md`, and current `git diff` in `$REPO`, writing evidence-backed root cause and concrete repair guidance to `$RUN_DIR/diag-r<N>.md`.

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
4. Set `status: "completed"` in `state.json`, append the final event to `events.jsonl`, and report the root cause, fix, regression test, verification results, and `$RUN_DIR` path to the user.
