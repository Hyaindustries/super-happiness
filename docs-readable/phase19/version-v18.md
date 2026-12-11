# Phase 19: Version 18 artifact

Version: v18
Name: Buildings: Owned Counts

## Artifact diff from v17
- Show owned in a right-aligned count span on each row.
- Show total output as owned * cps * buildingMult * allMult in the description.
- Keep the base per-building rate text beside upkeep.

Before this version the shipped-code shape matched v17 for every section not listed above. Only the lines above change. Apply the diff to the v17 file to rebuild v18.

## Rationale
Rows showed price but not progress, so owned counts and row totals were added. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Show owned count and total output per row. Expected benefit: Owned count and row output help the player choose the next purchase. The risk accepted in this draft was: Row total in draft ignored building multipliers in one path.

## Changelog entry
v18 Buildings: Owned Counts: Show owned count and total output per row.

## Deletion reason
Total output ignored some multipliers in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v18 and restore v17. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v18, in which case delete the saved text and start fresh. Concrete rollback for v18: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show owned count and total output per row.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v17.

## Checks for this version
- The diff above is complete for v18. No section outside the diff changes from v17.
- The rollback above returns to v17 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
