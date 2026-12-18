# ADR 0004: Agent notes in the repo

- **Status:** Accepted (implemented in `AGENTS.md` and `CLAUDE.md`)
- **Date:** 2026-12-18
- **Last updated:** 2026-12-18
- **Issue:** [#7](https://github.com/aharasymiw/spotlight/issues/7)
- **PRs:** [#8](https://github.com/aharasymiw/spotlight/pull/8)

## Context

How we work on this repo lived only in one machine's agent memory: ask before building, keep changes
minimal, how to verify without a test suite, and the issue → PR → ADR workflow. The ADRs record what
was decided and why, but not how to work here, so another agent on another computer couldn't pick up
where we left off.

## Decision

1. **`AGENTS.md` at the root** holds the agent notes: project rules, commands, testing approach,
   workflow, references and key conventions. It's short (under 60 lines) and points to the README,
   the ADRs and GitHub instead of copying them.
2. **`CLAUDE.md` is one line, `@AGENTS.md`**, so Claude Code loads the same file. Rejected: a symlink
   (breaks on Windows checkouts without symlink support) and two separate copies (they drift).
3. **No status section.** Open issues and PRs are the live status; a list in the file would go stale.
4. **One line about the fork:** this repo is forked from kunalsentry/spotlight and all development
   happens here. That stops a new agent from targeting upstream. Nothing else about upstream.
5. **Machine- and person-specific notes stay out** (credentials setup, hardware, personal
   preferences). Agent memory on a machine keeps only what's specific to that machine.

## Consequences

- PRs that change how we work (commands, workflow, conventions) should update `AGENTS.md` too.
- Agents that don't read `AGENTS.md` or `CLAUDE.md` won't get the notes automatically; the README's
  file table points to them.

## Change log

- 2026-12-18: Created and accepted (#8).
