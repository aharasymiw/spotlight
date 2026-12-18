# Agent Instructions

Forked from kunalsentry/spotlight; all development happens here. Don't open issues or PRs upstream.

## Project

- Manifest V3 Chrome extension in plain JavaScript: no build step, no `package.json`, no dependencies.
- Ask before adding tooling, dependencies, permissions or host matches.
- Keep it fast, responsive, lightweight and secure. It runs on screen-shared tabs during live demos.

## Commands

| Task | Command |
|------|---------|
| Syntax-check a script | `node --check content.js` |
| Check ADR links and index | `node .github/scripts/adr.mjs` |
| Regenerate the ADR index | `node .github/scripts/adr.mjs --write` |
| Run the extension | Load unpacked, see `README.md` "Load it in Chrome"; reload after edits |

## Testing

- There's no automated test suite.
- For content-script changes, serve a local HTML page that stubs `chrome` (`runtime.sendMessage`/`onMessage`, `storage.local`, `storage.onChanged`) and loads the real `content.js`, `cue-model.js` and `cues.js`.
- Dispatch test events at elements, not at `window`: real key and mouse events target elements, and listener order differs at `window`.
- Say in the PR what was tested and what wasn't.

## Workflow

1. Start from an issue: `Feat: ...`, one or two sentences (`.github/ISSUE_TEMPLATE/feature_request.md`).
2. Ask the user about unclear requirements and decisions before building.
3. Branch from `main`. Make the smallest change that does the job well.
4. Open the PR with `Closes #N` and an `ADR:` line (`.github/pull_request_template.md`).
5. Record decisions in an ADR in `docs/adr/`: list the PR on its **PRs:** line, add a Change log entry, then run `--write`.
6. Issues and PRs share numbers: create issues before the PR when links need its number.

## External References

| Need | File |
|------|------|
| Features, usage, file map | `README.md` |
| Every decision, with its issue and PRs | `docs/adr/README.md` |
| Linking rules and CI check | `docs/adr/0003-link-adrs-issues-and-prs.md` |
| Current and pending work | Open issues and PRs on aharasymiw/spotlight |

## Key Conventions

- Sentry-specific selectors, endpoints and maps live in the marked block at the top of `sentry-cards.js`; ADR 0001 explains how to fix them.
- `sentry-cards.js` matches sentry.io only; the other content scripts match `<all_urls>`.
- The index in `docs/adr/README.md` is generated; don't edit it by hand.

## Commit Attribution

AI commits must end with a `Co-Authored-By:` line naming the model.
