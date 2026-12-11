# Phase 47: Version 46 artifact

Version: v46
Name: Staff: Wage Levels

## Artifact diff from v45
- Add wageLow, wageStd, wageHigh buttons setting S.wageLevel.
- Wage cash per staff = wage * wageLevel.
- Show the current level label in the Staff tab.

Before this version the shipped-code shape matched v45 for every section not listed above. Only the lines above change. Apply the diff to the v45 file to rebuild v46.

## Rationale
Wages were fixed, so three wage levels let players trade cost against morale. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Add cut x0.6, standard x1.0, and generous x1.8. Expected benefit: Cut x0.6, Standard x1.0, and Generous x1.8 change wage cash and morale drift. The risk accepted in this draft was: Morale drift rates were guesses in this draft.

## Changelog entry
v46 Staff: Wage Levels: Add cut x0.6, standard x1.0, and generous x1.8.

## Deletion reason
Morale drift rates were guesses. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v46 and restore v45. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v46, in which case delete the saved text and start fresh. Concrete rollback for v46: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add cut x0.6, standard x1.0, and generous x1.8.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v45.

## Checks for this version
- The diff above is complete for v46. No section outside the diff changes from v45.
- The rollback above returns to v45 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
