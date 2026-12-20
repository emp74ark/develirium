# Support Configurable Feature Base Branch and PR Target Branch

Issue: #3

## Overview & Goals

Users need to choose separately which branch to create a feature branch from (for example, `main`) and which branch to target with the pull request (for example, `release`), configured in `.agents/config.yml` (and overridable in `.agents/config.local.yml`). When unset in config, behavior falls back to the profile's `Base branch` and then the git remote default branch (`origin/HEAD`), keeping existing setups backward-compatible.

Acceptance criteria:

1. Optional top-level keys `baseBranch` and `prTargetBranch` are documented (commented out by default) in all three `config.example.yml` templates, with `.agents/config.local.yml` overriding `.agents/config.yml`.
2. Branch resolution follows a single fallback chain (empty or unset values fall through):
   - `<base>` (source branch for Step 3): `baseBranch` (settings) → `Base branch` (profile) → git remote default branch (`git symbolic-ref --short refs/remotes/origin/HEAD` with `origin/` stripped, or the non-`(unknown)` `HEAD branch:` line of `git remote show origin`). If none yields a branch name, Step 1 stops with a clear message asking the user to set `baseBranch` in `.agents/config.yml` or `Base branch` in `.agents/deliver.profile.md`.
   - `<target>` (PR target branch for Steps 8 and 9): `prTargetBranch` (settings) → `<base>`.
3. Step 3 creates the feature branch from `origin/<base>` and, when `<target>` differs from `<base>`, also runs `git fetch origin <target>` so a missing or misspelled `prTargetBranch` fails fast before creating the branch.
4. Step 8 has the orchestrator run `git fetch origin <target>` before invoking the read-only implementation reviewer and pass `<target>`, and the reviewer inspects `git diff origin/<target>...HEAD` and `git log origin/<target>..HEAD --oneline`.
5. Step 9 opens the pull request with `gh pr create --base <target> --head <branch> ...`.
6. All three consumers (Claude plugin, Junie extension, Antigravity plugin) stay aligned, preserving the intentional line 5 difference in `skills/deliver/references/workflow.md`.
7. Existing `.agents/config.yml` and `.agents/deliver.profile.md` files keep working with no changes to `merge_config` in any `install.sh` script.
8. Documentation (`README.md`, `extensions/deliver/README.md`, `CHANGELOG.md`) is updated and all four version-bearing JSON manifests are bumped together from `0.5.0` to `0.6.0`.

## Suggestions Checked

