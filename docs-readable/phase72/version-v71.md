# Phase 72: Version 71 artifact

Version: v71
Name: Prestige: Rebrand Button

## Artifact diff from v70
- Add prestigeGainNow() with config divisor 100000.
- Gain label shows points and percent bonus (points*10 percent).
- Disable Rebrand when gain is 0.

Before this version the shipped-code shape matched v70 for every section not listed above. Only the lines above change. Apply the diff to the v70 file to rebuild v71.

## Rationale
Runs needed an ending goal, so Rebrand gain was defined from run baked. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Add rebrand gain from run baked with a divisor of 100K. Expected benefit: Points = floor(sqrt(runBaked / 100000)) gives the first point near 100K run cookies. The risk accepted in this draft was: Players could chase 1 point too early in this draft.

## Changelog entry
v71 Prestige: Rebrand Button: Add rebrand gain from run baked with a divisor of 100K.

## Deletion reason
Players could rebrand for 1 point too easily. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v71 and restore v70. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v71, in which case delete the saved text and start fresh. Concrete rollback for v71: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add rebrand gain from run baked with a divisor of 100K.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v70.

## Checks for this version
- The diff above is complete for v71. No section outside the diff changes from v70.
- The rollback above returns to v70 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
