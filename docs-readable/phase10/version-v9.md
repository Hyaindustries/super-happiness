# Phase 10: Version 9 artifact

Version: v9
Name: Click: Click Sound Draft

## Artifact diff from v8
- Create one AudioContext lazily on first cookie click.
- Play a 60 ms sine blip at about 600 Hz on each click.
- No sound files are loaded. Remove the draft at publishing.

Before this version the shipped-code shape matched v8 for every section not listed above. Only the lines above change. Apply the diff to the v8 file to rebuild v9.

## Rationale
Click feedback was visual only, so the draft tried sound for extra feel. In the Click group, manual baking is the first verb the player learns, so click changes were judged before any idle system in this step. The benefit was concrete: Add optional click sounds with Web Audio. Expected benefit: Web Audio can play a short tone with no external sound file. The risk accepted in this draft was: Audio needs a user gesture policy and adds code with no gameplay effect.

## Changelog entry
v9 Click: Click Sound Draft: Add optional click sounds with Web Audio.

## Deletion reason
Sound needs assets the file forbids externally. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v9 and restore v8. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v9, in which case delete the saved text and start fresh. Concrete rollback for v9: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Add optional click sounds with Web Audio.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v8.

## Checks for this version
- The diff above is complete for v9. No section outside the diff changes from v8.
- The rollback above returns to v8 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
