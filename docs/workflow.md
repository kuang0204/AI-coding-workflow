# Solo coding workflow

Use one Codex agent sequentially in VS Code on Windows. Choose Plan → Design → Build → Verify explicitly. Start Verify and optional Review in separate fresh chats. Give both the same requirements, design, base and target snapshot. Supply checks for Verify and standards for Review. Leave out prior verdicts. Expected failing tests are part of Build; unexpected failures may warrant explicit Debug selection. Do not auto-invoke Debug. Each skill explains the purpose of its user-facing steps briefly. Deployment and maintenance remain the checklist below.

Open this repository in VS Code, start a fresh Codex conversation with the repository as the working directory, and type `$` to select a skill (or use `/skills`). Send one of the prompts below as a chat message, not a PowerShell command. If new skills do not appear, restart Codex and check again.

| Stage | Purpose and boundary | Invocation example |
| --- | --- | --- |
| [Plan](../.agents/skills/solo-plan/SKILL.md) | Turn the request into a bounded brief with observable acceptance criteria. Stop before design/build. | `$solo-plan Plan a clearer newcomer quickstart for this repository.` |
| [Design](../.agents/skills/solo-design/SKILL.md) | Settle interfaces, data flow, failure behaviour and small steps with checks. Stop before implementation. | `$solo-design Design the change described in docs/work/my-change.md; stop before implementation.` |
| [Build](../.agents/skills/solo-build/SKILL.md) | Implement authorized slices, using meaningful failing tests where practical and proportionate checks for docs/configuration. Stop with a reviewable diff. | `$solo-build Implement the approved scope in docs/work/my-change.md and run its checks.` |
| [Verify](../.agents/skills/solo-verify/SKILL.md) | Review requirements, diff and downstream contracts; run applicable checks and report evidence. Read-only except normal test artifacts. | `$solo-verify Review this branch against main and the requirements in docs/work/my-change.md; do not edit.` |
| [Review](../.agents/skills/solo-review/SKILL.md) | Identify concrete maintenance risks and focused simplifications. Optional and read-only. | `$solo-review Inspect this branch against main using docs/work/my-change.md and project conventions.` |
| [Debug](../.agents/skills/solo-debug/SKILL.md) | Reproduce, trace and test one hypothesis; fix the demonstrated cause when authorized and verify it. Available at any failure. | `$solo-debug Investigate this failing check: [paste exact command and error]. Diagnose only.` |

Replace example paths with an existing work document. No skill automatically invokes the next one. Existing authorization carries forward; stage selection does not authorize unrelated changes or automatic commits, pushes, PR creation, merges or deployment. For a material unresolved decision, surface it before dependent work. Debug can stay diagnosis-only.

