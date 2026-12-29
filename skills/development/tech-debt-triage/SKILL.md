---
name: tech-debt-triage
description: Use when auditing technical debt, prioritizing legacy code refactoring, or deciding where to invest cleanup effort using Git hotspot data and 80/20 triage instead of full rewrites.
---

# Tech Debt Triage

Find the 20% of modules causing 80% of bugs, regressions, and delivery friction using objective repository data, then produce a staged, independently mergeable refactoring queue. Do not boil the ocean.

## Guardrails

- **No full rewrites by default:** Reject "rewrite from scratch" plans unless a bounded prototype or hard architectural constraint proves incremental extraction is impossible.
- **Leave stable legacy code alone:** Old or ugly code with near-zero churn and no recent bugs is low priority. Spend effort only where change frequency and fragility intersect.
- **Facts over intuition:** Every hotspot ranking must cite measurable Git history, complexity, or test-coverage evidence—not subjective aesthetic complaints.

## Workflow

### 1. Define the triage boundary

Clarify the target repo or subsystem, the time window (default: last 6 months, or last 200 commits for slower repos), and the primary pain signal (bugs/incidents, slow feature delivery, flaky tests, or high merge conflict rate).

### 2. Collect objective hotspot data

Run read-only commands to measure churn, bug density, co-change coupling, and size. Adapt paths/filters to exclude generated files, lockfiles, and vendored code:

```sh
# Top churned files (change frequency)
git log --since="6 months ago" --name-only --pretty=format: \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -n 30

# Bug-fix density (files touched most often by fix/revert/hotfix commits)
git log --since="6 months ago" --grep="fix\|bug\|revert\|hotfix" -i --name-only --pretty=format: \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -n 30

# Largest files among top hotspots (combine with churn list)
wc -l <candidate-files> | sort -rn
```

Also inspect:
- **Co-change coupling:** Files that repeatedly change together in the same commits (hidden boundary leaks).
- **Test protection:** Whether each high-churn, high-bug file has fast unit/integration tests covering its public boundary.

### 3. Score and separate into 3 buckets (80/20)

Rank candidate modules by `Churn × Bug Density × Complexity/Coupling` and assign each to a mutually exclusive bucket:

1. **Refactor now (Top 20% active hotspots):** High churn AND high bug/friction density. Highest leverage for immediate cleanup.
2. **Opportunistic (Boy Scout rule):** Medium churn or moderate debt; clean up only when already modifying that module for feature work.
3. **Do not touch (Stable legacy):** Low churn and low incident rate, regardless of age or style. Explicitly list these so the team avoids wasted rewrites.

### 4. Design staged, mergeable refactor slices

For each **Refactor now** hotspot, break the work into small, independently mergeable PRs (1–2 days max per slice):
- State the **target seam**, **expected payoff**, and **explicit non-goals** (what stays untouched).
- **Downstream handoff:**
  - Run `blast-radius` before changing high-coupling seams or shared data/API contracts.
  - Run `tdd` to lock characterization/regression tests on the public boundary before refactoring internals.
  - Keep behavior-preserving refactors in separate commits/PRs from feature changes.

## Output (Pyramid Format)

1. **Executive Verdict:** Which 2–4 hotspots account for most risk/friction, and what NOT to rewrite.
2. **Hotspot Matrix:** Table of top candidates with `file/module`, `churn`, `bug-fix commits`, `test coverage`, `coupling risk`, and `bucket`.
3. **Staged Refactor Queue:** Ordered list of small, independently mergeable slices with concrete acceptance criteria and `blast-radius` / `tdd` prerequisites.
4. **Explicitly Deferred (Do Not Touch):** Stable legacy modules intentionally left untouched with rationale.
