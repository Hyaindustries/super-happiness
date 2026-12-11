# Phase 45: Version 44 artifact

Version: v44
Name: Staff: Hire Costs

## Artifact diff from v43
- Add hireCost(t) with the formula above, ceil to whole cookies.
- Hire button label shows Hire plus formatted cost.
- Disable hire when cookies < cost.

Before this version the shipped-code shape matched v43 for every section not listed above. Only the lines above change. Apply the diff to the v43 file to rebuild v44.

## Rationale
Flat hire costs made mass hiring trivial, so hire cost scales per owned staff. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Scale hire cost by 1.35 per owned staff member. Expected benefit: Cost 50 * 1.35^owned * (1 + wage*10) slows spam hiring and varies by role. The risk accepted in this draft was: First hire cost differs by role and needs a visible price.

## Changelog entry
v44 Staff: Hire Costs: Scale hire cost by 1.35 per owned staff member.

## Deletion reason
First hire cost differed by role without a note. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v44 and restore v43. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v44, in which case delete the saved text and start fresh. Concrete rollback for v44: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Scale hire cost by 1.35 per owned staff member.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v43.

## Checks for this version
- The diff above is complete for v44. No section outside the diff changes from v43.
- The rollback above returns to v43 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
