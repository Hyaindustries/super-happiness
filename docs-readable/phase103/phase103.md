# Phase 103: Migration guide v1 to v101

## Path
v1 to v3 built the click loop. v4 to v13 added buildings and buy modes. v14 to v23 added upgrades. v24 to v33 added business and loans. v34 to v43 added staff and morale. v44 to v53 added research. v54 to v63 added events. v64 to v73 added prestige, saves, and offline progress. v74 to v83 added interface panels. v84 to v93 added themes and formats. v94 to v101 settled on the vanilla final file and cleanup.

## Save rule
Use save key `cookieTycoonSaveV1` in all versions. The final game merges saved data over safe defaults. Corrupt saved text starts a fresh game.

## Move steps
1. Open the final game.
2. Click Save.
3. Reload the page.
4. Confirm the cookie count remains.
