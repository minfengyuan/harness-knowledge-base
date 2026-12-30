# Playbook: `review-fix-loop`

Code review → main-thread fix plan → bounded worker implementation → verifier check → fresh `code-reviewer` root-cause diagnosis on failure, looping until tests pass or a circuit breaker trips.

Follow the **Loop Engine Protocol** in `../SKILL.md` for `state.json`, `events.jsonl`, terminal lifecycle, and circuit breakers.

## State Machine

```text
INIT
  └─> REVIEW (Round 1, fresh code-reviewer)
        ├─ no blockers ───────────────────────────────> ACCEPT_AND_CLEANUP
        └─ blockers found ────────────────────────────> PLAN (main thread)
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
| `INIT` | Main | Create run dir + `state.json` | `state.json` | `REVIEW` |
| `REVIEW` | `code-reviewer` | Fresh (`review-r1`); kill+rm after read | `review-r1.md` | `PLAN` or `ACCEPT_AND_CLEANUP` |
| `PLAN` | Main | Main thread only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `hc send` on Round 2+ | Worker report | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `hc send` on Round 2+ | `verify-r<N>.md` | `ACCEPT_AND_CLEANUP`, `PLAN`, `DIAGNOSE`, or `ESCALATED` |
| `DIAGNOSE` | `code-reviewer` | Fresh (`diag-r<N>`); kill+rm after read | `diag-r<N>.md` | `PLAN` |
| `ACCEPT_AND_CLEANUP` | Main | Kill+rm all remaining active terminals | Final summary | Done (`status: "completed"`) |
| `ESCALATED` | Main | Preserve artifacts; pause for user | `state.json` | Wait for user (`status: "escalated"`) |

## Step-by-Step Execution

Set `RUN_DIR=/tmp/hc-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>` and `REPO=/abs/path/to/repo`.

### 0. `INIT`

1. Create `$RUN_DIR`.
2. Write initial `$RUN_DIR/state.json` with `"workflow": "review-fix-loop"`, `"state": "REVIEW"`, `"round": 1`, `"max_rounds": 3`, `"status": "running"`.
3. Append the `INIT -> REVIEW` line to `$RUN_DIR/events.jsonl`.

### 1. `REVIEW` (Round 1 — Fresh `code-reviewer`)

Launch a fresh `code-reviewer` to inspect the target diff, branch, or files along with callers and tests:

```sh
hc run --bg --name review-r1 --cwd "$REPO" code-reviewer \
  "Goal: Review <diff/branch/file scope> for bugs, edge cases, lifecycle issues, security, and test gaps.
Context: Repo $REPO. Inspect git diff and surrounding callers/tests.
Ownership: Read-only; no subagents.
Stop when: Report written to $RUN_DIR/review-r1.md in pyramid format (Verdict + severity-grouped blocker / major / minor per templates/code-reviewer.md, exact file:line refs, trigger paths/counterexamples; unverified concerns under Questions / Risks).
Report: hc send $HC_TERMINAL_ID \"review-r1 done: $RUN_DIR/review-r1.md\""
hc wait review-r1
```

After reading `$RUN_DIR/review-r1.md`:
1. Immediately clean up the reviewer terminal: `hc kill review-r1 && hc rm review-r1` (set `terminals["code-reviewer"] = null` in `state.json`).
2. If there are **no verified `blocker` findings** (unless the user explicitly asked to fix `major`/`minor` items), transition directly to **Step 6 (`ACCEPT_AND_CLEANUP`)** and include any `major`/`minor` items as non-blocking notes in the final report.
3. Otherwise update `state.json` (`state: "PLAN"`), append event to `events.jsonl`, and proceed to `PLAN`.

### 2. `PLAN` (Main Thread)

In the main thread, read `$RUN_DIR/review-r1.md` (Round 1), `$RUN_DIR/verify-r<N-1>.md` (Round 2+ fast-path surface error), or `$RUN_DIR/diag-r<N>.md` (Round 2+ diagnosed failure):

1. Triage findings:
   - Round 1 (`review-r1.md`): keep **only verified `blocker` findings** (unless the user explicitly requested fixing `major`/`minor` items); drop false positives, unrequested refactors, and non-blocking `major`/`minor` suggestions (save non-blocking items for the final report).
   - Round 2+ (`verify-r<N-1>.md` or `diag-r<N>.md`): keep the verified root-cause fix for the verification failure.
2. Check the **high-risk circuit breaker** (data deletion, breaking public APIs, auth/permission boundary changes, external side effects). If triggered, transition to `ESCALATED` and ask the user.
3. Split work cleanly into strictly disjoint file/directory ownership for `backend-worker` and/or `frontend-worker` (assign shared contracts/types/root configs in the main thread first or exclusively to `backend-worker`; or use separate git worktrees via `--cwd`).
4. Write `$RUN_DIR/plan-r<N>.md` with:
   - Target findings / root cause to fix.
   - Exact file ownership per worker.
   - Minimal change plan and required unit/typecheck commands.
5. Update `state.json` (`state: "IMPLEMENT"`, updated `ownership`) and append to `events.jsonl`.

### 3. `IMPLEMENT` (Reused Workers)

- **Round 1** (launch only the needed worker role(s)):

```sh
hc run --bg --name worker-be --cwd "$REPO" backend-worker \
  "Goal: Apply the backend fixes in $RUN_DIR/plan-r1.md.
