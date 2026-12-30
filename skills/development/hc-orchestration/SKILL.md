---
name: hc-orchestration
description: Orchestrate multi-agent software workflows across local hc (herdr-core) templates (researcher, plan-reviewer, backend-worker, frontend-worker, verifier, code-reviewer). Supports both ad-hoc delegation and fixed-workflow agent loops (review-fix-loop, bug-fix-loop, feature-delivery) with structured on-disk state. Do not use for trivial single-step edits or simple lookups.
---

# HC Orchestration

Lead from the main terminal. Use the smallest useful set of local `hc` role templates. Choose **Ad-Hoc Routing** for flexible tasks, or load a **Fixed Workflow (Playbook)** from `workflows/` when you want a deterministic state-machine loop with on-disk progress and circuit breakers. Keep product, scope, authority, and external-action decisions in the main thread.

`npx skills add` installs only the skill itself, so copy or symlink the role templates from this skill's `templates/` directory into `~/.config/herdr-core/templates/` (and adjust model flags or make sure `codex`, `agy`, and `pi` are available on `hc`'s `PATH`).

## Preflight

1. Run `hc templates` to confirm the installed role templates.
2. Check `"$HC_TERMINAL_ID"` (when running inside `hc`) so child briefs specify the exact `hc send` target.
3. Run `hc --skill` when you need low-level `hc` flags, OSC 7501 status semantics, or recovery details.

## Pre-Execution Triage & Routing

Before delegating, assess three things in the main thread:
1. **Complexity**: Single-file/tightly coupled change vs multi-module or cross-stack work.
2. **Risk**: Whether the change touches data deletion, public APIs, auth/permission boundaries, or external side effects (requires explicit human approval).
3. **Acceptance criteria**: Concrete verification commands or objective pass/fail checks.

Then route to the smallest useful footprint:

| Task profile | Default route | Roles used |
| --- | --- | --- |
| **Simple** (single-file edit, quick lookup, tightly coupled change) | **Skip orchestration** — finish and verify directly in the main thread | None |
| **Moderate** (parallel discovery, bounded implementation, independent review, or cheap verification) | **Ad-Hoc Routing** — delegate only the steps that benefit | Minimum necessary roles only |
| **Complex** (cross-stack feature, multi-round bug/review fix loop, high regression risk) | **Fixed Workflow (Playbook)** — deterministic state machine with on-disk state | Playbook roles as needed |

## Role Routing

| Template | Use for | Never use for |
| --- | --- | --- |
| `researcher` | Parallel read-only code search, doc/PDF/image reading, web retrieval (switch to `agy --model gemini-4-neon --effort high` for native audio/video, or `gpt-6.2-sol` / `gemini-4-neon` for deep cross-module architecture or dense spec synthesis) | Editing files or running builds |
| `plan-reviewer` | Verifying plan assumptions against the codebase; reviewing architecture, scope, and risks (`high` reasoning by default; use `xhigh` for high-risk or cross-system architecture) | Editing files or implementing |
| `backend-worker` | Bounded backend implementation (APIs, services, data models, CLI/tooling), bug fixes, and targeted unit checks | Frontend UI work, unowned files, or recursive delegation |
| `frontend-worker` | Bounded frontend implementation (UI components, styling, client state, interactions), bug fixes, and UI checks | Backend/server work, unowned files, or recursive delegation |
| `verifier` | Running type checks, linters (when requested), and test scripts; reporting factual pass/fail results | Modifying source code |
| `code-reviewer` | Independent diff, caller, and test review for bugs, edge cases, lifecycle, and security | Applying fixes |

If `hc templates` lists extra role templates, route to them by their `description` using the same rules.

## Orchestration Rules

