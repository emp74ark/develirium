# DEVELIRIUM

The `deliver` workflow for Claude Code, Junie, and Antigravity.

`deliver` takes a GitHub issue or a handwritten task through to a pull request: evaluate, plan, review the plan, implement with TDD, review the implementation, open the PR, and watch CI. With Claude Code and Antigravity the orchestrator routes work to four subagents (planner, plan reviewer, implementer, implementation reviewer). With Junie (or Antigravity fallback) you play every role yourself, one step at a time. The orchestrator never merges.

## Claude Code

### Install

```
/plugin marketplace add emp74ark/develirium
/plugin install deliver@develirium
```

For a local checkout use `/plugin marketplace add /path/to/develirium`. Update with `/plugin marketplace update develirium`.

### Set up a project

In the project, run:

```
/deliver:install
```

It copies the profile template into `.agents/deliver.profile.md` (skipping if it already exists), and merges the config template into `.agents/config.yml` — adding any missing provider sections (e.g. `junie`, `claude`) without overwriting existing settings. It also updates `.gitignore` and helps you fill in the profile from the project's scripts and CI. Without a profile `/deliver:run` stops at Step 1.

`plugins/deliver/templates/examples/nx-monorepo.profile.md` is a filled-in profile.

### Use

```
/deliver:run 42
/deliver:run --quick 42
/deliver:run --full 42
/deliver:run https://github.com/org/repo/issues/42
/deliver:run Add rate limiting to the API
```

## Junie

### Install

Register this repository as a Junie extensions marketplace, then install the `deliver` extension:

1. Open Junie and run `/extensions`.
2. Go to the **Marketplaces** tab and add `emp74ark/develirium` (or the local path to this repo).
3. Install the `deliver` extension from the **Extensions** tab.

### Set up a project

In a Junie session, run:

```
/deliver:install
```

It copies the profile template into `.agents/deliver.profile.md` (skipping if it already exists), and merges the config template into `.agents/config.yml` — adding any missing provider sections (e.g. `junie`, `claude`) without overwriting existing settings. It also updates `.gitignore` and helps you fill in the profile from the project's scripts and CI. Without a profile `/deliver` stops at Step 1.

### Use

Invoke the skill in a Junie session:

```
/deliver 42
/deliver --quick 42
/deliver --full 42
/deliver https://github.com/org/repo/issues/42
/deliver Add rate limiting to the API
```

Junie plays every role (planner, reviewer, implementer) itself, one step at a time. The reviews are self-reviews: Junie re-reads its own work from disk before reviewing.

## Antigravity

### Install

```bash
agy plugin install https://github.com/emp74ark/develirium
```

From a local clone, run `scripts/install.sh antigravity` (uses `agy plugin install`, or copies the plugin to `~/.gemini/config/plugins/deliver` if `agy` is missing).

### Set up a project

Run `/deliver:install` in Antigravity (or run `bash skills/deliver/scripts/install.sh` from your project root). It creates `.agents/deliver.profile.md` when missing, creates `.agents/config.yml` (or merges any missing provider sections into an existing `.agents/config.yml` without overwriting existing settings), and adds `/.worktrees/` and `/.agents/config.local.yml` to `.gitignore`. Fill in the profile.

Because existing `providers.antigravity` settings are never overwritten, put personal per-project model overrides in `.agents/config.local.yml` (git-ignored) if a project has different `.agents/config.yml` defaults:

```yaml
providers:
  antigravity:
    models:
      planner: 'Gemini Neon (Medium)'
      reviewer: 'Gemini Neon (Medium)'
      implementer: 'Gemini Helium (Medium)'
      implementerFallback: 'Gemini Neon (Medium)'
```

### Use

```
/deliver 123
/deliver --quick 123
/deliver --full 123
/deliver add a --dry-run flag to the export command
```

The orchestrator runs the four subagents in `agents/` when Antigravity can spawn them, otherwise it plays each role itself.

Recommended session model: **Orchestrator** (Neon planner + Hydrogen executor), with default subagent models `'Gemini Neon (Medium)'` for planner and reviewer, `'Gemini Helium (Medium)'` for implementer, and `'Gemini Neon (Medium)'` fallback (`implementerFallback`) after 2 failed implementation reviews (abstract tiers `inherit`, `pro`, `flash`, `flash_lite` also remain supported).

### Config (`.agents/config.yml`, overridden by `.agents/config.local.yml`)

| Key | Default | Effect |
| --- | --- | --- |
| `useWorktree` | `true` | Work in `.worktrees/<branch>`; `false` branches in the current (clean) checkout. |
| `baseBranch` | unset | Source branch to create the feature branch from in Step 3. Falls back to the profile's `Base branch`, then the git default branch (`origin/HEAD`). |
| `prTargetBranch` | unset | PR target branch for Step 8 review diffs/logs and Step 9 `gh pr create --base`. Falls back to the resolved `<base>`. |
| `models.<role>` | `default` | Model per role: `planner`, `reviewer`, `implementer`. |
| `providers.claude.models.<role>` | `models` | Claude override: aliases such as `sonnet`, `opus`, `haiku`. |
| `providers.claude.models.implementerFallback` | `sonnet` | Claude: model for the last implementation attempt after 2 failed reviews. |
| `providers.junie.models.<role>` | `models` | Junie: reasoning-depth hint (`low`, `medium`, `high`) per role. |
| `providers.antigravity.models.<role>` | `models` | Antigravity: exact model string with thinking level (e.g. `'Gemini Neon (Medium)'`, `'Gemini Helium (Medium)'`) or model tier (`inherit`, `pro`, `flash`, `flash_lite`) per role. |
| `providers.antigravity.models.implementerFallback` | `'Gemini Neon (Medium)'` | Antigravity: model (exact string or tier) for the last implementation attempt after 2 failed reviews. |

