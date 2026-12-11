# Phase 46: Version 45 artifact

Version: v45
Name: Staff: Fire Buttons

## Artifact diff from v44
- Add fireStaff(id) that decrements only when count > 0.
- Disable Fire when count is 0.
- Recompute derived values and save after firing.

Before this version the shipped-code shape matched v44 for every section not listed above. Only the lines above change. Apply the diff to the v44 file to rebuild v45.

## Rationale
Staff could only be added, so fire buttons were added to undo mistakes. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Add fire with count and wage updates. Expected benefit: Firing reduces wage load and frees cookies tied up in upkeep of morale. The risk accepted in this draft was: Fire at zero needs a disabled state to avoid negative counts.

## Changelog entry
v45 Staff: Fire Buttons: Add fire with count and wage updates.

## Deletion reason
Fire at zero needed a disabled state. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v45 and restore v44. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v45, in which case delete the saved text and start fresh. Concrete rollback for v45: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add fire with count and wage updates.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v44.

## Checks for this version
- The diff above is complete for v45. No section outside the diff changes from v44.
- The rollback above returns to v44 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