- **Single coordinator, human-owned decisions**: Keep a flat star topology where only the main terminal starts, messages, and cleans up child terminals. Instruct every child not to spawn subagents. Keep product, scope, authority, and high-risk business decisions with the user.
- **Externalize state and long-term knowledge**: Keep workflow runtime state (`state.json`, `events.jsonl`, round artifacts) on disk in `$RUN_DIR` (`/tmp/...`) so runs survive context compaction without polluting the repo. Persist durable project knowledge (architecture decisions, shared contracts, recurring constraints) in repo docs, memory, or skills rather than leaving it only in chat history or `/tmp`.
- **Dependency analysis before decomposition**: For complex tasks, map dependencies first (shared contracts, schemas, APIs, root configs, upstream steps), then split work into bounded subtasks.
- **Parallel for independent, sequential for dependent**: Run independent subtasks in parallel with strictly disjoint file/directory ownership (or isolated git worktrees via `--cwd <worktree>`). Execute dependent stages sequentially—finalize shared contracts/types in the main thread (or exclusively in `backend-worker`) before dependent workers start, and merge/integrate isolated worktrees into `$REPO` before `VERIFY` or `REVIEW`. Keep the main thread read-only on worker-owned files until the worker finishes.
- **Self-contained brief (explicit contract)**: Every worker brief must specify **Input** (files/context/constraints), **Output** (exact deliverable or report path), **Boundary** (write ownership or read-only rule; no subagents), and **Done criteria** (checks and stop conditions), plus the reporting command (`hc send $HC_TERMINAL_ID` when set). If a brief is long, write it to a scratch file and pass the path in the launch message.
- **Check launch readiness**: Launch with `hc run --bg --name <slug> --cwd <repo-path> <template> "<brief>"`. Check `first_message.sent`; if `false`, run `hc read <slug>` to resolve any startup dialog before running `hc send <slug>`.
- **Event-driven waits only**: Use `hc wait --children any`, `hc wait --children all`, or `hc wait <slug>`. Never `sleep` or poll in a loop. On `reason: timeout`, inspect with `hc get`/`hc read` or wait again.
- **Blocked or error handling**: When a child reports `blocked` or `error`, run `hc read <slug>` and ask the user before approving permissions or answering dialogs. Never bypass a prompt with `hc send --force`.
- **Independent verification without redundant review**: Reuse `backend-worker`, `frontend-worker`, and `verifier` via `hc send <slug>` across fix iterations so they keep context. For consequential or high-risk changes, run `verifier` first and then a fresh `code-reviewer` for independent post-fix judgment. Skip repeating `code-reviewer` after low-risk micro-fixes that do not change core behavior or already-reviewed logic.
- **Blocker-only review rework**: Only verified `blocker` findings (per `templates/code-reviewer.md`) trigger a review rework round, unless the user explicitly asks to fix `major`/`minor` findings too. When a review contains both `blocker` and `major`/`minor` items, scope rework strictly to verified `blocker` items and record unfixed `major`/`minor` items as non-blocking notes in the final user report.
- **Turn recurring errors into durable assets**: When the same class of mistake recurs (for example, triggering `DIAGNOSE`, `same_error_streak`, or repeated review blockers), include concrete prevention proposals in the final report—such as a new test, lint/typecheck rule, script, role template update, or skill rule—and apply them once the user approves.
- **Cleanup**: Once results are accepted, kill and remove only the terminals you started (`hc kill <slug> && hc rm <slug>`). Leave the user's pre-existing terminals untouched.

## Fixed Workflows (Playbooks)

When a task calls for a strict, repeatable multi-agent loop, read the matching playbook in `workflows/` and follow the **Loop Engine Protocol** below.

| Playbook | File | Use when |
| --- | --- | --- |
| `review-fix-loop` | `workflows/review-fix-loop.md` | Review a diff/PR/module, plan fixes in the main thread, delegate fixes to workers, verify with tests, and loop back through `code-reviewer` root-cause diagnosis on failure until tests pass |
| `bug-fix-loop` | `workflows/bug-fix-loop.md` | Reproduce a bug or failing test, plan a minimal fix + regression test, delegate fixes, verify, and loop through `code-reviewer` diagnosis on failure |
| `feature-delivery` | `workflows/feature-delivery.md` | Deliver a non-trivial or cross-stack feature through optional research and plan gate (skip straight to `IMPLEMENT` when a finalized plan already exists in the main thread), parallel implementation, verify/diagnose loop, and independent code review |

