# Phase 27: Version 26 artifact

Version: v26
Name: Upgrades: Demand Upgrades

## Artifact diff from v25
- Add u_pack cost 20000 cond totalBaked 5000 effect demandAdd 0.30.
- Add u_ads cost 1500000 cond marketing owned 1 effect demandAdd 0.25.
- Instrument demandAdd totals in computeDerived for the Business display.

Before this version the shipped-code shape matched v25 for every section not listed above. Only the lines above change. Apply the diff to the v25 file to rebuild v26.

## Rationale
Demand had no purchasable boosts, so packaging and ads upgrades were added. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add Shiny Packaging and Radio Jingle demand. Expected benefit: Shiny Packaging +0.30 and Radio Jingle +0.25 demand reward pricing strategy. The risk accepted in this draft was: Business tab did not yet explain the demand gain in this draft.

## Changelog entry
v26 Upgrades: Demand Upgrades: Add Shiny Packaging and Radio Jingle demand.

## Deletion reason
Demand gain was not explained in Business. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v26 and restore v25. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v26, in which case delete the saved text and start fresh. Concrete rollback for v26: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Shiny Packaging and Radio Jingle demand.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v25.

## Checks for this version
- The diff above is complete for v26. No section outside the diff changes from v25.
- The rollback above returns to v25 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
