# Phase 71: Version 70 artifact

Version: v70
Name: Events: Inspector Gamble

## Artifact diff from v69
- Add event e8 with gambleCookieInspect true on the inspection choice.
- applyEffects rolls Math.random() < 0.5 for gain or reputation loss.
- Toast states the rolled outcome after resolution.

Before this version the shipped-code shape matched v69 for every section not listed above. Only the lines above change. Apply the diff to the v69 file to rebuild v70.

## Rationale
A gamble event tested risk text, so Inspector Gamble was added with a 50/50 outcome. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Add a 50/50 inspection outcome with rep swing. Expected benefit: Full inspection gains 10 percent cookies if impressed, else -8 reputation. Bribe costs 5 percent for +1 reputation. The risk accepted in this draft was: Result toast contradicted the sub note in one draft path.

## Changelog entry
v70 Events: Inspector Gamble: Add a 50/50 inspection outcome with rep swing.

## Deletion reason
Gamble result text contradicted the sub note. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v70 and restore v69. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v70, in which case delete the saved text and start fresh. Concrete rollback for v70: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add a 50/50 inspection outcome with rep swing.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v69.

## Checks for this version
- The diff above is complete for v70. No section outside the diff changes from v69.
- The rollback above returns to v69 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