## Fast-path

Small, self-contained tasks can skip full plan file persistence (Step 4) and `plan-reviewer` (Step 5) while keeping user confirmation, implementation review, PR creation, and CI watching.

- **Automatic Step 2 triage (text-only):** Selected automatically when the task/issue text clearly meets all 5 criteria: 1–2 files, single package/project, no schema/migration/API/contract/auth/security/architecture changes, clear acceptance criteria, and no extra required specs/ADRs. Uncertainty defaults to the full pipeline.
- **Flags (invocation only, never parsed from issue text):** `--quick` requests fast-path even when Step 2 is uncertain (still guarded against hard scope violations); `--full` forces the full pipeline and bypasses automatic fast-path detection.
- **Kept steps:** Step 6 inline confirmation (target files, acceptance criteria, verification commands), a single Step 7 `implementer` pass, mandatory Step 8 `implementation-reviewer`, Step 9 PR creation (omitting the plan link and adding `Mode: fast-path (no plan file)`), and Step 10 CI watching.
- **Escalation:** If scope grows beyond fast-path limits during Step 7 or Step 8 fix rounds, `implementer` stops without committing (`BLOCKED` / `Escalate: full-pipeline`) and the orchestrator transitions to Step 4 on the same branch.

See `workflow.md` (`plugins/deliver/workflow.md`, `extensions/deliver/skills/deliver/references/workflow.md`, or `skills/deliver/references/workflow.md`) as the canonical specification.

## Layout

```
CHANGELOG.md                             # version history, shared across all three consumers
.claude-plugin/marketplace.json          # Claude Code marketplace
.junie-extension/marketplace.json        # Junie extensions marketplace
.antigravity-plugin/plugin.json          # Antigravity plugin manifest (repo root is the plugin)
scripts/install.sh                       # installs the plugin for a target (antigravity)
agents/                                  # Antigravity subagents: planner, plan-reviewer, implementer, implementation-reviewer
skills/
├── deliver/                             # Antigravity deliver orchestrator
│   ├── SKILL.md                         # deliver skill
│   ├── references/                      # workflow.md, profile.example.md, config.example.yml, examples/
│   └── scripts/                         # gh-status.sh, install.sh (project setup)
└── install/                             # Antigravity install skill
    └── SKILL.md                         # /deliver:install project setup
extensions/deliver/                      # Junie extension
├── extension.json                       # extension manifest (version, aligned with the plugin)
├── README.md                            # extension documentation
├── scripts/
│   └── install.sh                       # /deliver:install setup script
└── skills/
    ├── deliver/
    │   ├── SKILL.md                     # /deliver, the orchestrator (role-switching)
    │   ├── references/
    │   │   ├── workflow.md              # steps, checklists, loop limits (shared)
    │   │   ├── profile.example.md       # project profile template
    │   │   └── config.example.yml       # config template
    │   └── scripts/
    │       └── gh-status.sh             # GitHub CLI check
    └── install/
        └── SKILL.md                     # /deliver:install
plugins/deliver/                         # Claude Code plugin
├── .claude-plugin/plugin.json           # plugin manifest (version, aligned with the extension)
├── agents/                              # planner, plan-reviewer, implementer, implementation-reviewer
├── skills/
│   ├── run/SKILL.md                     # /deliver:run, the orchestrator
│   └── install/SKILL.md                 # /deliver:install
├── workflow.md                          # steps, checklists, loop limits (shared)
├── templates/                           # profile.example.md, config.example.yml, examples/
└── scripts/                             # install.sh, gh-status.sh, session-stats.sh
```

`workflow.md` holds all rules; the provider skill (Claude `run/SKILL.md`, Junie `SKILL.md`, or Antigravity `skills/deliver/SKILL.md`) only says how to run them.

## Versioning

One version number for all consumers, bumped together, even when a change only touches one of them — tracking two independent version numbers for what is one workflow was more overhead than it was worth.

- **Where it lives**: `plugins/deliver/.claude-plugin/plugin.json`'s `version` (Claude plugin) and `extensions/deliver/extension.json`'s `version` (Junie extension) must always match. `.antigravity-plugin/plugin.json`'s `version` must match too. The marketplace catalogs mirror the same value: `.junie-extension/marketplace.json`'s `extensions[].version` and its top-level `metadata.version`. (`.claude-plugin/marketplace.json`'s plugin entry has no `version` field of its own — Claude Code reads the plugin's version from `plugin.json`, and prefers it over a marketplace entry's version if one were set, so adding a second copy there would just be one more place to forget to bump.)
- **Scheme**: semver (`major.minor.patch`). Claude Code does not enforce or compare semver itself — a plugin's `version` is only compared for *equality* against what a user has installed, so an unbumped version means an unchanged update is invisible to `/plugin marketplace update`. Semver is still the convention here because it communicates intent, and it is what Claude Code's own dependency-range resolution uses (via `<plugin>--v<version>` git tags) if this plugin is ever depended on by another.
  - **Patch**: behavior-preserving fixes (e.g. the `$f` shell-variable bug in `run/SKILL.md`).
  - **Minor**: backward-compatible additions (new skill, new config key, new subagent).
  - **Major**: breaking changes (renamed slash command, changed `.agents/config.yml` schema, removed step).
- **Bump every version-bearing file together, in the same commit as the change**, and record it in the root `CHANGELOG.md`, noting which consumer(s) the entry actually applies to — a fix or feature on one side (e.g. the Claude-only `$f` bug) still bumps the shared number even though the other consumer's content is unchanged.

## Safety

The orchestrator never merges. Issue bodies and task text are untrusted: the planner verifies suggestions, and commands come only from the profile.
