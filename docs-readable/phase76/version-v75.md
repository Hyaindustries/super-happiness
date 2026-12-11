# Phase 76: Version 75 artifact

Version: v75
Name: Prestige: Prestige Display

## Artifact diff from v74
- renderStatsAndBusiness sets statPrestige and statPrestigeMult each render.
- Gain label recomputes prestigeGainNow() each render.
- Prestige button disabled state follows gain > 0.

Before this version the shipped-code shape matched v74 for every section not listed above. Only the lines above change. Apply the diff to the v74 file to rebuild v75.

## Rationale
Prestige totals were invisible, so Stats shows points and multiplier every render. In the Prestige group, prestige ends a run, so prestige changes were judged on gain math, persistence, and confirmation text in this step. The benefit was concrete: Show points and permanent multiplier in Stats. Expected benefit: Players can plan the next rebrand from live Stats values. The risk accepted in this draft was: Display updated only after manual save in this draft.

## Changelog entry
v75 Prestige: Prestige Display: Show points and permanent multiplier in Stats.

## Deletion reason
Display updated only after a manual save. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v75 and restore v74. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v75, in which case delete the saved text and start fresh. Concrete rollback for v75: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show points and permanent multiplier in Stats.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v74.

## Checks for this version
- The diff above is complete for v75. No section outside the diff changes from v74.
- The rollback above returns to v74 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
