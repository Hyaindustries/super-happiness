# Phase 14: Version 13 artifact

Version: v13
Name: Buildings: Growth Costs

## Artifact diff from v12
- Set growth per building: mixer 1.15, oven 1.15, bakery 1.14, van 1.15, factory 1.15, warehouse 1.16, marketing 1.18, lab 1.20, franchise 1.25.
- Cost for count uses baseCost * growth^owned * (growth^count - 1) / (growth - 1).
- Max affordable uses log base growth of 1 + funds*(growth-1)/currentCost.

Before this version the shipped-code shape matched v12 for every section not listed above. Only the lines above change. Apply the diff to the v12 file to rebuild v13.

## Rationale
Flat costs would let players buy late buildings too soon, so growth rates were tuned per row. In the Buildings group, passive income is the second verb, so building rows were judged on cost clarity and goal spacing in this step. The benefit was concrete: Set cost growth from 1.14 to 1.25 per building. Expected benefit: Growth 1.14 to 1.25 slows repeat buys and creates saving goals. The risk accepted in this draft was: Franchise growth 1.25 felt unfair beside Bakery growth 1.14.

## Changelog entry
v13 Buildings: Growth Costs: Set cost growth from 1.14 to 1.25 per building.

## Deletion reason
Growth felt unfair on the Franchise row. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v13 and restore v12. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v13, in which case delete the saved text and start fresh. Concrete rollback for v13: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Set cost growth from 1.14 to 1.25 per building.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v12.

## Checks for this version
- The diff above is complete for v13. No section outside the diff changes from v12.
- The rollback above returns to v12 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