### Loop Engine Protocol

1. **Run directory (zero repo pollution)**: Create `/tmp/hc-workflows/<repo-slug>-<YYYYMMDD-HHMMSS>/` before launching the first terminal. Never write workflow state inside the target git repo.
   - `state.json` — current state snapshot (overwritten on every state transition).
   - `events.jsonl` — append-only transition log (1 JSON object per line).
   - Round artifacts — Markdown files passed by path between agents (`review-r<N>.md`, `plan-r<N>.md`, `verify-r<N>.md`, `diag-r<N>.md`, etc.).

2. **`state.json` schema**:

```json
{
  "run_id": "my-app-20261203-172000",
  "workflow": "review-fix-loop",
  "repo": "/abs/path/to/repo",
  "state": "VERIFY",
  "round": 1,
  "max_rounds": 3,
  "status": "running",
  "terminals": {
    "researcher": [],
    "plan-reviewer": null,
    "backend-worker": "worker-api",
    "frontend-worker": null,
    "verifier": "verify-main",
    "code-reviewer": null
  },
  "ownership": {
    "worker-api": ["src/api/", "tests/api/"]
  },
  "last_error_fingerprint": null,
  "same_error_streak": 0,
  "reviewed_once": false,
  "updated_at": "2026-12-03T17:25:00+08:00"
}
```

3. **`events.jsonl` format** (append 1 line per transition):

```jsonl
{"ts":"2026-12-03T17:20:10+08:00","round":1,"from":"INIT","to":"REVIEW","actor":"code-reviewer","outcome":"started","artifact":"review-r1.md"}
{"ts":"2026-12-03T17:24:30+08:00","round":1,"from":"IMPLEMENT","to":"VERIFY","actor":"verifier","outcome":"fail","artifact":"verify-r1.md","error_fingerprint":"tests/api/auth.test.ts:42:TypeError"}
```

4. **Terminal lifecycle policy**:
   - **Reuse**: Keep `backend-worker`, `frontend-worker`, and `verifier` alive across rounds and send follow-up instructions via `hc send <slug>`.
   - **Fresh per round**: Launch a fresh `code-reviewer` terminal for every `REVIEW` or `DIAGNOSE` step (for example, `review-r1`, `diag-r2`) so it evaluates the latest diff and failure evidence without prior-round anchoring. Immediately run `hc kill <slug> && hc rm <slug>` after reading its report and set `terminals["code-reviewer"]` to `null`.

5. **Autonomy and circuit breakers**:
   - Advance states automatically after planning fixes in the main thread; do not pause between rounds by default.
   - Immediately set `status: "escalated"` in `state.json`, append an escalation event to `events.jsonl`, preserve artifacts, and ask the user if any of these occur:
     1. `round >= max_rounds` when a `VERIFY` failure or blocker `REVIEW` would require another round (default `3` for fix loops, `4` for `feature-delivery`, unless overridden by the user).
     2. `same_error_streak >= 2` (the same normalized `error_fingerprint` fails two consecutive `VERIFY` rounds; reset `last_error_fingerprint` to `null` and `same_error_streak` to `0` whenever `VERIFY` passes).
     3. The fix plan requires high-risk actions (deleting data, breaking public APIs, changing auth/permission boundaries, or external side effects).
     4. Any child terminal reports `blocked` or `error` requiring human input or permission.

6. **Exit, cleanup, and compaction recovery**:
   - Default exit for fix loops: when `verifier` passes (exit code 0, no skipped or masked failures), inspect the final `git diff` in the main thread (optionally run one final fresh `code-reviewer` only if the fix touched high-risk logic), clean up every active terminal listed in `state.json` (`hc kill <slug> && hc rm <slug>`), set `status: "completed"`, append the final event, and report the verified summary.
   - If main-thread context compacts mid-run, read `state.json` and `tail -n 5 events.jsonl` to resume cleanly from the recorded state and round.

## Ad-Hoc Routing Workflow

### 1. Orient (Parallel Read-Only)

Spawn 1..N `researcher` terminals with non-overlapping research targets when discovery spans multiple areas (for example, local code paths vs external docs or media):

