# Deduplicate Pointer Rules Files in Deliver Profiles and Skip Already-Loaded Rules

Issue: #4

## Overview & Goals

When `/deliver:install` generates `.agents/deliver.profile.md` in repositories that use short redirect/pointer shims (for example, a root `AGENTS.md` or `CLAUDE.md` containing `Read .agents/AGENTS.md`), the shim files can end up listed alongside the canonical rules file. In addition, the shared workflow and two provider orchestrator skills unconditionally tell roles to read rules files even when those files are already auto-loaded in the agent's system context, causing redundant `read_file` calls (reported in issue #4 as 43 reads of a 1-line `CLAUDE.md` shim across 91 Antigravity transcripts in `evnt.help` v2.8.0).

Users and subagents running `/deliver:install` and `/deliver` across Claude Code, Junie, and Antigravity need generated profiles to list only canonical rules files and need workflow instructions to avoid re-reading rules files already loaded in system context.

Acceptance criteria:

1. All three `profile.example.md` templates and both `nx-monorepo.profile.md` example profiles explicitly instruct users to list only canonical rules files and omit redirect shims (and `profile.example.md` notes that roles skip files already loaded in their system context while still following subsystem rules files they point to).
2. All three `/deliver:install` skills (Claude Code, Junie, Antigravity) instruct setup to inspect candidate rules files (including `.agents/AGENTS.md`, `AGENTS.md`, `CLAUDE.md`, and Antigravity's `GEMINI.md`), resolve short redirect/pointer shims (including chained pointers) to their canonical target(s), list only canonical files once in `Rules files:`, keep a file alongside its target only if it holds distinct rules, preserve and flag dangling pointers, set `Rules files: none` when none exist, and propose `rules files` among the profile values for user confirmation.
3. All three `workflow.md` files clarify in `## Roles` and Steps 4, 5, 7, and 8 that roles skip re-reading rules files already loaded in their system context (and do not follow a redirect to a file already loaded, while still following subsystem rules files that are not loaded), preserving the intentional line 5 difference in `skills/deliver/references/workflow.md`.
4. The two provider orchestrator skills that instruct reading `AGENTS.md` / `GEMINI.md` before the profile (`extensions/deliver/skills/deliver/SKILL.md` and `skills/deliver/SKILL.md`) add the same skip-if-already-loaded caveat.
5. `CHANGELOG.md` documents the patch release `0.6.1` across all consumers, and all four version-bearing JSON manifests are bumped together from `0.6.0` to `0.6.1` (without adding `version` to `.claude-plugin/marketplace.json`).
6. Existing `install.sh` scripts, the eight subagent `.md` definitions, and `plugins/deliver/skills/run/SKILL.md` remain unchanged.

## Suggestions Checked

- **Update `install/SKILL.md` (Claude Code, Antigravity, Junie) to inspect root `AGENTS.md` and `CLAUDE.md` and list only canonical files — kept (with refinements).** Confirmed in `plugins/deliver/skills/install/SKILL.md:20-21`, `extensions/deliver/skills/install/SKILL.md:20-21`, and `skills/install/SKILL.md:19-20`. Refinements: preserve `GEMINI.md` in Antigravity's `skills/install/SKILL.md:19`, explicitly include `.agents/AGENTS.md` in the inspection list across all three skills (so it is found even when no root shim exists), handle chained pointers, mixed-content files, dangling pointers, and the no-rules-files (`Rules files: none`) case, and add `rules files` to step 2's proposed values list. `install.sh` scripts (`plugins/deliver/scripts/install.sh:87`, `extensions/deliver/scripts/install.sh:88`, `skills/deliver/scripts/install.sh:88`) only copy templates and merge config, so they stay untouched.
- **Update `profile.example.md` and `nx-monorepo.profile.md` templates to note listing only canonical rules files and omitting redirect shims — kept.** Confirmed all three `profile.example.md` copies (`plugins/deliver/templates/profile.example.md:9`, `extensions/deliver/skills/deliver/references/profile.example.md:9`, `skills/deliver/references/profile.example.md:9`) are byte-identical and default to listing `` `AGENTS.md`, `CLAUDE.md` `` without deduplication guidance, and both `nx-monorepo.profile.md` copies (`plugins/deliver/templates/examples/nx-monorepo.profile.md:7`, `skills/deliver/references/examples/nx-monorepo.profile.md:7`) are byte-identical and lack the same note. Note: `extensions/deliver/` has no `examples/nx-monorepo.profile.md` file (and `extensions/deliver/skills/install/SKILL.md:21` points to `references/profile.example.md`), so no new file is added there.
- **Clarify in `workflow.md` / subagent prompts that roles should skip re-reading rules files already loaded in their system context — kept for `workflow.md` and provider orchestrator skills; rejected editing the 8 subagent `.md` files.** Confirmed `plugins/deliver/workflow.md:19,97,155,178,203` (and its two copies) unconditionally tell roles to read the rules files, and `extensions/deliver/skills/deliver/SKILL.md:13` and `skills/deliver/SKILL.md:10` unconditionally tell the orchestrator to read `AGENTS.md` (`or GEMINI.md`). All eight subagent files (`plugins/deliver/agents/planner.md:11`, `plugins/deliver/agents/plan-reviewer.md:10`, `plugins/deliver/agents/implementer.md:10`, `plugins/deliver/agents/implementation-reviewer.md:11`, `agents/planner.md:11`, `agents/plan-reviewer.md:11`, `agents/implementer.md:11`, `agents/implementation-reviewer.md:11`) do not mention rules files and already delegate directly to `workflow.md`. Leaving them untouched keeps `workflow.md` as the single source of truth (`README.md:152`, matching `docs/plan/pr-target-branch_plan.md:130`). `plugins/deliver/skills/run/SKILL.md` also has no rules-file read instructions and stays untouched.

## Stages

Note: This repository contains markdown workflow definitions, YAML templates, JSON manifests, and bash setup scripts with no automated test suite or linter (`.agents/deliver.profile.md` sets `lint: none`, `test: none`, `build: none`, `all: none`). Each stage uses deterministic shell verification commands instead of unit tests.

### Stage 1: Update profile templates and example profiles

- Files:
  - `plugins/deliver/templates/profile.example.md`
  - `extensions/deliver/skills/deliver/references/profile.example.md`
  - `skills/deliver/references/profile.example.md`
  - `plugins/deliver/templates/examples/nx-monorepo.profile.md`
  - `skills/deliver/references/examples/nx-monorepo.profile.md`
- Changes:
  1. In all three `profile.example.md` files, replace line 9:
     - Old:
       ```markdown
       - Rules files: `AGENTS.md`, `CLAUDE.md` (every role reads those that exist; also follow the subsystem rules files they point to)
       ```
     - New:
       ```markdown
       - Rules files: `AGENTS.md`, `CLAUDE.md` (list only canonical rules files and omit redirect shims such as a short file pointing to `.agents/AGENTS.md`; every role reads those that exist unless already loaded in its system context, and follows the subsystem rules files they point to)
       ```
  2. In both `nx-monorepo.profile.md` files, replace line 7:
     - Old:
       ```markdown
       - Rules files: `AGENTS.md`, plus the `AGENTS.md` inside each app or library the task touches
       ```
     - New:
       ```markdown
       - Rules files: `AGENTS.md`, plus the `AGENTS.md` inside each app or library the task touches (list only canonical rules files and omit redirect shims)
       ```
  3. Do not create `extensions/deliver/skills/deliver/references/examples/nx-monorepo.profile.md`.
- Tests (written first): none — markdown template files only (`profile` sets `test: none`, `lint: none`).
- Reuse: existing `Rules files:` bullet format in `plugins/deliver/templates/profile.example.md:9` and `plugins/deliver/templates/examples/nx-monorepo.profile.md:7`.
- Verify:
  ```bash
  diff -u plugins/deliver/templates/profile.example.md extensions/deliver/skills/deliver/references/profile.example.md
  diff -u plugins/deliver/templates/profile.example.md skills/deliver/references/profile.example.md
  diff -u plugins/deliver/templates/examples/nx-monorepo.profile.md skills/deliver/references/examples/nx-monorepo.profile.md
  for f in \
    plugins/deliver/templates/profile.example.md \
    extensions/deliver/skills/deliver/references/profile.example.md \
    skills/deliver/references/profile.example.md; do
    { grep -q 'list only canonical rules files and omit redirect shims' "$f" && grep -q 'already loaded in its system context' "$f"; } || exit 1
  done
  for f in \
    plugins/deliver/templates/examples/nx-monorepo.profile.md \
    skills/deliver/references/examples/nx-monorepo.profile.md; do
    grep -q 'list only canonical rules files and omit redirect shims' "$f" || exit 1
  done
  agy plugin validate --strict .
  ```
- Commit: `fix(templates): note canonical-only rules files in profile templates`

### Stage 2: Update `/deliver:install` skills to deduplicate pointer rules files

- Files:
  - `plugins/deliver/skills/install/SKILL.md`
  - `extensions/deliver/skills/install/SKILL.md`
  - `skills/install/SKILL.md`
- Changes:
  1. `plugins/deliver/skills/install/SKILL.md` (lines 20–21): replace with:
     ```markdown
     1. Look at the project: `package.json` scripts, `nx.json`, `Makefile`, CI workflows, the base branch (`git symbolic-ref refs/remotes/origin/HEAD`), and the rules files (`.agents/AGENTS.md`, `AGENTS.md`, `CLAUDE.md`). Inspect each candidate that exists: if a file is only a short redirect/pointer to another canonical rules file (for example, `Read .agents/AGENTS.md`, `See AGENTS.md`, or `@.agents/AGENTS.md`), follow the pointer (including chained pointers) to its existing target, list **only** the canonical file(s) once in `Rules files:`, and omit the redirect shims (if the target does not exist, keep the pointer and flag it to the user). Keep a file alongside its target only when it contains distinct rules of its own; if no rules files exist, set `Rules files: none`.
     2. Propose values for the profile's commands, base branch, branch prefix, rules files, and required checks. Ask the user to confirm with AskUserQuestion before editing the file. See `${CLAUDE_PLUGIN_ROOT}/templates/examples/nx-monorepo.profile.md` for a filled-in profile.
     ```
  2. `extensions/deliver/skills/install/SKILL.md` (lines 20–21): replace with:
     ```markdown
     1. Look at the project: `package.json` scripts, `nx.json`, `Makefile`, CI workflows, the base branch (`git symbolic-ref refs/remotes/origin/HEAD`), and the rules files (`.agents/AGENTS.md`, `AGENTS.md`, `CLAUDE.md`). Inspect each candidate that exists: if a file is only a short redirect/pointer to another canonical rules file (for example, `Read .agents/AGENTS.md`, `See AGENTS.md`, or `@.agents/AGENTS.md`), follow the pointer (including chained pointers) to its existing target, list **only** the canonical file(s) once in `Rules files:`, and omit the redirect shims (if the target does not exist, keep the pointer and flag it to the user). Keep a file alongside its target only when it contains distinct rules of its own; if no rules files exist, set `Rules files: none`.
     2. Propose values for the profile's commands, base branch, branch prefix, rules files, and required checks. Ask the user to confirm before editing the file. See `references/profile.example.md` in the deliver skill's folder for a filled-in profile example.
     ```
  3. `skills/install/SKILL.md` (lines 19–20): replace with:
     ```markdown
     1. Look at the project: `package.json` scripts, `nx.json`, `Makefile`, CI workflows (`.github/workflows/`), the base branch (`git symbolic-ref refs/remotes/origin/HEAD` or `git remote show origin`), and the rules files (`.agents/AGENTS.md`, `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`). Inspect each candidate that exists: if a file is only a short redirect/pointer to another canonical rules file (for example, `Read .agents/AGENTS.md`, `See AGENTS.md`, or `@.agents/AGENTS.md`), follow the pointer (including chained pointers) to its existing target, list **only** the canonical file(s) once in `Rules files:`, and omit the redirect shims (if the target does not exist, keep the pointer and flag it to the user). Keep a file alongside its target only when it contains distinct rules of its own; if no rules files exist, set `Rules files: none`.
     2. Propose values for the profile's commands, base branch, branch prefix, rules files, and required checks. Ask the user to confirm before editing the file. See [profile.example.md](../deliver/references/profile.example.md) and [nx-monorepo.profile.md](../deliver/references/examples/nx-monorepo.profile.md) in the deliver skill's folder for reference.
     ```
  4. Do not modify any `install.sh` script.
- Tests (written first): none — markdown skill instructions only (`profile` sets `test: none`, `lint: none`).
- Reuse: existing numbered project-inspection steps in all three `install/SKILL.md` files, preserving provider-specific wording (`AskUserQuestion`, `GEMINI.md`, relative links, and `git remote show origin`).
- Verify:
  ```bash
  for f in \
    plugins/deliver/skills/install/SKILL.md \
    extensions/deliver/skills/install/SKILL.md \
    skills/install/SKILL.md; do
    {
      grep -q '\.agents/AGENTS\.md' "$f" &&
      grep -q 'omit the redirect shims' "$f" &&
      grep -q 'Rules files: none' "$f" &&
      grep -q 'branch prefix, rules files, and required checks' "$f"
    } || exit 1
  done
  grep -q 'GEMINI\.md' skills/install/SKILL.md
  grep -q 'AskUserQuestion' plugins/deliver/skills/install/SKILL.md
  agy plugin validate --strict .
  ```
- Commit: `fix(install): deduplicate pointer rules files during setup`

### Stage 3: Skip re-reading already-loaded rules files in `workflow.md` and orchestrator skills

- Files:
  - `plugins/deliver/workflow.md`
  - `extensions/deliver/skills/deliver/references/workflow.md`
  - `skills/deliver/references/workflow.md` (preserve line 5 intentional difference: `` `references/profile.example.md` in the deliver skill ``)
  - `extensions/deliver/skills/deliver/SKILL.md`
  - `skills/deliver/SKILL.md`
- Changes to all three `workflow.md` files (identical line numbers):
  1. Line 19 (`## Roles`):
     - Replace:
       `Every role reads the profile and the rules files it names first, and works only inside the working directory.`
     - With:
       `Every role reads the profile and the rules files it names first (skipping any rules file already loaded in its system context, and not following a redirect to one that is; still follow subsystem rules files they point to that are not already loaded), and works only inside the working directory.`
  2. Line 97 (`## Step 4: Plan (planner)` → `### Evaluate`, item 1):
     - Replace:
       `1. Read the rules files from the profile and follow them to every subsystem rules file and doc the task touches, including any ADRs.`
     - With:
       `1. Read the rules files from the profile (skipping any already loaded in your system context) and follow them to every subsystem rules file and doc the task touches, including any ADRs.`
  3. Line 155 (`## Step 5: Review the plan (plan reviewer)`):
     - Replace:
       `Read the task, the plan, the profile, the rules files, and the subsystem docs the plan touches.`
     - With:
       `Read the task, the plan, the profile, the rules files (skipping any already loaded in your system context), and the subsystem docs the plan touches.`
  4. Line 178 (`## Step 7: Implement (implementer)`):
     - Replace:
       `Read the profile and the rules files, then the subsystem rules for the code you change, then the plan.`
     - With:
       `Read the profile and the rules files (skipping any already loaded in your system context), then the subsystem rules for the code you change, then the plan.`
  5. Line 203 (`## Step 8: Review the implementation (implementation reviewer)`):
     - Replace:
       `Read the task, the plan, the profile, the rules files, and the subsystem docs for the changed code.`
     - With:
       `Read the task, the plan, the profile, the rules files (skipping any already loaded in your system context), and the subsystem docs for the changed code.`
- Changes to provider orchestrator skills:
  1. `extensions/deliver/skills/deliver/SKILL.md` (line 13):
     - Replace:
       `` Read `AGENTS.md` if it exists, then the profile (`.agents/deliver.profile.md`), then the shared workflow. The workflow holds the steps, checklists, loop limits, and verification rules. ``
     - With:
       `` Read `AGENTS.md` if it exists (unless it, or the canonical file a redirect shim points to, is already loaded in your system context), then the profile (`.agents/deliver.profile.md`), then the shared workflow. The workflow holds the steps, checklists, loop limits, and verification rules. ``
  2. `skills/deliver/SKILL.md` (line 10):
     - Replace:
       `` Read `AGENTS.md` (or `GEMINI.md`) if it exists, then the profile, then the shared workflow. ``
     - With:
       `` Read `AGENTS.md` (or `GEMINI.md`) if it exists (unless it, or the canonical file a redirect shim points to, is already loaded in your system context), then the profile, then the shared workflow. ``
  3. Do not modify `plugins/deliver/skills/run/SKILL.md` or any of the eight subagent `.md` files (`plugins/deliver/agents/*.md`, `agents/*.md`).
- Tests (written first): none — markdown workflow instructions only (`profile` sets `test: none`, `lint: none`).
- Reuse: `workflow.md` as the single source of truth for all role rules (`README.md:152`).
- Verify:
  ```bash
  diff -u plugins/deliver/workflow.md extensions/deliver/skills/deliver/references/workflow.md
  diff -u <(sed '5d' plugins/deliver/workflow.md) <(sed '5d' skills/deliver/references/workflow.md)
  grep -q '`references/profile.example.md` in the deliver skill' skills/deliver/references/workflow.md
  for f in \
    plugins/deliver/workflow.md \
    extensions/deliver/skills/deliver/references/workflow.md \
    skills/deliver/references/workflow.md; do
    test "$(grep -c 'already loaded in ' "$f")" -eq 5 || exit 1
  done
  grep -q 'already loaded in your system context' extensions/deliver/skills/deliver/SKILL.md
  grep -q 'already loaded in your system context' skills/deliver/SKILL.md
  agy plugin validate --strict .
  ```
- Commit: `fix(workflow): skip re-reading rules files already in context`

### Stage 4: Update `CHANGELOG.md` and bump shared version to `0.6.1`

- Files:
  - `CHANGELOG.md`
  - `plugins/deliver/.claude-plugin/plugin.json`
  - `extensions/deliver/extension.json`
  - `.antigravity-plugin/plugin.json`
  - `.junie-extension/marketplace.json`
- Changes:
  1. `CHANGELOG.md`: insert right above `## 0.6.0` (line 12):
     ```markdown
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

     ```
  2. Bump `"version"` from `"0.6.0"` to `"0.6.1"` in all four version-bearing JSON manifests (do **not** add `version` to `.claude-plugin/marketplace.json`):
     - `plugins/deliver/.claude-plugin/plugin.json:3`
     - `extensions/deliver/extension.json:3`
     - `.antigravity-plugin/plugin.json:5`
     - `.junie-extension/marketplace.json:8` and `.junie-extension/marketplace.json:16`
- Tests (written first): none — changelog and JSON manifests only (`profile` sets `test: none`, `lint: none`).
- Reuse: `0.6.0` changelog format (`CHANGELOG.md:12-20`) and shared patch-versioning rules (`README.md:154-163`).
- Verify:
  ```bash
  jq -es 'all(.[]; .version == "0.6.1")' \
    plugins/deliver/.claude-plugin/plugin.json \
    extensions/deliver/extension.json \
    .antigravity-plugin/plugin.json
  jq -e '.metadata.version == "0.6.1" and .extensions[0].version == "0.6.1"' .junie-extension/marketplace.json
  jq -e '(.plugins[0] | has("version") | not)' .claude-plugin/marketplace.json
  grep -q '^## 0\.6\.1$' CHANGELOG.md
  test "$(grep -rn '0\.6\.0' . --exclude-dir=.git --exclude-dir=docs | cut -d: -f1,3-)" = "./CHANGELOG.md:## 0.6.0"
  agy plugin validate --strict .
  ```
- Commit: `docs: record rules deduplication fix and bump to 0.6.1`

## Risks

1. **Existing `.agents/deliver.profile.md` files are not rewritten:** `install.sh` never overwrites existing profiles, so projects that ran `/deliver:install` before `0.6.1` keep any redirect shims already listed in their profile until edited manually. `CHANGELOG.md` notes this explicitly.
2. **Mixed-content vs pure redirect shims:** Over-eagerly omitting a file like `CLAUDE.md` when it contains unique instructions in addition to a pointer would lose rules. Stage 2 explicitly requires keeping a file alongside its target whenever it contains distinct rules of its own, and flagging dangling pointers.
3. **Preserving `skills/deliver/references/workflow.md` line 5:** Line 5 intentionally differs from the other two `workflow.md` copies (`references/profile.example.md` vs `templates/profile.example.md`). Stage 3's `diff -u <(sed '5d' ...)` check guards against accidental overwrite.
4. **No automated test suite or linter:** `.agents/deliver.profile.md` sets `lint: none`, `test: none`, `build: none`, `all: none`, and the behavior is executed by AI agents rather than code. Verification relies on structural parity (`diff -u`), targeted `grep` assertions, `jq` manifest checks, and `agy plugin validate --strict .`, plus Step 8 diff review.
5. **Version bump grouping vs `README.md:163`:** `README.md:163` calls for bumping every version-bearing file together in the same commit as the change. All four manifests and `CHANGELOG.md` are bumped together in Stage 4 so no manifest drifts; squash-merging the PR yields a single commit matching that wording strictly.
6. **Provider-specific differences in `install/SKILL.md`:** `plugins/deliver/skills/install/SKILL.md` uses `AskUserQuestion` and `${CLAUDE_PLUGIN_ROOT}`; `extensions/deliver/skills/install/SKILL.md` points to `references/profile.example.md`; `skills/install/SKILL.md` includes `GEMINI.md`, `git remote show origin`, and relative markdown links. Stage 2 specifies full replacement blocks per file so those differences are preserved.
