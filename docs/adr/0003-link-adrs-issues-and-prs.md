# ADR 0003: Link ADRs, issues and PRs

- **Status:** Accepted (implemented in `.github/scripts/adr.mjs` and `.github/workflows/adr.yml`)
- **Date:** 2026-12-18
- **Last updated:** 2026-12-18
- **Issue:** [#5](https://github.com/aharasymiw/spotlight/issues/5)
- **PRs:** [#6](https://github.com/aharasymiw/spotlight/pull/6)

## Context

Decisions are recorded as ADRs in `docs/adr/` (0001 from #1, 0002 from #2). Nothing tied an ADR to
the issue that asked for it or to the PRs that built it. This repo had issues turned off, so neither
PR had an issue. Without those links, you can't tell why something was built or where it was
discussed.

### Constraints

- The repo is plain MV3 JavaScript: no build step, no `package.json`, no dependencies. Keep it that
  way.
- PRs can come from forks whose authors can't push, triage or label here. So the system can't rely on
  their write access: issues are closed by closing keywords when a PR merges.
- Secure: nothing that runs untrusted PR content, and no secrets or write tokens.

## Decision

### The links

- **Issue → PR:** the PR description closes its issue (`Closes #N`). GitHub then shows the PR on the
  issue and closes the issue on merge.
- **PR → ADR:** the PR description names the ADR it adds or changes.
- **ADR → issue and PRs:** two header lines in every ADR: **Issue** (exactly one, the issue it
  addresses) and **PRs** (every PR that added or changed it), as full links, because `#N` doesn't
  link inside repository files. Links point only at this repository.
- One issue per feature, and new issues are short (`Feat: ...`, a sentence or two). A feature request
  template sets that up.
- An index table in `docs/adr/README.md` (ADR, decision, status, issue, PRs) is generated from the
  headers, so there's one place to see everything.

### Automation: a check, not a bot

- `.github/scripts/adr.mjs`: zero dependencies (Node built-ins only), so no `package.json`, install
  step or Vite+ setup. It checks each ADR's file name, heading, status, Issue and PRs lines (each
  link's text and URL must name the same number in this repo). It also checks that the index is up
  to date; `--write` regenerates it.
- `.github/workflows/adr.yml` runs it on every PR (opened, edited, pushed, reopened) and on pushes
  to `main`. On PRs it also checks that the description closes an issue (or says
  `No issue: <reason>`, so trivial fixes don't need an issue) and that every ADR the PR adds or
  changes lists the PR.
- Security: `pull_request` (not `pull_request_target`), `permissions: contents: read`, no secrets,
  `persist-credentials: false`, and the checkout action pinned to a commit SHA. The PR description
  goes to the script through an environment variable and is only matched with regular expressions.
  It never reaches a shell.
- Rejected: an Action that comments on issues or commits index updates. It would need write
  permissions and can't push to fork branches anyway. A check that tells the author what to fix
  keeps the links just as well.

### Bringing the repo in line (this PR, #6)

Order mattered, because issues and PRs share numbers and links need the numbers:

1. Turn on issues and Actions for this repo.
2. Create the missing issues, in the order the work happened: #3 for the hover cards (#1), #4 for
   Esc (#2), and #5 for this system. Then open this PR, so it gets #6 and every link is known up
   front.
3. #1 and #2 are already merged, so closing keywords can't fire. Instead, #3 and #4 are closed as
   completed with a "Done in #N" comment, and #1 and #2's descriptions get `Closes #N` and an `ADR:`
   line, so each issue and PR shows the other.
4. Fill in the links: ADR 0001 → #3, PRs #1 and #6; ADR 0002 → #4, PRs #2 and #6; this ADR → #5,
   PR #6. This PR closes #5.

## Consequences

- Every new PR needs an issue (or a `No issue:` reason), and any PR that changes an ADR must add
  itself to the ADR's **PRs** line. That's a little work per PR, and it's what keeps the links
  complete.
- The index has to be regenerated (`--write`) when ADRs change; CI says so if you forget.
- The repo URL is a constant at the top of the script. Change it if the repository moves.
- Fork PRs from first-time contributors need approval before the workflow runs.

## Change log

- 2026-12-18: Created and accepted (#6): header links, generated index, read-only CI check,
  templates. Created issues #3, #4 and #5, linked ADRs 0001 and 0002.
