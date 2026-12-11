# Implementation plan

## Order
1. Write the HTML shell, tabs, and styles.
2. Add `DATA`: config, buildings, upgrades, staff, research, and events.
3. Add state defaults and `computeDerived()`.
4. Add the 100 ms tick, reputation drift, morale drift, events timer, and research points.
5. Add buy logic for x1, x10, and Max.
6. Add upgrades, staff, research, loans, party, and rebrand actions.
7. Add save, load, offline progress, autosave, and reset.
8. Add the memory and RAM panel.
9. Check syntax.
10. Test in the browser: click, buy, reload, save, and check the console.
11. Publish to Sites.
12. Add the process chaos files under `docs/` and link them in the footer.

## Checks
- No console errors on load.
- Cookie count persists after reload.
- Disabled buttons match actual costs.
- No em dashes in user text.
- No external requests.
