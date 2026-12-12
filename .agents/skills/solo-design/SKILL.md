---
name: solo-design
description: Translate a brief into interfaces, data flow and small implementation steps with verification methods. Use explicitly before building a meaningful change.
---

# Solo Design

Settle the decisions that make a small implementation safe and checkable.

## Inputs

- A brief or equivalent agreed requirements, relevant code and repository instructions.
- The existing work document, if any, and the project's actual tools and checks.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status; preserve existing work and follow project conventions.
- Carry forward existing user authorization. Explain each user-facing step's purpose in 1–2 lines and unfamiliar concepts briefly.
- Do only this stage. Do not automatically invoke other skills, commit, push, open PRs, merge or deploy.

## Procedure

1. Read the brief and affected code, callers, tests and downstream contracts. If no brief exists, summarize equivalent requirements from context; surface material gaps instead of inventing decisions.
2. Describe the smallest complete design: data entering and leaving the system, internal types or models, interfaces, state ownership and the single source for each business decision. Mark items inapplicable to a docs-only change.
3. Define external-input validation, actionable errors and failure/recovery behaviour. Separate core business rules from I/O where useful; use simple interfaces that hide useful complexity, without speculative layers.
4. For interface work, include the user's path through the feature and relevant initial, loading, empty, success, invalid-input and error states. Include accessibility and retry/cancellation behaviour when they affect the flow.
5. Compare alternatives only where a meaningful tradeoff exists. Recommend one with its cost and reason. Surface significant choices such as persistence, public contracts, migrations or recovery; do not silently settle unresolved product decisions.
6. Write small, ordered implementation steps. Each names the affected area, observable result and verification method, using real commands when known. Map acceptance criteria to steps; identify missing checks without inventing project commands. Avoid writing the implementation into the plan.
7. Update Design in the same `docs/work/<change>.md` used for Brief and Progress, or the project's equivalent. Create it for a meaningful change if absent; keep tiny edits in the reply. Record pending decisions and the design's review status.

## Expected output

A compact design and checkable implementation steps, linked to the brief. Include the test surface (the public interface where behaviour is observed), expected outcomes and any unverified assumptions.

## Stopping conditions

Stop before implementation, including production code, tests and configuration changes. Present significant decisions for review. A request to design does not authorize building; preserve any build authorization already supplied, without executing it within this stage.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
