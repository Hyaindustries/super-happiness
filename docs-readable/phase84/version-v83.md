# Phase 84: Version 83 artifact

Version: v83
Name: Interface: Memory Estimate

## Artifact diff from v82
- Estimate = htmlBytes + saveBytes + domNodes*150.
- Header prefixes hidden-heap text with ~ and est. hidden by browser.
- Stats detail states Browser heap note: Not reported by this browser.

Before this version the shipped-code shape matched v82 for every section not listed above. Only the lines above change. Apply the diff to the v82 file to rebuild v83.

## Rationale
Hidden heap values left a blank panel, so a labelled estimate was added. In the Interface group, the player reads rates constantly, so interface changes were judged on header clarity and small screens in this step. The benefit was concrete: Show a labelled estimate when heap values are hidden. Expected benefit: HTML bytes plus save bytes plus 150 bytes per DOM node estimates page memory with a clear note. The risk accepted in this draft was: An estimate can be misread as exact without the note.

## Changelog entry
v83 Interface: Memory Estimate: Show a labelled estimate when heap values are hidden.

## Deletion reason
Estimate needed a clear note that it is not exact. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v83 and restore v82. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v83, in which case delete the saved text and start fresh. Concrete rollback for v83: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Show a labelled estimate when heap values are hidden.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v82.

## Checks for this version
- The diff above is complete for v83. No section outside the diff changes from v82.
- The rollback above returns to v82 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
