# Phase 6: Version 5 artifact

Version: v5
Name: Click: Baker Click Bonus

## Artifact diff from v4
- In computeDerived(), change raw click power to 1 * clickMult * (1 + bakers * 0.02).
- Add baker_cfg perBake 0.03 to the baker staff row in DATA.staff.
- Show +3% production each in the baker description text.

Before this version the shipped-code shape matched v4 for every section not listed above. Only the lines above change. Apply the diff to the v4 file to rebuild v5.

## Rationale
Bakers already existed as a concept, but they did not affect manual clicks, so hiring felt passive only. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Give each baker a small click power bonus. Expected benefit: Each baker now adds a small click bonus, so staff hiring helps active and idle play. The risk accepted in this draft was: The bonus was not shown on the Staff row, so players could not see why clicks rose.

## Changelog entry
v5 Click: Baker Click Bonus: Give each baker a small click power bonus.

## Deletion reason
Bonus was invisible in the Staff tab. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v5 and restore v4. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v5, in which case delete the saved text and start fresh. Concrete rollback for v5: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Give each baker a small click power bonus.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v4.

## Checks for this version
- The diff above is complete for v5. No section outside the diff changes from v4.
- The rollback above returns to v4 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
