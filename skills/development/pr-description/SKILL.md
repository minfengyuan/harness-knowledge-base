---
name: pr-description
description: Write clear, pyramid-structured pull request descriptions and lightweight RFC summaries from git diffs, commits, or branch context. Use when creating or updating a PR description.
---

# PR Description

Write pull request descriptions using the Pyramid Principle: conclusion and tradeoffs first, verification evidence second, rollback notes third, and implementation details last. Reviewers should grasp what changed, why, and whether it is safe in a single 30-second skim.

## Workflow

1. **Inspect actual changes first:** Read `git diff <base>...HEAD` and `git log <base>..HEAD --oneline`. Never invent tests, metrics, or behavior not backed by the diff or command output.
2. **Choose a Conventional Commits title** (matching `conventional-commits`, e.g., `feat(auth): enforce token rotation on refresh`).
3. **Draft top-down (Pyramid structure):**

```markdown
## Summary
- **What & why:** <1–2 sentences stating the concrete outcome and reason>
- **Key tradeoff:** <main design choice or rejected alternative; omit for trivial PRs>

## Impact & Verification
- **Scope / blast radius:** <affected modules, APIs, schemas, or "internal only">
- **Checks run:**
  - `<exact command>` — <pass/fail count or key result>

## Rollback & Risk
- **Risk level:** Low / Medium / High (<brief reason>)
- **Rollback:** <e.g., `git revert`, disable flag `X`, or migration rollback note>

<details>
<summary>Implementation details</summary>

- Group changes by concern (not a raw file-by-file changelog).
- Highlight non-obvious invariants or edge cases reviewers should check.

</details>
```

## Rules

- **No filler:** Cut throat-clearing ("This PR aims to..."), repetitive file lists that GitHub already shows, and unverified claims ("should fix", "improves performance" without numbers).
- **Scale to the diff:** For a 10-line bug fix, keep `Summary` + `Verification` to 4–6 lines and drop the collapsible details section.
- **Flag breaking changes and follow-ups explicitly:** Put breaking contract changes, required migrations, or intentionally deferred items in `Rollback & Risk` so reviewers cannot miss them.
