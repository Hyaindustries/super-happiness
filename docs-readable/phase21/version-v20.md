# Phase 21: Version 20 artifact

Version: v20
Name: Buildings: Building Doubling

## Artifact diff from v19
- Add effect buildingMult per upgrade id in DATA.upgrades.
- In computeDerived, multiply each building cps by its buildingMult value.
- Reveal each doubling upgrade at owned count 10 for that building.

Before this version the shipped-code shape matched v19 for every section not listed above. Only the lines above change. Apply the diff to the v19 file to rebuild v20.

## Rationale
Owning many of one building had no special reward, so doubling upgrades were drafted. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Add upgrades that double one building type. Expected benefit: A doubling upgrade rewards depth in one building type. The risk accepted in this draft was: Five similar cards repeated the same layout in the grid.

## Changelog entry
v20 Buildings: Building Doubling: Add upgrades that double one building type.

## Deletion reason
Cards repeated the same layout too many times. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v20 and restore v19. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v20, in which case delete the saved text and start fresh. Concrete rollback for v20: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add upgrades that double one building type.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v19.

## Checks for this version
- The diff above is complete for v20. No section outside the diff changes from v19.
- The rollback above returns to v19 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
