# Phase 25: Version 24 artifact

Version: v24
Name: Upgrades: Building Upgrades

## Artifact diff from v23
- Add u_mixer2 (800), u_oven2 (6000), u_bakery2 (60000), u_van2 (700000), u_factory2 (8000000).
- Each effect is buildingMult {id:2} with cond building count 10.
- Buy deducts cost, pushes id to S.upgrades, and recomputes derived values.

Before this version the shipped-code shape matched v23 for every section not listed above. Only the lines above change. Apply the diff to the v23 file to rebuild v24.

## Rationale
Doubling rules existed in data but no cards showed them, so the five building cards were added. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add doubling for Mixer, Oven, Bakery, Van, and Factory. Expected benefit: Mixer, Oven, Bakery, Van, and Factory each gain a clear x2 goal at 10 owned. The risk accepted in this draft was: Five similar cards crowd the grid on medium screens.

## Changelog entry
v24 Upgrades: Building Upgrades: Add doubling for Mixer, Oven, Bakery, Van, and Factory.

## Deletion reason
Five similar cards crowded the grid. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v24 and restore v23. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v24, in which case delete the saved text and start fresh. Concrete rollback for v24: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add doubling for Mixer, Oven, Bakery, Van, and Factory.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v23.

## Checks for this version
- The diff above is complete for v24. No section outside the diff changes from v23.
- The rollback above returns to v23 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
