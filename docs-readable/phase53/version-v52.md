# Phase 53: Version 52 artifact

Version: v52
Name: Research: Milestone RP

## Artifact diff from v51
- Loop m from milestoneBase 10000 by *10 while m <= totalBaked.
- If level > S.rpMilestone, add (level - rpMilestone)*2 RP.
- Suppress the milestone toast while modalOpen is true.

Before this version the shipped-code shape matched v51 for every section not listed above. Only the lines above change. Apply the diff to the v51 file to rebuild v52.

## Rationale
Milestone timing was vague, so explicit decades 10K, 100K, 1M were set. In the Research group, research points are a saved currency, so research changes were judged on income sources and stacking order in this step. The benefit was concrete: Grant +2 RP at 10K, 100K, 1M and each decade. Expected benefit: Each decade past 10K grants +2 RP and a toast outside modals. The risk accepted in this draft was: Toasts fired during event modals in this draft.

## Changelog entry
v52 Research: Milestone RP: Grant +2 RP at 10K, 100K, 1M and each decade.

## Deletion reason
Toast fired during event modals. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v52 and restore v51. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v52, in which case delete the saved text and start fresh. Concrete rollback for v52: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Grant +2 RP at 10K, 100K, 1M and each decade.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v51.

## Checks for this version
- The diff above is complete for v52. No section outside the diff changes from v51.
- The rollback above returns to v51 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
