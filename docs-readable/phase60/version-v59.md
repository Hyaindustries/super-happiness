# Phase 60: Version 59 artifact

Version: v59
Name: Research: Infinite Dough Loop

## Artifact diff from v58
- Add r7 Infinite Dough Loop cost 250 effect allMult 2.
- Combined research allMult with r1, r2, r5, r8 reaches x13.5 plus upgrades.
- Completed rows show Done check and disabled button.

Before this version the shipped-code shape matched v58 for every section not listed above. Only the lines above change. Apply the diff to the v58 file to rebuild v59.

## Rationale
Late research needed a top production row, so Infinite Dough Loop was added. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add x2 production at 250 RP. Expected benefit: x2 production at 250 RP is the highest research goal. The risk accepted in this draft was: Top cost gated most players from finishing research.

## Changelog entry
v59 Research: Infinite Dough Loop: Add x2 production at 250 RP.

## Deletion reason
Top cost gated most players from research. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v59 and restore v58. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v59, in which case delete the saved text and start fresh. Concrete rollback for v59: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add x2 production at 250 RP.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v58.

## Checks for this version
- The diff above is complete for v59. No section outside the diff changes from v58.
- The rollback above returns to v58 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
