# Phase 12: Version 11 artifact

Version: v11
Name: Buildings: Three Buildings

## Artifact diff from v10
- Add buildings mixer, oven, bakery to DATA.buildings with baseCost, growth 1.15/1.15/1.14, cps, and upkeep.
- Add buildingCost(cfg, owned, count) using the geometric series formula.
- Render one button row per building with owned count and cost.

Before this version the shipped-code shape matched v10 for every section not listed above. Only the lines above change. Apply the diff to the v10 file to rebuild v11.

## Rationale
Clicks alone gave no passive goal, so the draft added the first three buildings. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Add Hand Mixer, Oven, and Bakery with fixed income. Expected benefit: Hand Mixer (15, 0.1/s), Oven (100, 1/s), and Bakery (1100, 8/s) give idle income and spending goals. The risk accepted in this draft was: Three rows end too soon and leave mid game empty.

## Changelog entry
v11 Buildings: Three Buildings: Add Hand Mixer, Oven, and Bakery with fixed income.

## Deletion reason
Only three rows made mid game empty. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v11 and restore v10. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v11, in which case delete the saved text and start fresh. Concrete rollback for v11: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Hand Mixer, Oven, and Bakery with fixed income.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v10.

## Checks for this version
- The diff above is complete for v11. No section outside the diff changes from v10.
- The rollback above returns to v10 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
