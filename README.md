# Harness Knowledge Base

A small, opinionated collection of reusable agent skills for engineering, research, documentation, and everyday agent workflows.

Most skills work with any agent supported by the [skills CLI](https://github.com/vercel-labs/skills). Codex-specific skills live under `.codex/skills/` and may include additional Codex agent configuration.

## Install

Install skills with the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add minfengyuan/harness-knowledge-base
```

To install a specific skill:

```sh
npx skills add minfengyuan/harness-knowledge-base --skill <skill-name>
```

> [!NOTE]
> For Codex [`dev-mode`](.codex/skills/dev-mode), also copy [`.codex/agents/`](.codex/agents) into your project's `.codex/agents/` directory (or `$CODEX_HOME/agents/` for global installs) so its seven custom subagents are available.
>
> For [`hc-orchestration`](skills/development/hc-orchestration), also copy [`templates/`](skills/development/hc-orchestration/templates) into `~/.config/herdr-core/templates/` (and adjust model flags or ensure `codex`, `agy`, and `pi` are on `hc`'s `PATH`).

## Skills

### Development

- [`batch-grill-me`](skills/development/batch-grill-me) — batches material design decisions into focused interview rounds before planning
- [`blast-radius`](skills/development/blast-radius) — finds what a change could break beyond the diff and proves safety by running real code
- [`conventional-branch-naming`](skills/development/conventional-branch-naming) — generates a Git branch name using Conventional Commits 1.0.0 types
- [`conventional-commits`](skills/development/conventional-commits) — generates Conventional Commits 1.0.0 messages from staged git changes
- [`correct`](skills/development/correct) — finds repeated agent mistakes in a repo and prevents them structurally
- [`hc-orchestration`](skills/development/hc-orchestration) — orchestrates local `hc` role templates with ad-hoc routing and fixed-workflow agent loops (`review-fix-loop`, `bug-fix-loop`, `feature-delivery`)
- [`how`](skills/development/how) — explains how a codebase subsystem works in a single read-only pass
- [`no-comments`](skills/development/no-comments) — audits and deletes unnecessary comments, then fixes their underlying causes
- [`orca-orchestration`](skills/development/orca-orchestration) — orchestrates Orca worker role profiles with ad-hoc routing and fixed-workflow agent loops (`review-fix-loop`, `bug-fix-loop`, `feature-delivery`)
- [`plan-ceo-review`](skills/development/plan-ceo-review) — reviews a plan at the product level to challenge scope, ambition, and user value
- [`plan-eng-review`](skills/development/plan-eng-review) — reviews a written plan for architecture, data flow, testing, edge cases, and operational safety
- [`plan-exp-review`](skills/development/plan-exp-review) — rewrites a task, prompt, or plan around primary evidence, specific methods, and independent validation
- [`systematic-debugging`](skills/development/systematic-debugging) — diagnoses bugs, test failures, and regressions from root-cause evidence before fixing
- [`tdd`](skills/development/tdd) — guides test-driven development, red-green-refactor cycles, and test-first bug fixes

### Productivity

- [`clarifying-requirements`](skills/productivity/clarifying-requirements) — turns vague ideas into clear requirements through iterative questions
- [`handoff`](skills/productivity/handoff) — compacts the current conversation into a handoff document for another agent
- [`in-your-own-words`](skills/productivity/in-your-own-words) — restates the user's goals and problem in the agent's own words
- [`progressive-disclosure-agents-md`](skills/productivity/progressive-disclosure-agents-md) — designs and audits layered `AGENTS.md` files that load context on demand
- [`storm-research`](skills/productivity/storm-research) — conducts source-backed, multi-perspective research for complex questions
- [`unslop`](skills/productivity/unslop) — removes AI writing patterns from text
- [`writing-prd`](skills/productivity/writing-prd) — writes and revises PRD.md using the VibeVibe PRD template

### Miscellaneous

- [`photo-illustration-styles`](skills/misc/photo-illustration-styles) — recommends and transforms uploaded photos into curated illustration styles
- [`tailscale-api`](skills/misc/tailscale-api) — manages Tailscale tailnet objects over the REST API v2
- [`tailscale-cli`](skills/misc/tailscale-cli) — covers `tailscale` CLI subcommands, flags, and common workflows (v1.96+)

### Codex

- [`dev-mode`](.codex/skills/dev-mode) — coordinates seven specialized Codex subagents
- [`optimize-astra-instructions`](.codex/skills/optimize-astra-instructions) — audits and revises instructions for GPT-6 Astra

## License

[MIT](LICENSE)
