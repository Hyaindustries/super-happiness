# Phase 87: Version 86 artifact

Version: v86
Name: Interface: Floating Numbers

## Artifact diff from v85
- spawnFloat positions by clientX/clientY minus stage rect, center fallback for keyboard.
- Label text is +formatted click value.
- setTimeout removes the span after 1000 ms.

Before this version the shipped-code shape matched v85 for every section not listed above. Only the lines above change. Apply the diff to the v85 file to rebuild v86.

## Rationale
Click feedback at a distance was weak despite toasts, so floating numbers were kept at the click point. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Show +N at the click point for one second. Expected benefit: +N labels rise from the pointer and fade in one second beside the permanent counter. The risk accepted in this draft was: Rapid clicks stack labels over the cookie.

## Changelog entry
v86 Interface: Floating Numbers: Show +N at the click point for one second.

## Deletion reason
Floats lingered on rapid clicking. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v86 and restore v85. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v86, in which case delete the saved text and start fresh. Concrete rollback for v86: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show +N at the click point for one second.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v85.

## Checks for this version
- The diff above is complete for v86. No section outside the diff changes from v85.
- The rollback above returns to v85 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
