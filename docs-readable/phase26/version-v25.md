# Phase 26: Version 25 artifact

Version: v25
Name: Upgrades: Global Upgrades

## Artifact diff from v24
- Add u_all1 cost 100000 cond totalBaked 20000 effect allMult 2.
- Add u_all2 cost 5000000 cond totalBaked 1000000 effect allMult 1.5 and moraleFloor 40.
- Apply allMult after building cps and before baker, morale, rep, and prestige multipliers.

Before this version the shipped-code shape matched v24 for every section not listed above. Only the lines above change. Apply the diff to the v24 file to rebuild v25.

## Rationale
Per building gains alone plateaued, so global production upgrades were added. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add Secret Family Recipe and Artisan Training. Expected benefit: Secret Family Recipe x2 and Artisan Training x1.5 lift all output and expand goals. The risk accepted in this draft was: Stack order with research multipliers was unclear in this draft.

## Changelog entry
v25 Upgrades: Global Upgrades: Add Secret Family Recipe and Artisan Training.

## Deletion reason
Stack order with research was unclear. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v25 and restore v24. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v25, in which case delete the saved text and start fresh. Concrete rollback for v25: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Secret Family Recipe and Artisan Training.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v24.

## Checks for this version
- The diff above is complete for v25. No section outside the diff changes from v24.
- The rollback above returns to v24 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
