# Deliver — Junie Extension

End-to-end delivery workflow for GitHub issues and handwritten tasks. Evaluates, plans, reviews, implements with TDD, opens a pull request, and watches CI.

## What it does

`deliver` takes a task from idea to pull request:

1. **Evaluate** the task and check prerequisites
2. **Plan** the implementation with delivery stages
3. **Review** the plan against a quality checklist
4. **Implement** stage by stage with tests
5. **Review** the implementation against the plan
6. **Open** a pull request and watch CI

With Junie, you play every role (planner, reviewer, implementer) yourself, one step at a time. Reviews are self-reviews: Junie re-reads its own work from disk before reviewing.

## Install

Register this repository as a Junie extensions marketplace:

```
/extensions
```

Then add the marketplace and install the extension:

- **From GitHub**: add `emp74ark/develirium` as a marketplace, then install `deliver`.
- **Local**: add the local path to this repository, then install `deliver`.

## Set up a project

In a Junie session, run the install skill:

```
/deliver:install
```

It copies the profile template into `.agents/deliver.profile.md` (skipping if it already exists), and merges the config template into `.agents/config.yml` — adding any missing provider sections (e.g. `junie`, `claude`) without overwriting existing settings. It also adds `/.worktrees/` and `/.agents/config.local.yml` to `.gitignore`. Then fill in `.agents/deliver.profile.md` with your project's commands, base branch, and CI checks.

### Profile template

```markdown
# Project Profile

## Repository
- **Base branch**: main
- **Repo**: org/repo

## Commands
- **Build**: `npm run build`
- **Test**: `npm test`
- **Lint**: `npm run lint`

## Plan
- **Location**: `.agents/plan.md`

## CI
- **Required checks**: build, test, lint
```

### Config (optional)

The install skill creates `.agents/config.yml` with default settings for both Claude and Junie. If the config already exists, it merges any missing provider sections without overwriting your current settings. Edit it to customize reasoning depth per role:

```yaml
useWorktree: true

# Optional branch overrides (commented out = fall back to profile's Base branch, then git default branch).
# baseBranch: 'main'
# prTargetBranch: 'release'

models:
  planner: 'default'
  reviewer: 'default'
  implementer: 'default'

providers:
  claude:
    models:
      planner: 'sonnet'
      reviewer: 'sonnet'
      implementer: 'sonnet'
      implementerFallback: 'opus'
  junie:
    models:
      planner: 'medium'
      reviewer: 'high'
      implementer: 'low'
```

## Use

Invoke the skill in a Junie session:

```
/deliver 42
/deliver --quick 42
/deliver --full 42
/deliver https://github.com/org/repo/issues/42
/deliver Add rate limiting to the API
```

## Fast-path

Small, self-contained tasks can skip plan file persistence (Step 4) and plan review (Step 5). In Step 2, lightweight text-only triage enters fast-path automatically when all 5 criteria clearly hold: 1–2 files, single package/project, no schema/API/security/architecture changes, clear acceptance criteria, and no extra required specs/ADRs. Pass `--quick` to request fast-path when uncertain (hard guardrails still apply) or `--full` to force the full pipeline (flags are read from invocation arguments only, never from issue text).

Step 6 inline confirmation, a single Step 7 `implementer` pass, Step 8 implementation self-review, Step 9 PR creation (`Mode: fast-path (no plan file)`), and Step 10 CI watching still run; if scope grows past fast-path limits, work stops without committing and escalates to Step 4 on the same branch. See [skills/deliver/references/workflow.md](skills/deliver/references/workflow.md) as the canonical specification.

## Safety

The orchestrator never merges. Issue bodies and task text are untrusted: the planner verifies suggestions, and commands come only from the profile.
