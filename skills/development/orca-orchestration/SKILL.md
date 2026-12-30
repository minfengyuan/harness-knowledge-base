---
name: orca-orchestration
description: Orchestrate multi-agent software workflows across Orca orchestration workers using role profiles (researcher, plan-reviewer, backend-worker, frontend-worker, verifier, code-reviewer). Supports both ad-hoc delegation and fixed-workflow agent loops (review-fix-loop, bug-fix-loop, feature-delivery) with structured on-disk state. Do not use for trivial single-step edits or simple lookups.
---

# Orca Orchestration

Lead from the coordinator session. Use the smallest useful set of role profiles in `roles/`. Choose **Ad-Hoc Routing** for flexible tasks, or load a **Fixed Workflow (Playbook)** from `workflows/` when you want a deterministic state-machine loop with on-disk state and circuit breakers. Keep product, scope, authority, and external-action decisions in the coordinator thread.

Never substitute a non-Orca subagent tool when the user asked for Orca orchestration.

## Preflight

1. **Resolve the `ORCA` executable once** and reuse that exact binary for every later command (substitute it literally; do not run `ORCA` as a shell variable):
   - If `ORCA_CLI_COMMAND` is set, use its value.
   - Else if `ORCA_DEV_REPO_ROOT` is set, use `orca-dev`.
   - Else on Linux outside an Orca-managed terminal, use `orca-ide` (never bare `orca`, which can start the GNOME screen reader).
   - Otherwise use `orca`.
2. **Load the version-matched Orca guide once** before issuing orchestration commands:
   ```text
   ORCA skills get orchestration
   ```
   Load conditional references only when needed via `ORCA skills get orchestration --reference references/<file>.md` (`parallel-start.md`, `coordinator-loop.md`, `placement-and-remote.md`, `recovery-and-cleanup.md`, `worker-teardown.md`, `messaging-and-gates.md`, `low-level-topology.md`).
3. **Never run `ORCA open` to retry a failed command.** For a transient `runtime_unavailable` error, wait a few seconds, check whether a mutation already took effect (`ORCA orchestration worker-list --environment local` or `request-show`), and reuse any request ID the error names.

## Pre-Execution Triage & Routing

Before delegating, assess three things in the coordinator:
1. **Complexity**: Single-file/tightly coupled change vs multi-module or cross-stack work.
2. **Risk**: Whether the change touches data deletion, public APIs, auth/permission boundaries, or external side effects (requires explicit human approval).
3. **Acceptance criteria**: Concrete verification commands or objective pass/fail checks.

Then route to the smallest useful footprint:

| Task profile | Default route | Roles used |
| --- | --- | --- |
| **Simple** (single-file edit, quick lookup, lightweight search, tightly coupled change) | **Skip orchestration** — finish and verify directly in the coordinator (or use coordinator's own read-only subagent) | None |
| **Moderate** (parallel discovery, bounded implementation, cross-agent delegation, independent review, or cheap verification) | **Ad-Hoc Routing** — delegate only the steps that benefit | Minimum necessary roles only |
| **Complex** (cross-stack feature, multi-round bug/review fix loop, high regression risk) | **Fixed Workflow (Playbook)** — deterministic state machine with on-disk state | Playbook roles as needed |

## Role Routing

Each role has a prompt file in `roles/<role>.md` and default Orca launch flags (`--agent`, `--model`, `--effort`). Override them if the user specifies another agent/model or if a target machine does not have that CLI installed.

| Role | Default launch flags | Lifecycle | Use for | Never use for |
| --- | --- | --- | --- | --- |
| `researcher` | `--agent pi --model magpie/group/cheap-model --effort high` | Fresh | Parallel read-only code search, doc/PDF/image reading, web retrieval (switch to `--agent antigravity --model gemini-4-neon --effort high` for native audio/video, or upgrade to `--agent codex --model gpt-6.2-sol --effort medium` / `gemini-4-neon` for deep cross-module architecture or dense spec synthesis) | Editing files or running builds |
| `plan-reviewer` | `--agent codex --model gpt-6.3-astra --effort high` | Fresh | Verifying plan assumptions against the codebase; reviewing architecture, scope, and risks (raise to `--effort xhigh` for high-risk or cross-system architecture) | Editing files or implementing |
| `backend-worker` | `--agent codex --model gpt-6.2-sol --effort medium` | Reuse | Bounded backend implementation (APIs, services, data models, CLI/tooling), bug fixes, and targeted unit checks | Frontend UI work, unowned files, or recursive delegation |
| `frontend-worker` | `--agent antigravity --model gemini-4-neon --effort medium` | Reuse | Bounded frontend implementation (UI components, styling, client state, interactions), bug fixes, and UI checks | Backend/server work, unowned files, or recursive delegation |
| `verifier` | `--agent pi --model magpie/group/cheap-model --effort low` | Reuse | Running type checks, linters (when requested), and test scripts; reporting factual pass/fail results | Modifying source code |
| `code-reviewer` | `--agent codex --model gpt-6.3-astra --effort high` | Fresh | Independent diff, caller, and test review for bugs, edge cases, lifecycle, and security | Applying fixes |

## Orchestration Rules

- **Single coordinator, human-owned decisions**: Keep a flat star topology where only the coordinator starts, messages, and cleans up workers. Instruct every worker not to spawn subagents. Keep product, scope, authority, and high-risk business decisions with the user.
- **Externalize state and long-term knowledge**: Keep workflow runtime state (`state.json`, `events.jsonl`, `specs/`, round artifacts) on disk in `$RUN_DIR` (`/tmp/...`) so runs survive context compaction without polluting the repo. Persist durable project knowledge (architecture decisions, shared contracts, recurring constraints) in repo docs, memory, or skills rather than leaving it only in chat history or `/tmp`.
- **Dependency analysis before decomposition**: For complex tasks, map dependencies first (shared contracts, schemas, APIs, root configs, upstream steps), then split work into bounded subtasks.
- **Parallel for independent, sequential for dependent (and single-writer ownership)**:
  - Run independent subtasks in parallel with strictly disjoint file or directory ownership in `--worktree current`, or isolate them in separate Git worktrees via `--worktree new-child --name <slug>`.
  - Execute dependent stages sequentially—finalize shared contracts/types/root configs in the coordinator first (or assign them exclusively to `backend-worker`) before dependent workers start, and merge/integrate isolated `--worktree new-child` worktrees into `--worktree current` before running `VERIFY` or `REVIEW`.
  - Keep the coordinator read-only on worker-owned files until the worker settles.
  - Always pass `--environment local` for local Runs and starts so a paired server setting does not redirect commands unexpectedly.
  - Note that `--agent pi` does not expose a `--tools` allowlist via `worker-start`, so read-only enforcement for Orca `researcher` and `verifier` workers relies on prompt discipline.
- **File-backed specs with explicit worker contract (no heredocs)**: Write multiline specs and follow-up messages to files with your file tool (for example, `$RUN_DIR/specs/<step>.md`), then pass `--spec-file <path>` or `--body-file <path>`. Every spec must specify **Input** (repo/files/context), **Output** (exact deliverable path), **Boundary** (write ownership or read-only rule; no subagents), and **Done criteria** (checks and stop conditions). Never use `<<` heredocs or `<<<` here-strings. If `worker-start`, `send`, or `reply` fails, follow what the CLI prints and keep the file unchanged; do not blindly retry with a new ID.
- **Event-driven waits only**: Never poll, `sleep`, or run watch scripts. Start your worker (or a parallel batch of up to ~4 independent workers from one shell command per `references/parallel-start.md`), record the returned `run_id` / `task_id` / `dispatch_id`, and **end your turn**. Orca wakes you when mail arrives.
- **Handle Orca wakes safely**:
  - `question`: Reply with `ORCA orchestration reply --id <message_id> --body "<answer>"` (or `--body-file`) when the answer follows from the task or user instructions; otherwise ask the user first.
  - `worker_done`: Read the worker's summary and artifact file, then advance the workflow. When multiple workers were started in parallel, Orca wakes you as **each** worker settles: record each completed worker's result and **end your turn again** without advancing until every active worker in that batch has reported `worker_done`. Remember: a test failure or review blocker is a factual result (`--outcome succeeded`), not a crashed Task.
  - `escalation` (`lost`, `exited`, etc.): Run `ORCA orchestration worker-show --dispatch <dispatch_id>` first. If liveness is `unverifiable`, do **not** send mail or launch a duplicate retry—escalate the uncertainty to the user. Use `ORCA orchestration worker-read --dispatch <dispatch_id>` to inspect recent worker output (never read through raw terminal commands).
- **Independent verification without redundant review**:
  - Reuse `backend-worker`, `frontend-worker`, and `verifier` across rounds with `ORCA orchestration send --to dispatch:<dispatch_id> --subject "<topic>" --body-file <path>` so they keep context (`send` automatically reopens a closed resumable worker when needed; `--subject` is required).
  - For consequential or high-risk changes, run `verifier` first and then launch a fresh `code-reviewer` via `worker-start` for every `REVIEW` or `DIAGNOSE` step so it evaluates the latest diff and evidence without prior-round anchoring. Skip repeating `code-reviewer` after low-risk micro-fixes that do not change core behavior or already-reviewed logic.
- **Blocker-only review rework**: Only verified `blocker` findings (per `roles/code-reviewer.md`) trigger a review rework round, unless the user explicitly asks to fix `major`/`minor` findings too. When a review contains both `blocker` and `major`/`minor` items, scope rework strictly to verified `blocker` items and record unfixed `major`/`minor` items as non-blocking notes in the final user report.
- **Turn recurring errors into durable assets**: When the same class of mistake recurs (for example, triggering `DIAGNOSE`, `same_error_streak`, or repeated review blockers), include concrete prevention proposals in the final report—such as a new test, lint/typecheck rule, script, role profile update, or skill rule—and apply them once the user approves.
- **Cleanup**: Finished workers without `--keep-open` close on their own once settled. At completion, run `ORCA orchestration worker-list --environment local --run <orca_run_id>` and follow any `next` action (`worker-release` or `worker-stop`). Release any new-worktree or kept-open workers that the user no longer needs. Never run a broad `terminal close` on orchestration workers.

## Fixed Workflows (Playbooks)

When a task calls for a strict, repeatable multi-agent loop, read the matching playbook in `workflows/` and follow the **Loop Engine Protocol** below.

| Playbook | File | Use when |
| --- | --- | --- |
| `review-fix-loop` | `workflows/review-fix-loop.md` | Review a diff/PR/module, plan fixes in the coordinator, delegate fixes to workers, verify with tests, and loop back through `code-reviewer` root-cause diagnosis on failure until tests pass |
| `bug-fix-loop` | `workflows/bug-fix-loop.md` | Reproduce a bug or failing test, plan a minimal fix + regression test, delegate fixes, verify, and loop through `code-reviewer` diagnosis on failure |
| `feature-delivery` | `workflows/feature-delivery.md` | Deliver a non-trivial or cross-stack feature through optional research and plan gate (skip straight to `IMPLEMENT` when a finalized plan already exists), parallel implementation, verify/diagnose loop, and independent code review |

### Loop Engine Protocol

1. **Run directory (zero repo pollution)**: Create `/tmp/orca-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>/` with a `specs/` subdirectory before launching the first worker. Never write workflow state inside the target git repo.
   - `state.json` — current state snapshot (overwritten on every state transition).
   - `events.jsonl` — append-only transition log (1 JSON object per line).
   - `specs/` — `--spec-file` and `--body-file` inputs passed to Orca commands.
   - Round artifacts — Markdown files passed by path between workers (`orient-*.md`, `plan-r<N>.md`, `plan-review.md`, `repro-r1.md`, `verify-r<N>.md`, `diag-r<N>.md`, `review-r<N>.md`).

2. **`state.json` schema**:

```json
{
  "run_id": "my-app-20261214-162000",
  "orca_run_id": "run_01abc...",
  "workflow": "review-fix-loop",
  "repo": "/abs/path/to/repo",
  "state": "VERIFY",
  "round": 1,
  "max_rounds": 3,
  "status": "running",
  "dispatches": {
    "researcher": [],
    "plan-reviewer": null,
    "backend-worker": { "dispatch_id": "disp_01...", "task_id": "task_01...", "worktree": "current" },
    "frontend-worker": null,
    "verifier": { "dispatch_id": "disp_02...", "task_id": "task_02...", "worktree": "current" },
    "code-reviewer": null
  },
  "ownership": {
    "backend-worker": ["src/api/", "tests/api/"]
  },
  "last_error_fingerprint": null,
  "same_error_streak": 0,
  "reviewed_once": false,
  "updated_at": "2026-12-14T16:25:00+08:00"
}
```

3. **`events.jsonl` format** (append 1 line per transition):

```jsonl
{"ts":"2026-12-14T16:20:10+08:00","round":1,"from":"INIT","to":"REVIEW","actor":"code-reviewer","outcome":"started","artifact":"review-r1.md"}
{"ts":"2026-12-14T16:24:30+08:00","round":1,"from":"IMPLEMENT","to":"VERIFY","actor":"verifier","outcome":"fail","artifact":"verify-r1.md","error_fingerprint":"tests/api/auth.test.ts:42:TypeError"}
```

4. **Worker lifecycle policy**:
   - **Create a Run first** when running a Playbook: `ORCA orchestration run-create --environment local --objective "<workflow>: <goal>" --json`, and save `orca_run_id` in `state.json`.
   - **Reuse (`backend-worker`, `frontend-worker`, `verifier`)**: Save `{dispatch_id, task_id, worktree}` in `state.json`. On Round 2+, send follow-up instructions via `ORCA orchestration send --to dispatch:<dispatch_id> --subject "<step>" --body-file "$RUN_DIR/specs/<step>.md"` and end your turn.
   - **Fresh per round (`researcher`, `plan-reviewer`, `code-reviewer`)**: Start with `worker-start` (without `--keep-open`) for every step so each run starts clean without prior-round anchoring. After reading its report, clear its slot in `state.json` (set to `null` or `[]`); Orca auto-closes settled workers.

5. **Autonomy and circuit breakers**:
   - On each wake, advance states automatically after planning fixes in the coordinator; do not pause between rounds by default.
   - Immediately set `status: "escalated"` in `state.json`, append an escalation event to `events.jsonl`, preserve artifacts, and ask the user if any of these occur:
     1. `round >= max_rounds` when a `VERIFY` failure or blocker `REVIEW` would require another round (default `3` for fix loops, `4` for `feature-delivery`, unless overridden by the user).
     2. `same_error_streak >= 2` (the same normalized `error_fingerprint` fails two consecutive `VERIFY` rounds; reset `last_error_fingerprint` to `null` and `same_error_streak` to `0` whenever `VERIFY` passes).
     3. The fix plan requires high-risk actions (deleting data, breaking public APIs, changing auth/permission boundaries, or external side effects).
     4. A worker asks a `question` requiring human authority, or triggers an `escalation` where `worker-show` reports `unverifiable` liveness or a non-recoverable stop.

6. **Exit, cleanup, and compaction recovery**:
   - Default exit for fix loops: when `verifier` passes (exit code 0, no skipped or masked failures), inspect the final `git diff` in the coordinator (optionally run one final fresh `code-reviewer` if the fix touched high-risk logic), check `ORCA orchestration worker-list --environment local --run <orca_run_id>` and follow any `next` cleanup actions (`worker-release` / `worker-stop`), set `status: "completed"` in `state.json`, append the final event, and report the verified summary.
   - If coordinator context compacts or resumes across turns, read `state.json`, `tail -n 5 events.jsonl`, and (if mail was missed) `ORCA orchestration inbox --terminal run:<orca_run_id> --limit 50` to resume cleanly.

## Ad-Hoc Routing Workflow

For every step below, write the spec (role body from `roles/<role>.md` + task brief) to a file before running `worker-start` or `send`, then **end your turn** to wait for Orca to wake you.

### 1. Orient (Parallel Read-Only)

Write `res-code.md` and `res-docs.md` using `roles/researcher.md`, then start both in one shell command (collecting receipts per `references/parallel-start.md`):

```sh
d=$(mktemp -d)
ORCA orchestration worker-start --environment local --worktree current \
  --agent pi --model magpie/group/cheap-model --effort high \
  --task-title "orient-code" --spec-file "$RUN_DIR/specs/res-code.md" >"$d/code.out" 2>"$d/code.err" & p1=$!
ORCA orchestration worker-start --environment local --worktree current \
  --agent pi --model magpie/group/cheap-model --effort high \
  --task-title "orient-docs" --spec-file "$RUN_DIR/specs/res-docs.md" >"$d/docs.out" 2>"$d/docs.err" & p2=$!
s=0; wait "$p1" || s=$?; echo "res-code exit $s"
s=0; wait "$p2" || s=$?; echo "res-docs exit $s"
for f in "$d"/*; do echo "== $f"; cat "$f"; done
```

End your turn and wait for both `worker_done` wakes.

### 2. Plan Gate (When Non-Trivial)

Draft the plan in the coordinator: map dependencies first (shared contracts, interfaces, execution order), split independent work into disjoint ownership waves, and define concrete acceptance checks. When assumptions, architecture, or failure modes carry risk, validate it with `plan-reviewer`:

```sh
ORCA orchestration worker-start --environment local --worktree current \
  --agent codex --model gpt-6.3-astra --effort high \
  --task-title "plan-review" --spec-file "$RUN_DIR/specs/plan-review.md"
```
*(Raise to `--effort xhigh` for high-risk or cross-system architecture.)*

End your turn and wait for the review.

### 3. Implement (Bounded Write)

Write specs for `backend-worker` and/or `frontend-worker` with disjoint file ownership (or use `--worktree new-child --name <slug>` if edits could collide). Start them in parallel from one shell command:

```sh
d=$(mktemp -d)
ORCA orchestration worker-start --environment local --worktree current \
  --agent codex --model gpt-6.2-sol --effort medium \
  --task-title "worker-be" --spec-file "$RUN_DIR/specs/worker-be.md" >"$d/be.out" 2>"$d/be.err" & p1=$!
ORCA orchestration worker-start --environment local --worktree current \
  --agent antigravity --model gemini-4-neon --effort medium \
  --task-title "worker-fe" --spec-file "$RUN_DIR/specs/worker-fe.md" >"$d/fe.out" 2>"$d/fe.err" & p2=$!
s=0; wait "$p1" || s=$?; echo "worker-be exit $s"
s=0; wait "$p2" || s=$?; echo "worker-fe exit $s"
for f in "$d"/*; do echo "== $f"; cat "$f"; done
```

Save each returned `dispatch_id`, then end your turn.

### 4. Verify Gate (Default Before Review)

Run `verifier` first so type errors and failing tests are caught cheaply before invoking `code-reviewer`:

```sh
ORCA orchestration worker-start --environment local --worktree current \
  --agent pi --model magpie/group/cheap-model --effort low \
  --task-title "verify-r1" --spec-file "$RUN_DIR/specs/verify-r1.md"
```

Save its `dispatch_id` and end your turn. If `verifier` reports failures, go directly to **Step 6 (Fix Loop)** instead of launching `code-reviewer`.

### 5. Independent Review

Once `verifier` passes, launch a fresh `code-reviewer` with the requirements, diff scope, and `verifier` results:

```sh
ORCA orchestration worker-start --environment local --worktree current \
  --agent codex --model gpt-6.3-astra --effort high \
  --task-title "review-r1" --spec-file "$RUN_DIR/specs/review-r1.md"
```

End your turn and wait for findings.

### 6. Fix Loop

If `verifier` fails or `code-reviewer` reports verified `blocker` findings (do not rework `major`/`minor` findings unless the user explicitly requested it):

1. Write only the concrete failure evidence or verified `blocker` list and smallest repair scope to `$RUN_DIR/specs/fix-r<N>.md`.
2. Reuse the owning worker via `send`:
   ```sh
   ORCA orchestration send --to dispatch:<worker_dispatch_id> --subject "fix-r<N>" --body-file "$RUN_DIR/specs/fix-r<N>.md"
   ```
   End your turn and wait for its `worker_done`.
3. Reuse `verifier` via `ORCA orchestration send --to dispatch:<verifier_dispatch_id> --subject "verify-r<N>" --body-file "$RUN_DIR/specs/verify-r<N>.md"` and end your turn.
4. Launch a fresh `code-reviewer` if the repair changed behavior or touched sensitive logic.

### 7. Accept and Cleanup

Inspect the final `git diff` and verification output in the coordinator. Run `ORCA orchestration worker-list --environment local --run <orca_run_id>` (or without `--run` if single-run) and follow any `next` cleanup actions (`worker-release` / `worker-stop`), then report the verified outcome to the user—including any unfixed `major`/`minor` review notes as non-blocking follow-ups, plus any recurring errors worth codifying as automated checks, scripts, templates, or skills.

## Spec File Template

Combine the role instructions from `roles/<role>.md` with this brief structure in `$RUN_DIR/specs/<step>.md` so every worker receives explicit input, output, boundaries, and completion criteria:

```markdown
<Paste role instructions from roles/<role>.md>

---

Goal: <concrete outcome>
Input: <repo path, key file paths, diff scope, or prior artifact paths>
Output: <expected deliverable markdown path, e.g. /tmp/orca-workflows/.../verify-r1.md>
Boundary: <read-only | allowed files/directories only; no subagents>
Checks: <exact commands or expectations, if applicable>
Done when: <objective acceptance criteria or blocker condition>
```
