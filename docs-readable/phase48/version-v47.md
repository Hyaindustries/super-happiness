# Phase 48: Version 47 artifact

Version: v47
Name: Staff: Morale Drift

## Artifact diff from v46
- Tick moraleDelta: +0.6/s at wage >=1.8, -0.5/s at wage <=0.6, +0.08/s otherwise, plus recovery below 70 at standard wages.
- Clamp morale to [derived moraleFloor, 100].
- Show morale value, meter width, and output multiplier.

Before this version the shipped-code shape matched v46 for every section not listed above. Only the lines above change. Apply the diff to the v46 file to rebuild v47.

## Rationale
Wages needed a visible morale effect, so morale drifts by wage level each tick. In the Staff group, staff trade wages for output, so staff changes were judged on wage visibility and morale feedback in this step. The benefit was concrete: Drift morale up or down by wage level with upgrade floors. Expected benefit: Generous wages raise morale, cut wages lower it, with floors from upgrades and research. The risk accepted in this draft was: Morale pinned at the floor in early tests.

## Changelog entry
v47 Staff: Morale Drift: Drift morale up or down by wage level with upgrade floors.

## Deletion reason
Morale pinned at the floor in tests. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v47 and restore v46. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v47, in which case delete the saved text and start fresh. Concrete rollback for v47: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Drift morale up or down by wage level with upgrade floors.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v46.

## Checks for this version
- The diff above is complete for v47. No section outside the diff changes from v46.
- The rollback above returns to v46 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
