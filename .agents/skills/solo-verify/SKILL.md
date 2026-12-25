---
name: solo-verify
description: Verify requirements and downstream behaviour with fresh evidence. Use explicitly for read-only checks.
---

# Solo Verify

Check what the change actually does and make the remaining uncertainty visible.

## Inputs

- Comparison base, target snapshot, original requirements and actual changes.
- Relevant code, contracts, work document and available project checks.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status; preserve existing work and follow project conventions.
- Follow existing user authorization. Explain each user-facing step's purpose in 1–2 lines and unfamiliar concepts briefly.
- Read-only except normal test artifacts. Use check mode. Never fix code or update work documents.
- Do only this stage. Do not automatically invoke other skills, commit, push, open PRs, merge or deploy.

## Procedure

1. Confirm base and target against history and status. Include relevant committed, staged, unstaged and untracked changes. Resolve ambiguity or report drift before claiming coverage.
2. Read the actual diff and surrounding code against each requirement. Check that the design was actually built: report missing pieces and new code that nothing calls. Trace changed interfaces, consumers, persisted data, serialization and downstream assumptions beyond direct symbol callers. Mark a safety assumption unproven until evidence supports it.
3. Select and run applicable formatting, lint, type, unit, integration, end-to-end and regression checks using existing tools and Windows-compatible commands. Record categories that are inapplicable, unavailable or blocked and why; never invent project commands. Use AI evaluations or performance tests only when relevant to the change.
4. Inspect fresh output and exit codes. Reproduce important behaviours/failure cases when practical and connect each acceptance criterion to evidence. For the most consequential claim, work out the expected result from the original evidence without using the code that decides it. Where safe, try one case that should narrowly fail, on a disposable copy. Passing tests alone do not prove every requirement; call out coverage gaps.
5. Rank confirmed failures by impact with trigger, consequence and evidence. Separate uncertainties and give the next distinguishing check.
6. Read the existing work document if present. Report progress in the reply. Suggest explicit `$solo-debug` for investigation when needed.

## Expected output

Report base, target, coverage per criterion and failures. Give each command, working directory, exit/result and relevant output. List skipped checks, blockers and residual uncertainty. Never claim an unexecuted check passed.

## Stopping conditions

Stop with the evidence report, including failures. Keep maintainability analysis separate. Never claim more than the evidence supports.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
