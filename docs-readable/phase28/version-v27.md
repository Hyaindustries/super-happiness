# Phase 28: Version 27 artifact

Version: v27
Name: Upgrades: Upkeep Upgrade

## Artifact diff from v26
- Add u_upkeep cost 300000 cond totalBaked 100000 effect upkeepCut 0.40.
- Store upkeepCut as the max owned cut in derived build data.
- Multiply summed upkeepCash by (1 - upkeepCut) once.

Before this version the shipped-code shape matched v26 for every section not listed above. Only the lines above change. Apply the diff to the v26 file to rebuild v27.

## Rationale
Upkeep grew with building count and had no relief valve, so an upkeep cut upgrade was added. In the Upgrades group, one time boosts must be visible, affordable, and ordered, so upgrade changes were judged on reveal timing in this step. The benefit was concrete: Add Energy Saving Ovens at minus 40 percent upkeep. Expected benefit: Energy Saving Ovens cut building upkeep by 40 percent for large empires. The risk accepted in this draft was: Draft applied the cut before wages in one code path.

## Changelog entry
v27 Upgrades: Upkeep Upgrade: Add Energy Saving Ovens at minus 40 percent upkeep.

## Deletion reason
Cut applied before wages in draft math. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v27 and restore v26. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v27, in which case delete the saved text and start fresh. Concrete rollback for v27: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Energy Saving Ovens at minus 40 percent upkeep.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v26.

## Checks for this version
- The diff above is complete for v27. No section outside the diff changes from v26.
- The rollback above returns to v26 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
