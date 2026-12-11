# Phase 20: Version 19 artifact

Version: v19
Name: Buildings: Upkeep Rows

## Artifact diff from v18
- Add upkeep per building in DATA (0.001 to 600).
- Sum owned * upkeep in computeDerived, then apply (1 - upkeepCut).
- Convert cash upkeep to cookies per second by dividing by sell price.

Before this version the shipped-code shape matched v18 for every section not listed above. Only the lines above change. Apply the diff to the v18 file to rebuild v19.

## Rationale
Free buildings made profit always positive, so upkeep added a running cost per building. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Add upkeep cost per building per second. Expected benefit: Upkeep appears in expenses and in the finance table, so growth has a visible cost. The risk accepted in this draft was: Upkeep stayed hidden until profit turned red in this draft.

## Changelog entry
v19 Buildings: Upkeep Rows: Add upkeep cost per building per second.

## Deletion reason
Upkeep was invisible until profit went red. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v19 and restore v18. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v19, in which case delete the saved text and start fresh. Concrete rollback for v19: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add upkeep cost per building per second.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v18.

## Checks for this version
- The diff above is complete for v19. No section outside the diff changes from v18.
- The rollback above returns to v18 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
