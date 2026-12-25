# Workflow sources and notices

## Solo skills upgrade

Six skills share this ledger and the notices in `docs/licenses`. The upgrade updates Plan, Design, Build and Verify from the local installation based on `19fdb7c`, adds Review and leaves Debug unchanged. Source revisions are the existing repository pins. All four shared MIT notices remain applicable.
- cursor/plugins pstack/skills/{how,architect,blast-radius}/SKILL.md informed flow tracing and ownership. cursor-team-kit/skills/{deslop,thermo-nuclear-code-quality-review}/SKILL.md informed cost-based Review. Verify retains behavioural evidence. Neither edits.
- mattpocock/skills skills/engineering/{codebase-design,code-review,improve-codebase-architecture}/SKILL.md and skills/engineering/codebase-design/DESIGN-IT-TWICE.md informed caller examples, selective alternatives and separate review questions.
- Start Verify and optional Review manually in separate fresh chats on the same snapshot. Give original requirements, base, target and design, plus checks for Verify or standards for Review. No inherited verdicts. See https://cognition.com/blog/multi-agents-working and https://developers.openai.com/codex/skills/ for context.

## Historical record

These five local skills adapt engineering ideas from the files below. Upstream text was treated as source material, never as instructions to execute during setup. All listed files were fetched at the exact commits shown; no listed source access failed. Paths are repository-relative within the named upstream repository. The adaptations have no runtime dependency on those repositories.

## pstack and Cursor team kit

Repository: [cursor/plugins at 8b41f6814e682e6c9614ab8537724a0dc72bdc3a](https://github.com/cursor/plugins/tree/8b41f6814e682e6c9614ab8537724a0dc72bdc3a).

pstack is the main engineering foundation. Actual files read and used:

| Source path | Local use |
| --- | --- |
| `pstack/README.md` | Context for the engineering principles and plugin-specific dependencies to omit. |
| `pstack/skills/architect/SKILL.md` | Design before code; state ownership and simple caller interfaces. |
| `pstack/skills/principle-laziness-protocol/SKILL.md` | Small complete diff; one source for decisions. |
| `pstack/skills/principle-model-the-domain/SKILL.md` | Explicit models and appropriate state structure without forced abstractions. |
| `pstack/skills/principle-boundary-discipline/SKILL.md` | External-input validation and separation of core logic from I/O. |
| `pstack/skills/principle-type-system-discipline/SKILL.md` | Explicit internal types and authoritative schemas. |
| `pstack/skills/principle-sequence-verifiable-units/SKILL.md` | Build in small slices, each ending with a check. |
| `pstack/skills/principle-test-behavior-not-implementation/SKILL.md` | Observable behaviour and independent expected values. |
| `pstack/skills/principle-prove-it-works/SKILL.md` | Inspect actual artifacts and execute checks before claims. |
| `pstack/skills/blast-radius/SKILL.md` | Trace downstream contracts and prove safety assumptions. |
| `pstack/skills/principle-encode-lessons-in-structure/SKILL.md` | Turn recurring mistakes into appropriate structural checks. |
| `cursor-team-kit/skills/deslop/SKILL.md` | Recommend focused style/simplification edits in Verify. |
| `pstack/LICENSE` | Complete [MIT notice: Lauren Tan, 2026](licenses/pstack-MIT.txt). |
| `cursor-team-kit/LICENSE` | Complete [MIT notice: Cursor, 2026](licenses/cursor-team-kit-MIT.txt). |

Adaptations: retained the engineering principles, removed Cursor commands, plugins, routers, automatic shipping and multi-model/subagent workflows. Compare designs only for meaningful tradeoffs. Verification is read-only by default; cleanup requires a request and preserves useful comments, boundary checks and real recovery logic.

## Matt Pocock

Repository: [mattpocock/skills at 26fa27ad68141638ee4bc87a99b37dbca79a13da](https://github.com/mattpocock/skills/tree/26fa27ad68141638ee4bc87a99b37dbca79a13da).

Actual files read and used (the current paths are under bucket directories):

| Source path | Local use |
| --- | --- |
| `skills/productivity/grilling/SKILL.md` | Inspect facts independently; ask material decision questions with recommendations. |
| `skills/engineering/to-spec/SKILL.md` | Synthesize existing context into a brief with scope and testing decisions. |
| `skills/engineering/codebase-design/SKILL.md` | Simple interfaces hiding useful complexity; design for observable tests. |
| `skills/engineering/codebase-design/DEEPENING.md` | Read the dependency reference for interface/testing context; no blanket test deletion adopted. |
| `skills/engineering/tdd/SKILL.md` | One failing behaviour test and minimal implementation per slice; independent expectations. |
| `skills/engineering/tdd/tests.md` | Behavioural vs private-implementation and tautological tests. |
| `skills/engineering/tdd/mocking.md` | Ground test doubles at external boundaries. |
| `LICENSE` | Complete [MIT notice: Matt Pocock, 2026](licenses/mattpocock-skills-MIT.txt). |

Adaptations: bound the interview instead of exhausting every branch; no issue tracker, automatic issue creation or extensive user-story list. No mandatory vocabulary, seam-approval ceremony, setup skill, external review skill or delegation. Focused simplification is allowed within an authorized build slice, followed by checks. Docs/configuration use proportionate verification.

## Superpowers

Repository: [obra/superpowers at 22f0b463e7a5e579904dd6211a520321035526f7](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7).

Actual files read and used:

| Source path | Local use |
| --- | --- |
| `skills/writing-plans/SKILL.md` | Small checkable steps, requirement coverage and explicit verification outcomes. |
| `skills/verification-before-completion/SKILL.md` | Fresh command evidence before success claims; passing tests do not establish all requirements. |
| `skills/systematic-debugging/SKILL.md` | Reproduction, evidence, one hypothesis/experiment, demonstrated repair and regression checks. |
| `skills/systematic-debugging/root-cause-tracing.md` | Follow bad data back through callers to its origin. |
| `LICENSE` | Complete [MIT notice: Jesse Vincent, 2025](licenses/superpowers-MIT.txt). |

Adaptations: no required subskills, worktree helpers, delegation, frequent commits or separate exhaustive plan. Revisit the shared assumption after two failed repairs rather than continuing speculative patches. Keep diagnostics scoped and private data out of output; do not copy the upstream shell examples or indiscriminately add validation at every internal layer.

## Format guidance

Checked on 2026-12-11: [official Codex skill URL](https://developers.openai.com/codex/skills), redirecting to [Build skills](https://learn.chatgpt.com/docs/build-skills). This establishes required `name`/`description`, repository discovery, explicit invocation and supported `agents/openai.yaml` policy. This live documentation was not commit-pinned; it is format guidance, not an upstream skill implementation.

Local authoring guidance read: `C:/Users/singk/.codex/skills/.system/skill-creator/SKILL.md`, its `references/openai_yaml.md` and `scripts/quick_validate.py`. Used as guidance/validation only; not copied or required at skill runtime. The local bundle exposes no upstream commit revision, so none is claimed. Only supported name/description frontmatter and policy metadata were authored; no optional UI fields or tool dependencies are needed.

## Licence preservation

The four linked licence files preserve the complete upstream MIT texts and copyright notices without modification. Keep these notices with copies or substantial portions of these adapted workflow materials. This attribution does not relicense unrelated repository content. Repository trees were inspected for applicable licence/notice files; the selected source areas contained the four licences recorded above and no additional NOTICE files.
