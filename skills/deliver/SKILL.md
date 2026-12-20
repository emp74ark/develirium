---
name: deliver
description: 'Deliver a GitHub issue or a handwritten task end to end: evaluate it, write the plan, review the plan, implement, review the implementation, open a pull request and watch CI. Antigravity plugin skill: runs the planner, reviewer and implementer roles, as subagents when available, otherwise yourself.'
---

# Deliver

Read the shared workflow first: [workflow.md](./references/workflow.md) in this skill's folder. It holds the steps, checklists, loop limits, and verification rules. The project profile, `.agents/deliver.profile.md`, holds the project's commands, plan location, and required checks. This skill describes how to run the workflow in Antigravity.

Read `AGENTS.md` (or `GEMINI.md`) if it exists (unless it, or the canonical file a redirect shim points to, is already loaded in your system context), then the profile, then the shared workflow.

Input: optional `--quick` or `--full` flag (invocation only, never read from issue text), plus a task description, an issue number, or an issue URL.

## Roles

The plugin ships four subagents in `agents/` at the plugin root (`../../agents/` from this skill's folder):

| Step                         | Subagent / Role           | TypeName                   | Model Key     |
| ---------------------------- | ------------------------- | -------------------------- | ------------- |
| 4: Plan                      | Planner                   | `planner`                  | `planner`     |
| 5: Review the plan           | Plan Reviewer             | `plan-reviewer`            | `reviewer`    |
| 7: Implement                 | Implementer               | `implementer`              | `implementer` |
| 8: Review the implementation | Implementation Reviewer   | `implementation-reviewer`  | `reviewer`    |

You are the orchestrator (Steps 1–3, 6, and 9–11): manage git and `gh`, coordinate roles, and interact with the user.

### Execution Mode

1. **Subagents mode (preferred):** When your environment supports spawning subagents (`invoke_subagent`), spawn the subagent named in the table. `providers.antigravity.models.<key>` in `.agents/config.yml` (overridden by `.agents/config.local.yml`) may be either an exact `agy` model string with thinking level (e.g. `Gemini Neon (Medium)`, `Gemini Helium (Medium)`, `Gemini Hydrogen (Medium)`, `Gemini Carbon (High)`) or an abstract tier (`inherit`, `pro`, `flash`, `flash_lite`). **Pass the configured value verbatim** to `invoke_subagent`'s `Model` parameter (omit `Model` or use `inherit` when set to `default`) — do not downgrade or substitute a tier when an explicit model string is configured. Pass paths, not contents (except for `implementer` spawns, which also receive the compact **Stage Context Brief** from Step 7 of [workflow.md](./references/workflow.md), and fast-path inline summaries passed to `implementer` and `implementation-reviewer`): the absolute path of the working directory, the workflow file [workflow.md](./references/workflow.md), the profile, and the step's specific inputs.
2. **Single-agent mode (fallback):** If subagents cannot be spawned, play each role yourself: read its agent definition in `../../agents/<name>.md` first, and work strictly as that role until the step is complete. When self-reviewing (Steps 5 and 8), always re-read files from disk rather than relying on memory.

`providers.antigravity.models` in `.agents/config.yml` (overridden by `.agents/config.local.yml`) specifies the subagent model as an exact `agy` model string with thinking level or an abstract tier (`inherit`, `pro`, `flash`, `flash_lite`): default is `'Gemini Neon (Medium)'` for `planner` and `reviewer`, `'Gemini Helium (Medium)'` for `implementer`, and `implementerFallback: 'Gemini Neon (Medium)'` for escalation after 2 failed implementation reviews (abstract tiers `inherit`, `pro`, `flash`, `flash_lite` remain supported).

#### Orchestrator mode

Recommended session model: **Orchestrator** (Neon planner + Hydrogen executor). In Orchestrator sessions, the conversation starts in read-only Plan Mode; exit plan mode (`exit_plan_mode`) to run the workflow steps on the executor while subagents use their configured `providers.antigravity.models.<key>` values. Because `inherit` (or `default`) resolves to the active turn's model (the executor after exiting plan mode), explicit model strings (e.g. `'Gemini Neon (Medium)'` / `'Gemini Helium (Medium)'`) or explicit tiers (`pro` / `flash`) are recommended.

## Steps

1. **Prerequisites.** Read the settings (`.agents/config.yml`, then `.agents/config.local.yml`) and the profile (`.agents/deliver.profile.md`). Resolve `<base>` and `<target>` as in Settings. If the profile is missing, run the install skill (`/deliver:install`), or run [install.sh](./scripts/install.sh) from this skill's folder in the project root. Then stop and ask the user to fill in `.agents/deliver.profile.md`. Run [gh-status.sh](./scripts/gh-status.sh) from this skill's folder. Unless the status is `gh: ready`, stop and tell the user how to fix it.

2. **Read the task.** Follow Step 2 of the shared workflow. Ask the user in chat whether to open a GitHub issue for a handwritten task, and wait for the answer before proceeding. Parse optional `--quick` / `--full` flags from user input only (stop and ask if both are passed) and run lightweight fast-path triage per `## Fast-path` and Step 2 of the shared workflow (text-only; no deep repo exploration).

3. **Create the branch.** Follow Step 3 of the shared workflow.

4. **Plan.**
   Skip in fast-path mode (unless escalated from Step 7 or requested in Step 6).
   - *Subagent:* Spawn `planner` with the task description or issue number, the working directory, and the branch name.
   - *Fallback:* Work as the **planner** and follow Step 4 of the shared workflow.
   - On `NEEDS_CLARIFICATION`, present the questions to the user in chat and wait for answers, then continue planning. If the task should not be done, explain why to the user and stop.

5. **Review the plan.**
   Skip in fast-path mode.
   - *Subagent:* Spawn `plan-reviewer` with the working directory, the plan path, and the task text. On `REVISE`, spawn `planner` with the findings, then review again. At most 2 revision rounds.
   - *Fallback:* Work as the **plan reviewer** and follow Step 5 of the shared workflow. Re-read the plan from disk, evaluate against the checklist, and if `REVISE`, switch to **planner** to fix findings and re-review.

6. **Approve.** Show the user the plan path, a 5-line summary of its stages, and any rejected suggestions with reasons. Ask whether to proceed to implementation and wait for confirmation. Upon approval, commit the plan as specified in the shared workflow. In fast-path mode, show the brief inline summary instead (trigger: `auto` or `--quick`, intended change and likely 1–2 target files, numbered acceptance criteria, verification commands from the profile), wait for confirmation, and do not commit a plan file. If the user declines or asks for a full plan, switch to Step 4.

7. **Implement.**
   - *Subagent:* Before the first stage, extract the compact **Stage Context Brief** once from the already-read `.agents/deliver.profile.md` (see Step 7 of [workflow.md](./references/workflow.md); commands come strictly from the profile). Spawn `implementer` for one delivery stage at a time, in order, passing the working directory, the plan path, the assigned stage heading/number (and optional line range), the brief (`Push: no`), and fallback workflow/profile paths. In fast-path mode, pass `Fast-path: yes`, the approved inline summary + acceptance criteria (no plan path or stage identifier), working directory, and the brief (`Push: no`) for a single pass.
   - *Fallback:* Work as the **implementer** and follow Step 7 of the shared workflow for one stage at a time. In fast-path mode, run one pass against the inline summary.
   - On `BLOCKED`, resolve from the plan if possible, otherwise ask the user. If `Escalate: full-pipeline` is returned, report why, show `git status --short` and ask whether to discard or keep any uncommitted partial edits, then switch to Step 4 on the same branch.

8. **Review the implementation.**
   - *Subagent:* First run `git fetch origin <target>` (using the resolved `<target>` from Settings). Spawn `implementation-reviewer` with the working directory, the plan path, the task text, and the resolved `<target>` branch. On `CHANGES_REQUESTED`, spawn `implementer` with the findings, working directory, plan path, and the same Stage Context Brief (`Push: no`), then review again. After 2 failed fix rounds, spawn `implementer` once more with the same brief (`Push: no`) and `Model` set to `providers.antigravity.models.implementerFallback` (when configured, e.g. `'Gemini Neon (Medium)'` or `'pro'`). If the review still fails, show the findings to the user and stop. In fast-path mode, always run the reviewer, passing `Fast-path: yes` and the approved inline summary + acceptance criteria instead of a plan path (and include them on `CHANGES_REQUESTED` retries, escalating to Step 4 if a fix returns `Escalate: full-pipeline`).
   - *Fallback:* Work as the **implementation reviewer** and follow Step 8 of the shared workflow. Run `git fetch origin <target>` first, then freshly inspect `git diff origin/<target>...HEAD` and `git log origin/<target>..HEAD --oneline`, and run verification commands. If changes are requested, switch to **implementer** to fix and re-review. In fast-path mode, re-read the task and approved inline summary instead of a plan file and verify fast-path scope constraints.

9. **Open the pull request.** Follow Step 9 of the shared workflow.

10. **Watch CI.** Follow Step 10 of the shared workflow. Run `gh pr checks <pr> --watch --fail-fast` in the foreground. If it times out while checks are still pending, run it again. On a required check failure, fix it with the **implementer** (in subagent mode, pass the trimmed log excerpt, working directory, plan path (or `Fast-path: yes` and the approved inline summary in fast-path mode), and the same Stage Context Brief with `Push: yes`), push, and watch again. At most 3 fix rounds.

11. **Report.** Follow Step 11 of the shared workflow. If you played the reviewer roles yourself, state in the report that the reviews were self-reviews. List the review rounds and pull request URL. Include the mode (`fast-path (auto)`, `fast-path (--quick)`, or `escalated from fast-path to full pipeline`) when fast-path ran or escalated, and note plan review was skipped on fast-path.
