# Phase 54: Version 53 artifact

Version: v53
Name: Research: Better Flour

## Artifact diff from v52
- Add research r1 Better Flour cost 5 effect allMult 1.5.
- Research cards show cost in RP and a disabled state when unaffordable.
- Buy deducts RP, pushes id to researchDone, recomputes derived.

Before this version the shipped-code shape matched v52 for every section not listed above. Only the lines above change. Apply the diff to the v52 file to rebuild v53.

## Rationale
RP had no first purchase, so Better Flour became the cheapest research row. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add first research row at 5 RP for x1.5 production. Expected benefit: At 5 RP for x1.5 production, the first research goal is reachable in the first hour. The risk accepted in this draft was: Cost was low beside combined milestone income.

## Changelog entry
v53 Research: Better Flour: Add first research row at 5 RP for x1.5 production.

## Deletion reason
Cost was low beside milestone income. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v53 and restore v52. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v53, in which case delete the saved text and start fresh. Concrete rollback for v53: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add first research row at 5 RP for x1.5 production.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v52.

## Checks for this version
- The diff above is complete for v53. No section outside the diff changes from v52.
- The rollback above returns to v52 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