Context: Read $RUN_DIR/plan-r1.md and $RUN_DIR/review-r1.md.
Ownership: Edit only <backend-paths>; no subagents.
Checks: Run targeted backend unit tests/typecheck before reporting.
Stop when: Assigned fixes are implemented and local checks run, or a blocker occurs.
Report: hc send $HC_TERMINAL_ID \"worker-be r1 done\""
```

*(Launch `worker-fe` with `frontend-worker` in parallel if frontend files are in scope; ensure disjoint ownership.)*

```sh
hc wait --children all
```

- **Round 2+** (reuse existing worker terminals to preserve context):

```sh
hc send worker-be \
  "Round <N> fix: Read $RUN_DIR/plan-r<N>.md and $RUN_DIR/diag-r<N>.md (or $RUN_DIR/verify-r<N-1>.md on fast-path). Apply only the scoped fixes in <backend-paths>, run targeted checks, and report via hc send $HC_TERMINAL_ID."
hc wait worker-be
```

Record active worker slugs in `state.json` (`terminals["backend-worker"]`, `terminals["frontend-worker"]`). If a worker reports `blocked` or `error` needing human input, run `hc read <slug>` and transition to `ESCALATED`. If workers ran in isolated git worktrees (`--cwd <worktree>`), merge/integrate their changes into `$REPO` before starting `VERIFY`. Otherwise transition to `VERIFY`.

### 4. `VERIFY` (Reused `verifier`)

- **Round 1**:

```sh
hc run --bg --name verify-main --cwd "$REPO" verifier \
  "Goal: Run the project's typecheck and relevant test suite after Round 1 fixes.
Context: Repo $REPO. Scope described in $RUN_DIR/plan-r1.md.
Ownership: Read-only; no subagents.
Checks: Run exact typecheck, lint (if requested), and test commands.
Stop when: Full results (exact commands, exit codes, pass/fail counts, failure traces) are written to $RUN_DIR/verify-r1.md.
Report: hc send $HC_TERMINAL_ID \"verify r1 <PASS|FAIL>: $RUN_DIR/verify-r1.md\""
hc wait verify-main
```

- **Round 2+** (reuse `verify-main`):

```sh
hc send verify-main \
  "Round <N> verification: Re-run the typecheck and test suite for $RUN_DIR/plan-r<N>.md. Write full results to $RUN_DIR/verify-r<N>.md and report PASS/FAIL via hc send $HC_TERMINAL_ID."
hc wait verify-main
```

Evaluate `$RUN_DIR/verify-r<N>.md`:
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

Launch a **fresh** `code-reviewer` terminal (`diag-r<N>`) in DIAGNOSE mode so it investigates the failure without prior-round anchoring:

```sh
hc run --bg --name diag-r<N> --cwd "$REPO" code-reviewer \
  "Goal: [DIAGNOSE mode] Diagnose the root cause of the verification failure in $RUN_DIR/verify-r<N-1>.md.
Context: Read $RUN_DIR/verify-r<N-1>.md, $RUN_DIR/plan-r<N-1>.md, and inspect current git diff plus surrounding callers/tests in $REPO.
Ownership: Read-only on $REPO (read-only diagnostic commands allowed); no subagents.
Stop when: Report written to $RUN_DIR/diag-r<N>.md using DIAGNOSE format (Root Cause, Evidence with file:line + trace, Smallest Repair Guidance; skip blocker/major/minor review ratings).
Report: hc send $HC_TERMINAL_ID \"diag-r<N> done: $RUN_DIR/diag-r<N>.md\""
hc wait diag-r<N>
```

After reading `$RUN_DIR/diag-r<N>.md`:
1. Immediately clean up: `hc kill diag-r<N> && hc rm diag-r<N>` (set `terminals["code-reviewer"] = null`).
2. Update `state.json` (`state: "PLAN"`), append event to `events.jsonl`, and loop back to **Step 2 (`PLAN`)**.

### 6. `ACCEPT_AND_CLEANUP`

1. Inspect the final `git diff` and `$RUN_DIR/verify-r<N>.md` in the main thread.
2. If Round 1 included non-trivial logic, concurrency, lifecycle, or security `blocker` findings that unit tests alone do not fully prove, run one fresh post-fix `code-reviewer` to confirm the original blockers are closed without introducing regressions before cleanup.
3. Kill and remove every remaining active terminal recorded in `state.json`:
   ```sh
   hc kill <slug> && hc rm <slug>
   ```
4. Update `state.json` (`state: "ACCEPT_AND_CLEANUP"`, `status: "completed"`, all terminal slots `null`) and append the final event to `events.jsonl`.
5. Report to the user: rounds executed, root causes/blockers fixed, files changed, exact verification commands/results, any unfixed `major`/`minor` findings as non-blocking follow-ups, the `$RUN_DIR` path for audit trail, and—if `DIAGNOSE` or repeat failures occurred—concrete suggestions to codify recurring errors into automated checks, scripts, templates, or skills.
