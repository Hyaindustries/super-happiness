# Phase 67: Version 66 artifact

Version: v66
Name: Events: Award Nomination

## Artifact diff from v65
- Add event e4 choices with cookiesFrac 0.15/rep 6 and morale 8/rep 3.
- Sub text states percent cookies, not RP scaling.
- Resolve applies effects then saves.

Before this version the shipped-code shape matched v65 for every section not listed above. Only the lines above change. Apply the diff to the v65 file to rebuild v66.

## Rationale
An award event rewarded reputation play, so Award Nomination was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer campaign hard or stay humble. Expected benefit: Campaign hard gains 15 percent cookies and +6 reputation. Stay humble gives +8 morale and +3 reputation. The risk accepted in this draft was: Draft bonus text called the gain RP scaled, which was wrong.

## Changelog entry
v66 Events: Award Nomination: Offer campaign hard or stay humble.

## Deletion reason
Bonus text promised RP scaled cookies. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v66 and restore v65. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v66, in which case delete the saved text and start fresh. Concrete rollback for v66: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer campaign hard or stay humble.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v65.

## Checks for this version
- The diff above is complete for v66. No section outside the diff changes from v65.
- The rollback above returns to v65 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
