# Phase 78: Version 77 artifact

Version: v77
Name: Prestige: Offline Cap

## Artifact diff from v76
- Add offlineCapMs 2*60*60*1000 and offlineEfficiency 0.5 in DATA.config.
- Modal appends capped at only when awayMs > cap.
- Minutes shown use capped time.

Before this version the shipped-code shape matched v76 for every section not listed above. Only the lines above change. Apply the diff to the v76 file to rebuild v77.

## Rationale
Uncapped away time broke balance, so a 2 hour cap was added before earning math. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Cap away time at 2 hours before earning math. Expected benefit: Capped time = min(awayMs, 7200000) bounds offline gains to two hours. The risk accepted in this draft was: Cap wording appeared even under the cap in this draft.

## Changelog entry
v77 Prestige: Offline Cap: Cap away time at 2 hours before earning math.

## Deletion reason
Cap text appeared even under the cap. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v77 and restore v76. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v77, in which case delete the saved text and start fresh. Concrete rollback for v77: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Cap away time at 2 hours before earning math.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v76.

## Checks for this version
- The diff above is complete for v77. No section outside the diff changes from v76.
- The rollback above returns to v76 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
