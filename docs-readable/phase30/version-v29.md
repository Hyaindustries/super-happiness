# Phase 30: Version 29 artifact

Version: v29
Name: Upgrades: Morale Upgrade

## Artifact diff from v28
- Add u_morale cost 40000 cond totalBaked 8000 effect staffMult 1.15, moraleFloor 30.
- moraleFloor in derived data is the max of owned floors.
- Clamp morale to [floor, 100] each tick.

Before this version the shipped-code shape matched v28 for every section not listed above. Only the lines above change. Apply the diff to the v28 file to rebuild v29.

## Rationale
Morale could fall with no floor, so a chair upgrade added a staff floor and output gain. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add Ergonomic Chairs with staff and morale floor. Expected benefit: Ergonomic Chairs lift morale floor to 30 and staff output by 15 percent. The risk accepted in this draft was: Floor values from upgrades and research needed one max rule.

## Changelog entry
v29 Upgrades: Morale Upgrade: Add Ergonomic Chairs with staff and morale floor.

## Deletion reason
Floor values conflicted with research floors. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v29 and restore v28. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v29, in which case delete the saved text and start fresh. Concrete rollback for v29: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Ergonomic Chairs with staff and morale floor.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v28.

## Checks for this version
- The diff above is complete for v29. No section outside the diff changes from v28.
- The rollback above returns to v28 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
