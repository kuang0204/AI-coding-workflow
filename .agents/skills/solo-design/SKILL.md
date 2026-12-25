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

1. Read requirements, callers, tests and contracts. Flag material gaps. Start with one real or proposed use, showing input, result and failure. Keep what callers must know small, including ordering and setup.
2. Describe the smallest complete design: data entering and leaving the system, internal types or models, interfaces, state ownership and the single source for each business decision. Mark items inapplicable to a docs-only change. Where systems meet, name who assigns each identifier, check what you send against the other side's documented limits, and trace one valid variation through to the code that depends on it.
3. Define external-input validation, actionable errors and failure/recovery behaviour. For anything that writes, spends or sends, name the first lasting effect, what survives an interruption and what a retry may repeat. Plan a test of the riskiest failure through the real entry point. Separate core business rules from I/O where useful; use simple interfaces that hide useful complexity, without speculative layers.
4. For interface work, include the user's path through the feature and relevant initial, loading, empty, success, invalid-input and error states. Include accessibility and retry/cancellation behaviour when they affect the flow.
5. Only for a hard-to-reverse choice, such as the data model, storage or a public interface, sketch two viable shapes against that use. Compare caller burden, ownership and reversal cost. Recommend one and surface unresolved product decisions.
6. Map criteria to small, ordered steps with owned paths, observable outcomes and existing check commands or gaps. Name the project's full check command. If none exists, propose adding one as the first step. Do not write the implementation into the plan.
7. Update Design in the same `docs/work/<change>.md` used for Brief and Progress, or the project's equivalent. Create it for a meaningful change if absent; keep tiny edits in the reply. Record pending decisions and the design's review status.

## Expected output

A compact design and checkable implementation steps, linked to the brief. Include the test surface (the public interface where behaviour is observed), expected outcomes and any unverified assumptions.

## Stopping conditions

Stop before implementation, including production code, tests and configuration changes. Present significant decisions for review. A request to design does not authorize building; preserve any build authorization already supplied, without executing it within this stage.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
