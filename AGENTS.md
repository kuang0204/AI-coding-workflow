# Working Agreements

- Inspect existing code and instructions before making changes.
- Keep changes focused on the requested task.
- Explain unfamiliar concepts briefly; I am learning.
- Use the project's existing tools and dependency conventions.
- On Windows, use Unicode-safe file writes and verify non-ASCII content by reading it back.
- Define how a change will be verified before implementing it.
- Run relevant checks and report actual results.
- Never claim a check passed if it was not run.
- Keep credentials and private client documents out of Git.
- Do not deploy, push, or merge unless I request it.
- No application or verification commands are configured yet.

## Solo workflow

Choose explicitly: `$solo-plan` → `$solo-design` → `$solo-build` → `$solo-verify`.
For an optional read-only maintainability review, select `$solo-review` in a separate fresh chat on the same snapshot as Verify.
Expected failing tests are part of Build; unexpected failures may warrant explicit `$solo-debug` selection. Do not auto-invoke Debug. Work as one agent sequentially; no subagents or model panels.
See [workflow, invocation examples and smoke tests](docs/workflow.md).
