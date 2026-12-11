# Phase 43: Version 42 artifact

Version: v42
Name: Staff: Marketer Role

## Artifact diff from v41
- Add marketer row wage 0.35 perDemand 0.02.
- marketerDemand = min(0.60, marketers * 0.02 * marketerMult).
- State the +0.60 max in the row description.

Before this version the shipped-code shape matched v41 for every section not listed above. Only the lines above change. Apply the diff to the v41 file to rebuild v42.

## Rationale
Demand had no staff source, so marketers were added with a capped demand bonus. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Add marketers at +0.02 demand each, capped at +0.60. Expected benefit: Each marketer adds +0.02 demand up to +0.60, scaled by marketerMult. The risk accepted in this draft was: The cap was not stated on the row in this draft.

## Changelog entry
v42 Staff: Marketer Role: Add marketers at +0.02 demand each, capped at +0.60.

## Deletion reason
Cap was not stated on the row. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v42 and restore v41. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v42, in which case delete the saved text and start fresh. Concrete rollback for v42: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add marketers at +0.02 demand each, capped at +0.60.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v41.

## Checks for this version
- The diff above is complete for v42. No section outside the diff changes from v41.
- The rollback above returns to v41 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
