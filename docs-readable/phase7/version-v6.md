# Phase 7: Version 6 artifact

Version: v6
Name: Click: Keyboard Cookie

## Artifact diff from v5
- Change the cookie element from div to button with aria-label Bake a cookie.
- Keep the click handler on the button so pointer and keyboard use one path.
- Add :focus-visible outline 2px solid accent with 2px offset in CSS.

Before this version the shipped-code shape matched v5 for every section not listed above. Only the lines above change. Apply the diff to the v5 file to rebuild v6.

## Rationale
A div cookie only worked with a pointer, so keyboard players could not bake. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Make the cookie a real button for Enter and Space. Expected benefit: A real button gives Enter and Space activation plus a visible focus state. The risk accepted in this draft was: The focus outline can hide behind the round border unless offset is set.

## Changelog entry
v6 Click: Keyboard Cookie: Make the cookie a real button for Enter and Space.

## Deletion reason
Focus outline hid behind the cookie border. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v6 and restore v5. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v6, in which case delete the saved text and start fresh. Concrete rollback for v6: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Make the cookie a real button for Enter and Space.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v5.

## Checks for this version
- The diff above is complete for v6. No section outside the diff changes from v5.
- The rollback above returns to v5 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
