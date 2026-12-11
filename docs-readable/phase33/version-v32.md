# Phase 33: Version 32 artifact

Version: v32
Name: Business: Base Demand

## Artifact diff from v31
- Compute priceDemandBase = clamp(2.2 - price*0.35, 0.35, 2.0).
- Total demandMult = priceDemandBase + marketerDemand + demandAdd, floored at 0.05.
- Multiply grossCps by demandMult to get demandAppliedCps.

Before this version the shipped-code shape matched v31 for every section not listed above. Only the lines above change. Apply the diff to the v31 file to rebuild v32.

## Rationale
Price had no demand effect, so base demand was tied to price with a clamp. In the Business group, money rules must be stated before they bite, so business changes were judged on visible costs and caps in this step. The benefit was concrete: Tie demand to price with a clamped formula. Expected benefit: Lower prices raise demand and higher prices lower it, with bounds 0.35 to 2.0. The risk accepted in this draft was: Draft demand stayed too high at $5.00 before the clamp was tuned.

## Changelog entry
v32 Business: Base Demand: Tie demand to price with a clamped formula.

## Deletion reason
Demand stayed high at the top price in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v32 and restore v31. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v32, in which case delete the saved text and start fresh. Concrete rollback for v32: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Tie demand to price with a clamped formula.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v31.

## Checks for this version
- The diff above is complete for v32. No section outside the diff changes from v31.
- The rollback above returns to v31 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
