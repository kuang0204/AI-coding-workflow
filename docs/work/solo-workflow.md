# Solo workflow setup

## Brief

Create five explicit-only, repository-scoped Codex workflow skills for a solo builder on Windows: Plan → Design → Build → Verify, with Debug available at any failure. No application, dependency installs, global settings, delegation, commits or publishing.

Acceptance: valid skill frontmatter and supported invocation policy; independent inputs/procedure/output/stopping conditions; consistent authorization and stage boundaries; small AGENTS.md index; workflow guide, five fresh-conversation smoke prompts, pinned attribution and complete applicable notices.

## Design

- Five self-contained `.agents/skills/solo-*/SKILL.md` files, each under 100 lines, with policy-only `agents/openai.yaml` files. No runtime dependency on upstream skills.
- One guide at `docs/workflow.md`, source ledger at `docs/workflow-sources.md` and four complete upstream MIT licences under `docs/licenses/`.
- Meaningful changes share one work document with Brief, Design and Progress; tiny edits can stay in the reply. Verify stays read-only by default.
- Verify before completion: run the bundled skill validator on all five skills, parse metadata, resolve local Markdown links, inspect for unsupported commands/dependencies and inconsistent boundaries, compare licence contents with fetched sources, then check the actual diff and whitespace. No application checks exist here.
- Actual Codex discovery and behaviour need fresh VS Code conversations. Supply observable smoke-test criteria; do not count a written prompt or static check as execution.

## Progress

- Read AGENTS.md, README.md, .gitignore and Git status. Starting tree clean on `main`; only three tracked files.
- Created `setup/solo-workflow` with `git switch -c setup/solo-workflow` (no overwrite). The first sandboxed attempt could not write the ref; the authorized retry succeeded.
- Read the official skill documentation, local skill-creator guidance and relevant pinned upstream files/licences. See the source ledger for revisions and adaptation decisions.
- Created all five skills with explicit-only metadata, the guide/smoke prompts, attribution and four complete notices. No application, new dependencies, global settings or runtime integrations added.
- Bundled validator: ran the following from the repository root; all five reported `Skill is valid!` (exit 0):

  ```powershell
  Get-ChildItem -LiteralPath .agents/skills -Directory | Sort-Object Name | ForEach-Object { Write-Output $_.Name; python "$env:USERPROFILE/.codex/skills/.system/skill-creator/scripts/quick_validate.py" $_.FullName; if ($LASTEXITCODE -ne 0) { throw "Skill validation failed: $($_.Name)" } }
  ```

- Inline Python checks (`python -`, using the already available PyYAML): all five frontmatters contain only matching `name` and nonempty `description`; all policies parse to boolean false; all five layouts contain only SKILL.md and agents/openai.yaml; lengths are 40–43 lines. UTF-8, final-newline and whitespace checks passed across 18 workflow files. All 17 distinct local Markdown links resolve (the initial count was 18 before removing a duplicate index).
- Separate inline Python comparisons: all four local licence texts exactly equal the fetched pinned originals. All 27 source-ledger paths exist in the fetched trees at the recorded commits. The source-path check initially exceeded Windows' process command-length limit before execution; rerunning with only relevant tree entries passed (exit 0).
- Ran `rg -n --hidden -g '!\.git/**' 'disable-model-invocation|superpowers:|/architect|/deslop|poteto-mode|allowed-tools|dependencies:|spawn_agent|subagent_type|git (commit|push)|gh pr|/plugin|/add-plugin' .agents AGENTS.md docs`. Matches were confined to source URLs/paths in attribution, not operational instructions. Manually read the five actual skill files and guide: no Cursor commands, mandatory delegation, missing skill dependencies or automatic publishing remain. Plan/Design stop before implementation; Build stays in approved scope; Verify is read-only by default; Debug respects diagnosis-only scope. All preserve existing authorization and require explicit stage selection.
- Ran `git diff --check` successfully. Inspected `git diff -- AGENTS.md` and the complete new skill/guide/source files; removed a duplicated AGENTS.md index caught in that review. Confirmed a single index afterward. README.md and .gitignore remain unchanged.
- Git emitted warnings about the sandbox-inaccessible global ignore file and LF-to-CRLF normalization; the repository checks completed. No global Git settings were changed.
- Application formatting/lint/type/unit/integration/end-to-end checks are inapplicable: this is an instruction/documentation-only repository with no application checks configured. AI evaluations and performance tests are not relevant to this setup.
- VS Code native selector: the user confirmed that all five skills appeared.
- Native invocation: `solo-plan` was explicitly selected and loaded `C:/Users/singk/code/ai-coding-practice/.agents/skills/solo-plan/SKILL.md`. It identified the correct file and respected its planning-only boundary: no edits or other skill invocations.
- **Still unverified:** native invocation of `solo-design`, `solo-build`, `solo-verify` and `solo-debug`, implicit-invocation suppression, and the full five fresh-conversation behavioural smoke tests in `docs/workflow.md`. The focused solo-plan boundary check does not establish the complete Plan smoke test or every future coding/TDD behaviour.
- Save authorization: the user explicitly requested this work-document update, a focused commit, push of `setup/solo-workflow` to `origin`, and a draft PR against `main`. This extends the original setup scope above; merging remains unauthorized.
- Save review: confirmed `setup/solo-workflow`; inspected the tracked diff and all 17 untracked files. The intended set is AGENTS.md, five skills and five policy files, the workflow guide, attribution, four licences and this work document. No temporary fixtures, credentials or unrelated files were found. README.md and .gitignore remain unchanged. Final whitespace and staged-diff checks precede the commit; commit, push and draft-PR results are reported in the completion reply.
