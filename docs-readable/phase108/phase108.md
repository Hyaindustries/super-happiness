# Phase 108: Tests, edge cases, accessibility, performance budget

## Tests
Test records are in `docs/tests.md`. They cover formatting, costs, loans, prestige, saves, events, and memory reporting. Test code is not shipped in the game file.

## Edge cases
100 edge cases are listed in `docs/edge-cases-100.md`.

## Accessibility audit
The audit is in `docs/accessibility-audit.md`. Key checks: real buttons, visible focus, labelled controls, and readable text.

## Performance budget
Budget: one file, no external requests, 100 millisecond tick, list rebuilds about twice per second. The budget was kept for the shipped file.
