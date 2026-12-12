---
name: solo-verify
description: Review the actual change against requirements and downstream contracts, run applicable checks and report evidence. Use explicitly for read-only verification before completion.
---

# Solo Verify

Check what the change actually does and make the remaining uncertainty visible.

## Inputs

- The requested review scope or comparison base, requirements and actual changes.
- Relevant code, contracts, work document and available project checks.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status; preserve existing work and follow project conventions.
- Follow existing user authorization. Explain each user-facing step's purpose in 1–2 lines and unfamiliar concepts briefly.
- Review is read-only by default, apart from normal test artifacts. Do not update work documents or fix code unless requested. Avoid checks that rewrite source; use check mode when available.
- Do only this stage. Do not automatically invoke other skills, commit, push, open PRs, merge or deploy.

## Procedure

1. Establish the review base from the request and repository history; report it. Inspect committed branch changes, staged/unstaged changes and relevant untracked files as applicable. If the base is materially ambiguous, resolve it before claiming coverage.
2. Read the actual diff and surrounding code against each requirement. Trace changed interfaces, consumers, persisted data, serialization and downstream assumptions beyond direct symbol callers. Mark a safety assumption unproven until evidence supports it.
3. Select and run applicable formatting, lint, type, unit, integration, end-to-end and regression checks using existing tools and Windows-compatible commands. Record categories that are inapplicable, unavailable or blocked and why; never invent project commands. Use AI evaluations or performance tests only when relevant to the change.
4. Inspect fresh output and exit codes. Reproduce important behaviours/failure cases when practical and connect each acceptance criterion to evidence. Passing tests alone do not prove every requirement; call out coverage gaps.
5. Review for focused simplification: needless comments, redundant guards on trusted internal data, casts hiding type errors, avoidable nesting and inconsistency with local style. Cleanup must preserve observable behaviour; behaviour changes require explicit authorization unless already included in the requested scope. Preserve useful explanations, external-boundary validation and real recovery logic. Recommend edits with a reason; apply deslop edits only if requested, then rerun affected checks.
6. Separate confirmed bugs (trigger, consequence and code/evidence) from plausible concerns that still need investigation. Rank by impact and give a focused next check rather than presenting speculation as a defect.
7. Read the existing `docs/work/<change>.md` or project equivalent if present. Report verification progress in the reply for its owner to record; tiny reviews need no document. If a failure needs investigation, suggest explicitly choosing `$solo-debug` without invoking it.

## Expected output

State the reviewed base/scope, findings and requirement coverage. For every executed check report the exact command, working directory, exit/result and relevant output summary. Separately list checks not run, blockers, recommended deslop edits and residual uncertainty. Never claim an unexecuted check passed.

## Stopping conditions

Stop with the evidence report, even when checks fail; do not silently repair during review. If requested edits were applied, report the diff and rerun affected checks before concluding. Do not claim completion beyond what the evidence establishes.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
