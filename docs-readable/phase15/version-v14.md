# Phase 15: Version 14 artifact

Version: v14
Name: Buildings: Locked Rows

## Artifact diff from v13
- Compute unlocked as owned > 0 or totalBaked >= baseCost*0.25 or cookies >= baseCost*0.5.
- Locked rows show Unknown building, a lock hint, and cost ???.
- Disable locked rows and skip the buy handler.

Before this version the shipped-code shape matched v13 for every section not listed above. Only the lines above change. Apply the diff to the v13 file to rebuild v14.

## Rationale
Showing a 5.1B Franchise on minute one overwhelms new players, so rows lock until progress. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Hide buildings until total baked reaches a reveal point. Expected benefit: Locked rows hint at future goals without inviting impossible clicks. The risk accepted in this draft was: Hidden rows still used vertical space in the list during this draft.

## Changelog entry
v14 Buildings: Locked Rows: Hide buildings until total baked reaches a reveal point.

## Deletion reason
Hidden rows wasted space for first players. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v14 and restore v13. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v14, in which case delete the saved text and start fresh. Concrete rollback for v14: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Hide buildings until total baked reaches a reveal point.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v13.

## Checks for this version
- The diff above is complete for v14. No section outside the diff changes from v13.
- The rollback above returns to v13 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
