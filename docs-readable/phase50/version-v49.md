# Phase 50: Version 49 artifact

Version: v49
Name: Staff: Team Party

## Artifact diff from v48
- Party cost = max(500, staffCount*100).
- On click, deduct cost and clamp morale +15 to 100.
- Disable the button when cookies < cost and show cost in the label.

Before this version the shipped-code shape matched v48 for every section not listed above. Only the lines above change. Apply the diff to the v48 file to rebuild v49.

## Rationale
Morale fell with no quick fix besides wages, so a party button was added. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Add a morale party for a scaled cookie cost. Expected benefit: A party buys +15 morale for a cookie cost that scales with staff count. The risk accepted in this draft was: Cost grew too fast per staff member in this draft.

## Changelog entry
v49 Staff: Team Party: Add a morale party for a scaled cookie cost.

## Deletion reason
Party cost grew too fast per staff member. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v49 and restore v48. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v49, in which case delete the saved text and start fresh. Concrete rollback for v49: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add a morale party for a scaled cookie cost.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v48.

## Checks for this version
- The diff above is complete for v49. No section outside the diff changes from v48.
- The rollback above returns to v48 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
