# Phase 77: Version 76 artifact

Version: v76
Name: Prestige: Offline Progress

## Artifact diff from v75
- applyOffline returns early when awayMs < 5000.
- Earned = max(0, netCps) * cappedSeconds * 0.5 when earned > 0.
- Show welcome modal only when earned > 0.

Before this version the shipped-code shape matched v75 for every section not listed above. Only the lines above change. Apply the diff to the v75 file to rebuild v76.

## Rationale
Away time earned nothing, so offline progress was added at half efficiency. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Grant capped offline gains at 50 percent for 2 hours. Expected benefit: Net cookies per second for capped away seconds at 50 percent rewards returning players. The risk accepted in this draft was: The offline modal appeared on quick reloads in this draft.

## Changelog entry
v76 Prestige: Offline Progress: Grant capped offline gains at 50 percent for 2 hours.

## Deletion reason
Offline modal showed on quick reloads. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v76 and restore v75. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v76, in which case delete the saved text and start fresh. Concrete rollback for v76: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Grant capped offline gains at 50 percent for 2 hours.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v75.

## Checks for this version
- The diff above is complete for v76. No section outside the diff changes from v75.
- The rollback above returns to v75 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
