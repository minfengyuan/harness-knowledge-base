# Playbook: `bug-fix-loop`

Evidence-backed reproduction and localization → main-thread fix plan → bounded worker fix + regression test → verifier check → fresh `code-reviewer` root-cause diagnosis on failure, looping until tests pass or a circuit breaker trips.

Follow the **Loop Engine Protocol** in `../SKILL.md` for `state.json`, `events.jsonl`, terminal lifecycle, and circuit breakers.

## State Machine

```text
INIT
  └─> REPRODUCE (verifier + optional researcher)
        ├─ cannot reproduce ──────────────────────────> ESCALATED
        └─ repro-r1.md ───────────────────────────────> PLAN (main thread)
                                                          ├─ high-risk change ──> ESCALATED
                                                          └─ plan-r<N>.md ──────> IMPLEMENT (reused workers)
                                                                                    └─> VERIFY (reused verifier)
                                                                                          ├─ PASS ──────────────────> ACCEPT_AND_CLEANUP
                                                                                          ├─ breaker tripped ───────> ESCALATED
                                                                                          ├─ FAIL (obvious surface) > PLAN (Round N+1, main thread)
                                                                                          └─ FAIL (unclear/repeat) ─> DIAGNOSE (Round N+1, fresh code-reviewer)
                                                                                                                        └─> PLAN (main thread)
```

## Transition Table

| State | Actor | Terminal Policy | Artifact | Next State |
| --- | --- | --- | --- | --- |
| `INIT` | Main | Create run dir + `state.json` | `state.json` | `REPRODUCE` |
| `REPRODUCE` | `verifier` (+ optional `researcher`) | Reuse `verifier`; kill+rm `researcher` after read | `repro-r1.md` | `PLAN` or `ESCALATED` |
| `PLAN` | Main | Main thread only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `hc send` on Round 2+ | Worker report | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `hc send` | `verify-r<N>.md` | `ACCEPT_AND_CLEANUP`, `PLAN`, `DIAGNOSE`, or `ESCALATED` |
| `DIAGNOSE` | `code-reviewer` | Fresh (`diag-r<N>`); kill+rm after read | `diag-r<N>.md` | `PLAN` |
| `ACCEPT_AND_CLEANUP` | Main | Kill+rm all remaining active terminals | Final summary | Done (`status: "completed"`) |
| `ESCALATED` | Main | Preserve artifacts; pause for user | `state.json` | Wait for user (`status: "escalated"`) |

## Step-by-Step Execution

Set `RUN_DIR=/tmp/hc-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>` and `REPO=/abs/path/to/repo`.

### 0. `INIT`

1. Create `$RUN_DIR`.
2. Write initial `$RUN_DIR/state.json` with `"workflow": "bug-fix-loop"`, `"state": "REPRODUCE"`, `"round": 1`, `"max_rounds": 3`, `"status": "running"`.
3. Append `INIT -> REPRODUCE` to `$RUN_DIR/events.jsonl`.

### 1. `REPRODUCE` (Evidence First)

Launch `verify-main` (`verifier`) when a concrete reproduction command or failing test is known. If only a symptom is reported with no reproduction command yet, run `researcher` (`res-bug`) first (or in parallel) to locate the failing code path and identify or specify a failing reproduction test before concluding it cannot be reproduced:

```sh
hc run --bg --name verify-main --cwd "$REPO" verifier \
  "Goal: Reproduce the reported bug/failure (<repro command or test>).
Context: Repo $REPO.
Ownership: Read-only; no subagents.
Checks: Run the exact failing command and capture exit code and stack trace.
Stop when: Exact reproduction command, exit code, and failure output are written to $RUN_DIR/repro-r1.md.
Report: hc send $HC_TERMINAL_ID \"repro done: $RUN_DIR/repro-r1.md\""
```

*(Optional parallel discovery)*:
```sh
hc run --bg --name res-bug --cwd "$REPO" researcher \
  "Goal: Locate code paths, callers, and constraints related to <symptom/symbol>.
Context: Repo $REPO.
Ownership: Read-only; no subagents.
Stop when: Concise call-path map with file:line citations is written to $RUN_DIR/locate-r1.md.
Report: hc send $HC_TERMINAL_ID \"locate done: $RUN_DIR/locate-r1.md\""
```

```sh
hc wait --children all
```

- Clean up `res-bug` immediately if launched (`hc kill res-bug && hc rm res-bug`); keep `verify-main` alive for `VERIFY`.
- If the bug cannot be reproduced, transition to `ESCALATED` and ask the user for reproduction details.
- Otherwise transition to `PLAN`.

### 2. `PLAN` (Main Thread)

Read `$RUN_DIR/repro-r1.md` (+ `locate-r1.md` in Round 1), `$RUN_DIR/verify-r<N-1>.md` (Round 2+ fast-path surface error), or `$RUN_DIR/diag-r<N>.md` (Round 2+ diagnosed failure):

