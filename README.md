# Dev Harness

A personal collection of Claude Code skills and agents for spec-driven, test-driven software development. Each piece is a standalone building block; together they form a workflow from raw idea to tested, implemented code.

## Workflow

```
feature-brainstorm  →  rfc-writer  →  tdd-implementer  →  spec-conformance-reviewer
(explore the idea)     (write RFC     (conduct the cycle:    (independent read: does
                         + plan)       tdd-test-writer in a    the code deliver what
                                       separate context, then  the spec asked for?)
                                       spec-tdd-codegen,             │
                                       then green + refactor)        │
                                                                     ▼
                                                          spec findings → rfc-writer
                                                          code findings → tdd-implementer
```

- **feature-brainstorm** (skill) — open-ended exploration of a problem or idea before anything gets specced. Stays conversational and writes no files, but closes with a *brainstorm brief* in the chat (direction chosen, alternatives rejected and why, constraints, open questions) whose sections line up with the fields `rfc-writer` interviews for.
- **rfc-writer** (skill) — turns a chosen direction into a written RFC under `specs/`, plus a linked implementation plan for feature work.
- **tdd-implementer** (skill, `context: fork`) — the entry point for building anything that's been specced. Finds the spec, gets the constraining tests written in a context that isn't its own, implements against the plan, and lands it green with a refactor pass. It owns the sequence, not any single beat of it.
- **tdd-test-writer** (skill) — classifies the change, confirms the spec exists, and writes the failing (or characterization) test that will constrain the implementation, then reports back. Belongs in a context separate from the one writing the code — usually a `general-purpose` subagent, spawned by `tdd-implementer` or directly by Claude.
- **spec-tdd-codegen** (skill) — gated implementation: refuses to write code until a spec exists (from `rfc-writer`) and the tests are in the right state, then implements just enough to satisfy the plan.
- **spec-conformance-reviewer** (skill, `context: fork`) — reads the RFC, the plan and the diff, and reports whether the change actually delivers the specced feature: acceptance criteria not met, critical bugs (each with a concrete failure path), work built beyond the plan, and defects in the spec itself. Runs forked on `opus` with `Write`/`Edit` disallowed — it reports, and the report routes each finding to `code` or `spec` so it can be fed back into a TDD cycle or an `rfc-writer` pass. Deliberately declines style, naming and formatting findings; those are the developer's and the linter's. It's both a user entry point ("did we build what RFC-004 asked for?") and `tdd-implementer`'s final step.

The two implementation skills stay caller-agnostic in their *mechanics* — either can be invoked on its own, or from a subagent Claude spawns itself — but their descriptions deliberately do **not** advertise the entry-point phrases ("implement RFC-004", "build this feature"). Those route to `tdd-implementer`, which then calls the skills in order. Without that split, an "implement X" request could match `tdd-test-writer` or `spec-tdd-codegen` directly, and the skill that exists to enforce the ordering — `tdd-implementer` — never gets triggered at all.

## Layout

- Each skill is a top-level folder containing a `SKILL.md` (YAML frontmatter with `name` + `description`, optionally `context: fork`, `agent`, `model`, `disallowed-tools`, then instructions).
- There are no agents: isolation comes from `context: fork` instead. `install.sh` still syncs an `agents/` folder if one is ever added.

This repo has no plugin packaging (no `.claude-plugin/`) — it's a source/authoring location, not something Claude Code loads automatically from here.

## Installing

Claude Code doesn't load from this repo directly — skills and agents have to live under a `.claude/` directory. `install.sh` copies them there:

```sh
./install.sh --dry-run          # show what would change
./install.sh                    # sync into ~/.claude (all sessions)
./install.sh --target .claude   # sync into a project-local .claude/
```

This repo is the source of truth: anything it defines overwrites the target copy. Skills and agents in the target that this repo doesn't define are left alone. Because these are copies rather than symlinks, the target can drift — re-run the script (or `--dry-run` to check) after editing anything here.

**Renames need a manual cleanup.** Since the script never deletes, renaming a skill/agent here — or moving one from `agents/` to a skill folder — leaves the old copy installed in the target, where it goes on competing for the same triggers with stale instructions. Delete the orphan by hand after renaming.

Destinations, if you'd rather do it by hand: skill folder → `<target>/skills/<skill-name>/`, agent file → `<target>/agents/<name>.md`.

## No per-project setup

Every stage is a skill, so each one routes from its own description — there's no `CLAUDE.md` stanza to paste into the repos you use it in. (Earlier versions shipped `spec-conformance-reviewer` as an agent, which needed one: Claude Code sessions are often told not to use the Agent tool unless the user, a CLAUDE.md, or a skill asks.) If you installed that version, delete `~/.claude/agents/spec-conformance-reviewer.md` — and any copy in a project's `.claude/agents/` — so it doesn't compete with the skill. You can also drop the old "Delegation" stanza from those repos' `CLAUDE.md`.
