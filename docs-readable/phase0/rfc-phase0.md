# RFC-001: Cookie Tycoon single file game

Status: accepted for the current site.

## Proposal
Build a playable cookie business game in one HTML file. Put all fixed game data in one `DATA` object. Save progress in localStorage. Use no external files, fonts, libraries, or build step.

## Player loop
Click the cookie to bake. Buy buildings for cookies per second. Buy upgrades, hire staff, set price, take loans, do research, choose event outcomes, and rebrand for permanent gains.

## Rules
- Use a 100 ms tick.
- Show cookies, cookies per second, price, profit per second, and expenses per second.
- Support buy amounts x1, x10, and Max.
- Cap offline progress at 2 hours at 50% efficiency.
- Autosave every 10 seconds. Also save on page hide.
- Ask before reset.
- Keep numbers readable with K, M, B, and T.

## Tabs
Bake, Upgrades, Business, Staff, Research, and Stats.

## Memory display
Show JS heap use when the browser reports it. Otherwise show a labelled estimate from page size, save size, and element count.

## Rejected options
A backend, accounts, payments, multiplayer, and a framework are out of scope. They need services or files that this project does not use.
