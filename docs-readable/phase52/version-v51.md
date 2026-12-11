# Phase 52: Version 51 artifact

Version: v51
Name: Research: Research Points

## Artifact diff from v50
- rpPerSec from researchers and buildings, times rpMult.
- checkRpMilestones grants +2 RP per new decade level past 10K.
- Milestone level is stored so it fires once per level.

Before this version the shipped-code shape matched v50 for every section not listed above. Only the lines above change. Apply the diff to the v50 file to rebuild v51.

## Rationale
Research points needed income sources, so researchers and milestones both grant RP. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Add RP income from researchers and baking milestones. Expected benefit: Steady RP/sec plus decade milestone bonuses give two ways to earn research. The risk accepted in this draft was: Milestone RP triggered more than once in draft tick paths.

## Changelog entry
v51 Research: Research Points: Add RP income from researchers and baking milestones.

## Deletion reason
Milestone RP triggered more than once in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v51 and restore v50. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v51, in which case delete the saved text and start fresh. Concrete rollback for v51: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add RP income from researchers and baking milestones.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v50.

## Checks for this version
- The diff above is complete for v51. No section outside the diff changes from v50.
- The rollback above returns to v50 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
