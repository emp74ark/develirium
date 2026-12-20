---
name: install
description: 'Set up the deliver plugin in the current project: copy the profile and config templates into .agents/ and update .gitignore. Existing files are never overwritten.'
---

# Deliver: install

Run the setup script [install.sh](../deliver/scripts/install.sh) from the project root and show its output unchanged:

```bash
bash "$(dirname "$0")/../deliver/scripts/install.sh"
```
Or execute [install.sh](../deliver/scripts/install.sh) directly with bash in the current project directory.

It creates `.agents/deliver.profile.md` when missing, creates `.agents/config.yml` (or merges any missing provider sections into an existing `.agents/config.yml` without overwriting existing settings), and adds `/.worktrees/` and `/.agents/config.local.yml` to `.gitignore`. It never overwrites existing files.

### Antigravity model settings

Default `providers.antigravity.models` uses `'Gemini Neon (Medium)'` (`planner`, `reviewer`, `implementerFallback`) and `'Gemini Helium (Medium)'` (`implementer`). Both exact `agy` model strings with thinking levels (`Low`, `Medium`, `High`, `XHigh`) and abstract tiers (`inherit`, `pro`, `flash`, `flash_lite`) are supported.

Because `install.sh` never overwrites an existing `providers.antigravity` section, if `.agents/config.yml` already existed with different project settings, put your personal model overrides in `.agents/config.local.yml` (git-ignored) without modifying `.agents/config.yml`:

```yaml
providers:
  antigravity:
    models:
      planner: 'Gemini Neon (Medium)'
      reviewer: 'Gemini Neon (Medium)'
      implementer: 'Gemini Helium (Medium)'
      implementerFallback: 'Gemini Neon (Medium)'
```

Then inspect the project and help fill in the profile. If `.agents/deliver.profile.md` was just created:

1. Look at the project: `package.json` scripts, `nx.json`, `Makefile`, CI workflows (`.github/workflows/`), the base branch (`git symbolic-ref refs/remotes/origin/HEAD` or `git remote show origin`), and the rules files (`.agents/AGENTS.md`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`). Inspect each candidate that exists: if a file is only a short redirect/pointer to another canonical rules file (for example, `Read .agents/AGENTS.md`, `See AGENTS.md`, or `@.agents/AGENTS.md`), follow the pointer (including chained pointers) to its existing target, list **only** the canonical file(s) once in `Rules files:`, and omit the redirect shims (if the target does not exist, keep the pointer and flag it to the user). Keep a file alongside its target only when it contains distinct rules of its own; if no rules files exist, set `Rules files: none`.
2. Propose values for the profile's commands, base branch, branch prefix, rules files, and required checks. Ask the user to confirm before editing the file. See [profile.example.md](../deliver/references/profile.example.md) and [nx-monorepo.profile.md](../deliver/references/examples/nx-monorepo.profile.md) in the deliver skill's folder for reference.
3. Tell the user that `/deliver <issue number | issue URL | task>` is ready to use.

If the profile already existed, report what was kept.
