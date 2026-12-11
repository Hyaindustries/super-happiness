# Phase 85: Version 84 artifact

Version: v84
Name: Interface: Stats Tab

## Artifact diff from v83
- Add statTotal, statRun, statClicks, statBuildings, statTime, statPrestige, statEvents rows.
- playTimeRun increments by dt in tick only.
- fmtClock formats h:mm:ss or m:ss.

Before this version the shipped-code shape matched v83 for every section not listed above. Only the lines above change. Apply the diff to the v83 file to rebuild v84.

## Rationale
Lifetime totals had no home, so a Stats tab was added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Show lifetime totals, play time, prestige, and events seen. Expected benefit: Total baked, run baked, clicks, buildings, play time, prestige, and events seen live in Stats. The risk accepted in this draft was: Play time counted while the tab slept in draft paths.

## Changelog entry
v84 Interface: Stats Tab: Show lifetime totals, play time, prestige, and events seen.

## Deletion reason
Play time counted while the tab slept in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v84 and restore v83. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v84, in which case delete the saved text and start fresh. Concrete rollback for v84: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show lifetime totals, play time, prestige, and events seen.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v83.

## Checks for this version
- The diff above is complete for v84. No section outside the diff changes from v83.
- The rollback above returns to v83 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
