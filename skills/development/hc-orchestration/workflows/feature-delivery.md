# Playbook: `feature-delivery`

Optional parallel research → optional main-thread plan + `plan-reviewer` gate → bounded parallel implementation → `verifier` check (with fresh `code-reviewer` diagnosis loop on failure) → independent `code-reviewer` gate → accept and cleanup.

Follow the **Loop Engine Protocol** in `../SKILL.md` for `state.json`, `events.jsonl`, terminal lifecycle, and circuit breakers.

## State Machine

```text
INIT
  ├─ scope unclear ──────────────────────────────────────────> ORIENT (parallel researcher)
  │                                                              └─> PLAN_GATE
  ├─ scope clear, plan needs drafting/review ────────────────> PLAN_GATE (main thread plan + fresh plan-reviewer)
  │                                                              ├─ high-risk / unresolved ambiguity ────> ESCALATED
  │                                                              └─ approved plan-r1.md ─────────────────> IMPLEMENT
  └─ finalized plan already exists in main thread ───────────> IMPLEMENT (write plan-r1.md in INIT; reused workers, disjoint ownership)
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

| State | Actor | Terminal Policy | Artifact | Next State |
| --- | --- | --- | --- | --- |
| `INIT` | Main | Create run dir + `state.json` | `state.json` (+ `plan-r1.md` if skipping to `IMPLEMENT`) | `ORIENT`, `PLAN_GATE`, or `IMPLEMENT` |
| `ORIENT` | `researcher` (1..N) | Kill+rm after read | `orient-*.md` | `PLAN_GATE` |
| `PLAN_GATE` | Main + `plan-reviewer` | Kill+rm `plan-reviewer` after read | `plan-r1.md`, `plan-review.md` | `IMPLEMENT` or `ESCALATED` |
| `PLAN` (Round 2+) | Main | Main thread only | `plan-r<N>.md` | `IMPLEMENT` or `ESCALATED` |
| `IMPLEMENT` | `backend-worker` / `frontend-worker` | Reuse via `hc send` on Round 2+ | Worker reports | `VERIFY` or `ESCALATED` |
| `VERIFY` | `verifier` | Reuse via `hc send` on Round 2+ | `verify-r<N>.md` | `REVIEW`, `PLAN`, `DIAGNOSE`, `ACCEPT_AND_CLEANUP`, or `ESCALATED` |
| `DIAGNOSE` | `code-reviewer` | Fresh (`diag-r<N>`); kill+rm after read | `diag-r<N>.md` | `PLAN` |
| `REVIEW` | `code-reviewer` | Fresh (`review-r<N>`); kill+rm after read | `review-r<N>.md` | `ACCEPT_AND_CLEANUP`, `PLAN`, or `ESCALATED` |
| `ACCEPT_AND_CLEANUP` | Main | Kill+rm all remaining active terminals | Final summary | Done (`status: "completed"`) |
| `ESCALATED` | Main | Preserve artifacts; pause for user | `state.json` | Wait for user (`status: "escalated"`) |

## Step-by-Step Execution

Set `RUN_DIR=/tmp/hc-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>` and `REPO=/abs/path/to/repo`.

### 0. `INIT`

1. Create `$RUN_DIR`.
2. Choose the entry state based on what is already done in the main thread:
   - `ORIENT`: scope or codebase needs parallel discovery first.
   - `PLAN_GATE`: discovery is complete, but the plan is not yet drafted or needs `plan-reviewer` validation.
   - `IMPLEMENT`: a concrete plan is already finalized in the main thread (and has no unresolved high-risk ambiguity). Materialize that plan into `$RUN_DIR/plan-r1.md`—including requirements, interfaces/contracts, strictly disjoint worker ownership (`backend-worker` vs `frontend-worker`), and verification commands—so downstream `IMPLEMENT` and `DIAGNOSE` steps read the same artifact path.
3. Write initial `$RUN_DIR/state.json` with `"workflow": "feature-delivery"`, `"state": "<ORIENT|PLAN_GATE|IMPLEMENT>"`, `"round": 1`, `"max_rounds": 4`, `"reviewed_once": false`, `"status": "running"`.
4. Append the initial transition event (`INIT -> <entry state>`) to `$RUN_DIR/events.jsonl`. If entering `IMPLEMENT`, jump directly to **Step 3 (`IMPLEMENT`)**.

### 1. `ORIENT` (Parallel Read-Only Discovery)

Launch 1..N `researcher` terminals with non-overlapping targets (for example, local code paths vs external API/docs):

```sh
hc run --bg --name res-code --cwd "$REPO" researcher \
  "Goal: Map relevant modules, schemas, and tests for <feature>.
