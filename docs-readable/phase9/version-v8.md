# Phase 9: Version 8 artifact

Version: v8
Name: Click: Rapid Click Guard

## Artifact diff from v7
- In the tick loop, compute frame seconds from performance.now().
- Clamp frame to a maximum of 1 second before adding to the accumulator.
- Advance the fixed 100 ms step only while accumulator >= step.

Before this version the shipped-code shape matched v7 for every section not listed above. Only the lines above change. Apply the diff to the v7 file to rebuild v8.

## Rationale
After a tab sleep, a large frame delta could grant a sudden jump of cookies. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Cap frame delta after tab sleep to stop jumps. Expected benefit: Capping frame time to 1 second stops a sleep jump while offline gains handle away time separately. The risk accepted in this draft was: A slow device loses a little production for one tick after the cap.

## Changelog entry
v8 Click: Rapid Click Guard: Cap frame delta after tab sleep to stop jumps.

## Deletion reason
Guard also slowed a slow device for one tick. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v8 and restore v7. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v8, in which case delete the saved text and start fresh. Concrete rollback for v8: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Cap frame delta after tab sleep to stop jumps.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v7.

## Checks for this version
- The diff above is complete for v8. No section outside the diff changes from v7.
- The rollback above returns to v7 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
