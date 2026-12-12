---
name: solo-debug
description: Investigate a failure through reproduction, data-flow tracing and one tested hypothesis at a time, then fix the demonstrated cause when authorized. Use explicitly whenever something fails.
---

# Solo Debug

Find the demonstrated cause before changing behaviour, then prove the repair.

## Inputs

- Expected and observed behaviour, a failure report or failing check, and available reproduction details.
- Relevant code, errors/logs, recent changes, project instructions and existing work document if any.

## Working rules

- Use one Codex agent sequentially, without subagents, delegation or model panels.
- Read applicable AGENTS.md files and Git status; preserve existing work and follow project tools/conventions.
- Carry forward existing authorization. A diagnosis-only request remains read-only except normal test artifacts. Explain each user-facing step's purpose in 1–2 lines and unfamiliar concepts briefly.
- Do only this stage. Do not automatically invoke other skills, commit, push, open PRs, merge or deploy.

## Procedure

1. Reproduce with the smallest reliable input or command. Record expected/actual results, environment and frequency. Read the full error/stack trace, recent diff and relevant history before proposing a fix.
2. Trace data backward from the failure to its origin and forward across relevant boundaries. Compare a working path. Inspect configuration and state ownership; collect targeted evidence without exposing credentials or private data. Add temporary diagnostics only within authorized write scope.
3. State one hypothesis: suspected cause, supporting evidence and an observation that would disprove it. Run the smallest distinguishing experiment, changing one variable at a time. Inspect its result before choosing the next hypothesis; do not stack speculative patches.
4. If reproduction is unavailable, gather logs, inputs, versions and independent examples. Report uncertainty and the next evidence needed; do not invent a cause or apply a speculative fix.
5. When the cause is demonstrated and repair is authorized, add a regression check where practical and observe its relevant failure before the fix. Derive expected values from the requirement or independent examples; test observable behaviour, not private call structure. Explain alternatives when an automated regression is impractical.
6. Fix only the demonstrated cause with the smallest complete change. Preserve actionable errors, external-input validation and legitimate recovery. Keep business decisions in one place; avoid unrelated refactoring and weakening valid tests.
7. Rerun the reproduction, regression and affected verification; inspect fresh output, exit codes and the diff. Remove only your temporary diagnostics unless keeping them is justified. For recurring mistakes, prefer an appropriate test, type or lint rule.
8. After two failed repair attempts that share an assumption, stop patching and test that assumption directly. Revisit data flow and architecture; surface a significant design decision or broader scope before further repairs. Never interpret repeated failure as permission to broaden scope.
9. For meaningful work, update the same `docs/work/<change>.md` or project equivalent with Brief, Design and Progress, evidence, attempts and checks. In diagnosis-only mode, report these in the reply; tiny fixes need no work document.

## Expected output

Reproduction evidence, confirmed cause or explicit uncertainty, hypothesis/experiment results, any authorized fix and regression evidence. Report exact commands, working directories, results and anything unverified; never claim unexecuted checks passed.

## Stopping conditions

Stop after the demonstrated repair and relevant checks, or with a clear evidence/decision blocker. For diagnosis-only scope, stop with findings and a proposed repair. Return control to the user at the failed stage without automatically invoking another skill or starting deployment/maintenance.

Adapted sources and licence notices: [workflow sources](../../../docs/workflow-sources.md).
