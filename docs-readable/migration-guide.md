# Migration guide: v1 to the final game

## Path
v1 tested one click. v2 moved the counter to the top. Later versions added buildings, upgrades, price, reputation, loans, staff, morale, research, events, and prestige in that order. The final merge kept the parts that worked and deleted the rest.

## Save compatibility
All versions use one save key: `cookieTycoonSaveV1`. The final game merges saved state over safe defaults. If saved text is corrupt, the game starts fresh and does not break.

## How to move from any old version
1. Open the final game file.
2. Play once and click Save.
3. Reload the page. Your cookies must remain.
4. If the count resets, clear the saved text for this site and start again.