Context: Repo $REPO.
Ownership: Read-only; no subagents.
Stop when: Evidence-backed findings with file:line refs are written to $RUN_DIR/orient-code.md.
Report: hc send $HC_TERMINAL_ID \"res-code done: $RUN_DIR/orient-code.md\""
hc wait --children all
```

Clean up all `researcher` terminals (`hc kill <slug> && hc rm <slug>`) right after reading their reports, then transition to `PLAN_GATE`.

### 2. `PLAN_GATE` (Main Thread + `plan-reviewer`)

1. Draft `$RUN_DIR/plan-r1.md` in the main thread using a **Dependency-First MECE Decomposition Gate** before dispatching workers:
   - Map dependencies first (shared contracts, schemas, APIs, root configs, upstream steps) and separate sequential prerequisites from independent parallel waves.
   - Break the feature into mutually exclusive, collectively exhaustive subtasks where every subtask has explicit input, output, ownership boundary, acceptance criterion, and verification command.
   - Assign strictly disjoint file/module write ownership (`backend-worker` vs `frontend-worker`); finalize shared contracts/types/root configs in the main thread first or assign them exclusively to `backend-worker` so parallel workers cannot collide.
   - Document requirements, dependency order, interfaces/contracts, ownership map, and verification commands.
2. Validate the plan with `plan-reviewer` (uses `high` reasoning by default; for high-risk or cross-system architecture, override with `codex --no-daemon -m gpt-6.3-astra -c model_reasoning_effort=xhigh --dangerously-bypass-approvals-and-sandbox --dangerously-bypass-hook-trust`):

```sh
hc run --bg --name plan-rev --cwd "$REPO" plan-reviewer \
  "Goal: Verify $RUN_DIR/plan-r1.md against the codebase for feasibility, architecture, edge cases, and risks.
