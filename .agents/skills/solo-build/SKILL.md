---
name: solo-build
description: Implement an authorized change in small verified slices, using meaningful test-first development where practical. Use explicitly when scope is ready to build.
---

# Solo Build

Implement the approved scope one small, verifiable slice at a time.

## Inputs

- Approved scope and any brief/design, acceptance criteria and relevant code.
- Existing project tools, tests and the change's work document, if any.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status; inspect affected code and preserve existing work.
- Follow project conventions and existing user authorization; do not ask again for an already approved routine step. Explain each user-facing step's purpose in 1–2 lines and unfamiliar concepts briefly.
- Do only this stage. Do not automatically invoke other skills, commit, push, open PRs, merge or deploy.

## Procedure

1. Confirm the authorized scope from context and inspect the design if present. Do not require planning documents for tiny edits. If a material decision blocks implementation, report it before dependent work.
2. Define each slice's observable result and verification before editing. Choose the smallest complete change. Reuse the project's tools and dependencies; use Windows-compatible commands in this environment.
3. For business logic and bug fixes where practical, write one meaningful failing test at a public interface. For a critical rule, name a plausible wrong implementation and choose a case that would expose it. Derive expected values from requirements, worked examples or another independent reference, never by repeating the implementation. Ground boundary mocks in real contracts.
4. Run the test and inspect why it fails; an unrelated environment/import failure is not evidence of the missing behaviour. Implement only enough to satisfy this slice, then run the focused checks. Repeat one slice at a time.
5. For docs/configuration and low-impact edits, use proportionate format, reference and direct-output checks instead of artificial tests. If test-first is impractical, explain why and record the alternative verification and its limits.
6. Keep state ownership clear and business decisions in one place. Validate external input into explicit internal models; separate business logic from I/O where useful and preserve actionable errors. Avoid speculative abstractions.
7. Inspect the actual diff after each slice. Simplify within scope and rerun affected checks after edits. Never weaken valid tests to hide failures. Turn recurring mistakes into tests, types or lint rules where appropriate.
8. Expected failing tests are part of Build. On unexpected failure, pause the slice, reproduce and gather evidence; test one cause hypothesis before fixing. After repeated failures revisit the shared assumption. If a separate investigation is needed, report the evidence and suggest explicitly choosing `$solo-debug`; do not invoke it automatically.
9. Update Brief, Design and Progress in the same `docs/work/<change>.md` or project equivalent for meaningful work, including check results and deviations. Keep tiny edits in the reply.

## Expected output

A reviewable diff, implemented acceptance criteria, exact check commands with results, and anything unverified. Distinguish a passing slice check from full requirement coverage; identify remaining verification.

## Stopping conditions

Stop when the approved slices and relevant checks are complete, or when evidence, authorization or a significant decision blocks progress. Report failures honestly and leave the diff for review. Do not expand scope or begin deployment/maintenance automatically.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
