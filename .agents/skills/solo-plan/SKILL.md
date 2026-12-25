---
name: solo-plan
description: Clarify a change request and produce a bounded, testable brief before design or implementation. Use explicitly for planning scope and acceptance criteria.
---

# Solo Plan

Turn the request into a small, useful outcome the user can review.

## Inputs

- The request, existing conversation, repository instructions and relevant files.
- Any existing brief or work document; do not require one to begin.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status; inspect context before proposing changes. Preserve existing work.
- Follow project conventions and existing user authorization. Explain each user-facing step's purpose in 1–2 lines and unfamiliar concepts briefly.
- Do only this stage. Do not automatically invoke other skills, commit, push, open PRs, merge or deploy.

## Procedure

1. Trace one relevant input from entry to outcome through code and checks. In the brief cite the owning file, a pattern to reuse and where the change fits. For new work, name the nearest precedent or say none exists. Resolve repository facts yourself.
2. Separate known requirements, safe assumptions and material unknowns. Ask only questions whose answers could change scope, acceptance or a significant constraint; give a recommendation and its reason.
3. Bound the interview to at most two short rounds, normally no more than three questions each. Stop sooner when sufficient. At the limit, record remaining assumptions and blockers; never treat silence as approval of a material choice.
4. Write a concise brief containing:
   - Problem and intended behaviour from the user's perspective.
   - Constraints, out of scope and the smallest useful deliverable.
   - Observable acceptance criteria, including important failure cases.
   - Assumptions, unresolved decisions and how success could be checked.
5. For a meaningful change, create or update one `docs/work/<change>.md` with Brief, Design and Progress sections, or reuse the project's equivalent. Keep Design pending and record planning progress. For a tiny edit, the reply is enough.
6. Check that the deliverable is complete but minimal. Avoid speculative abstractions, exhaustive user stories and automatic issue creation.

## Expected output

Link the brief or include it in the reply. Identify the recommended next decision and any material blocker. Make acceptance criteria concrete enough for someone else to verify.

## Stopping conditions

Stop after the brief, before design or implementation. If a material decision remains unresolved, label the brief provisional and state what decision is needed; do not extend the interview indefinitely.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
