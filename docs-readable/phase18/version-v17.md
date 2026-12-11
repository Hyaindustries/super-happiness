# Phase 18: Version 17 artifact

Version: v17
Name: Buildings: Cost Labels

## Artifact diff from v16
- In renderBuildings, compute count from buyAmount before cost.
- Set cost text to the total for that count plus a count suffix when count > 1.
- Disable the row when cookies < that total cost.

Before this version the shipped-code shape matched v16 for every section not listed above. Only the lines above change. Apply the diff to the v16 file to rebuild v17.

## Rationale
Players could not tell what x10 or Max would charge before clicking, so cost labels were added. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Show total cost for the selected buy count. Expected benefit: The row cost now matches the selected count before purchase. The risk accepted in this draft was: Long formatted costs can wrap on narrow screens.

## Changelog entry
v17 Buildings: Cost Labels: Show total cost for the selected buy count.

## Deletion reason
Long costs wrapped on narrow screens. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v17 and restore v16. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v17, in which case delete the saved text and start fresh. Concrete rollback for v17: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show total cost for the selected buy count.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v16.

## Checks for this version
- The diff above is complete for v17. No section outside the diff changes from v16.
- The rollback above returns to v16 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
