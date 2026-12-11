# Phase 40: Version 39 artifact

Version: v39
Name: Business: Finance Table

## Artifact diff from v38
- Add rows finRevenue, finUpkeep, finWages, finInterest, finProfit.
- Revenue = demandAppliedCps * price. Profit display = revenue - expenses - interest*price.
- Right align money values in the table.

Before this version the shipped-code shape matched v38 for every section not listed above. Only the lines above change. Apply the diff to the v38 file to rebuild v39.

## Rationale
Profit was one number with no causes, so a finance breakdown was added. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Break out revenue, upkeep, wages, interest, and profit. Expected benefit: Revenue, upkeep, wages, interest, and profit are separated per second. The risk accepted in this draft was: Negative profit needed a clear color cue in this draft.

## Changelog entry
v39 Business: Finance Table: Break out revenue, upkeep, wages, interest, and profit.

## Deletion reason
Negative profit needed a clear color cue. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v39 and restore v38. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v39, in which case delete the saved text and start fresh. Concrete rollback for v39: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Break out revenue, upkeep, wages, interest, and profit.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v38.

## Checks for this version
- The diff above is complete for v39. No section outside the diff changes from v38.
- The rollback above returns to v38 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
