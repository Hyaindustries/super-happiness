# Phase 51: Version 50 artifact

Version: v50
Name: Staff: Staff Summary

## Artifact diff from v49
- Show wage each = wage * wageLevel in each staff row description.
- Keep total wagesCash as the single finance number.
- Remove the duplicate summary block at publishing.

Before this version the shipped-code shape matched v49 for every section not listed above. Only the lines above change. Apply the diff to the v49 file to rebuild v50.

## Rationale
Players could not see total wage load per role, so a per-role wage summary was drafted. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Show total wages per role at current wage level. Expected benefit: Per-role wage text helps hiring choices beside the finance table. The risk accepted in this draft was: The summary duplicated the finance table wages row.

## Changelog entry
v50 Staff: Staff Summary: Show total wages per role at current wage level.

## Deletion reason
Summary duplicated the finance table. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v50 and restore v49. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v50, in which case delete the saved text and start fresh. Concrete rollback for v50: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show total wages per role at current wage level.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v49.

## Checks for this version
- The diff above is complete for v50. No section outside the diff changes from v49.
- The rollback above returns to v49 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
