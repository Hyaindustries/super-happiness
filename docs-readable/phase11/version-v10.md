# Phase 11: Version 10 artifact

Version: v10
Name: Click: Click Bounce

## Artifact diff from v9
- Add #cookie:active transform scale(.97) in CSS.
- Keep the transition at 60 ms so release returns quickly.
- No JavaScript change is needed for this draft.

Before this version the shipped-code shape matched v9 for every section not listed above. Only the lines above change. Apply the diff to the v9 file to rebuild v10.

## Rationale
Press feedback was only the counter change, so the draft tried a stronger press animation. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Scale the cookie briefly on each press. Expected benefit: A brief scale change confirms the press at the pointer location. The risk accepted in this draft was: Bouncing on every press feels unstable at fast click rates.

## Changelog entry
v10 Click: Click Bounce: Scale the cookie briefly on each press.

## Deletion reason
Bounce on every press felt unstable. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v10 and restore v9. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v10, in which case delete the saved text and start fresh. Concrete rollback for v10: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Scale the cookie briefly on each press.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v9.

## Checks for this version
- The diff above is complete for v10. No section outside the diff changes from v9.
- The rollback above returns to v9 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
