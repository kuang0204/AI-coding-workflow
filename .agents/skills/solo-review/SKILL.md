---
name: solo-review
description: Inspect a change for concrete maintenance risks and focused simplifications. Use explicitly for read-only code quality review.
---

# Solo Review

Identify the smallest improvement that prevents a demonstrated maintenance problem.

## Inputs

- Original request, constraints, agreed design if any, comparison base and target snapshot.
- Actual changes, relevant callers, tests and repository standards.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status. Preserve all work. Explain unfamiliar concepts briefly.
- Read only. Do not run other skills, edit, commit, push, open PRs, merge or deploy.

## Procedure

1. Confirm base and target. Inspect the actual diff including relevant staged, unstaged and untracked files. Stop on ambiguous scope or a moving target.
2. Follow a changed use through its callers and tests. Look for decisions repeated across paths, invalid states, leaked ordering rules and unnecessary dependencies. Focus on problems introduced or worsened here. Then check for clutter with a real cost: needless comments, redundant guards on trusted data, casts hiding type errors and avoidable nesting. Flag tests that check internals or would still pass with a wrong result.
3. Try a concrete future change or failure. Show which edits must stay in sync or how a caller can misuse the interface. Check surrounding code for reasons the apparent complexity is necessary.
4. Prefer one smaller, behaviour-preserving change. Protect boundary validation, useful explanations and recovery. Cite a documented rule if relevant. Skip taste, file-length quotas, automated lint and speculative refactors.
5. Flag any incidental correctness risk separately with its trigger and next verification step. Do not certify requirements or repeat the verification suite.

## Expected output

Report scope and limits. Rank findings by impact. Give file and line, evidence, concrete cost, smallest remedy and a behaviour check for each. State when no material findings remain.

## Stopping conditions

Stop with recommendations. Leave fixes and checks to separately authorized work.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
