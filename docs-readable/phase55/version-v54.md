# Phase 55: Version 54 artifact

Version: v54
Name: Research: Chocolate Science

## Artifact diff from v53
- Add r2 Chocolate Science cost 25 effect allMult 1.5.
- Stacking multiplies allMult: 1.5 * 1.5 = 2.25 with r1.
- Keep distinct names in card titles.

Before this version the shipped-code shape matched v53 for every section not listed above. Only the lines above change. Apply the diff to the v53 file to rebuild v54.

## Rationale
One research row was too shallow, so Chocolate Science added a second x1.5 step. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add x1.5 production at 25 RP. Expected benefit: At 25 RP it gives a mid tier production goal after Better Flour. The risk accepted in this draft was: Identical effect text to Better Flour confused players.

## Changelog entry
v54 Research: Chocolate Science: Add x1.5 production at 25 RP.

## Deletion reason
Same effect text as Better Flour confused players. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v54 and restore v53. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v54, in which case delete the saved text and start fresh. Concrete rollback for v54: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add x1.5 production at 25 RP.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v53.

## Checks for this version
- The diff above is complete for v54. No section outside the diff changes from v53.
- The rollback above returns to v53 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