Context: Repo $REPO. Read $RUN_DIR/plan-r1.md and $RUN_DIR/orient-*.md.
Ownership: Read-only; no subagents.
Stop when: Findings and blockers are written to $RUN_DIR/plan-review.md.
Report: hc send $HC_TERMINAL_ID \"plan-rev done: $RUN_DIR/plan-review.md\""
hc wait plan-rev
```

3. Immediately clean up `plan-rev` (`hc kill plan-rev && hc rm plan-rev`).
4. Incorporate valid feedback into `$RUN_DIR/plan-r1.md`. If unresolved ambiguity or a high-risk decision requires user authority, transition to `ESCALATED`. Otherwise transition to `IMPLEMENT`.

### 3. `IMPLEMENT` (Bounded Parallel Workers)

- **Round 1**: Launch `backend-worker` (`worker-be`) and/or `frontend-worker` (`worker-fe`) with disjoint file ownership (or separate git worktrees via `--cwd`), referencing `$RUN_DIR/plan-r1.md`. Wait with `hc wait --children all`.
- **Round 2+**: Reuse existing worker terminals via `hc send <slug>` referencing `$RUN_DIR/plan-r<N>.md` and the latest `$RUN_DIR/diag-r<N>.md`, `$RUN_DIR/verify-r<N-1>.md` (on fast-path), or `$RUN_DIR/review-r<N-1>.md`. Wait with `hc wait --children all` (or the targeted slug).
- Record active worker slugs and `ownership` in `state.json`. If any worker is `blocked` or `error` needing human input, transition to `ESCALATED`. If workers ran in isolated git worktrees (`--cwd <worktree>`), merge/integrate their changes into `$REPO` before starting `VERIFY`. Otherwise transition to `VERIFY`.

### 4. `VERIFY` (Reused `verifier`)

- **Round 1**: Launch `verify-main` (`verifier`) to run typechecks, linters (if requested), and test suites, writing full output to `$RUN_DIR/verify-r1.md`.
- **Round 2+**: Reuse `verify-main` via `hc send verify-main`, writing full output to `$RUN_DIR/verify-r<N>.md`.
- Wait with `hc wait verify-main`.

Evaluate `$RUN_DIR/verify-r<N>.md`:
- **PASS**:
  1. Reset `last_error_fingerprint = null` and `same_error_streak = 0` in `state.json`.
  2. If `reviewed_once` is `false` (even on Round 2+ after fixing an earlier `VERIFY` failure), OR if prior review blockers were just fixed and touched sensitive behavior: transition to **Step 6 (`REVIEW`)**.
  3. Only if `reviewed_once` is `true` and a small post-review fix passed verification with no high-risk logic changed: transition directly to **Step 7 (`ACCEPT_AND_CLEANUP`)**.
- **FAIL**:
  1. Compute normalized `error_fingerprint` and update `same_error_streak`.
  2. If `round >= max_rounds` OR `same_error_streak >= 2` → transition to `ESCALATED`.
  3. Otherwise increment `round` and route by failure type:
     - **Obvious surface error on Round 1** (clear compile/typecheck/lint error, missing import, or single-file test assertion mismatch): skip `DIAGNOSE`, draft `$RUN_DIR/plan-r<N>.md` in the main thread (`PLAN`) from `$RUN_DIR/verify-r<N-1>.md`, and loop back to **Step 3 (`IMPLEMENT`)**.
     - **Unclear root cause, cross-module regression, or repeat failure**: update `state.json` (`state: "DIAGNOSE"`), and proceed to **Step 5 (`DIAGNOSE`)**.

### 5. `DIAGNOSE` (Fresh `code-reviewer` in DIAGNOSE Mode)

Launch a **fresh** `code-reviewer` (`diag-r<N>`) in DIAGNOSE mode (skip `blocker`/`major`/`minor` review ratings; output `Root Cause`, `Evidence` with `file:line` + trace, and `Smallest Repair Guidance`; read-only diagnostic commands allowed) to diagnose `$RUN_DIR/verify-r<N-1>.md` against `$RUN_DIR/plan-r<N-1>.md` and current `git diff`, writing `$RUN_DIR/diag-r<N>.md`.

Immediately run `hc kill diag-r<N> && hc rm diag-r<N>` after reading `$RUN_DIR/diag-r<N>.md`, then draft `$RUN_DIR/plan-r<N>.md` in the main thread (`PLAN`) and loop back to **Step 3 (`IMPLEMENT`)**.

### 6. `REVIEW` (Fresh `code-reviewer`)

Launch a **fresh** `code-reviewer` (`review-r<N>`) with requirements, `$RUN_DIR/verify-r<N>.md` (passed), and current `git diff`, writing findings to `$RUN_DIR/review-r<N>.md` using the `blocker` / `major` / `minor` criteria in `../templates/code-reviewer.md`.

Immediately run `hc kill review-r<N> && hc rm review-r<N>` after reading `$RUN_DIR/review-r<N>.md` and set `reviewed_once = true` in `state.json`:
- **No verified blockers** (even if `major`/`minor` suggestions exist, unless the user explicitly asked to fix them): transition to **Step 7 (`ACCEPT_AND_CLEANUP`)** and include non-blocking `major`/`minor` items in the final report.
- **Verified blockers found**:
  - If `round >= max_rounds`: transition to `ESCALATED`.
  - Otherwise increment `round`, draft `$RUN_DIR/plan-r<N>.md` in the main thread (`PLAN`) targeting **only verified `blocker` findings** (exclude `major`/`minor` items and save them for the final report), and loop back to **Step 3 (`IMPLEMENT`)**.

### 7. `ACCEPT_AND_CLEANUP`

1. Inspect the final `git diff` and verification output in the main thread.
2. Kill and remove every remaining active terminal recorded in `state.json`.
3. Update `state.json` (`state: "ACCEPT_AND_CLEANUP"`, `status: "completed"`) and append the final event to `events.jsonl`.
4. Report the verified feature summary, files changed, checks run, any unfixed `major`/`minor` review notes as non-blocking follow-ups, the `$RUN_DIR` path, and—if recurring failures or durable project constraints surfaced—concrete suggestions to codify them as automated checks, scripts, docs, templates, or skills.
