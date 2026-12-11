# Phase 68: Version 67 artifact

Version: v67
Name: Events: Slow Week

## Artifact diff from v66
- Add event e5 with cookiesFrac 0.08/rep -2 and morale -5 choices.
- Both subs state the tradeoff in one line.
- No price change is applied by this event.

Before this version the shipped-code shape matched v66 for every section not listed above. Only the lines above change. Apply the diff to the v66 file to rebuild v67.

## Rationale
A downturn event tested patience versus discounting, so Slow Week was added. In the Events group, events interrupt routine, so event changes were judged on stated costs and one modal at a time in this step. The benefit was concrete: Offer flash sale or ride it out. Expected benefit: Flash sale gains 8 percent cookies at -2 reputation. Riding it out costs -5 morale. The risk accepted in this draft was: Flash sale wording was unclear in draft.

## Changelog entry
v67 Events: Slow Week: Offer flash sale or ride it out.

## Deletion reason
Flash sale text was unclear in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v67 and restore v66. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v67, in which case delete the saved text and start fresh. Concrete rollback for v67: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Offer flash sale or ride it out.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v66.

## Checks for this version
- The diff above is complete for v67. No section outside the diff changes from v66.
- The rollback above returns to v66 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
