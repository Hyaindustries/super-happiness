# Phase 81: Version 80 artifact

Version: v80
Name: Prestige: Reset Flow

## Artifact diff from v79
- doReset wraps resetGame in confirm with cannot be undone text.
- resetGame preserves prestige fields, removes old key, saves fresh state.
- Top and Stats reset buttons share one handler.

Before this version the shipped-code shape matched v79 for every section not listed above. Only the lines above change. Apply the diff to the v79 file to rebuild v80.

## Rationale
Reset deleted progress with no guard, so confirmation was added before any deletion. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Reset run state, keep prestige, and confirm first. Expected benefit: Reset keeps prestige points, clears the run, and writes a fresh save. The risk accepted in this draft was: Draft removed the save before the confirm returned.

## Changelog entry
v80 Prestige: Reset Flow: Reset run state, keep prestige, and confirm first.

## Deletion reason
Reset removed the save before the confirm in draft. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v80 and restore v79. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v80, in which case delete the saved text and start fresh. Concrete rollback for v80: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Reset run state, keep prestige, and confirm first.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v79.

## Checks for this version
- The diff above is complete for v80. No section outside the diff changes from v79.
- The rollback above returns to v79 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
