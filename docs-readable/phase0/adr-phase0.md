# ADR-001: One HTML file, DATA object, localStorage

Status: accepted.

## Context
The game must open from one file and run with no console errors. It must work offline after download.

## Decision
- Use vanilla HTML, CSS, and JavaScript in one file.
- Put buildings, upgrades, staff, research, events, and balance values in `const DATA`.
- Keep live state separate from fixed data.
- Compute all rates in one `computeDerived()` function.
- Save the full state as JSON in localStorage under `cookieTycoonSaveV1`.
- Merge loaded state over safe defaults. If saved text is corrupt, start fresh.

## Consequences
Good: no install, no server, no build step.
Bad: no accounts, no multiplayer, no server database, and no cross-device saves.

## Alternatives rejected
A database needs a backend. Multiplayer needs a server. A fetch for DATA fails when the file is opened directly.