```sh
hc run --bg --name res-code --cwd /path/to/repo researcher "Map callers of Foo and summarize constraints. Read-only; no subagents. Report via hc send $HC_TERMINAL_ID."
hc run --bg --name res-docs --cwd /path/to/repo researcher "Fetch and summarize API docs for Bar. Read-only; no subagents. Report via hc send $HC_TERMINAL_ID."
hc wait --children all
```

### 2. Plan Gate (When Non-Trivial)

Draft the plan in the main thread: map dependencies first (shared contracts, interfaces, execution order), split independent work into disjoint ownership waves, and define concrete acceptance checks. When assumptions, architecture, or failure modes carry risk, validate the plan before writing code:

```sh
hc run --bg --name plan-rev --cwd /path/to/repo plan-reviewer "Verify the plan in /path/to/plan.md against the codebase. Read-only; no subagents. Report blockers via hc send $HC_TERMINAL_ID."
hc wait plan-rev
```

### 3. Implement (Bounded Write)

Launch `backend-worker` and/or `frontend-worker` with explicit, disjoint file ownership and expected local checks:

```sh
hc run --bg --name worker-api --cwd /path/to/repo backend-worker "Implement X in src/api/. Do not edit files outside src/api/ or spawn subagents. Run unit tests for src/api/. Report changed files and check results via hc send $HC_TERMINAL_ID."
hc run --bg --name worker-ui --cwd /path/to/repo frontend-worker "Build Y in src/ui/. Do not edit files outside src/ui/ or spawn subagents. Run frontend typecheck and tests for src/ui/. Report changed files and check results via hc send $HC_TERMINAL_ID."
hc wait --children all
```

### 4. Verify Gate (Default Before Review)

Run `verifier` first so type errors and failing tests are caught cheaply before invoking `code-reviewer`:

```sh
hc run --bg --name verify --cwd /path/to/repo verifier "Run the project's typecheck and test suite. Do not modify files or spawn subagents. Report exact commands, exit codes, and failure output via hc send $HC_TERMINAL_ID."
hc wait verify
```

If `verifier` fails, go directly to **Step 6 (Fix Loop)** instead of launching `code-reviewer`.

### 5. Independent Review

Once `verifier` passes, launch a fresh `code-reviewer` with the requirements, changed files/diff scope, and `verifier` results:

```sh
hc run --bg --name review --cwd /path/to/repo code-reviewer "Review current git diff for requirements X and verifier results (passed). Check callers, edge cases, lifecycle, and tests. Read-only; no subagents. Report findings via hc send $HC_TERMINAL_ID."
hc wait review
```

### 6. Fix Loop

If `verifier` fails or `code-reviewer` reports verified `blocker` findings (do not rework `major`/`minor` findings unless the user explicitly requested it):

1. Send only the concrete failure output or verified `blocker` list to the owning `backend-worker` or `frontend-worker` via `hc send <worker-slug> "<evidence and smallest repair scope>"`.
2. Re-run `verifier` after the fix.
3. Re-run `code-reviewer` if the repair changed behavior or touched sensitive logic.

### 7. Accept and Cleanup

Inspect the final `git diff` and verification output in the main thread. Once satisfied, clean up every child terminal started during the task (`hc kill <t> && hc rm <t>`) and report the verified outcome to the user—including any unfixed `major`/`minor` review notes as non-blocking follow-ups, plus any recurring errors worth codifying as automated checks, scripts, templates, or skills.

## Brief Template

Use this structure inside `"<brief>"` (or a scratch file for long briefs) so every worker receives explicit input, output, boundaries, and completion criteria:

```text
Goal: <concrete outcome>
Input: <repo path, key file paths, diff scope, or prior artifact paths>
Output: <expected deliverable or markdown report path>
Boundary: <read-only | allowed files/directories only; no subagents>
Checks: <exact commands or expectations, if applicable>
Done when: <objective acceptance criteria or blocker condition>
Report: hc send <$HC_TERMINAL_ID> "<concise summary or report file path>"
```
