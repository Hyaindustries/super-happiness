# Phase 5: Version 4 artifact

Version: v4
Name: Click: Click Upgrades

## Artifact diff from v3
- Add upgrades u_click1 Reinforced Whisk (cost 100, clickMult 2), u_click2 Golden Spatula (cost 5000, clickMult 2, clickCpsShare 0.05), u_click3 Turbo Finger Workout (cost 250000, clickMult 3) to DATA.upgrades.
- In computeDerived(), multiply base click power by owned clickMult values and add clickCpsShare of demandAppliedCps to each click.
- Reveal u_click1 at totalBaked 50, u_click2 at 1000, u_click3 at 50000 using cond type totalBaked.

Before this version the shipped-code shape matched v3 for every section not listed above. Only the lines above change. Apply the diff to the v3 file to rebuild v4.

## Rationale
Click upgrades alone made clicking scale without buildings, so idle rows looked weak by comparison. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Add Reinforced Whisk, Golden Spatula, and Turbo Finger Workout. Expected benefit: The player gained a direct way to spend early cookies on stronger clicks. The risk accepted in this draft was: Click power could outpace the first buildings and flatten early choices.

## Changelog entry
v4 Click: Click Upgrades: Add Reinforced Whisk, Golden Spatula, and Turbo Finger Workout.

## Deletion reason
Click only play made idle buildings feel weak. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v4 and restore v3. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v4, in which case delete the saved text and start fresh. Concrete rollback for v4: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add Reinforced Whisk, Golden Spatula, and Turbo Finger Workout.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v3.

## Checks for this version
- The diff above is complete for v4. No section outside the diff changes from v3.
- The rollback above returns to v3 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
