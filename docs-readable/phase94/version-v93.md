# Phase 94: Version 93 artifact

Version: v93
Name: Themes and Formats: Pop Revision

## Artifact diff from v92
- Draft increased button padding and font weights globally.
- Reverted to shipped padding 8-11px and weight 650.
- Recorded in copy-10-tones.md as a rejected pop pass.

Before this version the shipped-code shape matched v92 for every section not listed above. Only the lines above change. Apply the diff to the v92 file to rebuild v93.

## Rationale
A pop pass doubled control sizes to test emphasis. In the Themes and Formats group, presentation drafts were judged against the simple palette and one file rule in this step. The benefit was concrete: Double padding and font weights on all buttons. Expected benefit: Larger padding and weights were tried on buy and tab buttons. The risk accepted in this draft was: Oversized controls crowded small screens.

## Changelog entry
v93 Themes and Formats: Pop Revision: Double padding and font weights on all buttons.

## Deletion reason
Oversized controls crowded small screens. This exact form was deleted at publishing. Any part that tested well was merged into the later final file in changed form.

## Rollback plan
Discard v93 and restore v92. Re-run the syntax check. Keep save key `cookieTycoonSaveV1` unless the save fields changed in v93, in which case delete the saved text and start fresh. Concrete rollback for v93: revert only the diff lines above, in reverse order. Re-run the JavaScript syntax check on the reverted file. Reload the page and confirm the counter and save still work. If the diff touched save fields (Double padding and font weights on all buttons.), delete localStorage key `cookieTycoonSaveV1` for this site before reopening, because old saved fields may not match v92.

## Checks for this version
- The diff above is complete for v93. No section outside the diff changes from v92.
- The rollback above returns to v92 by reversing the listed lines only.
- Costs, gates, and caps named in the diff match DATA values in the shipped game where the part was kept.
- This file contains no em dash characters.
