# Phase 41: Version 40 artifact

Version: v40
Name: Business: Profit Colors

## Artifact diff from v39
- Set finProfit class good or bad by profitCashDisplay sign.
- Set stProfitBox class good or bad by the same sign.
- Keep the numeric text unchanged in both states.

Before this version the shipped-code shape matched v39 for every section not listed above. Only the lines above change. Apply the diff to the v39 file to rebuild v40.

## Rationale
A negative profit number looked the same as a positive one, so color was added. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Color profit green when positive and red when negative. Expected benefit: Green profit and red loss are spotted at a glance in header and table. The risk accepted in this draft was: Color alone cannot carry meaning, so the sign and $ remain in text.

## Changelog entry
v40 Business: Profit Colors: Color profit green when positive and red when negative.

## Deletion reason
Color alone carried meaning for some players. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v40 and restore v39. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v40, in which case delete the saved text and start fresh. Concrete rollback for v40: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Color profit green when positive and red when negative.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v39.

## Checks for this version
- The diff above is complete for v40. No section outside the diff changes from v39.
- The rollback above returns to v39 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
