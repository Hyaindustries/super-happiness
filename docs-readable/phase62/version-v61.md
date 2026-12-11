# Phase 62: Version 61 artifact

Version: v61
Name: Events: Event Timer

## Artifact diff from v60
- Add nextEventIn state initialized to random in [eventMinSec, eventMaxSec].
- Tick decrements nextEventIn only when no modal is open.
- At zero, triggerEvent() picks a random event row.

Before this version the shipped-code shape matched v60 for every section not listed above. Only the lines above change. Apply the diff to the v60 file to rebuild v61.

## Rationale
The game had no interruptions, so an event timer was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Trigger a random event every 75 to 150 seconds. Expected benefit: An event every 75 to 150 seconds breaks idle routine with a choice. The risk accepted in this draft was: The first event could fire during the tutorial minute.

## Changelog entry
v61 Events: Event Timer: Trigger a random event every 75 to 150 seconds.

## Deletion reason
First event fired during the tutorial minute. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v61 and restore v60. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v61, in which case delete the saved text and start fresh. Concrete rollback for v61: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Trigger a random event every 75 to 150 seconds.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v60.

## Checks for this version
- The diff above is complete for v61. No section outside the diff changes from v60.
- The rollback above returns to v60 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
