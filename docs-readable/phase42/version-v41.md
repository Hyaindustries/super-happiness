# Phase 42: Version 41 artifact

Version: v41
Name: Staff: Baker Role

## Artifact diff from v40
- Add baker staff row wage 0.20 perBake 0.03 desc text.
- bakerMult = 1 + bakers * 0.03 * staffMult in computeDerived.
- Wages sum in wagesCash and convert at sell price.

Before this version the shipped-code shape matched v40 for every section not listed above. Only the lines above change. Apply the diff to the v40 file to rebuild v41.

## Rationale
Staff had no first role, so bakers were added with production and wage effects. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Add bakers at +3 percent production each. Expected benefit: Each baker adds +3 percent production (scaled by staffMult) for a wage cost. The risk accepted in this draft was: Wage cost was hidden in early draft rows.

## Changelog entry
v41 Staff: Baker Role: Add bakers at +3 percent production each.

## Deletion reason
Wage cost was hidden in draft rows. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v41 and restore v40. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v41, in which case delete the saved text and start fresh. Concrete rollback for v41: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add bakers at +3 percent production each.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v40.

## Checks for this version
- The diff above is complete for v41. No section outside the diff changes from v40.
- The rollback above returns to v40 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
