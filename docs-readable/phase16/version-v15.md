# Phase 16: Version 15 artifact

Version: v15
Name: Buildings: Buy x10

## Artifact diff from v14
- Add a buy segment with data-buy values 1, 10, max in the Bake tab.
- Store buyAmount in state and persist it in the save.
- buildingCost is called with count 10 when x10 is active.

Before this version the shipped-code shape matched v14 for every section not listed above. Only the lines above change. Apply the diff to the v14 file to rebuild v15.

## Rationale
Buying one by one became slow after the first buildings, so a x10 mode was added. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Add a x10 purchase mode. Expected benefit: The player can buy ten at once and reach building milestones faster. The risk accepted in this draft was: The mode label did not state the total cost for ten.

## Changelog entry
v15 Buildings: Buy x10: Add a x10 purchase mode.

## Deletion reason
Mode label did not state the total cost. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v15 and restore v14. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v15, in which case delete the saved text and start fresh. Concrete rollback for v15: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add a x10 purchase mode.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v14.

## Checks for this version
- The diff above is complete for v15. No section outside the diff changes from v14.
- The rollback above returns to v14 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
