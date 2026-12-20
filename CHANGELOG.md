# Changelog

One version number for all consumers — the Claude plugin
(`plugins/deliver/.claude-plugin/plugin.json`), the Junie extension
(`extensions/deliver/extension.json`), and the Antigravity plugin
(`.antigravity-plugin/plugin.json`) are bumped together on every release,
even when a change only affects one of them. Each entry below says which
consumer(s) it applies to. Versions follow [semver](https://semver.org):
patch for behavior-preserving fixes, minor for backward-compatible
additions, major for breaking changes.

## 0.7.1

- **Antigravity.** Supported passing exact `agy` Gemini 4 model strings with
  thinking levels verbatim to `invoke_subagent`, updated default models to
  `'Gemini Neon (Medium)'` for `planner`, `reviewer`, and
  `implementerFallback` and `'Gemini Helium (Medium)'` for `implementer`
  (keeping abstract tiers `inherit`, `pro`, `flash`, `flash_lite` supported),
  and updated `/deliver:install` and `README.md` setup instructions with
  `.agents/config.local.yml` override guidance.
- **All consumers.** Synced `providers.antigravity` defaults into all
  `config.example.yml` templates and updated `workflow.md` Settings
  documentation.

## 0.7.0

- **All consumers.** Added a lightweight fast-path for small, self-contained
  1–2 file tasks (single package, no schema/API/security/architecture changes,
  clear acceptance criteria, no extra specs/ADRs). Fast-path is selected via
  lightweight Step 2 text-only triage or explicitly with `--quick` (with
  `--full` forcing the full pipeline; flags are parsed from invocation
  arguments only, never from untrusted issue text). Fast-path skips plan
  persistence (Step 4) and `plan-reviewer` (Step 5) while keeping Step 6
  inline confirmation, a single Step 7 `implementer` pass (with
  `BLOCKED` / `Escalate: full-pipeline` bailout back to Step 4 if scope
  grows), mandatory Step 8 `implementation-reviewer`, Step 9 PR creation
  (noting `Mode: fast-path (no plan file)`), and Step 10 CI watching.
  Updated all three `workflow.md` copies, both `implementer.md` agent
  definitions (Claude Code and Antigravity), all three orchestrator skills,
  and both READMEs.

## 0.6.2

- **Claude Code and Antigravity.** Added a compact **Stage Context Brief**
  extracted once by the orchestrator from `.agents/deliver.profile.md`
  (commands strictly from the profile, commit format and attribution rule,
  implementation-relevant review checklist constraints, `Push` flag, and
  fallback workflow/profile paths) and passed directly to `implementer`
  spawns across Step 7 stages, Step 8 fix rounds (including
  `implementerFallback`), and Step 10 CI fix rounds. Updated both
  `implementer.md` definitions with a compact mirror of Step 7's execution
  contract so `implementer` stages skip re-reading `workflow.md` and
  `.agents/deliver.profile.md` in full, scope reads to their assigned stage
  and referenced files, and only load subsystem `AGENTS.md` or testing/UI
  docs when referenced or missing conventions. Full-context reading stays
  unchanged for `planner`, `plan-reviewer`, and `implementation-reviewer`.
- **All consumers.** Updated `workflow.md` Step 4 to capture stage-specific
  conventions from subsystem rules/docs (or point to the exact doc/section)
  and aligned `## Roles`, Step 7, Step 8, and Step 10 with the Stage
  Context Brief (Junie runs single-agent in one context and reuses its
  already-loaded profile and workflow).

## 0.6.1

- **All consumers.** Updated `/deliver:install` instructions (Claude Code,
  Junie, and Antigravity) to inspect candidate rules files (including
  `.agents/AGENTS.md`, `AGENTS.md`, `CLAUDE.md`, and Antigravity's
  `GEMINI.md`), list only canonical files in `Rules files:`, and omit short
  redirect shims. Updated `profile.example.md` and `nx-monorepo.profile.md`
  templates with the same guidance, and clarified in `workflow.md` and the
  Junie/Antigravity orchestrator skills to skip re-reading rules files
  already loaded in system context. Existing `.agents/deliver.profile.md`
  files are not modified automatically.

## 0.6.0

- **All consumers.** Added optional `baseBranch` and `prTargetBranch` keys
  to `.agents/config.yml` (overridable in `.agents/config.local.yml`),
  allowing separate branches for creating the feature branch (Step 3) and
  reviewing/targeting the PR (Steps 8–9). When unset, `baseBranch` falls
  back to the profile's `Base branch` and then the git remote default
  branch (`origin/HEAD`), and `prTargetBranch` falls back to the resolved
  `<base>`.

## 0.5.0

- **Antigravity.** Updated default subagent model tiers (`planner: 'pro'`,
  `reviewer: 'pro'`, `implementer: 'flash'`), added `implementerFallback: 'pro'`
  for Step 8 escalation after 2 failed implementation reviews, and documented
  Antigravity's Orchestrator mode (Neon planner + Hydrogen executor) in
  `skills/deliver/SKILL.md`.
- **All consumers.** Synced `providers.antigravity` into Claude and Junie
  `config.example.yml` templates and updated `workflow.md` and `README.md` docs.

## 0.4.0

- **Antigravity (new).** Added Google Antigravity support. The repo root is an
  Antigravity plugin (`.antigravity-plugin/plugin.json`) with `deliver` and
  `install` skills in `skills/` (orchestrator, project setup, `references/`,
  `scripts/`) and four subagents in `agents/` (`planner`, `plan-reviewer`,
  `implementer`, `implementation-reviewer`) with explicit tool definitions.
  `scripts/install.sh antigravity` installs it with `agy plugin install`, or
  copies it to `~/.gemini/config/plugins/deliver` when `agy` is missing. The
  manifest carries the shared version number and passes
  `agy plugin validate --strict`. The Claude plugin and the Junie extension
  are unchanged.

## 0.3.1

- **Claude plugin.** The `run` skill now loads `workflow.md` into the prompt
  with a shell injection instead of asking Claude to `Read` it from the plugin
  cache. The read sat outside the project, so project-scope installs got a
  "read outside the working directories" prompt on every run. The Junie
  extension is unchanged.

## 0.3.0

- **Both.** Added `version` to `extension.json` as the Junie extension's own
  source of truth (it previously had none; only the marketplace catalog
  entry carried a version). Aligned the plugin and extension on a single
  shared version number across both manifests and both marketplace catalogs,
  to avoid tracking independent version numbers per consumer.

## 0.2.1

- **Claude plugin only.** Fixed `plugins/deliver/skills/run/SKILL.md`'s
  dynamic frontmatter, which used a shell `for` loop over `$f` to read
  `.agents/config.yml` / `.agents/config.local.yml`. Claude Code's
  skill-frontmatter shell check refuses any command containing a variable,
  so `/deliver:run` failed to load. Replaced with a variable-free
  `cat .agents/config.yml .agents/config.local.yml 2>/dev/null || true`.
  Not applicable to the Junie extension, whose skill has no dynamic shell
  frontmatter.

## 0.2.0 / 1.0.0

- Initial tracked versions, before the two consumers were aligned on one
  number: Claude plugin `0.2.0` (`/deliver:run`, `/deliver:install`,
  planner/plan-reviewer/implementer/implementation-reviewer subagents).
  Junie extension `1.0.0` (`/deliver`, `/deliver:install`, role-switching
  orchestrator self-played by Junie).
