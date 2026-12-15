---
name: codex-cold-review
description: Run an independent, read-only review of uncommitted changes, the current branch, or a pull request when asked for a cold, second-opinion, or Codex review. Use Codex only when explicitly requested as the reviewer; otherwise use a fresh subagent or the main agent according to prior session context.
---

# Cold Review

Keep the reviewer independent of prior implementation discussion and conclusions.

## Select the reviewer

1. If the user explicitly asks for Codex as the reviewer, such as "cold Codex review" or "have Codex review this", use the Codex runner below. Merely mentioning Codex as the author or caller does not select it. The skill name `/codex-cold-review` alone does not select Codex either.
2. Otherwise, if this session already contains implementation work, discussion, or review conclusions about the target, start one fresh `general-purpose` subagent with the Agent tool. Give it only the repository path, review scope, and the review instructions below. Do not use `fork`, and do not pass your conclusions or suspected issues.
3. Otherwise, perform the review in the main agent. A fresh Claude session invoked by Codex to review Codex's work belongs here. Receiving the target material in the review request does not by itself require a subagent.

A delegated reviewer must perform the review directly. It must not invoke this skill again, launch Codex, or delegate another review. If a fresh subagent is unavailable, state the independence limit and review directly; do not fall back to Codex.

## Prepare the target

1. Confirm that the current directory is the intended repository.
2. Translate the user's scope into a short target description. Use `current worktree, including committed, staged, unstaged, and untracked changes` by default.
3. For a pull request, include its URL or number. Do not check out another branch unless the user requested it. For the Codex runner, also pass the pull request with `--pr`, and pass each issue that states the intent of the change with `--issue`. Codex's read-only sandbox has no network, so Codex cannot run `gh` itself.
4. When delegating, do not pre-review or explain suspected issues to the reviewer. Preserve the independence of the review.

## Review directly or with a fresh subagent

Read applicable repository guidance, the complete diff, and enough surrounding code to check behavior and callers. Include staged, unstaged, and untracked changes when in scope; do not require a commit first. Focus on actionable bugs introduced by the changes, regressions, and violated repository requirements. For each finding, provide severity, file and line references, a concrete failure scenario, and supporting evidence. Exclude speculative concerns and style preferences.

Keep the review read-only. Do not edit files, alter git state, post comments, or update pull requests. Do not run builds, type checks, formatters, or broad test suites. Return findings for assessment below, or state that no actionable issues were found and identify material scope limits.

## Run Codex only when explicitly requested

Execute:

```bash
~/.claude/skills/codex-cold-review/scripts/run-review.sh \
  --target "<target description>" \
  [--pr <number or URL>]... [--issue <number or URL>]...
```

The runner fetches each `--pr` (description, comments and diff) and each `--issue` (description and comments) with `gh` before Codex starts, and gives Codex the files. If a fetch fails, the runner stops before the review. Run it from the repository that the numbers belong to.

Add `--output /absolute/path/report.md` only when the user requests a durable report. Otherwise, let the runner create a temporary report.

The runner always uses Codex `gpt-6-astra` (Astra) in Fast mode (`service_tier="priority"`). It has no option to select another model or tier. If the user asks for a different model, tell them that this skill uses only Astra. Effort defaults to `high`. Pass `--effort` only when the user asks for a different level. It invokes a non-persistent (`--ephemeral`) session with a `read-only` sandbox and no approval prompts (`approval_policy="never"`), because `codex exec` rejects every approval request. It hands Codex the sibling `code-review` global skill as the review contract, so both reviewers follow the same rubric.

If execution fails because Codex is not installed or authenticated, report the exact failure and the required setup. Do not substitute an internal Claude review without saying so.

## Read and assess the findings

1. Read the complete reviewer response. For the Codex runner, read the report at its printed `REPORT_PATH`.
2. Verify each finding against the local diff and cited code before presenting it as confirmed.
3. Separate confirmed findings from findings that are uncertain or false positives.
4. Preserve file and line references. Use clickable `file:line` references in the final response.
5. State the reviewed target and the actual reviewer: Codex Astra (Fast) with the effort used, a fresh subagent, or the main agent.
6. Do not modify code unless the user also asks for fixes.

Keep the handoff concise. Lead with confirmed findings in severity order. If none survive verification, state that the cold review found no confirmed issues and mention any important residual test or scope limits.