1. Maintain a **Hypothesis Ledger** in `$RUN_DIR/plan-r<N>.md` (top 1–3 hypotheses with status `confirmed` / `untested` / `disproved` and cheapest falsification check). On Round 2+, mark failed prior hypotheses `disproved` and prune them before choosing the next branch so the loop does not repeat disproved fixes.
2. Identify the confirmed root cause (or highest-probability untested hypothesis) and design the smallest fix that resolves it without masking the failure.
3. Specify a concrete regression test that fails before the fix and passes after.
4. Check the **high-risk circuit breaker**; if triggered, transition to `ESCALATED`.
5. Assign strictly disjoint write ownership for `backend-worker` and/or `frontend-worker` (assign shared contracts/types/root configs in the main thread first or exclusively to `backend-worker`; or use separate git worktrees via `--cwd`) and write `$RUN_DIR/plan-r<N>.md`.
6. Update `state.json` (`state: "IMPLEMENT"`) and append to `events.jsonl`.

### 3. `IMPLEMENT` (Reused Workers)

- **Round 1**: Launch needed worker(s) (`worker-be` / `worker-fe`) with `$RUN_DIR/plan-r1.md` and `$RUN_DIR/repro-r1.md`, plus strict file ownership and local test expectations. Instruct the worker to verify the new regression test **fails before the fix** (or reuse the failing case from `repro-r1.md`) and passes after, including that fail→pass evidence in its report. Wait with `hc wait --children all`.
- **Round 2+**: Reuse existing worker terminal(s) via `hc send <slug>` pointing to `$RUN_DIR/plan-r<N>.md` and `$RUN_DIR/diag-r<N>.md` (or `$RUN_DIR/verify-r<N-1>.md` on fast-path). Wait with `hc wait <slug>`.
- If any worker is `blocked` or `error` needing human action, transition to `ESCALATED`. If workers ran in isolated git worktrees (`--cwd <worktree>`), merge/integrate their changes into `$REPO` before starting `VERIFY`. Otherwise transition to `VERIFY`.

### 4. `VERIFY` (Reused `verifier`)

Send the verification request to the existing `verify-main` terminal:

```sh
hc send verify-main \
  "Round <N> verification: Re-run the reproduction test from $RUN_DIR/repro-r1.md, the new regression test from $RUN_DIR/plan-r<N>.md, and the relevant typecheck/test suite. Write full results to $RUN_DIR/verify-r<N>.md and report PASS/FAIL via hc send $HC_TERMINAL_ID."
hc wait verify-main
```

Evaluate `$RUN_DIR/verify-r<N>.md`:
- **PASS** (exit code 0, regression test passes, no skipped/masked failures) → reset `last_error_fingerprint = null` and `same_error_streak = 0` in `state.json`, then transition to **Step 6 (`ACCEPT_AND_CLEANUP`)**.
- **FAIL**:
  1. Compute normalized `error_fingerprint` and update `same_error_streak` in `state.json`.
  2. If `round >= max_rounds` OR `same_error_streak >= 2` → transition to `ESCALATED`.
  3. Otherwise increment `round` and route by failure type:
     - **Obvious surface error on Round 1** (clear compile/typecheck/lint error, missing import, or single-file test assertion mismatch): skip `DIAGNOSE`, update `state.json` (`state: "PLAN"`), and loop to **Step 2 (`PLAN`)** using `$RUN_DIR/verify-r<N-1>.md`.
     - **Unclear root cause, cross-module regression, or repeat failure**: update `state.json` (`state: "DIAGNOSE"`), and proceed to **Step 5 (`DIAGNOSE`)**.

### 5. `DIAGNOSE` (Round 2+ — Fresh `code-reviewer` in DIAGNOSE Mode)

Launch a **fresh** `code-reviewer` (`diag-r<N>`) in DIAGNOSE mode:

```sh
hc run --bg --name diag-r<N> --cwd "$REPO" code-reviewer \
  "Goal: [DIAGNOSE mode] Diagnose why the Round <N-1> bug fix failed verification in $RUN_DIR/verify-r<N-1>.md.
Context: Read $RUN_DIR/repro-r1.md, $RUN_DIR/plan-r<N-1>.md, $RUN_DIR/verify-r<N-1>.md, and inspect current git diff in $REPO.
Ownership: Read-only on $REPO (read-only diagnostic commands allowed); no subagents.
Stop when: Report written to $RUN_DIR/diag-r<N>.md using DIAGNOSE format (Root Cause, Disproved vs New Hypothesis based on plan-r<N-1>.md, Evidence with file:line + trace, Smallest Repair Guidance; skip blocker/major/minor review ratings).
Report: hc send $HC_TERMINAL_ID \"diag-r<N> done: $RUN_DIR/diag-r<N>.md\""
hc wait diag-r<N>
```

Immediately run `hc kill diag-r<N> && hc rm diag-r<N>` after reading `$RUN_DIR/diag-r<N>.md`, then loop back to **Step 2 (`PLAN`)**.

### 6. `ACCEPT_AND_CLEANUP`

1. Inspect the final `git diff` and `$RUN_DIR/verify-r<N>.md` in the main thread.
2. *(Optional)* Run one final fresh `code-reviewer` only if the fix touched high-risk logic.
3. Kill and remove all remaining active terminals listed in `state.json`.
4. Set `status: "completed"` in `state.json`, append the final event to `events.jsonl`, and report the root cause, fix, regression test, verification results, and—if `DIAGNOSE` or repeat failures occurred—concrete suggestions to codify recurring errors into automated checks, scripts, templates, or skills.
