# CLAUDE.md

This repo is a source/authoring location for Claude Code skills and agents (see `README.md` for the workflow they form together). It is not itself a plugin and is not auto-loaded by Claude Code — `install.sh` copies its skills and agents into `~/.claude/` (or a project's `.claude/`). After editing a skill or agent here, that copy is stale until the script is re-run; `./install.sh --dry-run` shows what has drifted.

## Context isolation

Every stage of the workflow is a skill; isolation comes from `context: fork`, not from agents. `spec-conformance-reviewer` is forked and read-only (`disallowed-tools: Write, Edit, NotebookEdit`) because it has to be a separate context from whoever wrote the code: an author reviewing their own work confirms their intent rather than checking it. Don't drop `context: fork` from it, and don't turn it back into an agent — skills route from their descriptions, whereas agent spawning has to be authorized per repo (via a CLAUDE.md stanza), which is the setup step this layout exists to avoid.

`tdd-implementer` (also `context: fork`) owns the test-writer/codegen ordering internally. Do **not** invoke `tdd-test-writer` or `spec-tdd-codegen` directly when `tdd-implementer` should be handling the cycle — it owns their ordering, and the whole point is that the test author and the code author never share a context.

## Conventions

- **Skills**: one top-level folder per skill, containing `SKILL.md`. Frontmatter is `name` + `description`, plus optionally `context: fork` (runs the skill as a subagent with no access to the conversation history — omit it for an inline skill; this is how the TDD skills and the reviewer stay isolated from each other), `agent` (the subagent type a fork runs as; default `general-purpose`), `model`, `allowed-tools` (pre-approves only — it does **not** restrict) and `disallowed-tools` (removes tools; use this for read-only skills). The `description` must be specific enough to trigger correctly (state exactly what phrases/situations invoke it, and what it explicitly does *not* do if it's easily confused with a neighboring skill).
- **Don't let a callee claim its caller's triggers.** A skill that a *skill* or *agent* is supposed to invoke must not advertise the phrases that should route to that caller — on a tie the skill wins (it loads in-context, with no agent spawn), so the entry point gets bypassed by its own sub-step. Descriptions for callee skills should say who invokes them and when, not what the user might type.
- **Agents**: none at the moment — prefer a forked skill. If one is ever needed, it's one file under `agents/<name>.md` (`install.sh` syncs that folder when it exists) with `name`, `description`, `tools` (allowlist) and optionally `model`, `disallowedTools`, `skills` (preloads the listed skills; doesn't restrict access) and the other keys documented at code.claude.com/docs/en/sub-agents. A subagent that should invoke skills needs `Skill` in `tools`.
- **No plugin packaging.** Don't add `.claude-plugin/plugin.json` or a marketplace manifest unless the project's scope explicitly changes to "installable plugin" — that was a deliberate choice, not an oversight.
- Keep skills and agents composable: a skill/agent should do one job well and explicitly hand off to the next one in the chain (see `README.md`) rather than absorbing its responsibilities.