- **"Add to the config target for PRs" (issue #3 body) — kept.** Confirmed with the user (Option B) to place the settings in `.agents/config.yml` (overridable in `.agents/config.local.yml`) rather than `.agents/deliver.profile.md`, and to add both `baseBranch` and `prTargetBranch` as optional commented-out keys (Option A for defaults/migration: no `merge_config` changes). Evidence: `plugins/deliver/templates/config.example.yml:1-28` uses flat top-level camelCase keys (`useWorktree: true`) before `models:`/`providers:`; `plugins/deliver/workflow.md:32` defines `.agents/config.yml` + `.agents/config.local.yml` override precedence; `README.md:159` classifies a new config key as a backward-compatible minor bump. Note the tension with `plugins/deliver/workflow.md:5` (which assigns project-specific values to `.agents/deliver.profile.md`); it is resolved by keeping the profile's `Base branch` as the fallback when `baseBranch` is unset in config.

## Stages

Note: This repository contains markdown workflow definitions, YAML templates, JSON manifests, and bash setup scripts with no test runner or linter (`.agents/deliver.profile.md` sets `lint: none`, `test: none`, `build: none`, `all: none`). Each stage uses deterministic shell verification commands instead of unit tests.

### Stage 1: Add optional `baseBranch` and `prTargetBranch` keys to config templates

- Files:
  - `plugins/deliver/templates/config.example.yml`
  - `extensions/deliver/skills/deliver/references/config.example.yml`
  - `skills/deliver/references/config.example.yml`
- Change:
  - Immediately after `useWorktree: true` (line 2) and before `models:` (line 4) in all three files, add:
    ```yaml

    # Optional branch overrides (commented out = fall back to profile's Base branch, then git default branch).
    # baseBranch: 'main'
    # prTargetBranch: 'release'
    ```
  - Do not modify any `install.sh` script (`merge_config` only scans lines under `^providers:`).
- Tests (written first): none — YAML template files only (`profile` sets `test: none`, `lint: none`).
- Reuse: follow the existing flat camelCase key style (`useWorktree: true`) and comment style (`plugins/deliver/templates/config.example.yml:1-28`).
- Verify:
  ```bash
  diff -u plugins/deliver/templates/config.example.yml extensions/deliver/skills/deliver/references/config.example.yml
  diff -u plugins/deliver/templates/config.example.yml skills/deliver/references/config.example.yml
  python3 -c '
  import yaml
  for p in [
      "plugins/deliver/templates/config.example.yml",
      "extensions/deliver/skills/deliver/references/config.example.yml",
      "skills/deliver/references/config.example.yml",
  ]:
      data = yaml.safe_load(open(p))
      assert data["useWorktree"] is True, (p, data)
      assert "baseBranch" not in data and "prTargetBranch" not in data, (p, data)
  '
  tmpdir=$(mktemp -d)
  trap 'rm -rf "$tmpdir"' EXIT
  for script in plugins/deliver/scripts/install.sh extensions/deliver/scripts/install.sh skills/deliver/scripts/install.sh; do
      fresh="$tmpdir/$(echo "$script" | tr '/' '_')_fresh"
      mkdir -p "$fresh"
      bash "$script" "$fresh" || exit 1
      python3 -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1])); assert "baseBranch" not in d and "prTargetBranch" not in d, d' "$fresh/.agents/config.yml" || exit 1
      existing="$tmpdir/$(echo "$script" | tr '/' '_')_existing"
      mkdir -p "$existing/.agents"
      printf "useWorktree: false\n\nproviders:\n  claude:\n    models:\n      planner: 'opus'\n" > "$existing/.agents/config.yml"
      bash "$script" "$existing" || exit 1
      python3 -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1])); assert d["useWorktree"] is False and "junie" in d["providers"] and "antigravity" in d["providers"] and "baseBranch" not in d and "prTargetBranch" not in d, d' "$existing/.agents/config.yml" || exit 1
  done
  ```
- Commit: `feat: add branch keys to config templates`

### Stage 2: Update shared workflow and provider orchestrator skills

- Files:
  - `plugins/deliver/workflow.md`
  - `extensions/deliver/skills/deliver/references/workflow.md`
  - `skills/deliver/references/workflow.md` (do **not** overwrite line 5; it intentionally says `` `references/profile.example.md` in the deliver skill `` instead of `` `templates/profile.example.md` in the plugin ``)
  - `plugins/deliver/skills/run/SKILL.md` (do **not** edit any `!`...`` shell frontmatter line — per `CHANGELOG.md:54-60`, Claude Code rejects variables there)
  - `extensions/deliver/skills/deliver/SKILL.md`
  - `skills/deliver/SKILL.md`
- Changes to all three `workflow.md` files (identical line numbers):
  1. `## Settings` table (right after the `useWorktree` row at line 36): add two rows:
     ```markdown
     | `baseBranch`                                  | unset     | Optional source branch to create the feature branch from in Step 3. Unset falls back to the profile's `Base branch`, then the git default branch (`origin/HEAD`). |
     | `prTargetBranch`                              | unset     | Optional PR target branch for Step 8 review diffs/logs and Step 9 `gh pr create --base`. Unset falls back to the resolved `<base>`. |
     ```
     And right after the Settings table (before `## Step 1: Check prerequisites`), add:
     ```markdown
     Branch resolution (resolved once in Step 1; `.agents/config.local.yml` overrides `.agents/config.yml`, and empty or unset values fall through):

     - `<base>`: `baseBranch` (settings) → `Base branch` (profile) → git remote default branch (`git symbolic-ref --short refs/remotes/origin/HEAD | sed 's|^origin/||'`, or, if `refs/remotes/origin/HEAD` is unset, the non-`(unknown)` `HEAD branch:` value from `git remote show origin`). If none yields a branch name, stop in Step 1 and ask the user to set `baseBranch` in `.agents/config.yml` or `Base branch` in `.agents/deliver.profile.md`.
     - `<target>`: `prTargetBranch` (settings) → `<base>`.
     ```
  2. `## Step 1: Check prerequisites` (line 43): replace `Read the settings and the profile.` with:
     ```markdown
     Read the settings and the profile. Resolve `<base>` and `<target>` using the branch resolution rules in Settings; stop with a clear message if `<base>` cannot be determined.
     ```
  3. `## Step 3: Create the branch` (line 66): replace `The base is the profile's base branch, \`<base>\` below.` with:
     ```markdown
     `<base>` is the resolved source branch and `<target>` is the resolved PR target branch from Settings. When `<target>` differs from `<base>`, also run `git fetch origin <target>` so a missing or misspelled `prTargetBranch` fails fast before creating the branch.
     ```
  4. `## Step 8: Review the implementation (implementation reviewer)` (line 194): replace line 194 with:
     ```markdown
     Before running the reviewer, the orchestrator runs `git fetch origin <target>` (where `<target>` is the resolved PR target branch from Settings) so `origin/<target>` is current, and passes `<target>` to the reviewer.

     Read the task, the plan, the profile, the rules files, and the subsystem docs for the changed code. Get the change with `git diff origin/<target>...HEAD` and `git log origin/<target>..HEAD --oneline`. The reviewer does not edit files or commit.
     ```
  5. `## Step 9: Open the pull request (orchestrator)` (line 216): replace `--base <base>` with `--base <target>` and clarify `(where <target> is the resolved PR target branch from Settings)`:
     ```markdown
     3. `gh pr create --base <target> --head <branch> --title "<title>" --body-file <file>` (where `<target>` is the resolved PR target branch from Settings). The title follows the profile's commit format. The body has a summary, the test plan, `Closes #<issue>` when there is an issue, and, if the profile says so, a link to the plan file.
     ```
- Changes to the three provider orchestrator skills:
  1. `plugins/deliver/skills/run/SKILL.md`:
     - Line 51 (`1. **Prerequisites.**`): replace `Use the settings and \`gh\` status above.` with `Use the settings and \`gh\` status above, and resolve \`<base>\` and \`<target>\` as in Settings.`
     - Line 58 (`8. **Review the implementation.**`): replace `Spawn \`deliver:implementation-reviewer\` with the working directory, the plan path, and the task text.` with `First run \`git fetch origin <target>\` (using the resolved \`<target>\` from Settings). Spawn \`deliver:implementation-reviewer\` with the working directory, the plan path, the task text, and the resolved \`<target>\` branch.`
  2. `extensions/deliver/skills/deliver/SKILL.md`:
     - Line 31 (`1. **Prerequisites.**`): insert `Resolve \`<base>\` and \`<target>\` as in Settings.` right after `Read the settings (\`.agents/config.yml\`, then \`.agents/config.local.yml\`) and the profile.`
     - Line 49 (`8. **Review the implementation.**`, item 1): replace `` 1. Re-read the plan and run `git diff origin/<base>...HEAD` and `git log origin/<base>..HEAD --oneline`. Do not rely on what you remember writing. `` with `` 1. Run `git fetch origin <target>` (using the resolved `<target>` from Settings), re-read the plan, and run `git diff origin/<target>...HEAD` and `git log origin/<target>..HEAD --oneline`. Do not rely on what you remember writing. ``
  3. `skills/deliver/SKILL.md`:
     - Line 40 (`1. **Prerequisites.**`): insert `Resolve \`<base>\` and \`<target>\` as in Settings.` right after `Read the settings (\`.agents/config.yml\`, then \`.agents/config.local.yml\`) and the profile (\`.agents/deliver.profile.md\`).`
     - Line 63 (`8. **Review the implementation.**`, *Subagent*): replace `Spawn \`implementation-reviewer\` with the working directory, the plan path, and the task text.` with `First run \`git fetch origin <target>\` (using the resolved \`<target>\` from Settings). Spawn \`implementation-reviewer\` with the working directory, the plan path, the task text, and the resolved \`<target>\` branch.`
     - Line 64 (`8. **Review the implementation.**`, *Fallback*): replace `` Freshly inspect `git diff origin/<base>...HEAD` and run verification commands. `` with `` Run `git fetch origin <target>` first, then freshly inspect `git diff origin/<target>...HEAD` and `git log origin/<target>..HEAD --oneline`, and run verification commands. ``
- Tests (written first): none — markdown workflow instructions only (`profile` sets `test: none`, `lint: none`).
- Reuse: existing `workflow.md` Settings precedence rule (line 32) and existing agent definitions (`agents/implementation-reviewer.md`, `plugins/deliver/agents/implementation-reviewer.md` already delegate directly to Step 8 and need no edits).
- Verify:
  ```bash
  diff -u plugins/deliver/workflow.md extensions/deliver/skills/deliver/references/workflow.md
  diff -u <(sed '5d' plugins/deliver/workflow.md) <(sed '5d' skills/deliver/references/workflow.md)
  grep -q '`references/profile.example.md` in the deliver skill' skills/deliver/references/workflow.md
  ! grep -n -E 'origin/<base>\.\.\.?HEAD|--base <base>' \
    plugins/deliver/workflow.md \
    extensions/deliver/skills/deliver/references/workflow.md \
    skills/deliver/references/workflow.md \
    plugins/deliver/skills/run/SKILL.md \
    extensions/deliver/skills/deliver/SKILL.md \
    skills/deliver/SKILL.md
  for f in \
    plugins/deliver/workflow.md \
    extensions/deliver/skills/deliver/references/workflow.md \
    skills/deliver/references/workflow.md; do
    { grep -q 'baseBranch' "$f" && grep -q 'prTargetBranch' "$f" && grep -q 'origin/<target>...HEAD' "$f" && grep -q -- '--base <target>' "$f"; } || exit 1
  done
  for f in \
    plugins/deliver/skills/run/SKILL.md \
    extensions/deliver/skills/deliver/SKILL.md \
    skills/deliver/SKILL.md; do
    grep -q 'git fetch origin <target>' "$f" || exit 1
  done
  agy plugin validate --strict .
  ```
- Commit: `feat: support baseBranch and prTargetBranch in workflow`

### Stage 3: Update docs, changelog, and bump shared version to `0.6.0`

- Files:
  - `README.md`
  - `extensions/deliver/README.md`
  - `CHANGELOG.md`
  - `plugins/deliver/.claude-plugin/plugin.json`
  - `extensions/deliver/extension.json`
  - `.antigravity-plugin/plugin.json`
  - `.junie-extension/marketplace.json`
- Changes:
  1. `README.md`: in the Config table right after the `useWorktree` row (line 99), add:
     ```markdown
     | `baseBranch` | unset | Source branch to create the feature branch from in Step 3. Falls back to the profile's `Base branch`, then the git default branch (`origin/HEAD`). |
     | `prTargetBranch` | unset | PR target branch for Step 8 review diffs/logs and Step 9 `gh pr create --base`. Falls back to the resolved `<base>`. |
     ```
  2. `extensions/deliver/README.md`: in the `### Config (optional)` YAML snippet right after `useWorktree: true` (line 67), add:
     ```yaml

     # Optional branch overrides (commented out = fall back to profile's Base branch, then git default branch).
     # baseBranch: 'main'
     # prTargetBranch: 'release'
     ```
     Leave the rest of `extensions/deliver/README.md` unchanged.
  3. `CHANGELOG.md`: add right above `## 0.5.0` (line 12):
     ```markdown
     ## 0.6.0

     - **All consumers.** Added optional `baseBranch` and `prTargetBranch` keys
       to `.agents/config.yml` (overridable in `.agents/config.local.yml`),
       allowing separate branches for creating the feature branch (Step 3) and
       reviewing/targeting the PR (Steps 8–9). When unset, `baseBranch` falls
       back to the profile's `Base branch` and then the git remote default
       branch (`origin/HEAD`), and `prTargetBranch` falls back to the resolved
       `<base>`.

     ```
  4. Bump `"version"` from `"0.5.0"` to `"0.6.0"` in all four version-bearing JSON files together (do **not** add a `version` field to `.claude-plugin/marketplace.json`):
     - `plugins/deliver/.claude-plugin/plugin.json:3`
     - `extensions/deliver/extension.json:3`
     - `.antigravity-plugin/plugin.json:5`
     - `.junie-extension/marketplace.json:8` and `.junie-extension/marketplace.json:16`
- Tests (written first): none — documentation and JSON manifests only (`profile` sets `test: none`, `lint: none`).
- Reuse: follow the `0.5.0` changelog format (`CHANGELOG.md:12-20`) and shared versioning rules (`README.md:152-162`).
- Verify:
  ```bash
  jq -es 'all(.[]; .version == "0.6.0")' \
    plugins/deliver/.claude-plugin/plugin.json \
    extensions/deliver/extension.json \
    .antigravity-plugin/plugin.json
  jq -e '.metadata.version == "0.6.0" and .extensions[0].version == "0.6.0"' .junie-extension/marketplace.json
  jq -e '(.plugins[0] | has("version") | not)' .claude-plugin/marketplace.json
  grep -q '^## 0\.6\.0$' CHANGELOG.md
  test "$(grep -rn '0\.5\.0' . --exclude-dir=.git --exclude-dir=docs | cut -d: -f1,3-)" = "./CHANGELOG.md:## 0.5.0"
  agy plugin validate --strict .
  ```
- Commit: `docs: document branch config and bump to 0.6.0`

## Risks

1. **Divergent or unrelated branch histories:** When `prTargetBranch` differs from `baseBranch`, `git diff origin/<target>...HEAD` computes from the merge-base between `origin/<target>` and `HEAD` (matching GitHub's PR diff). Any commits on `<base>` not yet merged into `<target>` will show up in the Step 8 review diff and the PR; if the two branches share no common ancestor, `...` fails.
2. **Offline or unset `origin/HEAD` fallback:** If `baseBranch` is unset in config, `Base branch` is unset in the profile, and `refs/remotes/origin/HEAD` is unset while offline (so `git remote show origin` fails), `<base>` cannot be determined. Step 1 mitigates this by stopping with a clear message asking the user to configure a branch.
3. **Preserving `skills/deliver/references/workflow.md` line 5:** Line 5 intentionally differs from the other two copies (`references/profile.example.md` vs `templates/profile.example.md`). Copying `plugins/deliver/workflow.md` verbatim would regress it; Stage 2's `diff -u <(sed '5d' ...)` check guards against this.
4. **No automated test suite or linter:** `.agents/deliver.profile.md` has `lint: none`, `test: none`, `build: none`, `all: none`, and the workflow rules are executed by AI agents rather than code. Mitigation relies on structural verification (YAML parse, `install.sh` temp-dir smoke test, `diff -u` parity, `grep` checks, `jq` version assertions, and `agy plugin validate --strict .`) plus careful Step 8 diff review.
5. **Version bump grouping vs `README.md:161`:** `README.md:161` states to bump every version-bearing file together in the same commit as the change. All four manifests and `CHANGELOG.md` are bumped together in Stage 3 (no manifest ever drifts from the others); squash-merging the PR yields a single commit matching that wording strictly.
6. **Claude Code skill frontmatter constraint:** Per `CHANGELOG.md:54-60`, `plugins/deliver/skills/run/SKILL.md` must not introduce shell variables in `!`...`` frontmatter lines. Stage 2 edits only plain prose bullets in `### Steps`.
7. **Outdated `extensions/deliver/README.md` profile snippet:** Lines 46–59 show an older profile template format; it is out of scope and intentionally left untouched (only its `### Config (optional)` YAML snippet gains the commented branch keys).