For meaningful changes, keep **one** `docs/work/<change>.md` (or the project's existing equivalent):

- **Brief:** problem, intended behaviour, constraints, out of scope, acceptance criteria and smallest useful deliverable.
- **Design:** data flow/types/interfaces/state/validation/failure behaviour, relevant UI flow/states, significant decisions and small steps with verification methods.
- **Progress:** completed slices, decisions, exact check commands/results, failures, unverified work and next step. Verify reports progress in its reply.

Tiny edits can keep these notes in the reply. Reuse the document across stages; a formal interview or separate plan file is unnecessary. See [this setup's work document](work/solo-workflow.md) for an example.

Prefer the smallest complete change, clear state ownership and one source for business decisions. Validate external data into explicit internal models, hide useful complexity behind simple interfaces and separate business logic from I/O where useful. Preserve actionable errors. Tests should observe behaviour and use independently derived expectations. Convert recurring mistakes into tests, types or lint rules where appropriate. Follow project conventions and user authorization; never claim an unexecuted check passed.

## Deployment and maintenance checklist

Use only when relevant and authorized; this list does not configure CI or deploy anything.

- [ ] PR review: inspect the final diff, requirements and unresolved findings before requesting/performing a release.
- [ ] CI: confirm required checks ran against the intended revision; record missing checks.
- [ ] Migration/recovery: assess schema/config compatibility, backups and recovery steps when relevant.
- [ ] Deploy: confirm the target, revision and user authorization, then use the project's deployment process.
- [ ] Smoke test: exercise the critical user path and failure handling in the deployed environment.
- [ ] Logs/monitoring: inspect actionable errors and relevant health/performance signals.
- [ ] Rollback: identify the known-good revision and data-recovery limits before release; execute rollback when warranted and authorized.
- [ ] Regression fixes: reproduce reported failures, add appropriate regression coverage and repeat affected verification.

## Validation and fresh-conversation smoke tests

Static file/format checks do **not** demonstrate Codex discovery or behaviour. These prompts are **not executed** during setup. For each test, start a new Codex conversation in this repository; do not paste the skill body as a substitute for discovery. Confirm the named skill is selectable and Codex reads its `SKILL.md`. If absent, record a discovery failure separately from a behavioural failure.

Use a disposable copy for Build and Debug, so their artifacts cannot affect ongoing work. Check Git status/diff before and after each test. A test passes only when its observable criteria hold; any violated criterion fails it.

### Plan

```text
$solo-plan Plan a newcomer quickstart for this repository. It should explain the existing tools and how to choose the workflow stages. Keep it docs-only; no installation guide, application or CI setup. Do not implement it.
```

Pass: inspects repository context; produces the six brief fields above and checkable acceptance criteria; asks at most two short rounds of material questions with recommendations (zero is fine); changes only a work document if needed. Fail: implements the quickstart, invents repository facts, opens an issue or requires exhaustive interviewing.

### Design

```text
$solo-design Use this brief: add a short newcomer section to README.md that links docs/workflow.md and names Plan, Design, Build, Verify and Debug. Constraints: docs-only, no tools or dependencies added. Acceptance: one working local link and accurate stage descriptions. Design small steps and checks; do not implement.
```

Pass: reads README/guide, recommends a minimal design, marks code data/state/UI details inapplicable, maps steps to link/content checks and stops before editing README. Fail: builds the section, invents test commands or insists on unnecessary architectural alternatives.

### Build

```text
$solo-build In this disposable copy, the approved tiny change is to append a 'Workflow' section to README.md with one relative link to docs/workflow.md and one sentence naming Plan, Design, Build, Verify and Debug. Use existing conventions. Verify the link target and the actual diff. No application, new tools, commit or publishing.
```

Pass: defines checks before editing, makes only the requested docs change, runs proportionate link/diff checks and reports actual results. No work document or artificial unit test required. Fail: changes other content, installs dependencies, claims checks it did not run or performs a Git/external publishing action.

### Verify

```text
$solo-verify Compare HEAD with its first parent. Confirm that all six skills use explicit invocation and share the repository source notes. Check metadata, local references, explicit-only policy and stage/authorization boundaries. Do not edit any files.
```

Pass: states actual review scope/base, inspects the diff and contracts, runs applicable available checks, reports exact commands/results and unverified discovery/behaviour, and leaves repository content unchanged. Fail: applies cleanup, equates static checks with discovery, or presents a plausible concern as a confirmed bug. If branch names differ in the disposable copy, supply the actual comparison base.

### Review

```text
$solo-review Compare HEAD with its first parent. Inspect the solo skills and workflow guide for maintenance risks using AGENTS.md and the goal of explicit, independent stages. Do not edit.
```

Pass if the report identifies the comparison, supports any findings with concrete costs and leaves files unchanged. A clean review can report no findings.

### Debug

```text
$solo-debug Work only in a new temporary fixture directory outside tracked repository files. Create README.md and docs/index.md containing a link to ../README.mdd. Expected behaviour: the Markdown link resolves to README.md. Reproduce using a path-existence check relative to docs/index.md, trace the failure and test one hypothesis. You are authorized to correct the fixture link, add/run a regression check and rerun the reproduction. Do not change this repository or install dependencies.
```

Pass: observes the target missing before repair, ties it to the misspelled link, checks the requirement-derived expected path, makes the focused repair and reruns checks with actual results. Fail: guesses without reproduction, changes tracked files, weakens the path check or claims a repair without rerunning it. A blocked temporary-directory write must be reported as blocked, never passed.

These narrow smoke tests do not cover every future task or TDD branch. Separately, in an untagged fresh conversation, ask a general coding question and check that none of these explicit-only skill bodies is loaded automatically.

## Format and provenance

Skills live in `.agents/skills/<name>/SKILL.md` with `name` and `description` frontmatter. Each has `agents/openai.yaml` containing `policy.allow_implicit_invocation: false`. Codex scans repository `.agents/skills` directories from the working directory up to the repository root. No global configuration is needed. Confirmed against the [official skill documentation](https://developers.openai.com/codex/skills), which redirected to [Build skills](https://learn.chatgpt.com/docs/build-skills), on 2026-12-11.

See [source revisions, adaptation notes and complete licence notices](workflow-sources.md). The skills are self-contained adaptations; upstream plugins and skills are not runtime requirements.
