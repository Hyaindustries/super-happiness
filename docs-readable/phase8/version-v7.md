# Phase 8: Version 7 artifact

Version: v7
Name: Click: Click Milestone Toast

## Artifact diff from v6
- Track last milestone level in state rpMilestone style counters per threshold.
- When totalBaked crosses 100, 1000, or 10000, call toast() with the threshold name.
- Remove each toast after 4500 ms in the toast helper.

Before this version the shipped-code shape matched v6 for every section not listed above. Only the lines above change. Apply the diff to the v6 file to rebuild v7.

## Rationale
Players had no feedback at round totals, so early goals felt invisible. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Show a toast at 100, 1K, and 10K total baked. Expected benefit: Toasts at 100, 1K, and 10K total baked mark progress without a new tab. The risk accepted in this draft was: Several toasts can stack and cover the cookie on small screens.

## Changelog entry
v7 Click: Click Milestone Toast: Show a toast at 100, 1K, and 10K total baked.

## Deletion reason
Toasts stacked over the cookie on mobile. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v7 and restore v6. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v7, in which case delete the saved text and start fresh. Concrete rollback for v7: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show a toast at 100, 1K, and 10K total baked.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v6.

## Checks for this version
- The diff above is complete for v7. No section outside the diff changes from v6.
- The rollback above returns to v6 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
